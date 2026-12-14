# 004 差距与刻意偏离

- 状态：current
- 日期：2026-12-14
- **本文件随我们的代码变化**：`file:line` 只对当前工作区有效；权威事实以 `003-authority-baseline.md` 为准，方法可达性以 `002` 为准。
- 我们（只读）：`quantlink-fasttrade/tradebot/src/main/java/com/quantlink/fasttrade/tradebot`、`quantlink-ors/src`（`execution`、`session`）；正文行号均按「相对包路径 + 行号」标注。
- 口径：
  1. §1 只收当前代码仍然存在的行为差；语义不同但属于有意选择的归 §2。
  2. 「权威不做」以「没有读取点」或「读取点不在 pair 可达路径上」为据，不因为某个策略没用过就断言。
  3. 每条差距的最坏后果写进「影响」，严重程度写进标题的风险。

## 1. 差距清单（G1–G3）

### G1 拒单计数口径不同

- 权威侧见 `003` §3.7。
- 我们：计数口径已逐项对齐——新单被拒 `+2`、撤单被拒 `+1`（`PairArbStrategy.java:324`、`:314`），`100107`/`100104` 在回报末尾自减 1（`:343-347`、`risk/FlowControlCodes.java`）。仍有两处不同：单一计数器跨两腿共享，任何一腿的 `Ack`/`Fill`/`Canceled` 都清零（`:266`、`:301`、`:306`）；`risk/RiskPolicy.java:46-48` 只有一级 `> rejectLimit`，默认 200（`pairarb/PairArbConfig.java:81`），没有 `> REJECT_LIMIT-100` 的提前告警级别。
- 影响：腿 A 的正常确认会把腿 B 累积的连续拒单清掉，混合交错时我们比权威更晚停机；超限前没有提前告警，越限只有 `fasttrade.risk.verdict` 与 `fasttrade.strategy.stop` 两条事后事实。
- 风险：中。停机时点偏移；最坏是带着敞口停机（停机动作本身见 D12）。

### G2 盘口无效时跳过撤单

- 权威侧见 `003` §3.1、§3.3。
- 我们：价格为 0 或越界时 `RiskPolicy` 返回 `PAUSE`（`risk/RiskPolicy.java:29-34`），`quoteCycle` 在 PAUSE 时直接返回（`PairArbStrategy.java:207-217`）；深度价算不出来时也在计划之前返回（`:218-225`）。两条路径都在 `QuotePlanner.cancelStale`（`quotearb/QuotePlanner.java:55-70`）之前退出，所以已有报价原样留在簿上。
- 影响：腿 B 单侧空簿、停板或行情中断时，权威仍会按（可能退化的）撤单判据处理存量挂单，我们把它们留在簿上；行情恢复后这些旧价位的挂单可能先被成交，成交价与当时的深度价脱节。
- 风险：低。只在盘口断档的边缘窗口影响存量挂单。

### G3 主动价路径的交叉定价未实现

- 权威侧见 `003` §2.1、§2.6；0 价分支可达性见 `002` #23/#25，基类六参报单不可达见 #24/#26。
- 我们：分支未实现；模型出现这 10 个键即拒绝启动（见 D15）。算出的主动价恰为 0 时，正常对冲、退出期腿 B 对冲与退出期腿 A 平仓均重取该腿同侧最优价，改发 `LIMIT + DAY`；同价同向未终结单阻止重复发送（`hedge/HedgePlanner.java`、`pairarb/PairArbStrategy.java`、`leg/OrderBook.java`）。
- 影响：不配这 10 个键时，交叉/改进分支与权威一样不命中；配了起不来。0 价重取与权威一致。
- 风险：低。fail-closed，无静默交易。

## 2. 刻意偏离（D1–D18）

### D1 交易日与快照协议

