# 004 差距与刻意偏离

- 状态：current
- 日期：2026-12-09
- **本文件随我们的代码变化**：`file:line` 只对当前工作区有效；权威事实以 `003-authority-baseline.md` 为准，方法可达性以 `002` 为准。
- 我们（只读）：`quantlink-fasttrade/tradebot/src/main/java/com/quantlink/fasttrade/tradebot`、`quantlink-ors/src`（`execution`、`session`）；正文行号均按「相对包路径 + 行号」标注。
- 口径：
  1. §1 只收当前代码仍然存在的行为差；语义不同但属于有意选择的归 §2。
  2. 「权威不做」以「没有读取点」或「读取点不在 pair 可达路径上」为据，不因为某个策略没用过就断言。
  3. 每条差距的最坏后果写进「影响」，严重程度写进标题的风险。

## 1. 差距清单（G1–G11）

### G1 FAK 在 CFFEX/CZCE 被 ORS 拒单

- 权威（`003` §3.6）：对冲单以 `CROSS` 发出，`CommonClient::SendNewOrder` 一律映射成 `Duration = FAK`；交易所级适配在旧 ORS 内部，tbsrc 不做前置检查。
- 我们：腿 B 对冲（`tradebot/pairarb/PairArbStrategy.java:477`）与退出期的对冲/平仓单（`:572`、`:606`）都是 `OrderDuration.FAK`，而 ORS 对 `LIMIT + FAK` 在 `CHINA_CFFEX`/`CHINA_ZCE` 直接 `RejectOrder`（`quantlink-ors/src/execution/OrderService.cpp:163-173`），错误码 `1000101`（`quantlink-ors/src/execution/OrderService.h:29`）。
- 影响：这两个所上第一笔 leg A 成交触发的对冲会被拒，随即按腿 B 非 flow 拒单进入退出流程；退出期的对冲单同样被拒，若 leg A 也在这两个所，平仓单一起被拒，10 次预算烧完写快照，敞口留在账户里。`Exchange.QUOTABLE` 含这两个所（`tradebot/leg/Exchange.java:31`），启动期不拦。
- 风险：高。唯一会直接留下未对冲敞口的路径，且启动期不拦。

### G2 对冲触发口径三处不同

- 权威（`003` §3.6）：回报路径在 leg A 订单全成、leg B 撤单被拒（枚举值 7，与 `CANCEL_CONFIRM` 同值）、或任一腿任意成交时进入判定，再按阈值或 10ms 间隔决定；阈值判据是 `abs(Exposure()) >= m_hedge_thres_qty - 1e-9`（`PairwiseArbStrategy.cpp:780`），带浮点容差；10ms 基准初值 `UINT64_MAX`，在 leg A 成交与发对冲单时重写。
- 我们：
  1. 腿 B 撤单被拒不触发对冲：`CancelRejected` 只记拒单并更新账本（`pairarb/PairArbStrategy.java:306-313`），不调 `hedge`。
  2. 10ms 基准初值 0、且只在发对冲单时刷新（`:466`）；leg A 成交只刷新 `legAFullyTraded`（`:288-290`），不刷新基准。首笔 leg A 成交后，间隔分支立即成立。
  3. `legAFullyTraded` 是策略级字段（`:107`），只在 leg A 成交时重写（`:289`），leg B 事件沿用上一次的值；leg A 曾全成后，腿 B 的成交回报可能直接走「leg A 全成」早退，绕过阈值/间隔。
- 影响：腿 B 撤单被拒不补对冲；首笔成交后比权威更早发对冲；腿 A 曾全成后，腿 B 的成交回报可能绕过阈值。笔数与让价成本随行情路径偏离。阈值比较已带浮点容差（`hedge/HedgePlanner.java:10`、`:61-62`），不再是差距。
- 风险：中。只影响对冲时点与笔数，不直接留下敞口。

### G3 拒单计数口径不同

