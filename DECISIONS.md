# 跨 repo 决策记录

追加式；已批准决策不覆盖，变更写新条目并标 `supersedes`。

格式：

```text
## YYYY-MM-DD — 标题
状态：accepted / superseded by ...
背景：
决定：
替代方案：
影响：
链接：
```

---

## 2026-11-09 — 不兼容、不迁移

状态：accepted

背景：`quantlink-new` 是在旧系统和公司原始资料基础上重新设计，不是旧部署的迁移。

决定：新代码只按新设计实现；不添加旧字段、旧配置、旧格式、旧路径的兼容分支；旧数据不迁移，直接按新结构重建。

替代方案：双写、旧 schema shim、legacy adapter。全部拒绝。

影响：旧系统移入 `quantlink-legacy`，只读参考；需要旧行为时按新设计重写并写 ADR。

链接：`../AGENTS.md`、`quantlink-legacy/README.md`

---

## 2026-11-09 — 管理面不计算派生数据

状态：accepted

背景：控制面曾出现请求时计算 PnL/指标/持仓的倾向。

决定：PnL、指标、账户权益、持仓、Greeks、对账、风险利用率和组合聚合必须来自 runtime/ORS/adapter 或调度数据任务；管理面只配置、授权、生命周期、读取已计算结果、转发 WS、存查历史。

替代方案：控制面请求时计算。拒绝。

影响：热路径无 HTTP/JDBC；控制面宕机不影响交易。

链接：`quantlink-legacy/quantlink-fin/AGENTS.md`、`quantlink-fasttrade/docs/v3/`

---

## 2026-11-09 — 1 strategy = 1 runner，1 account = 1 ORS

状态：accepted

背景：旧系统一策略一进程，但账户/柜台/runner 归属容易混。

决定：一个策略对应一个 runner；一个账户对应一个 RuntimeAgent 和一个 ORS；策略必须与 ORS 同主机。

替代方案：多策略共享 runner、账户复用。拒绝。

影响：部署、账本、PnL、收盘归属都按 strategy/account/instrument 隔离。

链接：`quantlink-fasttrade/docs/v3/001-layer-boundaries.md`

---

## 2026-11-14 — V3 事件驱动运行时

状态：accepted

背景：轮询和 HTTP 回退破坏热路径时延与确定性。

决定：Aeron poll 限制在 I/O 层；策略层使用单线程 `StrategyEventLoop` 回调；决策链路无 5 秒轮询；Ports 契约和投递语义固定。

替代方案：继续轮询/HTTP 回退。拒绝。

影响：runtime/runner 改造分 M0a、M0b、M2、M3 推进；M0b/M2/M3 需重新 review。

链接：`quantlink-legacy/quantlink-fin/docs/architecture/v3-event-driven-runtime.md`、`quantlink-legacy/quantlink-fin/docs/reviews/2026-11-14-v3-architecture-review-r3.md`

---

## 2026-11-30 — 工作区只保留当前系统

状态：accepted

背景：`quantlink-new` 混有 fin、旧 trading、146 和历史调查，导致 agent 和构建边界不清。

决定：`quantlink-new` 只保留当前系统、构建输入和 `quantlink-deploy`；fin/trading/146 移入 `/Volumes/DevDisk/git/quantlink-legacy`，只读。

替代方案：保留兼容软链、继续混放。拒绝。

影响：`quantlink-deploy` 只从当前 repo 构建；旧路径失效是预期。

链接：`LEGACY.md`、`quantlink-legacy/README.md`

---

## 2026-11-30 — 调查文档归项目/legacy，设计只留 v1..v4

状态：accepted

背景：`quantlink-docs` 同时存调查副本和设计副本，和项目真源漂移。

决定：`quantlink-docs` 只保留 `设计/v1..v4`；146/fin/fasttrade/trading-architecture 调查归入各自项目或 legacy；`设计/当前` 并入 `设计/v4`。

替代方案：保留中央调查副本。拒绝。

影响：`quantlink-docs` 是设计索引，不再做调查仓库。

链接：`README.md`、`LEGACY.md`

---

