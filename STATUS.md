# 当前状态

最后更新：2026-12-11

## 当前目标

190 unified deploy 已完成 build / install / data gate。TradeBot 设计已定稿（`009`/`010` + 骨架设计，2026-12-06 评审通过），下一步进入实现。

## 已完成

- `quantlink-new` 只保留当前系统；`quantlink-fin`、`quantlink-trading`、`146` 已移入 `quantlink-legacy`。
- `quantlink-trading` 的架构档案并入 `docs/trading-architecture/`。
- `quantlink-docs` 只保留 `设计/v1..v4`；调查文档已归入项目/legacy。
- `quantlink-docs/设计/v4/` 新增 TradeBot 设计族：`007` 设计依据、`009` 策略架构、`010` PairArb Java 设计；`ref/003` 控制面调研、`ref/004` 外部架构调研。
- `quantlink-docs/设计/权威/`（2026-12-09 新建）：权威代码分析独立目录，根目录只放可当依据的三份：`001` 业务表映射、`002` 方法覆盖、`003` 我们与权威的差距；`ref/` 下放 ORS 基线（参考）与早期研究（归档）；入口 `README.md` 写明判定纪律（不信注释、追到字段、按实际调用链判可达性）。
- contract / ORS / SDK 三仓落地 UUIDv7 `eventId`：`OrsResponse.eventId`（`eb16d02`）、ORS `ensureEventId()` 仅空时生成（`a39d051`）、SDK 暴露 `validBids/validAsks` 与 `eventId`（`a36312b`）。
- TradeBot 设计经四轮独立评审（首轮全量、二/三轮定点、四轮逐节覆盖）收敛：R1–R27、S1–S5、B1–B9 已修；P1 已实现并在 190 通过。D1 已定论（两套 ORS 的 `updateType` 都不是增量语义，队列位置改为纯差分）；P1/P2 已实现（畸形帧不杀线程、发送改为入队不阻塞，`Sent` 语义不变、新增 `Queued`）；另修复一个既有回归：SDK 对空 `eventId` 直接抛异常导致回报被丢（access-sdk 集成测试因此长期红），现改为解码成 `null` 并明确策略侧 fail closed；190 上 SDK 26、access-sdk 7 全绿。P4 已按与权威的对比结论重做（回报过滤默认按账户，旧单成交可见；orderId 续号）；P5 已完成（SDK 内置 `ErrorCodes`，344 条码表，来源与权威 `getErrorCodeDesciption` 一致）；SDK 与 access-sdk 已接入共享结构化日志（`QuantLinkLog` 信封、snake_case 字段、事件表见 `logging/non-order-log-design.md` §8.1/§8.2），logging 库修了按点分段分类的缺陷并升到 1.0.1；D2 已完成（`010` §5.5/§5.6 按权威 `CalculatePNL`/`UpdateNetPnl` 重写：未实现含平仓成本、费用分两层、已实现只在归零时结算）；`设计/权威/` 三份依据文档已逐行重写：`001` 配置语义（406 行）、`002` 方法可达性（41+57=98 个方法逐条状态）、`003` 差距清单（17 条差距、9 条刻意偏离、7 项待实测）；剩余项已完成与权威的逐项对比（revision plan §12）：D3/D4/D5 已落文档，D6 为自研分层无对等物，D7 的模拟时序与权威不同，P3 降级为可选增强，P6 只剩 190 实测。
- `eventId` 生成一次/重发复用的契约测试补齐：ORS `src/infra/EventId.{h,cpp}` + `tests/unit/EventIdTest.cpp`（`ctp_event_id`），contract `OrsContractTest` 增加重发重编码、空值、超长三例；190 通过（ORS 20/20、contract 9/9）。
- `quantlink-data` 纳入 `quantlink-deploy`：wheelhouse、venv、systemd units/timers、SQL migrations、`/opt/quantlink/data`。
- 190 release：`contract-1.0.0_simvenue-0.2.5_fasttrade-0.2.0_ors-v4_aeron-1.54.0_20261130T141145Z`。
- 190 install rc=0；Aeron / SimVenue active。
- 190 data product-master 成功：`product-master-20261201-night-220521`，133 products / 17437 instruments / 17962 contractfile rows。
- 190 data gate night 通过：`gate ok product-master-20261201-night-220521`。
- data timers 已 start；下次触发 2026-12-01 06:15 / 08:30 / 08:45 / 20:30 / 20:45。
- `quantlink-data` SQL migration 打包修复：`QUANTLINK_DATA_SQL_DIR`，wheel force reinstall。
- 146/3 codegraph 索引完成：12,274 files / 233,297 nodes / 500MB。
- 146/2 子目录索引完成：TradeBot 520 files / bld 4,822 / dalong 3,377。
- quantlink-fin codegraph 重建完成：775 files / 28,378 nodes / 47,003 edges / 69MB；SimpleHedgingStrategy 查询正常。
- backup/home/hft codegraph：tbadmin 140 files、tbadmin_agent 249、tbadmin-py 153、TBMonitor 158、py 11、tbdata_py 2；HftManager 查询正常。

