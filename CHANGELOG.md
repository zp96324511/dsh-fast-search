# 变更记录

## 0.7.2 — 2026-12-07

**面板恢复「可见的实时性」+ 修复 F8 自动暂停后无法自愈。**

0.7.0/0.7.1 的性能修复把建库轮次压到 0.3~3 秒后，面板「打开时正在建库才启动 1.5s 轮询」的
老逻辑几乎永远等不到触发时刻——状态行冻结在挂载快照上，看起来像索引死了（数据实际一直在涨）。
本次让面板空闲时也能证明自己活着，并顺手修掉两个真实缺陷：

- **状态行新增「最近同步 n 秒前 +m 块」**：宿主记录最近一轮有产出的建库（`lastRound`），
  打开面板即可见，不必撞见 building 阶段。
- **空闲低频刷新**：语义启用且空闲时面板每 30s 拉一次轻量 `/vectors`（不打重 `/status`），
  块数与「最近同步」跟着走；标签页隐藏（`document.hidden`）时暂停。
- **docsTotal 计数缓存 TTL 10s → 60s**：30s 的轮询不再每次都顶穿缓存触发一次 FTS count。
- **修复探活失败被缓存**：`probe()` 此前无条件缓存结果，一次失败后所有探活（含自愈）
  都命中失败缓存短路，远端恢复也永远探不到；现在只缓存成功结果。
- **修复 F8 自愈不可达**：自动暂停（连续嵌入失败 ≥ maxConsecutiveErrors）后，sweep 定时器
  跳过 paused、路径队列只攒不跑，全流程再无任何路径调用 `sync()`——「探活成功自动恢复」
  的代码永远轮不到执行，只能重启宿主。现在自动暂停当场起一个 60s 低频探活定时器，
  探活成功即解停并补一轮同步；`stop()` 时清理。

## 0.7.1 — 2026-12-04

**修复面板加载卡顿与宿主被拖慢：`/status` 从冷 12.4s（并发 48s）降到热 <50ms，索引库不再墓碑膨胀。**

yhzp 设备上的完整诊断（740MB 库 / 174 万墓碑 / 面板一开 4 次并发 `/status`）定位出三条正反馈链：
`/status` 每次 `readFile` 整读 740MB 只为量一个字节数；`stats()`/`workspaces()` 对 FTS5 全表做统计（扫墓碑）；
高频追加的会话被整文件重灌（DELETE 只写墓碑），库越膨胀统计越慢。全部按根因修复：

- `src/router.js`（F1）：`dbBytes` 改用 `stat`（含 `-wal`），不再整读数据库文件。
- `src/store.js`（F2）：`stats()` 的 `docs` 走 `files` 表水位线求和（B-tree 小表），
  不再对 FTS5 做 `count(*)`；口径与 FTS 存活文档一致（`replaceFile`/`appendDocs`/`removeFile` 同步维护）。
- `src/store.js`（F3）：`workspaces()` 改从 `sessions`/`files` 小表聚合（`SUM(files.docs)`），
  不再扫 FTS5。`updatedAt` 仍是「最后一条消息时间」：`sessions` 新增 `last_doc_time`，
  写文件时顺手存 `max(doc.time)`（老库打开时自动加列，`compact()` 回填历史行；未回填前回退到索引时刻）。
  同刻并列时按 `cwd` 兜底排序，结果稳定。
- `client.js`（F4）：`probeBase` 加 in-flight 去重——面板挂载的三个并发 effect 只发一次探测；
  探测载荷在 2s 内被 `statusApi` 复用，面板打开从 4 次 `/status` 降到 1 次。
- `client.js`（F5）：embedding 阶段的轮询改打轻量 `GET /vectors` 并并入 status，
  连续 5 次 progress 无变化退避到 15s；全文对账（短促）仍走 `/status`。
- `src/indexer.js` + `src/store.js`（F6）：**追加式索引**——会话日志严格只追加，
  文件变大时只 INSERT 新增文档（`store.appendDocs`，`files.docs` 水位线做文档光标），
  不再 DELETE 前缀重灌，终结 FTS5 墓碑膨胀（rowid 从 191 万的增长曲线断掉）；
  文件变小/重写仍走整文件 replace 兜底。zstd 多帧拼接实测可整体解压，但字节偏移不保证帧对齐，
  所以光标用文档数而不是字节偏移，明文与压缩两种格式都正确。
