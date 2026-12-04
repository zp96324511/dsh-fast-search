# 性能诊断与修复记录（0.7.0）

> 背景：2026-12-03，yhzp 设备报告「全文搜索」面板打开需要几十秒，且打开后宿主整体持续卡顿。
> 本文档记录完整测量数据与修复，作为后续性能回归的基准。

## 现象与假象

- DevTools 网络面板里 `/status` 15.92s、`/update` 6.60s、`/describe` 4.56s 全部标 `client.js:499`——
  那是 dsh-mobile-upgrade 包的 fetch 兜底行号，**与请求归属无关**；宿主自身的 RPC 是被连累的。
- 慢的不是浏览器渲染，是宿主 Node 进程：每个 `/status` 把 740MB 索引库整读一遍并做 FTS5 全表统计。

## 实测（yhzp，2026-12-03，dsh-fast-search@0.6.3）

| 项 | 值 |
|---|---|
| 索引库 | 740,429,824 B（706 MiB），40min 再涨 2MB |
| 原始会话 | 649 文件 / 206.1MB（库是源数据的 3.5 倍） |
| `docs` 存活 | 176,867 条，`max(rowid)=1,914,023` → **9.8 倍墓碑冗余** |
| `dbstat` 大头 | docs_data 297.9MB + docs_content 271.4MB（大半是死记录） |
| `GET /status`（冷） | **12.37s**；×6 并发每个 **47.9–48.9s**（互相踩冷缓存） |
| `readFile(706MB)` 整读 | 1118–1342ms——只为拿一个长度 |
| `count(*) FROM docs` | 冷 2.5s / 热 0.36s（扫全部墓碑） |
| 面板打开序列 | 3 个并发 `probeBase` 各打一次 `/status` + `statusApi` 第 4 次 |
| embedding 期间 | 每 1.5s 拉一次重 `/status`（bge 服务 2.8s/call，phase 长期 embedding） |

## 根因链

1. **R1** `/status` 的 `dbBytes` 用 `readFile` 整读 + `stats()` 对 FTS5 做 `count(*)`。
2. **R2** 面板挂载三个 effect 并发探测，`probeBase` 无 in-flight 去重，4 次 `/status`。
3. **R3** embedding 阶段每 1.5s 轮询重 `/status` → 740MB 反复整读 → 事件循环被堵 → 全宿主卡。
4. **R4** 会话日志只追加，但 0.6.x 每次「文件一变就整文件重灌」（DELETE 只写墓碑 + 全量 INSERT），
   高频追加把 rowid 从 17.6 万顶到 191 万。
5. **R5** 语义引擎远端失败不退避，`phase` 停在 embedding，喂大 R3。

## 修复（0.7.0）

| 编号 | 改动 | 效果 |
|---|---|---|
| F1 | `dbBytes` 改 `stat`（含 `-wal`） | 单次 `/status` 12.4s → 热 <50ms |
| F2 | `stats().docs` 走 `files` 水位线求和 | 摆脱墓碑对统计的影响，毫秒级 |
| F3 | `workspaces()` 走 `sessions`/`files` 小表聚合 | 0.4–0.6s → <5ms；`updatedAt` 仍取「最后一条消息时间」（`sessions.last_doc_time`，写文件时算好） |
| F4 | `probeBase` in-flight 去重 + 载荷复用 | 面板打开 4×`/status` → 1 次 |
| F5 | embedding 轮询走轻量 `/vectors` + 5 次无变化退避到 15s | 断掉「远端慢 → 轮询密 → 宿主卡」 |
| F6 | 追加式索引（`files.docs` 做文档光标，只 INSERT 新增） | 终结墓碑膨胀；文件变小仍整文件 replace 兜底 |
| F7 | `store.compact()`（FTS5 optimize + VACUUM），首轮对账后自动一次；`POST /reindex {"compact":true}` 手动 | 740MB 预期回落 200–250MB，`freelist_count` 归零，`count(*)` 回到毫秒级 |
| F8 | 连续嵌入失败 ≥ `maxConsecutiveErrors`（默认 5）自动暂停；探活成功自动恢复 | 远端故障不再空转 |

## 设计取舍：为什么光标是文档数而不是字节偏移

交接文档最初提议 `files.bytes_indexed` 字节偏移 + 只解码尾部。实测 Node 的
`zstdDecompressSync` 可以解多帧拼接（帧对齐时），但**无法保证宿主追写字节时帧一定对齐**——
非帧对齐的尾部偏移不可独立解压。所以光标改用 `files.docs` 水位线：解码是确定性的、追加不改前缀，
「已索引 N 条文档」的前缀稳定性比字节偏移强，且对明文 `.jsonl` 与 `.jsonl.zstd` 都成立。
代价是每次追加仍要整文件解码（1–3ms/文件，实测可忽略），换来的是**永不 DELETE 前缀**。

## 验证命令（升级后本地直连）

```powershell
curl.exe -s -o NUL -w "status: %{time_starttransfer}s`n" http://127.0.0.1:10551/plugin-api/dsh-fast-search/status
curl.exe -s -o NUL -w "workspaces: %{time_starttransfer}s`n" http://127.0.0.1:10551/plugin-api/dsh-fast-search/workspaces
Get-Item D:\DeepSeekHarness\data\storages\fast-search.db | Select-Object Length
```

期望：`status`/`workspaces` 热请求 <50ms / <5ms；首轮对账完成后库尺寸明显回落（compact 后 200–250MB）；
面板打开只有 1 次 `/status`（+1 `/workspaces`、`/update`），1s 内就绪。