## V4 范围

- `quantlink-fasttrade` 负责 Access + TradeBot。
- `access-sdk` 与 `tradebot` 均已实现：TradeBot 有完整策略/账本/快照链路，并在 190 上跑过 SimNow 与 SimVenue 两套 E2E。
- TradeBot 设计定稿：`009`（策略自持账本、路由、SPI）、`010`（PairArb 领域模型）、`fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md`（骨架，已按 009/010 重写）；2026-12-06 评审通过。
- 工作区入口 `AGENTS.md` 补齐：读序、硬规则、memory 契约，以及「所有测试在 190 执行」。
- 不恢复 `4c25b17` 删除的 Java `fasttrade-tradebot` MVP；FastTrade E2E 等 TradeBot 实现后再做。

## 阻塞

- TradeBot 实现前 2 个未验证项（`010` §14）：`tbadmin_agent` 是否接受含 `px1/px2/max_pnl/pnl` 的完整 header；ORS 是否真的不发 `FROZEN`/`MODIFY_*`。（`eventId` 两项已实现并有测试；`daily_init` 交易日归属已由 sidecar meta 解决）
- FastTrade E2E：TradeBot 未实现；release 只有 `access-sdk`。
- CTP VenueSession 4100/4110 实盘验证：等交易时段。
- 24h soak 最终 PASS：需要新的完整交易日窗口。
- SimShengli 平仓账本归属：等开盘后复测。
- 146 全量 root index：8GB 机器上 OOM；已索引 `146/3` 和 `146/2` 的 `TradeBot/bld/dalong`；`146/2` 的 `usr/opt/includeBak` 未索引。

## 各 repo 状态

| repo | 当前状态 | 当前文档 |
|---|---|---|
| `quantlink-venue-contract` | 1.0.0（含 UUIDv7 `eventId`） | `docs/plan.md`、`docs/contract-fields.md` |
| `quantlink-java-logging` | 1.0.0 | repo README |
| `quantlink-ors-sdk` | 4.0.0 | repo README |
| `quantlink-ors` | v4 | `docs/v3/` |
| `quantlink-simvenue` | 0.2.5 | `docs/independence-plan.md` |
| `quantlink-fasttrade` | 0.2.0 | `docs/v3/`、`docs/v4/`（TradeBot 设计） |
| `quantlink-data` | 0.1.0 | `docs/status.md` |
| `quantlink-deploy` | data integrated | `docs/version-matrix.md` |
| `quantlink-docs` | v4 current | `设计/v4/` |

## 当前焦点（2026-12-11）