- 权威侧见 `003` §1.5、§1.6、§3.10。
- 我们（策略号）：把权威相互独立的 `--strategyID` 与 control `m_id` 合并为 control `token[3]`，同时作为策略键、ORS 策略号与 `daily_init.<sid>` 编号（`app/ConfigRepository.java:84`、`:120`、`:145-146`、`snapshot/StateSnapshotStore.java:156-160`）。
- 我们（交易日）：control 窗口的结束不晚于开始时视为跨午夜，交易日取次日，直到该起点时刻再次到来（`app/TradingDay.java:43-51`）。我们没有人每次启动前手填日期。
- 我们（写盘）：tmp + fsync、回读校验、`.prev`、原子替换、meta（sha256 + 交易日 + 消费标记）（`snapshot/StateSnapshotStore.java:48-94`、`snapshot/DailyInitProvider.java:26-69`）；首次部署要先用 `--bootstrap` 生成（`app/TradeBotMain.java:231-262`）。
- 我们（归属）：夜盘把快照记在自己的交易日下，日盘记在次日（`pairarb/PairArbStrategy.java:719-721`）。启动时该日期必须等于本次进程的交易日（`snapshot/DailyInitProvider.java:47`），否则 `WRONG_TRADING_DAY`。
- 理由：策略号只保留一个部署来源，避免同一进程的策略键与恢复文件编号分叉；日期与写盘协议挡住把旧文件或半个文件当成今日起点的事故。快照在我们这里还要充当交接棒：夜盘交给同一交易日的日盘，日盘交给次日夜盘，而次日夜盘的交易日已经进了一天，所以两段必须记在不同的日子。
- 后果：迁移必须按 control `token[3]` 重建快照，不能沿用权威 `--strategyID` 推断文件名；两者不同的权威配置在我们这里会对应不同的快照编号。权威的 daily_init 没有 meta，我们直接读会拒绝，迁移必须先跑 `--bootstrap`（现场备份格式见 `003` §1.5）；`--resign` 是解除「当日已消费」的唯一入口。漏跑一段会断链：日盘没跑，次日夜盘读到的是前一个交易日的快照，被 `WRONG_TRADING_DAY` 拒绝，只能 `--resign` 或人工改 meta。换成按日历日匹配可以消掉断链，代价是失去「旧文件不可用」这条保护。交易日靠窗口推导，窗口与部署不一致时（例如日盘用了夜盘的 control）会推出错误的日期并当场自停。

### D2 `2day != 0` 拒绝启动

- 权威侧见 `003` §1.5。
- 我们：拒绝启动（`snapshot/DailyInitFormat.java:76-84`、`snapshot/DailyInitProvider.java:59-63`）。
- 理由：两日仓位迁移未实现，猜错方向比不启动更贵。
- 后果：真实旧文件（`2day != 0`）会挡住启动，必须先人工归零。

### D3 交易所白名单

- 权威侧见 `003` §1.4；FAK 拒绝的源码定论见 §3.1 #4。
- 我们：`Exchange.QUOTABLE` 只允许 SHFE/DCE，其余四所启动失败（`leg/Exchange.java:31`、`:47-56`）。
- 理由：INE/GFEX 的平今/平昨与部分撤单语义未实现；CZCE/CFFEX 的对冲单发不出去，腿 A 成交即等于留下敞口。
- 后果：四个所的配置直接起不来；现网 SHFE 不受影响。原先单列的「FAK 被拒、启动期不拦」由这条门禁兜住。

### D4 「在途单」计数口径

- 权威侧见 `003` §3.3。
- 我们：报价侧只统计 `ACKED`/`PARTIALLY_FILLED`（`quotearb/QuotePlanner.java:235-237`；终态定义见 `leg/OrderState.java:14-16`）；对冲在途仍按「已提交未终结」统计（`leg/OrderBook.java:50-57`）。
- 理由：对未确认单发撤单会被拒（RMS 100109）只增噪声。
- 后果：ack 窗口内我们可能比权威多挂一张同向报价；对冲在途上限与权威一致。

### D5 合约规格与费率来源

- 权威侧见 `003` §1.3、§1.4。
- 我们：product-master `instruments.csv` + `fee.csv`；fee 按表头列名取值、精确匹配、首个命中生效，两腿各查一次，并与 control 交叉校验（`app/InstrumentMaster.java:31-76`、`app/FeeFile.java:37-84`、`app/ConfigRepository.java:119-128`、`:160`）。
- 理由：单一数据源、字段命名稳定，每腿费率显式可追溯。
- 后果：数据管道未产出该行时我们起不来，权威只需 `contractfile` 有行；fee 的匹配顺序与两腿费率来源不同，PnL 口径会分叉；无表头的权威 fee 文件我们直接解析失败，迁移前要洗文件。