- `src/store.js` + `src/indexer.js` + `src/router.js`（F7）：`store.compact()` 一次性空间回收
  （FTS5 `optimize` 合并段 + `VACUUM`，740MB 预期回落 200–250MB）；首轮对账全部成功后自动执行一次，
  也可 `POST /reindex {"compact":true}` 手动触发。VACUUM 独占锁库，只在空闲期跑。
- `src/vectors.js`（F8）：`VectorEngine` 记录连续嵌入失败次数，达到 `maxConsecutiveErrors`（默认 5，0 关闭）
  自动暂停并写明原因；探活成功或手动恢复后自动解停。远端故障不再空转轮询。
- 测试：`query-smoke` 断言 F2/F3 聚合口径与 F6 追加（rowid 保留），并覆盖老库 `sessions.last_doc_time`
  补列与回填；`http-smoke` 增加预膨胀库上 `/status` 快速返回 + `compact()` 后 `freelist_count` 归零
  且检索仍可用；`client-smoke` 断言挂载只探测一次 `/status`、embedding 轮询走 `/vectors`；
  `vectors-smoke` 断言 F8 自动暂停/自动恢复。
- CI：自检拆成分步（清单 / 语法 / 每个冒烟各一步），失败时直接定位到具体测试；测试失败输出
  `::error::`，GitHub Actions 会生成可读注解。
- 文档：README 实测表补充 0.7.1 的 `/status` 数据；`docs/perf.md`（新增）记录本次诊断的完整数据。

## 0.6.3 — 2026-11-23

**语义建库中不再显示「复用率」，建完之后才统计。**

建库中的复用率是 `progress.reuseRatio`（复用引用 / 本轮新增引用），它回答的是「这一轮省了多少次嵌入」，
不是语料去重率：从空库重建时根本没有旧向量可复用，全程恒为 0%，而建完之后按「1 − 唯一内容/引用」算
立刻变成几十个百分点。实测 v0.6.2 面板在 49,522/49,853 时显示「复用 0%」，看着就像复用整个失效了。

- `client.js`：建库行只保留「语义索引 x/y · n 块/秒」；复用率改由 `reusePercent(vec)` 在**跑完之后**
  按 `1 − 唯一内容/引用` 算，`progress.phase` 不是 `idle`（暂停、出错也算）时不显示。
- 测试：`client-smoke` 断言建库中即使宿主给了 `reuseRatio` 也不渲染复用率、暂停时同样不渲染；
  空闲时仍按 1−唯一/引用 报 36%。
- 文档：`docs/semantic.md` 说明 `progress.reuseRatio` 只是诊断字段、面板不显示，以及两种口径的差别。

## 0.6.2 — 2026-11-16

**语义阈值 0.45 → 0.55，并把判定过程显示到面板上。**

23,339 块的生产库副本复测：相关查询 top 0.587–0.808，无关查询最高 0.463（天气）、0.419（电影）。
旧的 0.45 落进无关区，天气类查询能过门；0.55 两边各留 0.037 / 0.087 的余量。

- `src/vectors.js`：`DEFAULT_VECTORS.minScore` 升到 `0.55`；抽出 `ITEM_FLOOR_RATIO = 0.75`；
  `semanticSearch()` 的**所有**返回分支（disabled / empty / 无候选 / no-match / ok）都带
  `threshold` 与 `floor`；`status()` 新增 `minScore` 与 `minItemScore`（0.4125）。
- `src/search.js`：`semantic` 对象在成功和空结果里都带 `threshold` / `floor`；
  RRF 融合时 `both` 条目也带上 `similarity`，面板才能统一显示余弦分。
- `client.js`：语义下拉旁显示本轮阈值；meta 行显示最高分；`no-match` 时直接写
  「最高 x < 阈值 y」；每条结果右侧显示分数——向量/两路命中显示 `相似度 0.xxx`
  （按阈值拉亮度），只有全文命中的显示 `融合 0.0xxx`（虚线圈，避免和相似度混着比大小）；
  `both` 条目补「全文+语义」徽标。