**G12 主动价交叉定价已处置**：交叉/改进分支仍不实现，模型出现 10 个定价键即拒绝启动（`CROSS` 不再归入 inert）；主动价算出 0 时按权威重取同侧最优价并改发 `LIMIT + DAY`，三处价格点（正常对冲、退出期腿 B 对冲、退出期腿 A 平仓）都有同价同向守卫。覆盖清单改为以 `003` §2.1–§2.3 为准（41 个模型键），扫描脚本退成校验。交接见 `handoffs/2026-12-11-g12-cross-pricing.md`。

### 一天两段与回报链路（2026-12-10）

交接见 `handoffs/2026-12-10-two-sessions-and-response-path.md`。

**一个交易日两段（夜盘 + 日盘）曾经全线不可运营**，四个缺陷连在一起：

| 缺陷 | 现场 | 状态 |
|---|---|---|
| 交易日取日历日 | 夜盘 21:00 启动 0.3 秒后 `END_OF_DAY` | 已修（`app/TradingDay.java`） |
| 夜盘收尾把快照写成次日 | 次早日盘以 `WRONG_TRADING_DAY` 拒掉 | 已修（按窗口形状定归属日） |
| 停机超时不写快照 | 停机后 meta 仍是 `consumedFor=本日` | 已修（`snapshotNow()` + 60 秒） |
| `--resign` 不清 `consumedFor` | 唯一出口失效 | 已修 |

另有：一份 control 装不下两段（改为 `control.day.cfg` / `control.night.cfg` 按时钟选）、CTP 遗留单卡启动门禁（`STARTUP_LIVE_ORDER_OVERRIDE=1` 显式放行）、日志/状态目录属主被 root 抢走（重建后 `chown`）。

**未决**：日盘 ORS 侧 214 笔成交、242 笔拒单，策略侧一条回报都没有（`fill`/`rejected`/`orphanFills` 全 0）；账户存在非本策略持仓（`ag2612` 空 168–185、`ag2706` 空 88），那些成交在平遗留仓。两端诊断日志（`ors.response.dropped` / `ors.response.filtered`）已随发布安装，待开盘复现。

夜盘自包含会话测试与复验，交接见 `handoffs/2026-12-09-selfcontained-session-test.md`。

**会话测试随发布安装**：`deploy.sh` 打包 `scripts/session-test.sh` 并安装为
`/opt/quantlink/fasttrade/bin/quantlink-session-test.sh`；TradeBot 输入（`tradebot.cfg`、
control 行、模型、`fee.csv`）由 `FASTTRADE_CONFIG_DIR` 打进 release，首次安装落到
`/etc/quantlink/fasttrade/`、已存在不覆盖。190 上的两个手拷脚本（`pm-`/`night-session-test.sh`）
已删除：它们调用 `tb.properties` 且不传 `--control`，夜盘那场整场没起来。

**复验中修掉三个缺陷**（190，release `…20261209T145927Z`）：

| 缺陷 | 现象 | 修复 |
|---|---|---|
| 夜盘交易日取日历日 | 22:05 启动 0.3 秒后 `END_OF_DAY` 进 `EXITING`；`--bootstrap` 写错归属日 | `app/TradingDay.java`：跨零点窗口取日历日 + 1，收盘窗口/`--bootstrap`/快照归属日三条路径统一 |
| ORS 被自己订单阻断启动 | `ors.startup.blocked`，`order_refs` 指向本进程 15ms 前发的报价 | `OpenOrderGuard` 排除本会话 `SessionID`；日志 `count`/`order_refs` 只计真正在途的行 |
| 清挂单缺凭据 | 脚本调 `cancel-live-orders` 报 `缺少配置项: ctp.password` | 从 ORS 实例配置导出 `CTP_*`，不做第二份凭据副本 |

修后同一脚本（release `…20261209T151717Z`，不跳过 ref 校验，MANIFEST 记录 git 提交）：
`cancel pass rc=0`、`ors.startup.orders_flat`、44 笔报价全部接受、0 拒单、`health ready=true`。
遗留：每场 3–9 笔 `New not found for Cancel request`、撤单突发时 16 次 RMS `100107`、
本场 0 成交（静默行情，被动价未被吃到）；账户持有昨仓，报价全被归为 `CLOSE_YESTERDAY`，
开仓与成交路径仍未在 190 夜盘验过。