### D6 模型与 control 的腿交叉校验

- 权威侧见 `001` §3.1、`003` §1.1、§1.4。
- 我们：腿名必须在模型合约行里，且与 control 符号按大写归一后逐字相等（`app/ConfigRepository.java:123-128`）；**交易所由 product-master 决定**，control 写了交易所时只做一致性校验，8 token 没有声明就跳过（`app/ConfigRepository.java:113-116`、`applyContractFacts`）。
- 理由：腿名交叉校验防止「看的是 A 合约、交易的是 B 合约」；交易所的真相与权威一致地放在数据文件里，而不是 control。
- 后果：8 token 的 control 现在能启动（交易所取 product-master）；9 token 但交易所与 product-master 不一致时拒绝启动。模型只写指标行、不写合约行时仍拒绝。

### D7 配置层只加载一个 control 行

- 权威侧见 `003` §1.6。
- 我们：`ControlFile.parse` 只接受一行（`app/ControlFile.java:70-73`），`ConfigRepository` 因此只产出一个策略（`app/ConfigRepository.java:80`）。
- 框架已有多策略基础：`BotConfig.strategies` 是 `Map`、`StrategyRegistry.build` 遍历全部、`MarketDataRouter` 按 symbol 分发、`OrderRouter` 按 `orderId` 归属（`app/BotConfig.java:13`、`app/StrategyRegistry.java:23-38`、`routing/MarketDataRouter.java:16-18`、`routing/OrderRouter.java:22-30`）。
- 未闭环项：除多行 control 装配与逐策略门禁外，`TradingDay.resolve(config, ...)` 只取第一个带窗口策略的交易日（`app/TradingDay.java:57-71`），`TradeBotApp.start()` 再把同一个交易日用于全部策略的快照加载（`app/TradeBotApp.java:92-111`）。现有 `MultiStrategyTest` 只覆盖 fake strategy，不证明 PairArb 多策略启动正确。
- 理由：先跑通单策略；传输与归属层复用现有多策略基础，配置与交易日仍按单策略处理。
- 后果：多策略目前要靠多进程；开放同进程多策略前，必须统一「全部策略同窗口」的约束或改成逐策略交易日。

### D8 回撤告警频率

- 权威侧见 `003` §3.11。
- 我们：每段越界只报一条 `fasttrade.risk.drawdown`，恢复到阈值内后重新布防（`PairArbStrategy.java:728-752`）。
- 理由：行情级刷屏会淹没事实流。
- 后果：告警次数不能用于统计，只能看首次越界时间。

### D9 模型文件的行级解析

- 权威侧见 `003` §1.2。
- 我们：剥掉 `#` 注释、跳过空行继续解析（`app/ModelFile.java:42-67`）。
- 理由：运维习惯写行内注释。
- 后果：我们接受的文件权威不接受；同一份文件中间有空行时两侧读到的键集不同，反向迁移要先洗文件。

### D10 停止后的退出与平仓

- 权威侧见 `003` §3.8、§3.9。
- 我们：`stop()` 置 EXITING 并按 `StopPlan` 分档（`risk/StopPlan.java:17-25`）：NORMAL 撤单后用腿 B FAK 把敞口打到零，LEG2_REJECT 撤单后把 leg A 平到零，RISK/SPREAD_AWAY/END_OF_DAY 只撤单；每次按对手价 ∓ `SLOP×tick` 发全量 FAK，最多 10 次（`PairArbStrategy.java:97`、`:489-507`、`:529-621`）。
- 理由：停机必须落在一个确定的仓位状态，否则次日从快照恢复的仓位与账户不一致。
- 后果：退出会主动吃单，多出手续费与冲击成本；10 次内没打平就带残仓写快照。

### D11 收盘窗口、停机与快照时点