## 2026-11-30 — quantlink-data 纳入统一部署

状态：accepted

背景：data 有独立 systemd units 和 `/opt/quantlink-data` 路径，和统一 deploy 分离。

决定：`quantlink-deploy` 构建 data wheelhouse，目标机创建 venv，统一安装到 `/opt/quantlink/data`、`/etc/quantlink/data`、`/var/lib/quantlink/data`、`/var/log/quantlink/data`；systemd timers 由 deploy enable。

替代方案：保留独立手工安装。拒绝。

影响：`versions/1.0.0.env` 增加 `DATA_*` 和 `TARGET_PYTHON`；190 build/install 需验证。

链接：`quantlink-deploy/README.md`、`quantlink-deploy/docs/version-matrix.md`、`quantlink-data/deploy/README.md`

---

## 2026-11-30 — 记忆层用仓库原生文件

状态：accepted

背景：新 session 接不上进度，设计和代码检索分散；不引入外部记忆服务。

决定：用 `AGENTS.md` 读序 + `quantlink-docs/STATUS.md` + `INDEX.md` + `DECISIONS.md` + `handoffs/`；codegraph 负责代码结构，`rg` 只做精确确认。

替代方案：ai-memory、Basic Memory、向量库。暂不采用。

影响：session 结束必须更新 STATUS 和 handoff；新增文档登记 INDEX。

链接：`../AGENTS.md`、`STATUS.md`、`INDEX.md`

---

## 2026-11-30 — trading 架构档案随 trading 归档

状态：accepted

背景：`quantlink-trading-architecture` 是旧 trading 的架构调查，原先独立存放。

决定：并入 `quantlink-legacy/quantlink-trading/docs/trading-architecture/`，随旧仓库保留；`.codegraph` 保留用于历史查询。

替代方案：继续作为独立目录。拒绝。

影响：旧 trading 仓库增加 docs 提交；当前系统不依赖。

链接：`LEGACY.md`

---

## 2026-11-30 — FastTrade TradeBot 尚待设计

状态：accepted

背景：`fasttrade-tradebot` 是 2026-11-24 删除的 Java 单策略 MVP（`4c25b17`）。`quantlink-fasttrade` 的边界是 **Access + TradeBot**；当前实现只有 `access-sdk`，TradeBot 还没有设计/实现。

决定：保留 `quantlink-fasttrade` 的 Access + TradeBot 边界；不恢复已删除的 Java MVP 作为最终实现；TradeBot 重新设计后再做实现和 E2E。

替代方案：从 git 历史恢复 MVP，或直接复用 `tb_origin` TradeBot 作为最终实现。V4 不采用。

影响：FastTrade E2E 阻塞在 TradeBot 设计，不是部署打包；release 暂时只有 `access-sdk`。

链接：`4c25b17`、`设计/v4/001-v4-architecture.md`、`设计/v4/004-ors-sdk.md`

---

## 2026-11-30 — data live contractfile 使用可写路径

状态：accepted

背景：`product-master` 以 `quantlink` 用户运行，`/home/hft/tbdata` 和旧 trading 的 contractfile 目标对 `quantlink` 不可写；发布到旧路径会 `PermissionError`，且 current 已切换后无法回滚。

决定：新 data 的 live contractfile 改为 `/var/lib/quantlink/data/contractfile`；旧 `/home/hft/tbdata/contractfile` 保留给旧 trading，不混用。SimNow data 使用 `tcp://182.254.243.31:30001`，`40001` 返回的 trading day 过期。

替代方案：给旧路径加 ACL/改 owner。暂不采用，避免影响旧系统。

影响：新 ORS/TradeBot 消费方必须读取新路径；下次 deploy 不再覆盖已有生产配置。

链接：`quantlink-data/config/product-master.ini.example`、`quantlink-data/deploy/README.md`

---

## 2026-12-06 — TradeBot 策略自持账本（单一状态边界）

状态：accepted

背景：v4 早期设计把订单/成交/仓位/PnL 放在 `StrategyRuntime`，策略只返回 `StrategyDecision`；这样同一笔成交要跨策略与运行时两个写者，停机和迟到回报时无法保证一次更新完。`009`/`010` 评审后改为策略自持。