SimNow 委托链路排查，交接见 `handoffs/2026-12-09-simnow-order-path.md`。

**拒单根因已定位**：TradeBot 把 `exchangeType` 传成 0，ORS 因此把 ag 单当非 SHFE：
平今标志发错、撤单 `ExchangeID` 为空。修复在 ors `a0ac443`（交易所代码解析 + SHFE 常量
49→57），045 拒单日志已补（`6656629`），fasttrade 节流/撤单时机见 `2664b22`。
20/20 ORS 单测在 190 通过；release `…20261209T041212Z` 已安装，MANIFEST 带 `source.*` 内容摘要。

**已验证**（190，SimNow 日盘，release `…20261209T060106Z`）：

| 轮次 | 请求 | 到 CTP | 交易所接受 | 100107 | 成交 |
|---|---|---|---|---|---|
| 13:28–13:53 | 121 | 27 | 20 | 149 | 4 |
| 14:25–14:38 | 26 | 26 | 26 | 1 | 0 |

两个根因：`exchangeType=0` 使 ag 被当非 SHFE（平今标志错、撤单 `ExchangeID` 空）；
毫秒时间戳使 RMS 纳秒频率窗口失效（100107）。修复后交易所侧 0 拒单。
未决：撤单仍会拿到 `New not found`（客户端时机）、pm3 余 1 条 100107、收盘后残留活动单会 fail-closed 拦启动。

## 下一步

0. `plans/2026-12-08-tradebot-implementation.md`：`tradebot` 已完成 M0–M5、M4 交接纯逻辑与 PairArb 编排层，并产出可执行 distribution（127 测试，190 全绿；`--check` 在 190 通过）。日志按 quantlink-java-logging 规范重做（事件名即 event、severity 分层、报价/成交/对冲/停止/快照字段齐全，可从日志还原现场；事件表见 `logging/non-order-log-design.md` §8.3）。剩余：M6 真实链路、M4 的 DB 审计通道与 P6。

M6 进展（2026-12-08）：按 `plans/2026-12-08-190-e2e-deployment.md` 在 190 起隔离环境（streamBase 19000）跑通"启动→注册→行情→报价"。E2E 期间发现并修复 6 个真实缺陷：distribution 缺 `--add-opens`、首次部署无 bootstrap、**策略发单未注册 `OrderRouter` 归属导致全部回报成 orphan**、重复撤单抛异常、SimVenue 行情流不跟随 `streamBase`、日志线程丢 `service/instance`。
**E1/E2/E6 已通过**（2026-12-08，190 隔离环境，连续两次可重复）：报价→成交→对冲→停止→写入 `daily_init`，同日重启被拒、次日读回一致。E2E 期间又修掉 4 个缺陷：成交后的撤单拒绝导致策略失败、`consumedFor` 从不回写、全部策略失败时进程空转、SimVenue 回报缺 `eventId`（此前 24 笔成交被幂等规则丢弃）。详情见 `handoffs/2026-12-08-tradebot-e2e.md`。E3（重复帧幂等）、E4（孤儿回报）也已纳入脚本并通过；E5（背压）端到端未构造；SimNow 7x24 链路未使用。

自包含构建/安装（2026-12-08）：`deploy.sh build` 在 190 上从零跑通（离线输入：`third_party/aeron-1.54.0.tar.gz` + `sbe-all-1.35.6.jar`），产出 `contract-1.0.0_simvenue-0.2.6_fasttrade-0.3.0_ors-v4_aeron-1.54.0_20261208T132826Z.tar.gz`；`deploy.sh install --with-observability` 已安装并切换 `/opt/quantlink/current`，安装后的 `fasttrade-tradebot --check` 通过，`quantlink-aeron` active，Grafana health `13.3.2`；**并用安装后的 `current` 二进制重跑 E2E：E1/E2/E3/E4/E6 全部 PASS**。