- 权威（`003` §3.7）：两腿各自计数，清零点是本腿的成功回报；每次回报末尾把两腿相加后比较；普通新单被拒一次计 +2（`ORS_REJECT` 分支与 `NEW_ORDER_FREEZE` 分支各加一次），撤单/改单拒单各 +1；只有 `100107` 与 `100104` 在回报末尾自减 1（不是全部流控类错误码，`E_RMS_UNEXPECTED_ORDERID` 同样不在此列）；`> REJECT_LIMIT-100` 先告警、`> 200` 才停。
- 我们：计数口径已逐项对齐——新单被拒 `+2`、撤单被拒 `+1`（`PairArbStrategy.java:311`、`:318`），`100107`/`100104` 在回报末尾自减 1（`:337-341`、`risk/FlowControlCodes.java`）。仍有两处不同：单一计数器跨两腿共享，任何一腿的 `Ack`/`Fill`/`Canceled` 都清零（`:266`、`:298`、`:303`）；`risk/RiskPolicy.java:46-48` 只有一级 `> rejectLimit`，默认 200（`pairarb/PairArbConfig.java:81`），没有 `> REJECT_LIMIT-100` 的提前告警级别。
- 影响：腿 A 的正常确认会把腿 B 累积的连续拒单清掉，混合交错时我们比权威更晚停机；超限前没有提前告警，越限只有 `fasttrade.risk.verdict` 与 `fasttrade.strategy.stop` 两条事后事实。
- 风险：中。停机时点偏移；最坏是带着敞口停机（停机动作本身见 D12）。

### G4 三个键的缺省值不同

- 权威（`003` §2.6）：`MAX_QUOTE_LEVEL=3`、`SUPPORTING_ORDERS=0`、`AVG_SPREAD_AWAY=20`。
- 我们：1、1、4（`tradebot/app/ModelParams.java:146-149`）。
- 影响：模型漏写这三个键时，报价层数、同向在途单上限与停机阈值全部不同；`AVG_SPREAD_AWAY` 差 5 倍会让我们在正常价差波动里停机。
- 风险：中。只在模型漏写这三个键时生效。

### G5 control 8 token 视为单腿

- 权威（`003` §1.1）：`TokenCount == 8` 即 `pairStrat = true`，只是没有独立的腿 B 交易所。
- 我们：`PAIR_TOKENS=9`，`tokens.length < 9` 返回 `legBSymbol=null` 的 `ControlFile`（`app/ControlFile.java:39`、`:99-103`），随后 `ConfigRepository.java:91-94` 拒绝启动。
- 影响：权威合法的 8 token 控制行在我们这里起不来，且报错指向「control file has no second leg」，不是 token 数。
- 风险：中。合法输入起不来，属可用性，不产生错误交易。

### G6 运营控制面只有 Stop 有生产者

- 权威（`003` §1.7）：信号分四支，分别负责停策略、恢复、激进停策略与重载模型；`./config/signal.txt` 决定符号命中。
- 我们：`strategy/ControlEvent.java` 的 `Resume`/`SetExternalOffset` 有消费者（`PairArbStrategy.java:365-374`），`ReloadThresholds` 是空实现（`:375-377`），但三者都没有生产者——`onControl` 的调用点只有进程下线（`app/TradeBotMain.java:178`）与策略失败（`app/TradeBotApp.java:344`）。
- 影响：停一次只能重启进程；`tValue` 式外部偏移没有入口，`effective()` 恒等于 `ewma`，模型里的 `TVAR_KEY` 也会因未登记被拒绝；盘中改参数无法生效。
- 风险：中。停机与改参只能重启，盘中失控时没有软着陆手段。

### G7 模型行注释、空行截断与 fee 表解析

- 权威（`003` §1.2、§1.3）：模型行按 token 数分流，`>2` 视为指标/腿定义行；空行即停止解析，之后的键被静默忽略；`fee.csv` 按位置取列、前缀匹配、最后一条命中生效，且只按 leg A 查一次、两腿共用。
- 我们：模型行先剥 `#` 注释再解析，空行跳过继续读（`app/ModelFile.java:42-67`）；`fee.csv` 按表头列名取值、精确匹配、首个命中生效（`app/FeeFile.java:45-70`、`:66`），两条腿各查一次（`app/ConfigRepository.java:119-120`、`:160`）。
- 影响：`MAX_SIZE 100 # note` 这类行权威会当指标/腿定义行解析，合约查不到就退出，我们能读；模型中间有空行时权威只读到空行为止，我们继续读后面的键，同一份文件可能得到不同参数；fee 的匹配顺序与费率来源不同（权威两腿用 leg A 费率），PnL 口径会分叉；无表头的权威 fee 文件我们直接解析失败。
- 风险：中低。同一份输入两侧读到不同参数，但差异可预判、可洗文件消除。

### G8 未校验两腿同名