决定：策略实例是订单、成交、仓位、PnL 的唯一写者，在自己的事件回调内一次更新完；`TradeBotApp` 只做组合根、事件循环、共享端口和路由，不持有账本；`OrderRouter` 只维护 `clientOrderId -> strategyId`；`LegLedger` 是策略内部组件，不是第二个事务边界。

替代方案：`StrategyRuntime` 持有账本、策略返回决策（v4 早期版本）。不采用。

影响：`quantlink-fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md` 已按此重写（去掉 `StrategyRuntime`/`StrategyDecision`）；`007` §8.5 的 `N 个 StrategyRuntime` 表述同步修正。策略回调必须同步完成，不做阻塞 I/O（停止快照除外）。

链接：`设计/v4/009-tradebot-strategy-architecture.md` §3/§4、`设计/v4/010-pairarb-strategy-java-design.md` §3、`quantlink-fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md`

---

## 2026-12-06 — 成交幂等键使用 eventId（UUIDv7）

状态：accepted

背景：CTP `OrsResponse` 没有可靠 `tradeId`，早期方案用 SDK/Aeron 事件序号做幂等键；事件序号在重连、重放、多实例下不稳定，且不能标识“同一事件的重发”。

决定：`OrsResponse.eventId` 是 ORS 在创建执行事件时生成一次的 UUIDv7，重发必须复用同一个值；策略用 `FillKey = eventId` 做成交幂等，`clientOrderId` 只标识订单，不能作为成交级幂等键。未命中订单的成交记 orphan，不猜归属。

替代方案：事件序号、`clientOrderId + 累计量`、交易所 `tradeId`。均不采用。

影响：contract（`eb16d02`）、ORS（`a39d051`，`ensureEventId()` 仅空时生成）、SDK（`a36312b`）已落地；若 ORS 将来改成每次重发重新生成 UUIDv7，幂等失效，必须先补契约测试。

链接：`设计/v4/010-pairarb-strategy-java-design.md` §5.4、`quantlink-venue-contract/docs/contract-fields.md`、`设计/v4/009-tradebot-strategy-architecture.md` §9

---

## 2026-12-06 — strategyId 是 OrsRequest 字段，request-only

状态：accepted

背景：`002-contract-v4.md` 曾写“`StrategyID` 不在公司 `RequestMsg` 中”，`007` §3.3 把它列为 TradeBot 设计前必须决策的契约冲突；实际 SBE schema 与 `contract-fields.md` 从 2026-11-27 起已有 `strategyId`。

决定：`strategyId int32` 是 `OrsRequest` 的 contract 字段，随请求上行，仅用于归属和日志；ORS 不用它做路由或风控，`OrsResponse` 不回填；TradeBot 的订单归属只靠 `clientOrderId -> strategyId` 路由表。

替代方案：走 Aeron envelope、完全不进 v4、由 ORS 回填。均不采用。

影响：`002-contract-v4.md` §12/§13、`007` §3.3/§8.1 已改为已决；`OrsResponse` 不含策略字段，`OrderRouter` 因此是必需品而不是优化。

链接：`quantlink-venue-contract/docs/contract-fields.md`、`设计/v4/002-contract-v4.md`、`设计/v4/009-tradebot-strategy-architecture.md` §3.4

---

## 2026-12-06 — TradeBot 设计定稿

状态：accepted

背景：`009` 策略架构、`010` PairArb Java 设计与 fasttrade 骨架设计在 2026-12-06 完成对齐；账本归属（策略自持）、成交幂等键（`eventId` UUIDv7）、`strategyId` 归属已分别裁决，前两项已有 190 上通过的测试。

决定：`009`/`010`/骨架设计定稿，作为 TradeBot 实现基线，不再以 DRAFT 对待。实现顺序按骨架设计 §16：共享端口 → `Strategy` SPI → PairArb 账本 → 多策略隔离。

替代方案：保持 DRAFT、边实现边改设计。不采用，理由是账本归属一旦动摇会重写整个策略层。