- 测试：`vectors-smoke` 断言阈值/下限随结果返回、`minScore` 真的读配置、`both` 带 `similarity`；
  `http-smoke` 断言 `/status` 的 `minScore`/`minItemScore` 与 `no-match` 的阈值；
  `client-smoke` 断言阈值、最高分、相似度、融合分都渲染出来。
- 文档：README 与 `docs/semantic.md` 更新复测数据与 0.55；示例 patch 同步。

## 0.6.1 — 2026-11-13

**面板的语义进度改报「块/秒 + 复用率」。**

0.6.0 上线后看着像没提速：面板报的是「字符/秒」，而去重之后重复块完成时字符增量为 0，
字符率被稀释（实测 1,346–1,379，反而低于 0.5.x 的 1,443–1,613）。进度条的单位本来就是块，
速率跟着块走才和看到的进度一致。

- `src/vectors.js`：`progress` 新增 `chunkRate`（块/秒）、`reuseRatio`（复用引用 / 本轮新增引用）、
  `reusedChars`（复用省下的字符，仅统计）；`etaMs` 改由 `chunkRate` 倒推。
  `progress.reused` 修正为**引用条数**（此前误存字符数，与文档口径不一致）。
- `client.js`：建库中显示 `语义索引 9,000/13,219 · 42.5 块/秒 · 复用 38%`；
  空闲时显示 `语义索引 26,994 块 · 唯一 16,661 · 复用 38%`（静态去重率）。
  宿主没有 `chunkRate`（旧版）时自动省略速率段，不显示假数据。
- 测试：`vectors-smoke` 断言 `reused` 是条数、纯复用一轮的 `reuseRatio === 1`；
  `http-smoke` 断言 `/status` 暴露 `chunkRate`/`reuseRatio`；`client-smoke` 断言两种状态行的文案与取值。

## 0.6.0 — 2026-11-13

**建库提速约 3.5×：内容级向量复用 + 并发请求 + 向量表去重存储。**

三件事是叠加的：同一段文本只嵌一次（实测省掉 49% 的字符量）、请求改成 N 路并行
（2 路实测 1.9×）、存储从「每行一份向量」改成「一份内容 + 多条引用」。5.09M 字符的全量建库
从约 42 分钟降到约 12 分钟。

- `src/store.js`：向量表拆成 `vec_content(hash PK, scale, vec)` + `vec_refs(path, hash, chunk_ix,
  rid, start, len)`，新增 `vec_refs_hash` 索引；`migrateVectorSchema()` 在打开库时把 0.5.x 的
  `vec_chunks` 一次性迁过去（同 hash 只留一份）并删旧表——**不重建全文索引、不重新嵌入**。
  `SCHEMA_VERSION` 升到 2，但迁移是就地完成的，旧库不会整体重建。
- `src/vectors.js`：`VectorStore` 改为按唯一内容分配内存槽位（`hashes` / `hashSlots` /
  `refsByHash`），`search()` 每份内容只算一次点积，命中后再从引用里挑一条满足筛选的位置；
  `insertMany()` 对已有内容只写引用、不再要求传向量。
- `src/vectors.js`：扫描阶段跨文件按 hash 分组，库里已有的内容直接补引用（`progress.reused`），
  只把真正的新内容送去嵌入；`progress.charsTotal` 改为「去重后待嵌字符」，ETA 因此变准。
- `src/embed.js`：`Embedder` 新增 `concurrency`（默认 1，上限 4）。`embedTexts()` 按 `batch`
  切片后由 N 条 lane 并行请求，结果按下标回填，顺序与输入严格一致；任一路失败即整批失败。
- 配置新增 `vectors.concurrency`；`batch` 建议回到 8（实测 8→64 总吞吐不变，只是拉长单请求）。
  CLI 增加 `--concurrency`。