- 权威（`003` §1.5）：`m_origbaseName1 == m_origbaseName2` 时 `exit(-1)`。
- 我们：`ConfigRepository.pairStrategy` 只校验两条腿在模型合约行里（`app/ConfigRepository.java:123-128`），`ControlFile` 的构造校验也只要求腿 B 有名字、有交易所（`app/ControlFile.java:41-57`），没有同名判断。
- 影响：误配同名腿会启动成功，敞口与对冲都算在同一合约上，结果是自成交式的空转。
- 风险：低。只在误配同名腿时发生。

### G9 模型相对路径的解析基准不同

- 权威（`003` §1.1）：模型路径原样 `open`，相对进程工作目录。
- 我们：相对 control 文件所在目录（`app/ControlFile.java:74`、`:106-113`）。
- 影响：同一份 control 行（`../data/model_x`）在两种基准下指向不同文件；从不同目录启动会得到不同模型。
- 风险：低。只在相对路径加非预期工作目录时发生。

### G10 盘口无效时跳过撤单

- 权威（`003` §3.1、§3.3）：撤单判据在报价前置门之前执行；两腿任一 `bidPx[0]`/`askPx[0]` 为 0 时，仍按当前盘口算出的深度价跑一遍撤单（深度价被置 0 时判据退化），然后 `return` 不发新报价。
- 我们：价格为 0 或越界时 `RiskPolicy` 返回 `PAUSE`（`risk/RiskPolicy.java:29-34`），`quoteCycle` 在 PAUSE 时直接返回（`PairArbStrategy.java:207-217`）；深度价算不出来时也在计划之前返回（`:218-225`）。两条路径都在 `QuotePlanner.cancelStale`（`quotearb/QuotePlanner.java:55-70`）之前退出，所以已有报价原样留在簿上。
- 影响：腿 B 单侧空簿、停板或行情中断时，权威仍会按（可能退化的）撤单判据处理存量挂单，我们把它们留在簿上；行情恢复后这些旧价位的挂单可能先被成交，成交价与当时的深度价脱节。
- 风险：低。只在盘口断档的边缘窗口影响存量挂单。

### G11 主动价路径的交叉定价未实现

- 权威（`003` §2.1）：主动价路径（`Hedge`/`Flat`/waiting-stop 补敞口）以 `level=0` 调 `GetBidPrice`/`GetAskPrice`（pair 路径入口 `Strategies/ExtraStrategy.cpp:151-152`、`:182-183`；基类 `ExecutionStrategy::SendBidOrder` 在 pair 不可达，`002` #24/#26）。算出的价落在 0 上时进 `level==0` 分支（`Strategies/ExecutionStrategy.cpp:1251-1311`、`:1382-1442`），用 `CROSS`/`CLOSE_CROSS`/`MAX_CROSS`/`MAX_LONG_CROSS`/`MAX_SHORT_CROSS`/`CROSS_TICKS`/`CROSS_TARGET`/`IMPROVE`/`CLOSE_IMPROVE`/`CLOSE_PNL` 决定是否改成交叉价或让一 tick，并用双参 `CalculatePNL` 判盈亏。默认值下两个分支都不命中：交叉要 `bidCross > place + 1e9`，改进要 `bidImprove > place + 1e9`，`CLOSE_IMPROVE = -1` 过不了 `> 0`。
- 我们：分支未实现；模型出现这 10 个键即拒绝启动（见 D15）。算出的主动价恰为 0 时，正常对冲、退出期腿 B 对冲与退出期腿 A 平仓均重取该腿同侧最优价，改发 `LIMIT + DAY`；同价同向未终结单阻止重复发送（`hedge/HedgePlanner.java`、`pairarb/PairArbStrategy.java`、`leg/OrderBook.java`）。
- 影响：不配这 10 个键时，交叉/改进分支与权威一样不命中；配了起不来。0 价重取与权威一致。
- 风险：低。fail-closed，无静默交易。

## 2. 刻意偏离（D1–D16）

### D1 交易日与快照协议