影响：实现可以开始。但实现前必须先闭环 `010` §14 的三个未验证项（`tbadmin_agent` header、`daily_init` 交易日归属、`FROZEN`/`MODIFY_*` 是否真不发），并确定 `StateSnapshotStore` 的写入边界（策略直连 DB 还是经 Local Agent）；边界未定则 `010` §9.3 继续视为待修订。未闭环前不进入 190 联调与发布。

链接：`设计/v4/009-tradebot-strategy-architecture.md`、`设计/v4/010-pairarb-strategy-java-design.md`、`quantlink-fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md`

---

## 2026-12-07 — daily_init 交接、开平语义与费率口径

状态：accepted

背景：2026-12-07 独立评审（基准 `company/tb_origin/tbsrc`）发现 7 项阻断，其中 4 项是事实认定问题，不属于措辞。`daily_init` 是下一交易日的唯一输入，`tbhft_strategy.posdetail` 只是审计副本；公司 ORS 用自身持仓决定开平；权威费用是买卖分别计。

决定：

1. **文件是输入源，且必须是本次更新写出的文件**。`persist` 只负责文件 + sidecar meta（`daily_init.<sid>.meta`：`forTradingDay`/`seq`/`sha256`/`consumedFor`），同步、必须成功；写入走"tmp → fsync → 回读校验 → rename → meta 最后提交"，启动按 hash 与 `forTradingDay` 校验，不匹配 fail closed。DB 退为审计（`auditAsync`），失败时 `STOPPED` + `auditBehind` + `AUDIT_PENDING`，不阻塞交易。
2. **`2day != 0` 的旧文件 fail closed**，确认语义后再改"相加并归一化"。
3. **`Offset` 只作审计意图**：开平由公司 ORS 按自身持仓推导（`orsChina src/ORSServer.cpp:488-540`），`tb_origin` 的 C++ 侧从不设 `PosDirection`；`FLAT` = 请求把策略净仓打到 0，发单前后做净值校验；`RISK`/`END_OF_DAY` 默认不主动平仓/对冲，`LEG2_REJECT` 只平 leg A。
4. **费率 4 个口径 + `perYield`**（买/卖 × 比例/每手），`pnl = realized - fees`；未实现前不写 `pnl` 上生产。

替代方案：DB 为权威（早期 `010` §9.3 写法）；忽略 `2day`；把 `CLOSE` 当平仓指令；单一费率。全部不采用，理由分别是丢交接、丢仓、错单、污染次日回撤基准。

影响：`010` §9 重写、§5.3/§5.5/§7.1/§8.2/§12/§13/§14 同步；`009` §7/§15；骨架 §14/§16/§18。剩余修订（对冲模型 R1–R5、平台能力 P1–P6）见 `设计/v4/plans/2026-12-07-tradebot-revision.md`。

链接：`设计/v4/010-pairarb-strategy-java-design.md` §9、`设计/v4/plans/2026-12-07-tradebot-revision.md`、`quantlink-fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md` §14

---

## 2026-12-08 — perYield 排除在范围外，pnl 列按 GetRealPnl 复刻

状态：accepted（supersedes 2026-12-07「费率 4 口径 + perYield」中的 perYield 部分）

背景：第二轮评审（基准 `tb_origin`）指出 `perYield` 不是"另一种费率口径"：它把成交金额按 `BondPrice(price, days)` 折算（`ExecutionStrategy.cpp:2003-2016`）、已实现符号翻转、未实现 PnL 走另一条公式（`:2130-2133`）。把它当费率开关实现，会算错债券类标的的全部 PnL。同时发现 `daily_init` 的 `pnl` 列不是 `realized - fees`：权威用 `ExtraStrategy::GetRealPnl()`（`ExtraStrategy.cpp:627-636`），**净仓为 0 时直接返回 0**。

决定：