- 权威侧见 `003` §3.8。
- 我们（收盘）：control 的结束时间进 `CloseSchedule`（`PairArbStrategy.java:162-164`、`risk/CloseSchedule.java:29-37`）：-3 分钟撤单并置 EXITING（END_OF_DAY 不平仓），收盘点对仍在退出中的策略撤单并强制写快照（`PairArbStrategy.java:652-674`）；这两个点除行情回调外还有 1 秒 timer 入口（`app/TradeBotMain.java:164-172`）。
- 我们（停机）：`--stop-timeout-seconds`（默认 60）内没停下来，就调 `snapshotNow("shutdown-timeout")` 强制写一份，再等 5 秒（`app/TradeBotMain.java:174-187`、`app/TradeBotApp.java:210-215`）。
- 理由：收盘后没有行情与回报，把落盘钉在墙钟上，leg A 静默时也能收尾；停机同理，无限等待会让进程永远退不出去，而一份没写的快照会让次日读到「当日已消费」直接拒绝启动。
- 后果：END_OF_DAY 的快照通常在 -3 分钟撤单终结后立即写出，早于收盘；收盘点的「强制」只对仍在退出中的策略生效，我们不等敞口归零，也不等第 11 次调用。停机超时写出的那份记录的是**尚未打平的仓位**，比没有快照好（次日能起），比打平后落盘差（带着敞口进次日）。

### D12 拒单上限后的动作

- 权威侧见 `003` §3.7。
- 我们：`stop(RISK)` → 撤两腿全部挂单 → 等终结 → 写快照 → `STOPPED`，不平仓（`PairArbStrategy.java:489-507`、`:529-545`、`risk/StopPlan.java:22`）。
- 理由：停机后留在簿上的挂单没人管，撤干净才能保证恢复文件与账户一致。
- 后果：我们停得干净但带着净敞口过夜；权威把存量单留在簿上等人工处理，退出期间还能靠新成交把敞口反向掉。

### D13 已实现盈亏的时点

- 权威侧见 `003` §3.10、§2.1；主动价路径差距见 G3。
- 我们：`Position.realized()` 只在腿归零时累计 `realizedAtFlat`，持仓未平时 `realizedAtFlat` 为 0、只剩当日累计手续费的负值（`leg/Position.java:63-76`、`:103-105`）；快照对两腿各传一次（`PairArbStrategy.java:676-689`）。
- 理由：按「平仓周期」结算，避免把浮盈写成已实现再跨日结转。
- 后果：快照时有腿持仓则 `pnl` 低于账户权益，差额是未平仓腿的浮盈亏与当日已摊费用；逐笔对账口径与权威不同。

### D14 flow-control 窗口

- 权威侧见 `003` §3.9。
- 我们：命中 79/100052/100065/100107 即开一个固定 1 秒窗口（`risk/FlowControlCodes.java:34-38`、`risk/FlowControl.java:15-25`）：窗口内 `RiskPolicy` 返回 `PAUSE`、回调路径不对冲，过期自动恢复（`PairArbStrategy.java:207-217`、`risk/RiskPolicy.java:37-39`）。
- 理由：限流是可预期的时间窗，不能靠溢出后的随机状态。
- 后果：窗口固定 1 秒，与交易所真实的限流窗口无关；窗口内我们连报价一起停，报价尾的对冲也不发，而权威的报价尾仍会对冲。

### D15 启动期门禁（比权威更严为主，两处更宽）

- 权威侧见 `003` §1.1、§1.2、§1.6、§2.6。
- 我们：下面这些条件直接拒绝启动（D1/D2/D3/D5/D6 已单列的除外）。`TVAR_KEY`/`TCACHE_KEY`/`AHEAD_PERCENT` 的权威行为见 `003` §2；`CROSS` 与其余 9 个交叉/改进定价键一样，出现即拒绝，不与默认值比较：

| 条件 | 我们的位置 |
|---|---|
| control 非恰好一行（忽略空行与 `#` 行）、token 数 <7 或 >9 | `app/ControlFile.java:70-73`、`:85-92` |
| `token[3]` 非整数 | `app/ControlFile.java:131-138` |
| control 起止时间不是 `HHMM` | `app/ControlFile.java:116-129` |
| 模型缺六个 place/remove 键之一，或参数行无值 | `app/ModelParams.java:140-145`、`app/ModelFile.java:55-63` |
| `ALPHA ∉ (0,1]`（含缺键） | `app/ModelParams.java:148`、`quotearb/SpreadState.java:17-21` |
| 模型出现 `CROSS` 及另外 9 个交叉/改进定价键、`AHEAD_PERCENT`、`TVAR_KEY`、`TCACHE_KEY`、`USE_PERCENT` 或任何未登记键 | `app/ModelParams.java:113-124`、`:162-175` |
| `PERCENT_SIZE > 0`、`AGGFLAT_BOOKSIZE`/`AGGFLAT_BOOKFRAC > 0`、`USE_AHEAD_PERCENT = 1/true` | `app/ModelParams.java:164-172` |
| INI 重复键、`EXCHANGES` 不是恰好一个交易所或缺少对应段 | `app/IniConfig.java:83-85`、`:123-133` |
| 缺 `ACCOUNT_ID`/`MASTER_DIR`/`FEE_FILE` | `app/ConfigRepository.java:35`、`:53-71` |
| product-master 无该合约行、tick/乘数非正、交易所与 control 不一致、合约在 fee 无行 | `app/InstrumentMaster.java:70-75`、`app/ConfigRepository.java:143-165`、`app/FeeFile.java:78-84` |