- `/vectors` 与 `/status` 增加 `contents`、`batch`、`concurrency`、`progress.reused`。
- 实测（2026-11-13，硬件升级后的 bge 服务，48 个真实块 / 21,529 字符）：串行 2.0k 字符/秒；
  2 路 3.9k（1.9×）；4 路 3.6–3.8k（无增益）；8 路 HTTP 502。批大小 8/16/32/64 的串行吞吐一致。
  服务端没有文本级缓存，所以内容去重的收益是真实的。
- 测试：`vectors-smoke` 增加「跨文件只嵌一次」「第三场会话零嵌入调用」「删一条引用不误删内容」
  「concurrency=2 并行且顺序正确」「concurrency=1 严格串行」「0.5.x 老库自动迁移」六组断言。

## 0.5.0 — 2026-11-11

**新增「消息类型」筛选。** 除工作区和时间窗，结果还可以按会话事件的 `type` 收窄：
用户 / 助手 / 工具调用 / 工具结果 / 会话标题；芯片可多选（取并集），不选就是全部类型。

- `src/store.js`：新增 `KIND_VALUES` 与 `normalizeKinds()`——事件全名（`tool/result`）和短名
  （`user` / `assistant` / `tool` / `result` / `title`）等价，未知值忽略而不是报错；
  `createFilter` 接受 `kinds`，`#filterClauses` 把它拼进与工作区/时间同一个 `WHERE`，
  `ridFilter` 同步约束语义召回的候选集，`filters.kinds` 回显规范化后的数组。
- `src/router.js`：`/search` 接受 `kinds`（数组或逗号/空白分隔字符串）与单值别名 `kind`；
  `filters.kinds` 回显事件全名，认不出时回 `null`。
- `client.js`：筛选行新增「类型」芯片组（全部 + 五种类型），切换立即重跑当前查询，
  选择与工作区/时间一起存 `localStorage`；筛选回显与结果徽标都覆盖 `session/title`
  （此前落进「记录」）。`system/message` 不做开关——它默认不进索引，摆一个永远 0 条的
  按钮只会让人怀疑搜索坏了。
- `cli.mjs`：`search --kind user,assistant,tool,result,title`，别名与 HTTP 同一套归一逻辑。
- 测试：`query-smoke` 增加类型/别名/组合/`ridFilter` 断言；`http-smoke` 增加数组、单值、
  未知值与「语义召回受类型约束」；`client-smoke` 增加芯片默认态、多选叠加与请求体断言。
- 索引结构不变（`kind` 列早已存在于 `docs`），升级**不需要**重建索引。

## 0.4.4 — 2026-11-10

**搜索改为显式触发。** 面板已经有「搜索」按钮，输入框的实时检索（160ms 防抖）随之移除：
打字只更新草稿，不再每敲一个字就发一轮查询。

- `client.js`：`onChange` 只写 `text` / `memory.text`；`DEBOUNCE_MS` 与防抖计时器一并删除，
  检索只由「搜索」按钮或 `Enter` 触发。
- `Enter` 按草稿是否改过分流：词改过 → 先检索新词；词没改 → 保持原来的「打开第一条命中」。
- 只输入、未检索时，空态提示「按 Enter 或点右侧「搜索」开始检索」，不再误报「没有找到匹配的会话」。
- 筛选、日期、语义开关切换仍立即重跑当前查询（一次性动作，不需要再点按钮）。
- 更新 `test/client-smoke.mjs`：输入不自动发请求、未检索空态提示、回车检索新词；
  `bench/cdp-verify.mjs`、`bench/cdp-click.mjs` 改为输入后点「搜索」。
- 不涉及索引、API 与查询语义；升级后不需要重建索引。

## 0.4.3 — 2026-11-09

**修正索引的数据根。** `sessionsDir` / `dbPath` 的默认值不再写死 `~/.dsh`，改为与 DSH 同口径：
显式配置 > `$DSH_HOME` > `~/.dsh`。

- 病灶：`DSH_HOME` 不在用户目录的机器（如 Windows 上 `D:\DeepSeekHarness\data`）会去索引
  `C:\Users\<user>\.dsh\sessions`——那往往是一份历史遗留的旧 home。表现是工作区下拉只剩几个
  旧项目、近期会话一条都搜不到，而界面本身毫无异常，很容易被误判成前端 bug
  （yhzp 实测：16 场 / 2,024 条 / 2 个工作区，真实数据是 520 个会话日志、19 个项目目录）。