- 权威（`003` §1.5、§3.10）：`SaveMatrix2` 直接文本覆写同一路径，`DSN` 非空时再 `UPDATE` 一行；写到一半崩溃会留下半个文件。写出的十列是 `StrategyID 2day avgPx m_origbaseName1 m_origbaseName2 ytd1 ytd2 px1 px2 max_pnl pnl`，**没有任何日期列**。
- 权威的日期不在策略里：`m_currDate` 由 `--startDate`、日期文件、或 live 模式下的系统时钟给出（`main/TradeBotUtils.cpp:2543-2570`），再与配置的起止时间拼成收盘窗口（`main/TradeBotUtils.cpp:2604-2610`）。跨午夜不做任何调整——夜盘的交易日必须由调用方自己传对，传成日历日就会把 02:30 算成 18 小时前，启动即收尾。
- 我们（交易日）：control 窗口的结束不晚于开始时视为跨午夜，交易日取次日，直到该起点时刻再次到来（`app/TradingDay.java:43-51`）。我们没有人每次启动前手填日期。
- 我们（写盘）：tmp + fsync、回读校验、`.prev`、原子替换、meta（sha256 + 交易日 + 消费标记）（`snapshot/StateSnapshotStore.java:48-94`、`snapshot/DailyInitProvider.java:26-69`）；首次部署要先用 `--bootstrap` 生成（`app/TradeBotMain.java:231-262`）。
- 我们（归属）：夜盘把快照记在自己的交易日下，日盘记在次日（`pairarb/PairArbStrategy.java:711-713`）。启动时该日期必须等于本次进程的交易日（`snapshot/DailyInitProvider.java:47`），否则 `WRONG_TRADING_DAY`。
- 理由：三处改动挡的是同一类事故——把一份不属于本次运行的旧文件当成今日起点，而权威的文本覆写会留下半个文件。快照在我们这里还要充当交接棒：夜盘交给同一交易日的日盘，日盘交给次日夜盘，而次日夜盘的交易日已经进了一天，所以两段必须记在不同的日子。
- 后果：权威的 daily_init 没有 meta，我们直接读会拒绝，迁移必须先跑 `--bootstrap`（现场备份的 `daily_init.*` 是旧格式，没有 `px1`/`px2`/`max_pnl`/`pnl` 四列，连权威当前版本也会在构造时 `exit(-1)`，`003` §1.5）；`--resign` 是解除「当日已消费」的唯一入口。漏跑一段会断链：日盘没跑，次日夜盘读到的是前一个交易日的快照，被 `WRONG_TRADING_DAY` 拒绝，只能 `--resign` 或人工改 meta。换成按日历日匹配可以消掉断链，代价是失去「旧文件不可用」这条保护。交易日靠窗口推导，窗口与部署不一致时（例如日盘用了夜盘的 control）会推出错误的日期并当场自停。

### D2 `2day != 0` 拒绝启动

- 权威（`003` §1.5）：`2day` 叠加到 A 腿净仓。
- 我们：拒绝启动（`snapshot/DailyInitFormat.java:76-84`、`snapshot/DailyInitProvider.java:59-63`）。
- 理由：两日仓位迁移未实现，猜错方向比不启动更贵。
- 后果：真实旧文件（`2day != 0`）会挡住启动，必须先人工归零。

### D3 交易所白名单

- 权威（`003` §1.4）：六个期货所同权，都按手数报单。
- 我们：`Exchange.QUOTABLE` 只允许 SHFE/DCE/CZCE/CFFEX，INE/GFEX 启动失败（`leg/Exchange.java:31`、`:47-54`）。
- 理由：INE 的平今/平昨与部分撤单语义未实现。
- 后果：INE/GFEX 组合直接起不来；与 G1 无关，G1 是 ORS 侧限制。

### D4 「在途单」计数口径

- 权威（`003` §3.3）：提交即计数，成交、撤单确认、新单被拒三种回报都会递减在途量，因此计数包含尚未确认的单。
- 我们：报价侧只统计 `ACKED`/`PARTIALLY_FILLED`（`quotearb/QuotePlanner.java:235-237`；终态定义见 `leg/OrderState.java:14-16`）；对冲在途仍按「已提交未终结」统计（`leg/OrderBook.java:50-57`）。
- 理由：对未确认单发撤单会被拒（RMS 100109）只增噪声。
- 后果：ack 窗口内我们可能比权威多挂一张同向报价；对冲在途上限与权威一致。

### D5 合约规格与费率来源

- 权威（`003` §1.3、§1.4）：`contractfile` + `fee.csv`，两腿共用 leg A 费率。
- 我们：product-master `instruments.csv` + `fee.csv` 列名匹配，两腿各查一次，并与 control 交叉校验（`app/InstrumentMaster.java:31-76`、`app/FeeFile.java:37-84`、`app/ConfigRepository.java:119-128`）。
- 理由：单一数据源、字段命名稳定。
- 后果：数据管道未产出该行时我们起不来，权威只需 `contractfile` 有行；两腿费率可能不同（G7）。