- 两处比权威宽：`AGGFLAT_BOOKSIZE`/`AGGFLAT_BOOKFRAC` 的值为 0 时静默接受（权威只要出现就 `exit(1)`）；`USE_AHEAD_PERCENT` 取 `1`/`true` 以外的值时接受（权威没有这个键，出现即按未登记键 `exit(1)`）。两处都没有交易行为差异。
- 另：`ModelParams.classify()` 与 `enablesUnsupportedBehaviour()` 口径不一致——`classify` 对 `AGGFLAT_BOOKSIZE`/`AGGFLAT_BOOKFRAC`/`PERCENT_LEVEL`/`PERCENT_SIZE`/`USE_AHEAD_PERCENT`/`USE_PERCENT` 都返回 `UNSUPPORTED`，但运行时这 6 个是按值放行（`> 0` / `1`/`true` 才拒，`PERCENT_LEVEL` 恒放行），所以覆盖测试里的「unsupported 计数」不等于「启动会失败的键数」。
- 理由：配错方向比不启动更贵；模型键出现即说明有人在按旧系统的方式配置。
- 后果：权威能跑的 control/model 有一部分在我们这里起不来，迁移前要先按上面的规则洗文件。

### D16 invisible book 的开关入口

- 权威侧见 `003` §3.5；增量更新可达性见 `002` #14。
- 我们：同一个开关放在交易所 INI 段（`USE_INVISIBLE_BOOK`，`app/ConfigRepository.java`），默认关；队列估计在 ACK 时按该档聚合量取一次（`pairarb/PairArbStrategy.java`、`quotearb/QueuePosition.java`），与 `003` §3.5 的确认回报重算一致，不做增量更新。
- 理由：我们的部署没有向进程传命令行参数的口子，开关只能来自 INI；两处都是默认关、显式打开才改变报价。
- 后果：从权威迁移时要把 `--useInvisibleBook` 改写成 `USE_INVISIBLE_BOOK = 1`；漏写即为关闭。

### D17 运营控制面只有 Stop 有生产者

- 权威侧见 `003` §1.7。
- 我们：`strategy/ControlEvent.java` 的 `Resume`/`SetExternalOffset` 有消费者（`PairArbStrategy.java:372-380`），`ReloadThresholds` 是空实现（`:381-383`），但三者都没有生产者——`onControl` 的调用点只有进程下线（`app/TradeBotMain.java:178`）与策略失败（`app/TradeBotApp.java:344`）。
- 理由：当前运维入口只接进程停止，恢复与模型变更由部署和重启流程承担；外部偏移当前不接入。
- 后果：停一次只能重启进程；`tValue` 式外部偏移没有入口，`effective()` 恒等于 `ewma`，模型里的 `TVAR_KEY` 也会因未登记被拒绝；盘中改参数无法生效。
- 风险：中。停机与改参只能重启，盘中失控时没有软着陆手段。

### D18 模型相对路径的解析基准

- 权威侧见 `003` §1.1。
- 我们：相对 control 文件所在目录（`app/ControlFile.java:77-78`、`:97`、`:109-116`）。
- 理由：control 与 model 作为一组部署，相对路径不依赖进程启动目录。
- 后果：同一份 control 行（`../data/model_x`）在两种基准下指向不同文件；迁移时要按 control 所在目录布置模型或改用绝对路径。
- 风险：低。仅影响相对模型路径；当 control 所在目录与权威进程工作目录不同时，两侧解析结果不同，绝对路径不受影响。