- 修复：`index.js` 新增 `resolveDataPaths()`，复用 `update.js` 已有的 `resolveDshHome()`
  ——升级通道早就按 `$DSH_HOME` 找 profile，只有索引这两条路径没跟上，属于插件内部不自洽。
- 升级影响：`DSH_HOME` 与 `~/.dsh` 相同的机器（含 win10）行为逐字节不变；不同的机器第一次
  启动会在 `$DSH_HOME/storages/fast-search.db` 全量重建索引（会话日志本来就可重建），
  旧位置那份索引的是错误目录，可以直接删。
- 新增 `test/paths-smoke.mjs`：`$DSH_HOME` 生效、显式配置优先、空白 `$DSH_HOME` 回退、
  默认 `~/.dsh` 四组断言，并接进 `npm run check` / `npm test`。

## 0.4.2 — 2026-11-09

**修正运行要求。** 功能与 0.4.1 相同；0.3.0 起存储层直接使用内置 `node:sqlite`，
但 `engines` 仍写着 Node 20，CI 也还覆盖 20——实际从 Node 22.13 起才不需要
`--experimental-sqlite` 开关。

- `engines.node` 改为 `>=22.13.0`，README 安装段写明运行要求。
- CI 矩阵从 `20/22/24` 改为 `22/24/26`，避免再出现「Node 20 装不上却发布成功」。
- 不涉及查询、索引、API 或面板行为；从 0.4.1 升级不需要重建索引。

## 0.4.1 — 2026-11-09

**面板布局与升级流程调整。** 不改查询、索引和 API 语义，只调整控件位置与安全边界。

- 过滤组件与语义开关统一移到搜索框上方；语义开关从「点击循环」的按钮改成原生下拉
  （关 / 自动 / 开），宿主没启用向量服务时下拉禁用并显示「关」。
- 空态与无结果提示写详细：空格、`AND`/`&`、`OR`/`|`、括号分组、`"短语"`、词尾 `*` 前缀，
  都给了可直接照抄的示例。
- 「重建索引」按钮移到状态行，紧跟「x 条消息 · 语义索引 x/x」之后，并保留禁用与进度。
- 升级完成或检测到磁盘版本更新（`stale`）时只提示「请手动重启 dsh web」；移除面板重启按钮、
  客户端 `/update/restart` 调用、宿主重启端点与 `respawn.cjs`。宿主可能由外部脚本带自定义参数、
  端口和环境变量拉起，插件不再替用户操作宿主进程。
- 搜索框右侧增加「搜索」按钮；`Enter` 仍保持打开第一条命中的行为。
- 时间筛选增加自定义起止日期（本地时区、含首尾两天，可只填一端），快捷档 `1 天 / 1 周 / 1 月`
  仍是一键选择；自定义区间与工作区、语义召回继续共用同一组筛选。
- 重建索引按钮不再被状态文字推到最右边，版本号移到重建按钮之后；原生下拉和日期框显式声明
  `color-scheme`，宿主深色主题下不再出现白底白字弹层。
- 更新 client 冒烟（控件顺序、语义下拉、状态行顺序、搜索按钮、日期区间、版本号位置、无重启入口）
  与 update 冒烟（重启端点不再认领）。

## 0.4.0 — 2026-11-09

**查询组合与结果筛选。** 搜索框不再只能「所有词同时出现」：`且 / 或 / 括号` 可以自由组合；
结果可以按工作区（项目）和 `1 天 / 1 周 / 1 月` 收窄，全文命中、总数、分组与语义召回共用同一组条件。

- 重写 `src/tokenize.js` 的查询编译：递归下降解析器，支持 `AND`/`OR`/`且`/`或`/`&`/`|`（含全角）、
  `()`/`（）`、`"..."`/`“...”` 短语、词尾 `*` 前缀；优先级 `AND > OR`，相邻词仍是隐式 AND。
  纯词查询完全保留旧行为（空格 AND、最后一个 ASCII 词自动前缀），布尔查询要前缀必须显式写 `*`。