### D6 模型与 control 的腿交叉校验

- 权威（`003` §1.1）：不校验，腿名只来自 control。
- 我们：两条腿的首 token 必须在模型合约行里，且与 control 符号按大写归一后逐字相等（`app/ConfigRepository.java:123-128`）。
- 理由：防止「看的是 A 合约、交易的是 B 合约」。
- 后果：模型只写指标行、不写合约行时拒绝启动；合约行首 token 的形态见本文 §3 第 6 项。

### D7 一个进程一个策略

- 权威（`003` §1.6）：`--controlList` 可装多策略，`--controlFile` 只装第一个。
- 我们：单 control 文件、单行、单策略（`app/ControlFile.java:63-73`）。
- 理由：工作区约定 `1 strategy = 1 runner`。
- 后果：多策略要靠多进程，进程数与账户/ORS 的对应关系由部署保证。

### D8 回撤告警频率

- 权威（`003` §3.11）：每次 `UpdateNetPnl` 都判一次、都刷一条日志；`MAX_DRAWN_DOWN <= 0` 时整段关闭（`PairwiseArbStrategy.cpp:1427-1437`）。
- 我们：每段越界只报一条 `fasttrade.risk.drawdown`，恢复到阈值内后重新布防（`PairArbStrategy.java:720-744`）。
- 理由：行情级刷屏会淹没事实流。
- 后果：告警次数不能用于统计，只能看首次越界时间。

### D9 模型文件的行级解析

- 权威（`003` §1.2）：`#` 行只认少数、空行即停止解析、行尾注释会被当成指标/腿定义行。
- 我们：剥掉 `#` 注释、跳过空行继续解析（`app/ModelFile.java:42-67`）。
- 理由：运维习惯写行内注释。
- 后果：我们接受的文件权威不接受；同一份文件中间有空行时两侧读到的键集不同，反向迁移要先洗文件。

### D10 停止后的退出与平仓

- 权威（`003` §3.8）：停止后不主动平仓，只在新成交回报上按敞口反向补腿 B，归零才收尾；腿 B 拒单后的 `Flat` 也只在一侧发单。
- 我们：`stop()` 置 EXITING 并按 `StopPlan` 分档（`risk/StopPlan.java:17-25`）：NORMAL 撤单后用腿 B FAK 把敞口打到零，LEG2_REJECT 撤单后把 leg A 平到零，RISK/SPREAD_AWAY/END_OF_DAY 只撤单；每次按对手价 ∓ `SLOP×tick` 发全量 FAK，最多 10 次（`PairArbStrategy.java:97`、`:481-496`、`:521-614`）。
- 理由：停机必须落在一个确定的仓位状态，否则次日从快照恢复的仓位与账户不一致。
- 后果：退出会主动吃单，多出手续费与冲击成本；10 次内没打平就带残仓写快照；CFFEX/CZCE 上退出单同样被 ORS 拒（G1），预算烧完只能留敞口。

### D11 收盘窗口、停机与快照时点

- 权威（`003` §3.8）：-3 分钟撤单后保留敞口，同一函数计数到第 11 次调用才收尾；-1 分钟只在策略仍 active 时强收；两个点都只由 A 腿行情回调推进。信号退出 `HandleSquareoff`（`:1036-1049`）在敞口为 0 且无在途单时立即写文件，否则置 `m_wating_stop` 并全撤，**等敞口归零才写，没有上限**。
- 我们（收盘）：control 的结束时间进 `CloseSchedule`（`PairArbStrategy.java:162-164`、`risk/CloseSchedule.java:29-37`）：-3 分钟撤单并置 EXITING（END_OF_DAY 不平仓），收盘点对仍在退出中的策略撤单并强制写快照（`PairArbStrategy.java:644-666`）；这两个点除行情回调外还有 1 秒 timer 入口（`app/TradeBotMain.java:164-172`）。
- 我们（停机）：`--stop-timeout-seconds`（默认 60）内没停下来，就调 `snapshotNow("shutdown-timeout")` 强制写一份，再等 5 秒（`app/TradeBotMain.java:174-187`、`app/TradeBotApp.java:210-215`）。
- 理由：收盘后没有行情与回报，把落盘钉在墙钟上，leg A 静默时也能收尾；停机同理，无限等待会让进程永远退不出去，而一份没写的快照会让次日读到「当日已消费」直接拒绝启动。
- 后果：END_OF_DAY 的快照通常在 -3 分钟撤单终结后立即写出，早于收盘；收盘点的「强制」只对仍在退出中的策略生效，我们不等敞口归零，也不等第 11 次调用。停机超时写出的那份记录的是**尚未打平的仓位**，比没有快照好（次日能起），比打平后落盘差（带着敞口进次日）。