1. 本设计只支持 `InstrumentSpec.perYield == false`；配置为 `true` 时启动失败，不半实现。
2. 费用按非 perYield 口径：`(buyExchTx*buyValue + sellExchTx*sellValue)*multiplier + (buyExchContractTx*buyQty + sellExchContractTx*sellQty)`，买卖分别计。
3. `daily_init.pnl = Carry.pnl + legA.snapshotRealized + legB.snapshotRealized`，其中 `snapshotRealized` 复刻 `GetRealPnl()`（空仓贡献 0、非空仓扣双边 perContract）。

替代方案：完整实现 perYield（含 BondPrice 与符号翻转）。不在本设计范围，另立设计。

影响：`010` §5.5、§9.3、§12 测试 32。债券/收益率标的的 TradeBot 支持需要单独设计，不能复用本节公式。

链接：`设计/v4/010-pairarb-strategy-java-design.md` §5.5、§9.3、`设计/v4/plans/2026-12-07-tradebot-revision.md` §6

---

## 2026-12-08 — STOPPED 不是终态，恢复语义与 meta.dirty

状态：accepted

背景：权威用 `SIGUSR1` → `HandleSquareON` 在停止后恢复报价，`SIGUSR2` 重载阈值；新设计原先把 `STOPPED` 当终态，止损后只能重启进程，而重启会重读 `daily_init`，把已经正确的内存状态退回旧快照。同时发现：恢复之后如果盘中有交易而进程崩溃，磁盘上的快照会被后续交易超越，但 `forTradingDay` 仍然匹配，次日启动会静默接受旧数据。

决定：

1. `onControl` 支持 `Resume` / `ReloadThresholds` / `Stop` / `SetExternalOffset` / 可选 `ForceFlat`。
2. `STOPPED` 不再是终态：`Resume` 只允许从 `STOPPED`/`HOLDING` 回到 `QUOTING`，**不重读 `daily_init`**（内存状态仍是最新的），`hedgeRepeat` 置 1。
3. `Resume` 把 meta 的 `dirty` 置真；启动校验遇到 `dirty == true` 一律 fail closed，只能人工确认后 `--resign` 或 `--restore-from-db`。
4. `FAILED` 仍是终态，只能人工重启。

替代方案：把 `STOPPED` 当终态、恢复靠重启进程。不采用：重启会退回到盘前快照，丢掉当日已实现状态。

影响：`010` §6.5、§7 状态机表、§9.4 meta 字段、§9.5 启动矩阵、§12 测试 40、§13 范围。控制面需要在 `ControlEvent` 里提供 `Resume` 与 `ReloadThresholds`。

链接：`设计/v4/010-pairarb-strategy-java-design.md` §6.5、§9.4、`设计/v4/plans/2026-12-07-tradebot-revision.md` §6

---

## 2026-12-08 — S 系列：三处刻意偏离与两处口径修正

状态：accepted

背景：第三轮评审（基准 `tb_origin`）指出 S1–S5 的落地细节多处与权威不符，其中三处是设计主动偏离权威、两处是权威自身的缺陷。逐条裁定后保留偏离、修正口径。

决定：

1. **撤单退避按订单记录**（权威是单槽位 `set/lastOrderID/lastTime`）。理由是权威只记最后一单，第 3 单被拒后会丢掉第 1 单的抑制记录；按单记录是严格超集，只补抑制不放行。三条守卫：终态不写退避、窗口用严格 `>`、`EXITING` 的 `CANCEL` 阶段豁免但限次强制撤。
2. **`cancelReqPause` 单位是毫秒**，不是秒：配置 `atoi(value) * 1000000` 配纳秒时钟（`Watch.hpp:6`）。字段改名 `cancelReqPauseMillis`。
3. **撤单拒绝按剩余量补记**（权威按 `m_Qty` 总量）。权威在部分成交后只减 `m_openQty`、不减 `m_Qty`，按总量补记会多计仓位并把 `m_openQty` 打成负数触发 `assert(0)`（`ExecutionStrategy.cpp:2113`）。合成成交用确定性 `eventId`（UUIDv5）并写进 `LegFillLedger` 参与去重。
4. **RMS 上限只截断 `FLAT` 单**，报价与对冲量不读 `rmsQtyCap`（权威 `:2437-2438` 只作用于轧差量）；折半下限取一手，避免权威"折半到 0 → 下次复位到 `|netQty|`"的震荡。
5. **"交易日"= 交易所交易日**，不是日历日；夜盘属于次一交易日，`D+1` 不能按日历加一天。