- 语法错误不再等于 0 条：括号不匹配、运算符缺词等会降级为「全部词 AND」，响应里带
  `syntax: "fallback"` 与 `parseError`，面板显示提示而不是让用户以为搜不到。
- `store.search()` 新增 `workspace` / `since` / `until` 筛选：工作区精确匹配 `sessions.cwd`
  （`COLLATE NOCASE`、容忍末尾斜杠），时间按消息 `docs.time` 过滤；筛选在 MATCH 查询、
  `total`、分组与截断之前生效。
- 新增 `GET /workspaces`：按最近一条消息倒序列出 `{ cwd, sessions, docs, updatedAt }`。
- `/search` 新增 `workspace`、`since`/`until`（毫秒或 ISO 日期）、`range`（`1d`/`1w`/`1m` 及别名，
  `1m`=30 天）；响应新增 `filters`、`terms`、`words`、`syntax`、`parseError`，分组新增 `lastTime`。
- 语义召回在打分前套用同一份筛选（`VectorStore.search(..., accept)`），topK 不会被别的项目/时间段占满。
- 面板新增第二行筛选：工作区下拉（`cwdTail · 会话数`，含「全部工作区」）+ 时间 chips；
  选择存 `localStorage`（`dsh-fast-search:filters`），切换立即重跑；筛选回显在 meta，
  时间筛选下分组时间改用 `lastTime`；语法错误单独提示。
- CLI `search` 新增 `--workspace` / `--since` / `--until` / `--range`。
- 引号转义修正：`"a ""b"" c"` 里的 `""` 现在是一个字面引号，不再被误判成短语收尾。
- 修正「重建索引」按钮的进度读取（读 `status.index.phase`，而不是不存在的 `status.phase`）：
  对账期间按钮禁用、文案变成「重建中…」，meta 行显示 `done/total`。
- 面板发现磁盘版本比运行中的宿主新（`stale` / `restartRequired`）时显示重启条，
  不再等下一次线上升级才给重启入口。
- 新增 `test/query-smoke.mjs`（17 组语法 + 10 组筛选断言）；HTTP 冒烟增加 `/workspaces`、
  工作区/时间筛选、布尔组合、语义召回筛选共 5 项；client 冒烟增加筛选行、选中态与重启条断言。
- 不新增 schema 列、不改 `SCHEMA_VERSION`：工作区与时间都落在已有的 `sessions.cwd` / `docs.time` 上，
  升级后**不需要重建索引**。

## 0.3.0 — 2026-11-09

**可选语义检索：换个词也能找到那句话。** 全文索引照旧是快路径（默认行为逐字节不变），
语义是叠在旁边的第二条召回通道，用自己的一台 bge-large 服务把会话正文嵌进本地向量库。

- 新增 `src/chunk.js`：按 bge 的 512 token 上限切块（默认 480 字符），切点优先段落 > 换行 >
  句末标点 > 空格，只有长代码块这类硬切才带 64 字重叠；块内容哈希用于「这条已经嵌过」判断。
- 新增 `src/embed.js`：OpenAI 兼容 `/v1/embeddings` 客户端，零依赖；4xx 不重试、429/5xx 退避重试，
  返回的向量强制 L2 归一化并按 int8 量化（4KB/块 → 1KB/块）。
- 新增 `src/vectors.js`：`vec_chunks` 存 int8 向量（`(path, hash)` 唯一），内存里按 4096 块一组
  装进独立 `Int8Array`，1024 维暴力点积 + 定长 top-k 小顶堆。追加写盘的文件整文件重解后，
  只有**新块**要重新嵌入，老块的 rowid 会自动改指向（`updateSpans`）。
- 新增 `src/search.js`：RRF（k=60）融合全文与语义两路排名，按会话重新分组；
  语义只补不替——全文结果原样保留，语义命中标 `source: "vec"`。
- 查询开关 `off` / `auto` / `on`：`auto` 只在全文命中少于 `autoThreshold`（默认 5）时补一轮，
  面板 meta 行上的「语义 关/自动/开」就是它，选择记在 `localStorage`。