### D12 拒单上限后的动作

- 权威（`003` §3.7）：只置 flag 与 deactive，不撤存量单、不平仓，之后靠新成交反向。
- 我们：`stop(RISK)` → 撤两腿全部挂单 → 等终结 → 写快照 → `STOPPED`，不平仓（`PairArbStrategy.java:481-496`、`:521-537`、`risk/StopPlan.java:22`）。
- 理由：停机后留在簿上的挂单没人管，撤干净才能保证恢复文件与账户一致。
- 后果：我们停得干净但带着净敞口过夜；权威把存量单留在簿上等人工处理，退出期间还能靠新成交把敞口反向掉。

### D13 已实现盈亏的时点

- 权威（`003` §3.10）：`pnl` 列含两腿 `GetRealPnl()`，后者把当前周期已平掉的部分（含部分平仓）立即计入。双参 `CalculatePNL(buy, sell)` 在主动价路径的 `level=0` 分支可达（`Strategies/ExecutionStrategy.cpp:1265`、`:1396`），因此费率也参与「这笔交叉价是否盈利」的判断（见 G11）。
- 我们：`Position.realized()` 只在腿归零时累计 `realizedAtFlat`，持仓未平时 `realizedAtFlat` 为 0、只剩当日累计手续费的负值（`leg/Position.java:63-76`、`:103-105`）；快照对两腿各传一次（`PairArbStrategy.java:675-680`）。
- 理由：按「平仓周期」结算，避免把浮盈写成已实现再跨日结转。
- 后果：快照时有腿持仓则 `pnl` 低于账户权益，差额是未平仓腿的浮盈亏与当日已摊费用；逐笔对账口径与权威不同。

### D14 flow-control 窗口

- 权威（`003` §3.9）：窗口用截断的 `int` 时间戳比较，要么不成立、要么长期抑制回调路径的对冲与 `Flat`；报价尾的对冲不受该门控。拒单计数侧只有 `100107`/`100104` 自减，其余流控码照样累加。
- 我们：命中 79/100052/100065/100107 即开一个固定 1 秒窗口（`risk/FlowControlCodes.java:34-38`、`risk/FlowControl.java:15-25`）：窗口内 `RiskPolicy` 返回 `PAUSE`、回调路径不对冲，过期自动恢复（`PairArbStrategy.java:207-217`、`risk/RiskPolicy.java:37-39`）。
- 理由：限流是可预期的时间窗，不能靠溢出后的随机状态。
- 后果：窗口固定 1 秒，与交易所真实的限流窗口无关；窗口内我们连报价一起停，报价尾的对冲也不发，而权威的报价尾仍会对冲。

### D15 启动期门禁（比权威更严为主，两处更宽）

- 权威（`003` §1.1、§1.2、§1.6、§2.6）：control 只读第一行、`<7` 才退出、8 token 即双腿；模型缺键按 0 继续；`StrategyConfig.cfg` 重复键后值覆盖；一个进程可挂多所；合约与费率只有 contractfile/fee.csv 两个来源。
- 我们：下面这些条件直接拒绝启动（D1/D2/D3/D5/D6 已单列的除外）。权威对同一输入的处置多数是接受；`TVAR_KEY`/`TCACHE_KEY`/`AHEAD_PERCENT` 权威也接受（行为见 `003` §2），只有真正未登记的键（含 `USE_PERCENT`）权威同样 `exit(1)`。`CROSS` 与其余 9 个交叉/改进定价键一样，出现即拒绝，不与默认值比较：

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

- 权威（`003` §3.5）：`--useInvisibleBook` 是命令行开关，默认关；打开后 `GetBidPrice_first`/`GetAskPrice_first` 按该价位的 `m_quantAhead > lotSize` 让一 tick。
- 我们：同一个开关放在交易所 INI 段（`USE_INVISIBLE_BOOK`，`app/ConfigRepository.java`），默认关；队列估计在 ACK 时按该档聚合量取一次（`pairarb/PairArbStrategy.java`、`quotearb/QueuePosition.java`），对应权威 NEW_ORDER_CONFIRM 的重算（`Strategies/ExecutionStrategy.cpp:994-1027`）。权威的增量 `SetQuantAhead` 在 CTP 帧上不触发（`002` #14），我们也不做增量。
- 理由：我们的部署没有向进程传命令行参数的口子，开关只能来自 INI；两处都是默认关、显式打开才改变报价。
- 后果：从权威迁移时要把 `--useInvisibleBook` 改写成 `USE_INVISIBLE_BOOK = 1`；漏写即为关闭。