SimNow 链路（2026-12-08 夜盘，交易日配置 `ors.cfg`）：CTP 登录、结算确认、行情均通（`ors.md.tick` 24043 条，`au2612`），但 **ORS 启动被 `instrument query timeout` 阻断**（`ors.startup.blocked`，P1，"no response within 10s"），未到 ready，客户端无法接入。已停止该实例。已修：`INSTRUMENT_QUERY_TIMEOUT_MS` 可配置，默认 300000（`quantlink-ors df7568c`），重编重装后夜盘复验——`ors.startup.blocked` 为 0，合约定义 550+ 条、`ors.startup.position_ready`、`ors.startup.orders_flat`、`ors.md.tick` 均出现；TradeBot 以 `au2612` 注册成功（ORS 侧 `ors.client.register`、客户端 `ors.session.registered`）。**ORS 崩溃已定位到调用栈**（2026-12-08 22:34，复现并抓到 crash 文件）：

```text
signal=11 fault_addr=24(0x18) si_code=1
FunctorBase<...>::operator()            ← 被调用的 functor 为空/未注册
RmsImpl::invokeSignal(...)
RmsImpl::executeNewOrderChecks<...>(RequestMsg const&)
OrderService::sendNewOrder
ORSServer::ProcessRequest               ← Aeron poll 线程
```

即：**新单进入 RMS 检查时，invokeSignal 调用了一个未注册（空）的 signal functor**，解引用空指针。同一轮 18 笔 `ors.order.rejected`，说明拒绝路径触发了这个信号。修复方向：`invokeSignal` 对未注册槽位判空（或补注册该信号），并加单测。

**修复已验证**（2026-12-08 23:05）：根因是第三方 RMS 的 `signalcallback.h` —— `SIGNAL_INIT` 的数组未零初始化，且 `_INVOKE_SIGNAL_` 直接解引用槽位。修复为「零初始化 + 判空并打印 signal id」，重编重装后同一压测跑完：**ORS 存活、无 crash 文件**，supervisor log 出现 `rms: signal 0 has no registered handler`。`Signals` 枚举里 0 = `RMS_ERROR`，即 ORS 未注册错误回调；当前以"跳过 + 记录"降级，后续可补注册把拒绝原因写进结构化日志。同一轮 33 笔 submitted / 30 笔 rejected（属**交易所/CTP** 拒绝，不是 RMS）。

**2026-12-08 23:35 对齐公司 ORS**：`RmsError`/`RmsWarning` 本来就实现了（构造响应 + `transport_.sendResponse` + `ors.rms.error`），但从未注册信号。已在 `initRmsImpl` 后注册两个回调（`2529023`），编译+安装通过，重跑：ORS 存活、无 crash 文件。**回调已用违规单验证生效**（2026-12-08 23:38）：把 `bidSize/askSize` 调到 100 触发 RMS 限制，日志出现 4 条 `ors.rms.error`，样本 `order_id=25000009 error_code=100107`（= `E_RMS_TOTAL_ORDERS_PER_TRADE_LIMIT_BREACHED` "Total Order Per Second Limit breached"），ORS 存活、无 crash。RMS 链路（检查 → 信号 → 拒绝响应 → 结构化日志）闭环。

**长测（2026-12-08 23:41，285s，正常报价参数）**：TradeBot 36 笔报价/32 笔撤单，**0 成交**；ORS 侧 45 submitted、28 accepted、**77 rejected、72 条 `ors.rms.error`** —— RMS 拒单的码只有两个：**40×100107「每秒委托数超限」**、**32×100109「撤单的 order id 不在 ORS cache」**——即"报价/撤单太频繁"+ "撤了还没被接受的单"，不是合约没配。修复方向：调高 `ORDER_FREQUENCY_CHECK` 限额或降低策略换价频率；不要对 `SUBMITTING` 未确认单发撤单。另外停止时出现 `fasttrade.tradebot.stop_timeout`，且 TB 侧未观察到 `fasttrade.order.rejected` 事实（B 已实现，但本轮未见），需确认拒绝响应是否被当成 orphan 或映射漏了。