替代方案：完全照抄权威（单槽位退避、按总量补记、cap 截断全部下单量）。不采用，理由分别是漏抑制、多计仓位 + 断言、破坏价差配比。

影响：`010` §5.3、§5.4、§6.5、§6.6、§6.7、§8.1、§9.4、§9.5、§9.7、§12（33–36）、§14-1。

链接：`设计/v4/010-pairarb-strategy-java-design.md` §6.6、§6.7、§9.7

---

## 2026-12-08 — 启动门、HEDGING 语义与 RISK 路径的定性

状态：accepted

背景：全面评审（逐节覆盖）发现三处设计与权威的关系被写错：① 骨架要求"等待 session READY"，但 ORS 全仓没有 `SessionEvent` 的发布者（只有 `sendSession` 定义），按文档实现会永久阻塞；② `HEDGING` 被写成"只发 leg B 对冲/撤单"的互斥相位，与权威"同一周期既报价又对冲"矛盾；③ RISK 路径的平仓被归因到 `CheckSquareoff → HandleSquareoff`，但 `PairwiseArbStrategy` 覆写了 `MDCallBack` 且不调基类，`CheckSquareoff` 在该策略里不可达。

决定：

1. **启动门改为"注册成功"**：以 `ClientRegisterResponse` 为准；`SessionEvent` 只在 P3 补发布后用于降级/断开检测，不作为启动门。线程模型统一为"回调运行在 SDK 的 `ors-sdk-poll` 线程，TradeBot 不自建 poll 循环"。
2. **`HEDGING` 降为标记型子状态**：表示"当前有未对冲敞口"，不承担门控；报价与对冲在同一周期并存。
3. **RISK 路径定性为"修正权威的不可达路径"**：权威只置 `m_aggFlat/onFlat` 并停发新单，不撤单、不直接平仓；本设计的 `CANCEL + FLATTEN` 是新增安全语义，文档不得写"与权威一致"。

替代方案：改 ORS 发布 `SessionEvent` 并保留 READY gate（成本高、收益低）；保留 `HEDGING` 互斥相位（与权威和 §6.1 冲突）。

影响：`009` §3.1/§12/§14、`010` §6.7/§7/§7.1/§8.1、骨架 §8.4/§15/§16。P3 若实现，仅影响降级检测，不改启动流程。

链接：`设计/v4/010-pairarb-strategy-java-design.md` §6.7/§7、`设计/v4/009-tradebot-strategy-architecture.md` §3.1、`quantlink-fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md` §16

---

## 2026-12-09 — 文档与代码更新不打补丁、不做兼容

状态：accepted

背景：权威分析文档反复"改一处、留一处"，正文里堆积「复核修正：原为…已改为…」和编号沿革，导致同一事实出现两三种写法，复核时无法判断哪句是当前结论；代码侧也存在为旧格式/旧字段留分支的倾向。

决定：

1. **文档**：直接删掉错误内容、重写为正确内容。正文不写修订痕迹（「复核修正」「原为…」「已改为…」「编号沿革」「复核统计」）；修订过程只留在 git 历史与 handoff。
2. **代码**：直接替换实现并改掉所有调用方；不写兼容层、垫片、双写、特性开关回退、按版本分支的旧路径。格式/接口变更就改调用方与数据，不做"兼容旧格式"的读取分支；无法解析的旧输入按 fail-closed 拒绝，而不是尽力兼容。
3. **唯一例外**是对外 wire contract：用版本号演进（当前 `contract 1.0.0`），新版替换旧版，不在同一份代码里同时支持两版。

替代方案：在文档里保留修订标记（读者能看历史）——不采用，因为读者要的是当前事实，历史已在 git。

影响：`AGENTS.md` 硬规则 9；`设计/权威/README.md` 的写作规则；三份权威文档已按此重写。

链接：`AGENTS.md` §硬规则 9、`设计/权威/README.md`