## 3. 验证状态

### 3.1 已从源码或生产文件定论（不需要实测）

| # | 项 | 定论与依据 |
|---|---|---|
| 4 | 旧 ORS 对 FAK 的交易所支持 | **已从源码定论**，不需要实盘回报。权威 ORS `src/ORSServer.cpp`：`MARKET`/`LIMIT` + `FOK`/`IOC`/`FAK` 在 `CHINA_CFFEX`/`CHINA_ZCE` 一律 `RejectOrder("Order type not supported in this market")`（`:648`、`:662`、`:683`、`:697`、`:724`、`:736`、`:757`、`:773`、`:785`），`DAY` 不拒。我们 `src/execution/OrderService.cpp:111`、`:125`、`:156`、`:168` 同构。与 G1 一致。 |
| 5 | 撤单拒的 `Quantity` | **已从源码定论：恒为 0**。我们 `OrderService::reject`（`src/execution/OrderService.cpp:51-76`）`ResponseMsg response{}` 零初始化后从不写 `Quantity`；CTP 撤单拒绝路径（`src/session/ORSServer.cpp:1324-1329`、`:1383-1387`）同样只写 `Response_Type = CANCEL_ORDER_REJECT`，不写 `Quantity`。190 夜盘已见 CTP 以 `New not found for Cancel request` 拒撤（每场 3–8 笔），这些回报的 `Quantity` 按源码就是 0，不必再逐笔拉日志核对。 |
| 6 | 生产模型文件的合约行首 token 形态 | **已从 190 生产文件定论**：`/etc/quantlink/fasttrade/model.pair` 前两行是 `ag2612 FUTCOM Dependant 0 MID_PX`、`ag2706 FUTCOM Dependant 0 MID_PX`；`control.day.cfg` = `ag2612 model.pair SFE 1 PAIRARB 0900 1500 ag2706 SFE`，`control.night.cfg` = `ag2612 model.pair SFE 1 PAIRARB 2100 0230 ag2706 SFE`。首 token 与 control 符号逐字一致（ag2612 / ag2706），D6 的交叉校验会通过；control 是 9 token，与 `PAIR_TOKENS=9` 一致。 |
| 7 | 我们的 ORS 与旧 ORS 在 `MinVolume`/`TimeCondition` 上是否等价 | **已从源码定论等价**，不需要各发一笔。权威 `src/ORSServer.cpp:709-750` 与我们 `src/execution/OrderService.cpp:142-192` 同构：`LIMIT + DAY` → `TimeCondition = GFD`、`VolumeCondition = VC_AV`、`MinVolume = 1`（权威 `:744-749`，我们 `:176-181`）；`LIMIT + FAK` → `VC_AV` + `MinVolume = 1`（权威 `:739-740`，我们 `:171-172`）；`LIMIT + IOC/FOK` → `VC_CV` + `MinVolume = Quantity`（权威 `:728-729`，我们 `:160-161`）。 |
| 10 | FAK 未成交部分的回报类型 | **已从源码定论：落在 `CANCEL_ORDER_CONFIRM`（即 `Canceled`），不是 `Expired`**。我们 `src/session/ORSServer.cpp:1552-1553`、`:1610-1611`：`case THOST_FTDC_OST_Canceled: response.Response_Type = CANCEL_ORDER_CONFIRM;`；`ORDER_EXPIRE` 在整个 `src/` 不存在，所以 `Expired` 分支没有生产者。清零拒单计数（`PairArbStrategy.java:298-303`）这条会走到。 |
| 12 | 与价格相关的 RMS 规则是否启用、阈值多少 | **已从 190 当前配置定论**（2026-12-12）：ORS 的 `RMS_CONFIG_FILE` 指向 `/var/lib/quantlink/ors/rms/prod.china.rms.xml`（与 `/var/lib/quantlink/data/config/rms/prod.china.rms.xml` 内容相同），未启用 `X_PERCENT_AWAY_FROM_LTP_CHECK` 与 `NEGATIVE_PRICE_OR_QUANTITY_CHECK`；启用 `CANCEL_CONFIRMS_COUNT_CHECK`，`MaxCancelConfirmationLimit=1000`；启用 `TICKER_LIMIT_CHECK`、`QUANTITY_FIRMLEVEL_CHECK`、`ORDER_FREQUENCY_CHECK`；`ALLOWED_SYMBOL_CHECK`、`ORDER_LIMIT_CHECK`、`STOP_LOSS_CHECK` 被注释掉。因此价 0 与负价都不会被价格规则拒绝，重取后的 `LIMIT + DAY` 单会进入撤单确认计数。 |