## 3. 验证状态

### 3.1 已从源码或生产文件定论（不需要实测）

| # | 项 | 定论与依据 |
|---|---|---|
| 4 | 旧 ORS 对 FAK 的交易所支持 | **已从源码定论**，不需要实盘回报。权威 ORS `src/ORSServer.cpp`：`MARKET`/`LIMIT` + `FOK`/`IOC`/`FAK` 在 `CHINA_CFFEX`/`CHINA_ZCE` 一律 `RejectOrder("Order type not supported in this market")`（`:648`、`:662`、`:683`、`:697`、`:724`、`:736`、`:757`、`:773`、`:785`），`DAY` 不拒。我们 `src/execution/OrderService.cpp:111`、`:125`、`:156`、`:168` 同构。见 D3 的门禁。 |
| 5 | 撤单拒的 `Quantity` | **已从源码定论：恒为 0**。我们 `OrderService::reject`（`src/execution/OrderService.cpp:51-76`）`ResponseMsg response{}` 零初始化后从不写 `Quantity`；CTP 撤单拒绝路径（`src/session/ORSServer.cpp:1324-1329`、`:1383-1387`）同样只写 `Response_Type = CANCEL_ORDER_REJECT`，不写 `Quantity`。190 夜盘已见 CTP 以 `New not found for Cancel request` 拒撤（每场 3–8 笔），这些回报的 `Quantity` 按源码就是 0，不必再逐笔拉日志核对。 |
| 6 | 生产模型文件的合约行首 token 形态 | **已从 190 生产文件定论**：`/etc/quantlink/fasttrade/model.pair` 前两行是 `ag2612 FUTCOM Dependant 0 MID_PX`、`ag2706 FUTCOM Dependant 0 MID_PX`；`control.day.cfg` = `ag2612 model.pair SFE 1 PAIRARB 0900 1500 ag2706 SFE`，`control.night.cfg` = `ag2612 model.pair SFE 1 PAIRARB 2100 0230 ag2706 SFE`。首 token 与 control 符号逐字一致（ag2612 / ag2706），D6 的交叉校验会通过；control 是 9 token，与 `PAIR_TOKENS=9` 一致。 |
| 7 | 我们的 ORS 与旧 ORS 在 `MinVolume`/`TimeCondition` 上是否等价 | **已从源码定论等价**，不需要各发一笔。权威 `src/ORSServer.cpp:709-750` 与我们 `src/execution/OrderService.cpp:142-192` 同构：`LIMIT + DAY` → `TimeCondition = GFD`、`VolumeCondition = VC_AV`、`MinVolume = 1`（权威 `:744-749`，我们 `:176-181`）；`LIMIT + FAK` → `VC_AV` + `MinVolume = 1`（权威 `:739-740`，我们 `:171-172`）；`LIMIT + IOC/FOK` → `VC_CV` + `MinVolume = Quantity`（权威 `:728-729`，我们 `:160-161`）。 |
| 10 | FAK 未成交部分的回报类型 | **已从源码定论：落在 `CANCEL_ORDER_CONFIRM`（即 `Canceled`），不是 `Expired`**。我们 `src/session/ORSServer.cpp:1552-1553`、`:1610-1611`：`case THOST_FTDC_OST_Canceled: response.Response_Type = CANCEL_ORDER_CONFIRM;`；`ORDER_EXPIRE` 在整个 `src/` 不存在，所以 `Expired` 分支没有生产者。清零拒单计数（`PairArbStrategy.java:301-306`）这条会走到。 |
| 12 | 与价格相关的 RMS 规则是否启用、阈值多少 | **已从 190 当前配置定论**（2026-12-12）：ORS 的 `RMS_CONFIG_FILE` 指向 `/var/lib/quantlink/ors/rms/prod.china.rms.xml`（与 `/var/lib/quantlink/data/config/rms/prod.china.rms.xml` 内容相同），未启用 `X_PERCENT_AWAY_FROM_LTP_CHECK` 与 `NEGATIVE_PRICE_OR_QUANTITY_CHECK`；启用 `CANCEL_CONFIRMS_COUNT_CHECK`，`MaxCancelConfirmationLimit=1000`；启用 `TICKER_LIMIT_CHECK`、`QUANTITY_FIRMLEVEL_CHECK`、`ORDER_FREQUENCY_CHECK`；`ALLOWED_SYMBOL_CHECK`、`ORDER_LIMIT_CHECK`、`STOP_LOSS_CHECK` 被注释掉。因此价 0 与负价都不会被价格规则拒绝，重取后的 `LIMIT + DAY` 单会进入撤单确认计数。 |