**早期记录（保留）**：**ORS 崩溃（2026-12-08 22:00:39）**：下单/撤单跑完后 ORS 段错误退出（supervisor 记录 `Segmentation fault (core dumped)`，退出码 139），崩溃前日志无 ERROR/WARN，系统未开启 core 收集，暂无可用的 backtrace。这是继续验证"成交→对冲"的阻塞项。日志现状评估：够还原"何时崩、崩前有哪些委托"，**不够定位崩溃点**（无 signal handler、无 core、无最后报文上下文、无心跳）——补齐建议见 `plans/2026-12-08-ors-crash-observability.md`。

**委托路径已验证**（2026-12-08 夜盘）：发现并修复配置缺陷——`ors.cfg` 用的是单数 `INSTRUMENT`，而代码只读复数 `INSTRUMENTS`，导致白名单为空、ORS 订阅全市场（817 条 subscribe_response）。改为 `INSTRUMENTS = ag2612,ag2706` 后订阅降到 2 条。随后 TradeBot 两腿对 ORS 运行：客户端 12 笔 `quote_submitted`/10 笔 `quote_cancel`，ORS 侧 11 笔 `order.submitted`/11 笔 `accepted`/9 笔 `canceled`——**真实 CTP 委托与撤单链路打通**。无成交属预期（被动报价 45 秒内未被吃）。

可观测性（2026-12-08）：190 的 Vector/VictoriaLogs 容器此前处于停止状态，已拉起；`vector.toml` 的 fasttrade 采集从 `*-supervisor.log` 扩大到 `*.log`（覆盖 `tradebot.log`）。用真实事件验证通过：`event:fasttrade.tradebot.config_checked` 在 VictoriaLogs（`127.0.0.1:9428`）可查，字段 `service/instance/event/type/level/schema_version` 均正确解析。Grafana 服务已启动，配置端口 3001（3000 被 dietitian-api 占用），启动时在装插件。

1. 按 `设计/v4/plans/2026-12-07-tradebot-revision.md` 执行 P1–P6（SDK/ORS 平台能力）；R 系列与 S 系列已完成（2026-12-08）。
2. 在 190/agent 环境验证 `daily_init` 两个解析器的兼容性（S5）。
3. 实现前闭环 `010` §14 剩余 2 个未验证项（`tbadmin_agent` header、`FROZEN`/`MODIFY_*`）。
4. 按骨架设计 §16 顺序实现 TradeBot（`ExecutionCommandGateway` → `Strategy` SPI → PairArb 账本 → 多策略隔离）。
5. FastTrade E2E 在 TradeBot 实现后再做。
6. 如需要，再按子目录索引 `146/2/usr`、`opt`、`includeBak`；主代码已覆盖。
7. CTP VenueSession / 24h soak / SimShengli 等窗口；更新版本矩阵和 handoff。
8. G12 后续：在低价/大 tick 合约上构造 `bidB == repeat × SLOP × tick`，统计 `fasttrade.hedge.decision` 的 `repriced` 次数与 DAY 单存续时间（`004` §3 第 11 项）；`设计/权威/002` 的 `Pair.cpp` 命名与既有行号相对当前 tbsrc 副本有偏移，需专项复核。

## 最后验证

```text
190:   fasttrade :tradebot:test            192 tests / 0 failures
190:   fasttrade-tradebot --check（现网 model.pair 19 键）  rc=0，strategy_count=1
190:   含 CROSS 5 的模型 --check            rc=1，报错含 [CROSS=5]
190:   tools/extract-authority-keys.sh      校验通过（28 可见 / 41 已核定）
190:   ORS ctest                            20/20
190:   venue-contract gradle test           9/9
```

不要把凭据、完整日志、CSV 或原始 CTP 行写进本文件。