### 3.2 仍需实测或配置核对

| # | 项 | 为什么源码不够 | 怎么验 |
|---|---|---|---|
| 1 | 生产环境的 control/model/fee/daily_init 是否与样例一致 | 样例与备份只证明格式与样例取值，不证明生产取值。tbsrc 树内有 control/model/config 样例（`controls/day/control.TB_PAIR_STRAT.92201`、`controls/night/control.TB_PAIR_STRAT.92201`、`models/model.ag2506.ag2508.par.txt.92201`、`config/StrategyConfig.cfg`，见 `001` §2.1–§2.3）；fee/contractfile/daily_init 不在 tbsrc 树内，但本地备份在 `/Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/`（见 `001` §2.4、`003` §1.3–§1.5）。备份的 `daily_init.*` 是旧格式，缺 `px1`/`px2`/`max_pnl`/`pnl` 四列（见 D1） | 取生产文件与样例/备份逐键比对，再跑 `--check`（`app/TradeBotMain.java:96`）比对模型键分类结果 |
| 2 | `tValue` 外部价差偏移的生产方与取值范围 | 权威 `hftlib::tvar<T>` 只有 `load()` 的读点（`Strategies/ExecutionStrategy.cpp:101-107`、`Strategies/PairwiseArbStrategy.cpp:851-860`），`tvar.h` 的 `store()` 在 tbsrc 全树没有调用点，生产者不在源码树内；我们的 `SetExternalOffset` 无生产者（G6） | 从部署侧确认生产进程与取值范围 |
| 3 | flow-control 窗口的真实行为 | 可推导但取决于运行时时间戳：`m_last_flow_control_time` 是 `int`（`Strategies/include/PairwiseArbStrategy.h:109`），`getcurtime()` 纳秒截断进 int 后与 `NANOS_PER_SEC`（`Strategies/include/ExecutionStrategy.h:19` = 1e9）相加可能溢出为负。截断值为正时右边最大约 3.1e9，远小于左边纳秒时间戳（~1.7e18），门恒不成立；截断值为负时右边转 uint64 变成极大值，门恒成立。哪种发生取决于 `getcurtime()` 的低 32 位 | 取一次流控回报的时间戳，代入 `PairwiseArbStrategy.cpp:749-753` 与 `:697-701` 计算该门是否成立，据此判断 1 秒窗口（D14）是否可比 |
| 8 | 退出期的 10 次 FAK 预算在实盘是否够用 | 成不成取决于盘口深度与 FAK 成交率，源码只能给出上限（`PairArbStrategy.java:97`） | 制造敞口后触发 stop，统计 `fasttrade.exit.hedge` 次数与收盘时的残留仓位（D10） |
| 9 | 快照 `pnl` 与账户权益的差额 | 公式在源码里（`Strategies/ExtraStrategy.cpp:627-636` 的 `GetRealPnl`、`leg/Position.java:63-76`），但差额大小取决于收盘时的持仓与浮盈亏 | 收盘快照后与账户 PnL 对账，差额应与未平仓腿的浮盈亏同量级 |
| 11 | 0 价重取分支的实际触发频率与后果 | 触发条件可推导：`bidB == repeat × SLOP × tick` 的精确数值巧合；ag（tick 1.0、bidB ~1.5 万、`repeat` 每轮归零）不可达，低价或大 tick 合约可达。重取后按权威是 `STANDARD`→`DAY` 挂单，会占用 `Hedge()` 的 `< 2` 在途预算（`PairwiseArbStrategy.cpp:802`、`:820`），且不参与 `PairwiseArbStrategy.cpp:228-243` 的 CROSS/MATCH 撤单循环 | 在低价/大 tick 合约上构造 `bidB == repeat × SLOP × tick`，统计 `fasttrade.hedge.decision` 里重取标记的次数与挂单存续时间 |