- 后台建库：启动 8s 后跑一轮，之后 30 分钟兜底；`maxCharsPerMinute` 可限速，
  `/vectors` 看覆盖率与 ETA，`POST /vectors/sync`、`POST /vectors/pause` 手动控制。
- 服务不可达时静默降级成纯全文（`semantic.reason = "error"`），不会让搜索失败；
  模型/维度/切块版本变化时旧向量整库作废，不混用两套距离。
- 默认只嵌 `user/message`、`assistant/message`、`session/title`：工具输出占字符量的 86%、
  语义价值最低，实测这台服务约 600 字符/秒，全量 53M 字符要 23 小时，对话正文 5.6M 约 2.6 小时。
- 新增 `test/vectors-smoke.mjs`（假嵌入器端到端 15 项）、CLI 的 `vectors status|sync` 与
  `search --semantic`。

## 0.2.1 — 2026-11-07

**对账不再把「读不到」当成「已删除」。** 会话目录在 Windows 上偶发 EPERM/EMFILE
（杀毒扫描、目录正在被改写），旧的 `walk` 会静默跳过整个子目录；随后那轮对账把
它们的 5,400 条水位线当成"文件已删除"清掉，下一轮再全量重解一遍。

- `discover()` 现在把遍历失败的位置收集起来，`/status` 的 `index.partial` 会置真。
- 只要这一轮有遍历失败，就**跳过删除回收**（水位线与文档一条不动），日志里写明保留了多少条。
- 遍历完全成功时才回收，语义与之前一致。

## 0.2.0 — 2026-11-07

**在线升级。** 插件现在是一次发布、长期跟进的形态：安装来自 GitHub Release 的 tarball，
面板上出现新版本时点一下就能换到新版，不用再手工 clone / 改 patch / 重启终端。

- 新增 `update.js`：按 `package.json` 里那条依赖判断「这一份是从哪个通道装的」
  （Release tarball → GitHub；`^1.2.3` → npm registry；`link:` / `file:` / git spec → 不提供在线升级），
  然后问那个通道的最新版本。答案缓存 6 小时，`GET /update?force=1` 可强制刷新。
- 新增面板内的版本号入口：平时显示当前版本，有新版本时变成 `↑ vX.Y.Z`；
  升级走 `dsh plugin --profile <name> add <spec>`（和用户手敲同一条命令），
  作业状态、日志、超时、真装到的版本都在 `GET /update/job` 里可查。
- 新增一键重启：宿主侧 `respawn.cjs` 等旧进程退出、端口释放后把同一条命令行重新拉起；
  `update.restart` 可配 `respawn`（默认）/ `exit` / `none`。
- 新增 `scripts/check-manifest.mjs` 与 `.github/workflows/{ci,publish}.yml`：
  打 tag 即发布 tarball + 稳定文件名 + `channel.json`。
- `version` 改为从 `package.json` 读取，不再有两处版本号可以走散。

## 0.1.1 — 2026-11-06

- 加 `PRAGMA busy_timeout = 5000`：宿主启动对账与 CLI 全量建库撞车时不再立刻报 `database is locked`。
- 大重建后 `PRAGMA wal_checkpoint(TRUNCATE)`：曾观察到 `-wal` 涨到 71MB 不回收。
- 面板：切换会话再回来会重跑上次查询；空结果文案带上查询词；分组计数与总数改成千分位。

## 0.1.0 — 2026-11-06

首个可用版本。

- 自建 SQLite FTS5 索引：每文件按大小 + mtime 增量对账，不随每轮对话重建。
- 中文按字分词（建索引时逐字插空格，查询端还原成短语），英文/代码仍走 `unicode61`；
  末尾 ASCII 词自动前缀匹配（`mmap` 命中 `mmap3`、`mmap_size`）。
- 两阶段查询：先 `bm25` 排序取 top-N，再只对展示的十几条取正文并在 JS 侧高亮；
  5,400 个会话 / 4.9 万条消息上稳态 3–15ms。
- 侧栏图标 + 独立面板：按会话分组、kind 徽标、相对时间、键盘上下键、回车跳会话。
- `cli.mjs`：`build` / `search` / `status`，可脱离宿主验证索引。