### 3.2 仍需实测或配置核对

| # | 项 | 为什么源码不够 | 怎么验 |
|---|---|---|---|
| 1 | 生产环境的 control/model/fee/daily_init 是否与样例一致 | 样例与备份只证明格式与样例取值，不证明生产取值。tbsrc 树内有 control/model/config 样例（`controls/day/control.TB_PAIR_STRAT.92201`、`controls/night/control.TB_PAIR_STRAT.92201`、`models/model.ag2506.ag2508.par.txt.92201`、`config/StrategyConfig.cfg`，见 `001` §2.1–§2.3）；fee/contractfile/daily_init 不在 tbsrc 树内，但本地备份在 `/Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/`（见 `001` §2.4、`003` §1.3–§1.5）。备份的 `daily_init.*` 是旧格式，缺 `px1`/`px2`/`max_pnl`/`pnl` 四列（见 D1） | 取生产文件与样例/备份逐键比对，再跑 `--check`（`app/TradeBotMain.java:96`）比对模型键分类结果 |
| 2 | `tValue` 外部价差偏移的生产方与取值范围 | 权威 `hftlib::tvar<T>` 只有 `load()` 的读点（`Strategies/ExecutionStrategy.cpp:101-107`、`Strategies/PairwiseArbStrategy.cpp:851-860`），`tvar.h` 的 `store()` 在 tbsrc 全树没有调用点，生产者不在源码树内；我们的 `SetExternalOffset` 无生产者（D17） | 从部署侧确认生产进程与取值范围 |
| 3 | flow-control 窗口的真实行为 | 可推导但取决于运行时时间戳：`m_last_flow_control_time` 是 `int`（`Strategies/include/PairwiseArbStrategy.h:109`），`getcurtime()` 纳秒截断进 int 后与 `NANOS_PER_SEC`（`Strategies/include/ExecutionStrategy.h:19` = 1e9）相加可能溢出为负。截断值为正时右边最大约 3.1e9，远小于左边纳秒时间戳（~1.7e18），门恒不成立；截断值为负时右边转 uint64 变成极大值，门恒成立。哪种发生取决于 `getcurtime()` 的低 32 位 | 取一次流控回报的时间戳，代入 `PairwiseArbStrategy.cpp:749-753` 与 `:697-701` 计算该门是否成立，据此判断 1 秒窗口（D14）是否可比 |
| 8 | 退出期的 10 次 FAK 预算在实盘是否够用 | 成不成取决于盘口深度与 FAK 成交率，源码只能给出上限（`PairArbStrategy.java:97`） | 制造敞口后触发 stop，统计 `fasttrade.exit.hedge` 次数与收盘时的残留仓位（D10） |
| 9 | 快照 `pnl` 与账户权益的差额 | 公式在源码里（`Strategies/ExtraStrategy.cpp:627-636` 的 `GetRealPnl`、`leg/Position.java:63-76`），但差额大小取决于收盘时的持仓与浮盈亏 | 收盘快照后与账户 PnL 对账，差额应与未平仓腿的浮盈亏同量级 |
| 11 | 0 价重取分支的实际触发频率与后果 | 触发条件可推导：`bidB == repeat × SLOP × tick` 的精确数值巧合；ag（tick 1.0、bidB ~1.5 万、`repeat` 每轮归零）不可达，低价或大 tick 合约可达。重取后按权威是 `STANDARD`→`DAY` 挂单，会占用 `Hedge()` 的 `< 2` 在途预算（`PairwiseArbStrategy.cpp:802`、`:820`），且不参与 `PairwiseArbStrategy.cpp:228-243` 的 CROSS/MATCH 撤单循环 | 在低价/大 tick 合约上构造 `bidB == repeat × SLOP × tick`，统计 `fasttrade.hedge.decision` 里重取标记的次数与挂单存续时间 |
