# 003 TradeBot 与权威对照

- 状态：current
- 日期：2026-12-09
- 权威基准（只读）：`/Volumes/DevDisk/git/quantlink-legacy/company/tb_origin/tbsrc`
- 我们（只读）：`quantlink-new/quantlink-fasttrade/tradebot/src/main/java/com/quantlink/fasttrade/tradebot`、`quantlink-new/quantlink-ors/src/execution`
- 边界：本文只回答「我们与权威差在哪」——差距清单、模型键覆盖分类、未实现项与 fail-closed 门禁的唯一 owner。权威侧的完整业务说明在 `001`，方法可达性在 `002`；正文只引用，不复述。

判定口径：

1. 只认执行路径与字段赋值，不认注释与枚举名。`CROSS` 到传输层被 `main/CommonClient.cpp:998-1001` 映射成 `Duration = FAK`，决定行为的是这个字段（见 001 §4「对冲成交方式」）。
2. 「权威不做」必须给出「没有读取点」或「读取点不在 pair 可达路径上」的证据，不能因为某个策略没用过就断言。
3. 我们侧的行号指 fasttrade 的 `tradebot` 包，或 ORS 的 `src/execution`，均在文件头标注。

## 1. 输入文件对照

| 输入 | 权威（引用） | 我们的读取点 | 差异 / 门禁 |
|---|---|---|---|
| 全局 INI | 见 001 §1/§3.3；`DSN` 的落库开关见 002 #30。INI 的 `ACCOUNT` 会覆盖 `StrategyConfig.cfg`（`main/main.cpp:1008-1011`） | `app/IniConfig.java:41-89`、`app/ConfigRepository.java:33-53`：`EXCHANGES`/`ACCOUNT_ID`/`AERON_DIR`/六条流号/`MASTER_DIR`/`FEE_FILE`，另有 `BOT_ID`/`ACCOUNT_LABEL`/`ENVIRONMENT`/`REQUEST_TIMEOUT_MILLIS`（`:36-52`） | 传输层不同（Aeron 流号 vs 共享内存）。`MAX_POS_SIZE`/`MAX_ORDERS` 只在 `CheckSquareoff` 比较、pair 不可达（002 #45），我们无对应物，无行为影响；`DSN` 的落库开关没有对应物（D1）；INI 重复键我们拒绝启动（§2.4） |
| control 行 | 见 001 §3.1 | `app/ControlFile.java:57-118`：单文件单行（`:68-71`）、7–9 token（`:83-90`）、`token[3]` 必须整数（`:111-118`）、9 token 才是双腿（`:95-99`） | 8 token 权威视为双腿、我们拒绝（G14）；模型相对路径基准不同（G18）；`token[3]` 的类型校验是我们加的 |
| 模型文件 | 见 001 §3.2 | `app/ModelFile.java:36-76` + `app/ModelParams.java:102-176` | 行尾注释与空行截断不同（G16、D9）；未登记键拒绝启动（§2.4）；`AHEAD_PERCENT`/`USE_AHEAD_PERCENT` 的处置见 §2 |
| 手续费 `fee.csv` | 见 001 §3.4 | `app/FeeFile.java:37-84`：路径来自 `FEE_FILE`，按表头列名取值，合约名大写归一后精确匹配（`:62`、`:79`），首个命中行生效（`putIfAbsent`） | 权威按位置取列、前缀匹配、最后一条命中生效，且只按 leg A 查一次、两腿共用（G16、D5） |
| 合约规格 | 见 001 §3.5 | `app/InstrumentMaster.java:31-76`：product-master 的 `instruments.csv`，按列名取 `price_tick`/`volume_multiple`/`exchange_id`；与 control 的交易所交叉校验（`ConfigRepository.java:139-151`） | 来源不同（D5）；我们多一道来源交叉校验与正数校验（§2.4） |
| `daily_init.<id>` | 见 001 §3.6 | `snapshot/DailyInitFormat.java:44-73`（固定 11 列表头、整行数组相等）、`snapshot/DailyInitProvider.java:26-69` | 列集合一致，但我们要求列顺序与数量完全一致，且多 meta/sha256/交易日/消费标记校验（D1）；`2day != 0` 拒绝（D2） |
| 运行时开关 | `--useInvisibleBook`（见 002 #32/#33）；`--selfBook`（`main/main.cpp:474-482`）、`--squareOff`（`:498-504`） | INI `USE_INVISIBLE_BOOK=1` 直接拒绝启动（`ConfigRepository.java:173-180`）；无 selfBook/squareOff 对应物 | 盘前量让价未接线（G11）；`--squareOff` 的停机控制列表没有入口（G15） |
| 运营信号 | 见 001 §5.7（四个信号分支 + `./config/signal.txt`） | `strategy/ControlEvent.java`；生产者只有进程下线（`app/TradeBotMain.java:175`）与策略失败（`app/TradeBotApp.java:332`） | 没有恢复/重载/外部偏移入口（G15） |

## 2. 模型键覆盖

`tools/extract-authority-keys.sh` 对 `Strategies/PairwiseArbStrategy.cpp`、`Strategies/ExtraStrategy.cpp` 及两个头文件做 `->[A-Z][A-Z0-9_]{2,}` 文本提取，得到 30 个标识符（`tradebot/src/test/resources/authority-pair-model-keys.txt`）。这是文本口径，不等于 pair 路径的模型键全集：

- `USE_PERCENT`、`USE_AHEAD_PERCENT` 是派生标志，不是模型键：前者由 `PERCENT_SIZE` 置位，后者由 `AHEAD_PERCENT` 置位（`main/TradeBotUtils.cpp:2833-2837`、`:2932-2936`）。
- `AGGFLAT_BOOKSIZE`/`AGGFLAT_BOOKFRAC` 在 `AddThreshold` 没有分支，模型里出现会走 `exit(1)`，没有模型入口。
- 两个文件之外还有 `TVAR_KEY`、`TCACHE_KEY`（`Strategies/ExecutionStrategy.cpp:101-115`，解析在 `main/TradeBotUtils.cpp:3175-3178`）。

下表 32 项 = 30 个文本标识符 + 这 2 个提取外键；第 28 项按真实模型键 `AHEAD_PERCENT` 列，文本提取到的派生名括注。分类：

| 分类 | 数量 | 含义 |
|---|---|---|
| 已实现 | 21 | 映射到策略字段并参与决策 |
| 无行为影响 | 10 | 权威读了但 pair 路径不据此决策：只写/只日志、读取点不可达、没有模型入口，或只影响缓存 |
| 未实现 | 1 | 权威会据此改变交易行为，我们没有实现，模型出现即拒绝启动（`TVAR_KEY`） |

21 + 10 + 1 = 32。

### 2.1 完整清单

「我们」列给出 `app/ModelParams.java` 的目标字段；权威语义以 001/002 为准。

| # | 键 | 权威（见 001/002） | 我们 | 分类 |
|---|---|---|---|---|
| 1 | `SIZE` | 见 001 §4「SIZE」 | `size`（`ModelParams.java:130,138`） | 已实现 |
| 2 | `MAX_SIZE` | 见 001 §4「MAX_SIZE」 | `maxSize`（`:131,139`） | 已实现（作为 `BID_MAX_SIZE`/`ASK_MAX_SIZE` 的兜底） |
| 3 | `BID_SIZE` | 见 001 §4「BID_SIZE」 | `bidSize` | 已实现 |
| 4 | `ASK_SIZE` | 见 001 §4「ASK_SIZE」 | `askSize` | 已实现 |
| 5 | `BID_MAX_SIZE` | 见 001 §4「BID_MAX_SIZE」 | `bidMaxSize` | 已实现 |
| 6 | `ASK_MAX_SIZE` | 见 001 §4「ASK_MAX_SIZE」 | `askMaxSize` | 已实现 |
| 7 | `BEGIN_PLACE` | 见 001 §4「BEGIN_PLACE」 | `beginPlace` | 已实现 |
| 8 | `LONG_PLACE` | 见 001 §4「LONG_PLACE」 | `longPlace` | 已实现 |
| 9 | `SHORT_PLACE` | 见 001 §4「SHORT_PLACE」 | `shortPlace` | 已实现 |
| 10 | `BEGIN_REMOVE` | 见 001 §4「BEGIN_REMOVE」 | `beginRemove` | 已实现 |
| 11 | `LONG_REMOVE` | 见 001 §4「LONG_REMOVE / SHORT_REMOVE」 | `longRemove` | 已实现 |
| 12 | `SHORT_REMOVE` | 见 001 §4「LONG_REMOVE / SHORT_REMOVE」 | `shortRemove` | 已实现 |
| 13 | `MAX_QUOTE_LEVEL` | 见 001 §4「MAX_QUOTE_LEVEL」 | `maxQuoteLevel`（`ModelParams.java:147`） | 已实现（默认值不同，G13） |
| 14 | `SUPPORTING_ORDERS` | 见 001 §4「SUPPORTING_ORDERS」 | `supportingOrders`（`:148`） | 已实现（默认值不同，G13） |
| 15 | `ALPHA` | 见 001 §4「ALPHA」 | `alpha`（`:149`） | 已实现（缺键即启动失败，§2.4） |
| 16 | `AVG_SPREAD_AWAY` | 见 001 §4「AVG_SPREAD_AWAY」 | `avgSpreadAway`（`:150`） | 已实现（默认值不同，G13） |
| 17 | `FIX_SIZE` | 见 001 §4「FIX_SIZE」 | `fixSize`（`:151`） | 已实现 |
| 18 | `SLOP` | 见 001 §4「SLOP」 | `slopTicks`（`:152`） | 已实现 |
| 19 | `HEDGE_THRES` | 见 001 §4「HEDGE_THRES」 | `hedgeThresholdLots`（`:153`，经 `integer()` 截断） | 已实现（类型不同，G9） |
| 20 | `FADE_TICKS` | 见 001 §4「FADE_TICKS」 | `fadeTicks`（`:154`，int） | 已实现（非整数会被截断，整数模型无差） |
| 21 | `MAX_DRAWN_DOWN` | 见 001 §4「MAX_DRAWN_DOWN」 | `maxDrawdown`（`:155`） | 已实现 |
| 22 | `PRICE_RATIO` | 见 001 §4「PRICE_RATIO」 | 未映射，`INERT` | 无行为影响 |
| 23 | `BEGIN_SIZE` | 见 001 §4「BEGIN_SIZE」 | 未映射，`INERT` | 无行为影响 |
| 24 | `QUOTE_MAX_QTY` | 见 001 §4「QUOTE_MAX_QTY」、002 #24/#26 | 未映射，`INERT` | 无行为影响 |
| 25 | `PERCENT_SIZE` | 只在 `SendBidOrder/SendAskOrder` 里参与报单量（见 001 §4「USE_PERCENT / PERCENT_SIZE」）；pair 的 2 号报单变体不读 | 未映射：`>0` 拒绝启动（`ModelParams.java:167-168`），`0` 静默接受 | 无行为影响（pair 路径不据此下单） |
| 26 | `USE_PERCENT`（派生） | 由 `PERCENT_SIZE` 置位的派生开关，不是模型键；pair 报单入口不读（同 001 §4 行） | 模型里出现即拒绝（`ModelParams.java:174-175`），`>0` 另加一条（`:118-121`） | 无行为影响（派生项） |
| 27 | `PERCENT_LEVEL` | 只用于 `m_avgQty` 估算（`Strategies/ExtraStrategy.cpp:516-530`），pair 报单入口不读 | 未映射，静默接受（`ModelParams.java:169-171` 返回 false） | 无行为影响（只更新不被消费的 `m_avgQty`） |
| 28 | `AHEAD_PERCENT`（派生 `USE_AHEAD_PERCENT`） | 由它置位的 `USE_AHEAD_PERCENT` 驱动 `SetQuantAhead`，而该函数在 CTP 帧上 dead（见 002 #14） | 未映射：模型里出现即按未登记键拒绝（`:174-175`）；派生名 `USE_AHEAD_PERCENT` 仅在 `1`/`true` 时拒绝（`:172-173`） | 无行为影响 |
| 29 | `AGGFLAT_BOOKSIZE` | `AddThreshold` 无该键分支，模型出现即 `exit(1)`；读取点在 `ExtraStrategy::HandleSquareoff(Instrument*)`（pair 不调用，`Strategies/ExtraStrategy.cpp:544`、`:564-566`）与基类同名函数（002 #47 不可达） | 未映射，`>0` 时拒绝启动（`ModelParams.java:165-168`），`0` 静默接受 | 无行为影响（无模型入口） |
| 30 | `AGGFLAT_BOOKFRAC` | 同 #29 | 同 #29 | 无行为影响（无模型入口） |
| 31 | `TVAR_KEY` | 见 001 §4「TVAR_KEY」 | 未映射：模型出现即按未登记键拒绝（`ModelParams.java:174-175`）；外部偏移只有 `SetExternalOffset` 入口、无生产者（G15） | 未实现 |
| 32 | `TCACHE_KEY` | 只决定是否建 tcache，写缓存在 `SendTCacheLeg1Pos`，不影响决策（见 002 #36） | 未映射，模型出现即拒绝（`ModelParams.java:174-175`） | 无行为影响 |

### 2.2 其余 9 个键

模型里还可能出现 `AddThreshold` 认识、但 pair 路径没有读取点或读取点不可达的 9 个键：`UPNL_LOSS`、`STOP_LOSS`、`MAX_LOSS`、`PIL_FACTOR`、`OPP_QTY`、`MIN_TRADE_TICK`、`DELTA_HEDGE_THRES`、`DELTA_REMOVE_THRES`、`CROSS`。不可达依据见 001 §6 与 002 #45。我们只报一条 `config_notice` 后忽略（`ModelParams.java:59-76`、`ConfigRepository.java:126-129`）。

### 2.3 缺省值差异

模型缺键时两侧取值不同（权威默认值取自 `main/include/TradeBotUtils.h`）：

| 键 | 权威默认 | 我们默认 | 影响 |
|---|---|---|---|
| `MAX_QUOTE_LEVEL` | 3（`TradeBotUtils.h:295`） | 1（`ModelParams.java:147`） | 缺键时权威报 3 层，我们只报 1 层 |
| `SUPPORTING_ORDERS` | 0（`:300`） | 1（`:148`） | 缺键时权威在已有 1 张同向挂单后就转「撤最远单重挂」，我们允许 1 张在途再挂 |
| `AVG_SPREAD_AWAY` | 20（`:316`） | 4（`:150`） | 缺键时我们的偏离停机阈值严 5 倍 |
| `SLOP` | 1（`:508`） | 1（`:152`） | 一致 |
| `FIX_SIZE` | 1（`:320`） | 1（`:151`） | 一致 |
| `HEDGE_THRES` | 0（`:497`，double） | 0（`:153`，`(int)` 截断） | 缺键一致；非整数值不同（G9） |
| `FADE_TICKS` | 1.0（`:534`） | 1（`:154`） | 一致 |
| `MAX_DRAWN_DOWN` | -1（`:521`，关闭） | 0（`:155`，`limit<=0` 关闭，`PairArbStrategy.java:507-510`） | 一致 |
| `BEGIN_PLACE`、`LONG_PLACE`、`SHORT_PLACE`、`BEGIN_REMOVE`、`LONG_REMOVE`、`SHORT_REMOVE`、`ALPHA` | 0（`simConfig` 是全局数组，静态零初始化：`main/main.cpp:80`、`TradeBotUtils.h:372-377`、`:499`）。`ALPHA=0` 时 EWMA 不更新 | 六个 place/remove 键必填，缺 `ALPHA` 由 `SpreadState` 拒绝（`ModelParams.java:141-146`、`quotearb/SpreadState.java:17-21`） | 权威缺键按 0 继续跑；我们 fail-closed |

### 2.4 fail-closed 门禁（我们主动拒绝启动的条件）

| 条件 | 我们的位置 | 权威对应行为 |
|---|---|---|
| 模型含 `AHEAD_PERCENT` | `ModelParams.java:174-175` | 权威接受并置 `USE_AHEAD_PERCENT`，后者驱动的 `SetQuantAhead` 在 CTP 帧上 dead（002 #14），无行为影响；我们更严 |
| 模型含 `TVAR_KEY` 或 `TCACHE_KEY` | `ModelParams.java:174-175` | 权威接受：`TVAR_KEY>0` 时用共享内存的 `tValue` 平移平均价差（001 §4「TVAR_KEY」）；`TCACHE_KEY` 只决定是否建 tcache（002 #36）。两个键我们都不认 |
| 模型含其它未登记键 | `ModelParams.java:174-175` | `exit(1)`（`main/TradeBotUtils.cpp:3255-3260`），同向 |
| `PERCENT_SIZE > 0` | `ModelParams.java:167-168` | 权威接受并置 `USE_PERCENT`，但 pair 报单入口不读（001 §4「USE_PERCENT / PERCENT_SIZE」），无行为影响；我们更严 |
| `AGGFLAT_BOOKSIZE`/`AGGFLAT_BOOKFRAC > 0` | `ModelParams.java:165-168` | `AddThreshold` 无该键分支，模型出现即 `exit(1)`；同向。值为 0 时我们静默接受，比权威宽 |
| `USE_AHEAD_PERCENT` = `1`/`true` | `ModelParams.java:172-173` | 权威无该模型键，出现即 `exit(1)`；同向。其它值我们接受，比权威宽 |
| `USE_PERCENT` 任意值 | `ModelParams.java:174-175` | 权威无该模型键，出现即 `exit(1)`；同向 |
| control 非恰好一行 / token 数 <7 或 >9 / `token[3]` 非整数 | `ControlFile.java:68-71`、`:83-90`、`:111-118` | 只读第一行、<7 `exit(1)`；8 token 即双腿（001 §3.1） |
| control 只有 8 token（单腿） | `ControlFile.java:95-99` → `ConfigRepository.java:91-94` | 8 token 即双腿（001 §3.1）；G14 |
| 模型缺参数行或缺合约行 / 参数无值 | `ModelFile.java:55-63`、`:69-74` | 权威不校验行数，缺键取 0 |
| 六个 place/remove 键缺一 | `ModelParams.java:141-146` | 缺键取 0（全局数组静态零初始化，`main/main.cpp:80`、`TradeBotUtils.h:372-377`） |
| `ALPHA ∉ (0,1]`（含缺键） | `SpreadState.java:17-21` | 接受任意值；`ALPHA=0` 时 EWMA 不更新（`TradeBotUtils.h:499`） |
| 合约在 product-master 无行，或 tick/乘数非正 | `InstrumentMaster.java:70-75`、`ConfigRepository.java:148-151` | contractfile 缺行/非正值 `exit(1)`（001 §3.5）；来源不同（D5） |
| 合约在 fee 无行 | `FeeFile.java:78-84` | fee 无匹配 `exit(1)`（001 §3.4） |
| control 与 product-master 的交易所不一致 | `ConfigRepository.java:143-151` | 不校验（交易所只来自 contractfile，001 §3.5） |
| control 的两条腿不在模型合约行里 | `ConfigRepository.java:119-125` | 不校验（腿名只来自 control，001 §3.1）；首 token 逐字相等，见 D6 |
| `EXCHANGES` 不是恰好一个交易所 / 缺对应段 | `IniConfig.java:123-131` | 一个进程可挂多所 |
| 缺 `ACCOUNT_ID`/`MASTER_DIR`/`FEE_FILE` | `ConfigRepository.java:35`、`:55-77`、`:187-193` | `ACCOUNT` 可从 StrategyConfig/INI 回落（001 §3.3）；无 MASTER_DIR/FEE_FILE 概念 |
| 交易所是 INE/GFEX | `leg/Exchange.java:31`、`:47-54` | 六个所同权（001 §3.5） |
| `USE_INVISIBLE_BOOK=1` | `ConfigRepository.java:173-180` | 命令行开关，默认关（002 #32/#33） |
| `2day != 0` | `DailyInitFormat.java:76-84`、`DailyInitProvider.java:59-63` | 叠加到 leg A 净仓（001 §3.6） |
| 快照缺 meta、哈希不符、非当日、当日已消费、dirty | `DailyInitProvider.java:29-58` | 没有这些概念（D1） |
| INI 重复键 | `IniConfig.java:83-86` | 后值覆盖、不报错（`hftbase/CommonUtils/include/configreader.h:171`、`:176`） |

## 3. 语义对照

| 行为 | 权威（引用） | 我们 | 结论 |
|---|---|---|---|
| 价差基准 | 见 001 §4「FIX_SIZE」/「FADE_TICKS」，算法见 002 #38 | `quotearb/DepthPrice.java:28-43`：按 `fixSize`/`fadeTicks` 逐档累计，空侧返回 `NaN`；每个报价周期算一次（`PairArbStrategy.java:181-187`） | 等价（含簿薄外推） |
| 平均价差 | 见 001 §4「ALPHA」/「TVAR_KEY」 | `SpreadState.updateEwma()`（`quotearb/SpreadState.java:28-30`）、`effective()=ewma+externalOffset`（`:52-54`），只在 leg A 行情更新（`PairArbStrategy.java:145-154`） | 公式等价；外部偏移没有输入端（G15） |
| 报价层与价格 | 见 001 §4「MAX_QUOTE_LEVEL」；越界 0 价的例外见 002 #23 | `QuotePlanner.plan` 逐层，价格取 leg A 同层价（`quotearb/QuotePlanner.java:37-41`），层数取 `min(maxQuoteLevel, validBids, validAsks)`（`:34-35`） | 等价（我们对层数夹逼；权威越界价的 0 在 `--useInvisibleBook` 下有例外） |
| 放置条件 | 见 001 §4「BEGIN_PLACE」 | 卖 `shortSpread > effective+askPlace`（`QuotePlanner.java:43`）；买 `longSpread < effective-bidPlace`（`:47`） | 等价 |
| 放置的数量与上限 | 见 001 §4「ASK_SIZE」/「BID_SIZE」/「SUPPORTING_ORDERS」 | 同式（`QuotePlanner.java:83-95`、`:109-121`）；「最远挂单」=同向最差价（`:184-195`） | 等价（在途单计数口径见 D4） |
| 撤单条件 | 见 001 §4「BEGIN_REMOVE」 | `cancelStale`：买 `price-depthBid > effective-bidRemove`、卖 `price-depthAsk < effective+askRemove`，状态限 `ACKED/PARTIALLY_FILLED`（`QuotePlanner.java:55-70`、`:231-233`） | 等价 |
| 每轮先撤 CROSS/MATCH 残单 | 见 001 §4「撤单」；撤单的计数副作用见 001 §5.3 | 无对应动作：我们的报价是 DAY，对冲是 FAK，不存在 CROSS 残单 | 结构性差异（不单列差距）：权威的撤单拒绝会计入拒单，腿 B 上还会命中 `ShouldHedge` 的同值条件（002 #18）；这是 CROSS 残单路径的副作用，我们不产生该路径 |
| 库存偏斜 | 见 001 §4「BEGIN_PLACE」/「LONG_PLACE」/「SHORT_PLACE」 | `InventorySkew.of` 同三支同式（`quotearb/InventorySkew.java:9-32`） | 等价 |
| 偏斜分母 | 见 001 §4「MAX_SIZE」/§3.5 | 单支：`max(bidMaxSize,askMaxSize)`（`PairArbConfig.java:90-96`） | 等价：`Exchange.QUOTABLE` 的四个所都是 `sendInLots`，非手数分支不可达（`leg/Exchange.java:31`；枚举六个值见 `:18-23`） |
| 盘前量让价 | 见 002 #32/#33 | 分支在 `QuotePlanner.java:129-159`，但 `QuoteContext.queue` 恒为 `Map.of()`（`PairArbStrategy.java:204`）、`useInvisibleBook` 无来源（`PairArbConfig.java:74`），`queueAt` 恒返回 null（`:161-174`） | 未接线（G11）；即使接线，判据也不同：我们用偏斜后的 `askPlace`/`bidPlace`，权威用未偏斜的 `BEGIN_PLACE` |
| 对冲触发 | 见 001 §4「对冲触发」（报价尾只在报价循环正常走完时执行）、002 #18 | `HedgePlanner.decide`（`hedge/HedgePlanner.java:32-58`）：cycleEnd 直接冲；回调路径按 flow-control / leg A 全成 / check / 阈值 / 间隔 | 结构等价，口径三处不同（G12） |
| 对冲价格 | 见 001 §4「SLOP」 | 同式，`repeat+1`，每个报价周期清零（`HedgePlanner.java:60-67`、`PairArbStrategy.java:192,208`），Resume 置 1（`:296`） | 等价 |
| 对冲时长 | 见 001 §4「对冲成交方式」 | `OrderDuration.FAK`（`PairArbStrategy.java:400`）；ORS 把 FAK 翻成 `VC_AV + MinVolume=1`（`quantlink-ors/src/execution/OrderService.cpp:163-173`） | 等价；CFFEX/CZCE 上 ORS 直接拒单（G7） |
| 对冲在途上限 | 见 001 §4「对冲在途上限」 | `inFlightSameSide >= 2` 返回 null（`HedgePlanner.java:36-38`），但计数按 `exposure > 0` 取买侧（`PairArbStrategy.java:380`、`leg/OrderBook.java:50-58`），与对冲方向相反（`HedgePlanner.java:61`） | 不同（G8） |
| 敞口定义 | 见 001 §4「数量比例」 | `hedge/Exposure.java:6-8` 同式 | 等价 |
| 拒单上限 | 见 001 §5.3 | 单一计数器，任何 `Rejected` 都 +1（`PairArbStrategy.java:258`、`:371`），永不重置；`>rejectLimit` 即 `stop(RISK)`（`risk/RiskPolicy.java:46-48`） | 不同（G1） |
| 拒单超限后的动作 | 见 001 §5.3、002 #8 | 撤两腿挂单 → 等全部终结 → 写快照 → `STOPPED`（`PairArbStrategy.java:404-421`、`:443-452`），不平仓 | 不同（G2） |
| 腿 B 非 flow 拒单 | 见 002 #14/#15 | `legBReject=NON_FLOW_CONTROL` → `stop(LEG2_REJECT)`；`StopPlan.flattenLegA=true` 但 `stop()` 只消费 `cancelOrders`（`PairArbStrategy.java:266-274`、`:411-419`、`risk/StopPlan.java:21`） | 不同（G3） |
| 价差偏离停机 | 见 002 #20 | 只在 leg A 行情更新 `current` 并判停（`PairArbStrategy.java:145-154`、`SpreadState.java:57-59`）；leg B 行情也会走 `quoteCycle` 的同一判据（`:167`、`RiskPolicy.java:43-44`），但 `current` 不变，结果与只在 leg A 判定一致 | 等价（见 002 #20） |
| 回撤 | 见 001 §5.5 | 同判据，每段越界只报一条 `fasttrade.risk.drawdown` 事实（`PairArbStrategy.java:502-526`） | 语义等价（告警频率见 D8） |
| 收盘停机 | 见 001 §5.6 | 无：`risk/CloseSchedule.java` 生产代码无调用点（只有 `CloseScheduleTest`），`onTimer` 只做退出期对冲（`PairArbStrategy.java:284-287`），control 的 `token[5]/[6]`（起止时间）没有读取（`ControlFile.java:91-99` 只取 0–3、7、8） | 不同（G6） |
| 快照 | 见 001 §3.6 | 原子写 + `.prev` + meta/sha256（`snapshot/StateSnapshotStore.java:48-94`）；`pnl` 列定义正确（`DailySnapshot.java:41-43`），调用处传 0/0（`PairArbStrategy.java:466-473`） | 结构增强（D1），`pnl` 少算当日已实现（G10） |
| 日志与监控 | 见 001 §4「审计」 | JSONL 事实流（`TradeBotApp.java:245-252`） | 设计选择，不属缺陷 |

## 4. 差距清单

按风险排序。每条只写「权威行为 / 我们的行为 / 影响」，权威侧只给一句结论并引用 001/002。

### G1 拒单计数：权威按「连续」清零，我们只累加——风险：高

- 权威：每腿统计「两次成功回报之间的连续拒单数」：新单确认（`Strategies/ExecutionStrategy.cpp:997`）/改单确认（`:1034`）/撤单确认（`:1039`）/成交（`:1061`）清零，四类拒单累加（`:1075`、`:1108`、`:1120`、`:1128`；ORS/RMS/SIM 拒单在状态不属撤单/成交/改单时同一次回报会 +2，见 002 #36），频率类错误码自减（`:1160`；`:1112` 仅 WIN32）；Pair 每次活跃回报末尾合计两腿后与 200 比较（见 001 §5.3）。
- 我们：`rejectCount++`（`PairArbStrategy.java:258`、`:371`）后永不清零；`RiskPolicy.java:46-48` 直接比 `>rejectLimit`（默认 200，`PairArbConfig.java:71`）。
- 影响：权威一天里零星被拒不会停机；我们把全天拒单累加，正常运行数小时后可能因累计拒单误停，且停得越晚越难复盘。

### G2 拒单超限后的动作：权威不撤存量单、按成交反向对冲；我们撤单 + 快照——风险：高

- 权威：置 `m_onCancel/m_onFlat`、`m_Active=false`，不主动撤存量挂单；此后新确认单立即撤、每笔成交按 `SLOP` 反向发 CROSS（见 001 §5.3）。超限当下不写 `daily_init`，但进入收盘前 3 分钟窗口后仍会撤单并在收尾时写快照（见 001 §5.6）。
- 我们：`stop(StopReason.RISK)` → 撤两腿全部挂单 → 等 `allTerminal` → 写快照 → `STOPPED`（`PairArbStrategy.java:404-421`、`:443-452`），不平仓。
- 影响：我们停掉后残留的净敞口没有平仓动作（`StopPlan.hedgeToZero/flattenLegA` 无人消费），敞口留到收盘或下一次重启；同时把当时仓位写进 `daily_init`，次日按该仓位恢复并继续对冲。权威会持续把新成交反向平掉，但存量挂单留在簿上，需要人工处理。

### G3 腿 B 非 flow 拒单：权威只在一侧平腿 A，我们只停机——风险：高

- 权威：`ShouldFlat` 命中非 flow 拒单后 `Flat()`：撤两腿挂单；敞口 >0 时卖 leg A，敞口 <0 时不发单、只告警（见 002 #14/#15）。
- 我们：`legBReject=NON_FLOW_CONTROL` → `stop(StopReason.LEG2_REJECT)`（`PairArbStrategy.java:266-274`）；`StopPlan` 的 `flattenLegA=true`（`risk/StopPlan.java:21`）没有消费点，`stop()` 只读 `plan.cancelOrders()`（`:416`）。
- 影响：腿 B 一次拒单就把策略停在一腿有仓、另一腿没对冲的状态，且不会再发平仓单；即使敞口为正，权威会平 leg A，我们不会。

### G4 退出阶段不补平敞口——风险：高

- 权威：waiting_stop 期间不发新报价，但每笔成交后按 Exposure 用腿 B 补单，敞口归零才收尾（见 001 §5.7、002 #11）。
- 我们：`phase=EXITING` 时 `onMarketData` 直接返回（`PairArbStrategy.java:142-144`），`hedge()` 被 `hedgingEnabled = phase==QUOTING||HEDGING` 挡住（`:382`、`HedgePlanner.java:33-35`），`onTimer` 的 `runHedgeIfExiting` 因此恒不产生意图（`:454-459`）。
- 影响：停止路径上的敞口只能等市场自己回来，退出即定格。

### G5 flow-control：分类口径不同，且我们一次拒单后永久停摆——风险：高

- 权威：按错误码分类并记录时间戳，但时间戳存进 `int`，窗口要么不成立、要么（溢出为负时）长期抑制回调路径的对冲与 Flat，直到下一次流控回报；报价尾的 `Hedge()` 不受此门控（见 002 #15/#18）。
- 我们：按错误消息文本是否含 `flow` 分类（`PairArbStrategy.java:267-269`）；`flowControlActive` 在一次腿 B flow 拒单后置真（`:270`），后续腿 B 非 flow 拒单会把它写回 false，但同一分支随即 `stop`（`:271-273`）；`legBReject` 停在 `FLOW_CONTROL` 时 `RiskPolicy.java:37-39` 也恒返回 `PAUSE`；`risk/FlowControl.java` 在生产代码无调用方。
- 影响：一次腿 B flow-control 拒单后我们既不再报价也不再对冲，策略不进入退出流程，敞口原地保留；按文本分类还可能把非 flow 判成 flow（该停不停）或反之。

### G6 收盘停机完全未接线——风险：高

- 权威：收盘前 1 分钟（届时仍 active）置 deactive、撤单、写快照（不平仓）；3 分钟窗口按挂单与净仓撤单/停策略（见 001 §5.6）。
- 我们：`risk/CloseSchedule.java` 生产代码无调用点（只有 `CloseScheduleTest`），`onTimer` 只服务退出期（`PairArbStrategy.java:284-287`），control 的 `token[5]/[6]`（起止时间）没有读取（`ControlFile.java:91-99` 只取 0–3、7、8）。
- 影响：收盘前不撤单、不写快照；挂单留到收盘，持仓与当日已实现盈亏只存在于内存，次日只能从更早的 `daily_init` 恢复，仓位/均价与账户不一致且没有当日快照可对账。

### G7 FAK 在 CFFEX/CZCE 被我们 ORS 拒单——风险：高

- 权威：`CROSS` 一律映射成 `Duration=FAK`，交易所级适配在旧 ORS 内（见 001 §4「对冲成交方式」）。
- 我们：腿 B 对冲固定 `OrderDuration.FAK`（`PairArbStrategy.java:400`），而 ORS 对 `LIMIT+FAK` 在 `CHINA_CFFEX`/`CHINA_ZCE` 直接 `RejectOrder`（`quantlink-ors/src/execution/OrderService.cpp:163-173`）。
- 影响：这两个所上每一笔对冲都会被 ORS 拒掉，进而按 G3 触发腿 B 非 flow 拒单停机；`Exchange.QUOTABLE` 里包含这两个所（`leg/Exchange.java:31`），启动期不会拦。

### G8 对冲在途上限数错了方向——风险：高

- 权威：同向腿 B 未终结挂单 `<2` 才发对冲（见 001 §4「对冲在途上限」）。
- 我们：`hedge()` 传 `legB.openCount(HEDGE_LEG_B, exposure.value() > 0)`（`PairArbStrategy.java:380`），第二参是 `buy`（`leg/OrderBook.java:50-58`）；而对冲方向是 `buy = exposure < 0`（`HedgePlanner.java:61`）。敞口 >0（要卖）时数的是在途买单，敞口 <0（要买）时数的是在途卖单。
- 影响：同向上限 2 不生效——已有两张同向对冲单在途时仍可继续发；方向翻转后又被反向在途单误挡。对冲单可叠加，敞口与在途量被放大，极端行情下可能反复超发。

### G9 `HEDGE_THRES` 被截成整数——风险：中高

- 权威：`HEDGE_THRES` 是 double，阈值 = `HEDGE_THRES × max(SIZE,BID_SIZE,ASK_SIZE)`（见 001 §4「HEDGE_THRES」）。
- 我们：`ModelParams.java:153` 用 `integer()`（`ModelFile.java:122-123` 的 `(int)` 截断）读，样例 0.5 → 0；`HedgeParams.thresholdQty()`（`:24-26`）因此为 0，`HedgePlanner.java:55` 的 `threshold == 0` 使 `sizeHit` 恒真。
- 影响：样例模型下只要同向在途 <2，任何非 0 敞口的成交回报都立即对冲，等于没有阈值；权威要等敞口 ≥2（阈值 1.5）或满足 10ms。对冲笔数与让价成本偏高；整数阈值不受影响。

### G10 快照 `pnl` 列漏掉当日已实现盈亏——风险：中高

- 权威：`pnl` 列 = `m_pnl + 腿A.GetRealPnl() + 腿B.GetRealPnl()`（`Strategies/PairwiseArbStrategy.cpp:1118`；语义见 001 §3.6）。
- 我们：`DailySnapshot.pnl()` 的定义正是 `carry.pnl() + legARealized + legBRealized`（`DailySnapshot.java:41-43`），但写盘时两个已实现参数传 0（`PairArbStrategy.java:466-473`）。
- 影响：每天的 `pnl` 只剩前一日结转，当日已实现盈亏在次日丢失；跨日累计 PnL 单调偏低，回撤阈值的基数也随之偏移（`max_pnl` 列走的是另一条路径 `pairNet()`，两者口径不一致）。

### G11 盘前量让价未接线——风险：中

- 权威：`--useInvisibleBook` 打开后，按该价位的 `m_quantAhead > lotSize` 决定是否让一 tick；`m_quantAhead` 在新单确认时按当前档位重算，判据用腿 B 最优价与未偏斜的 `BEGIN_PLACE`（见 002 #32/#33）。
- 我们：分支存在（`QuotePlanner.java:129-159`），但 `QuoteContext.queue` 恒为 `Map.of()`（`PairArbStrategy.java:204`）、`useInvisibleBook` 无配置来源（`PairArbConfig.java:74`），`queueAt` 恒返回 null（`:161-174`）；INI 里 `USE_INVISIBLE_BOOK=1` 直接拒绝启动（`ConfigRepository.java:173-180`）。
- 影响：权威打开后在该分支命中时会改变报价价格，我们永远按该档原价挂单；打开开关的运行环境我们会起不来。即使接线，判据也不同：我们用偏斜后的 `askPlace`/`bidPlace`，权威用未偏斜的 `BEGIN_PLACE`。

### G12 对冲触发口径三处不同——风险：中

- 权威：回报路径在 leg A 全成、leg B 撤单被拒（枚举值 7，与 `CANCEL_CONFIRM` 同值）、或任一腿任意成交时进入判定，再按阈值或 10ms 间隔决定（见 001 §4「对冲触发」、002 #18）。
- 我们：
  1. 腿 B 撤单被拒不触发：`CancelRejected` 只更新账本（`PairArbStrategy.java:254-256`），不调 `hedge`。
  2. 10ms 基准只在对冲发单时刷新（`:387`），leg A 成交不刷新（`:241-248`），且初值 0 使首笔成交后的间隔分支立即成立；权威在 leg A 成交与每次对冲发单时都刷新（见 001 §4「HEDGE_THRES」）。
  3. `legAFullyTraded` 只在 leg A 成交时重写（`:242`），leg B 事件沿用上一次的值；腿 B 成交时可能直接走「leg A 全成」早退，而权威按当前回报的订单状态判定。
- 影响：我们对腿 B 撤单被拒不补对冲；首笔成交后比权威更早发对冲；腿 A 曾全成后，腿 B 的成交回报可能绕过阈值/间隔。笔数与让价成本随行情路径偏离。

### G13 三个键的缺省值不同——风险：中

- 权威：`MAX_QUOTE_LEVEL=3`、`SUPPORTING_ORDERS=0`、`AVG_SPREAD_AWAY=20`（`main/include/TradeBotUtils.h:295`、`:300`、`:316`；键语义见 001 §4）。
- 我们：1、1、4（`ModelParams.java:147-150`）。
- 影响：模型漏写这三个键时，报价层数、同向在途单上限与停机阈值全部不同；`AVG_SPREAD_AWAY` 差 5 倍会让我们在正常价差波动里停机。

### G14 control 8 token 视为单腿——风险：中

- 权威：`TokenCount == 8` 即 `pairStrat=true`，腿 B 没有独立交易所（见 001 §3.1）。
- 我们：`PAIR_TOKENS=9`，`tokens.length < 9` 返回 `legBSymbol=null` 的 `ControlFile`（`ControlFile.java:37`、`:95-99`），随后 `ConfigRepository.java:91-94` 拒绝启动。
- 影响：权威合法的 8 token 控制行在我们这里起不来，且报错指向「control file has no second leg」，不是 token 数。

### G15 运营控制面只有 Stop 有生产者——风险：中

- 权威：信号分四支，分别负责停策略、恢复、激进停策略与重载模型；`./config/signal.txt` 决定符号命中（见 001 §5.7）。
- 我们：`ControlEvent` 的 `Resume`/`SetExternalOffset` 有消费者（`PairArbStrategy.java:293-301`），`ReloadThresholds` 是空实现（`:302-304`），但三者都没有生产者——`onControl` 的调用点只有进程下线（`TradeBotMain.java:175`）与策略失败（`TradeBotApp.java:332`）。
- 影响：停一次只能重启进程；`tValue` 式外部偏移没有入口，`effective()` 恒等于 `ewma`，模型里的 `TVAR_KEY` 也会因未登记被拒绝；盘中改参数无法生效。

### G16 模型行注释、空行截断与 fee 表解析——风险：中低

- 权威：模型行按 token 数分流，>2 视为指标/腿定义行；空行即停止解析，之后的键被静默忽略；`fee.csv` 按位置取列、前缀匹配、最后一条命中生效，且只按 leg A 查一次、两腿共用（见 001 §3.2、§3.4）。
- 我们：模型行先剥 `#` 注释再解析，空行跳过继续读（`ModelFile.java:42-67`）；`fee.csv` 按表头列名取值、精确匹配、首个命中生效（`FeeFile.java:45-70`），两条腿各查一次（`ConfigRepository.java:115-116`、`:156`）。
- 影响：`MAX_SIZE 100 # note` 这类行权威会当指标/腿定义行解析，找不到合约就退出，我们能读；模型中间有空行时权威只读到空行为止，我们继续读后面的键，同一份文件可能得到不同参数；fee 的匹配顺序与费率来源不同（权威两腿用 leg A 费率），PnL 口径会分叉；无表头的权威 fee 文件我们直接解析失败。

### G17 未校验两腿同名——风险：低

- 权威：`m_origbaseName1 == m_origbaseName2` 时 `exit(-1)`（见 001 §3.6）。
- 我们：`ConfigRepository.pairStrategy` 只校验两条腿在模型合约行里（`:119-125`），没有同名判断。
- 影响：误配同名腿会启动成功，敞口与对冲都算在同一合约上，结果是自成交式的空转。

### G18 模型相对路径的解析基准不同——风险：低

- 权威：模型路径原样 `open`，相对进程工作目录（见 001 §3.1）。
- 我们：相对 control 文件所在目录（`ControlFile.java:92`、`:103-109`）。
- 影响：同一份 control 行（`../data/model_x`）在两种基准下指向不同文件；从不同目录启动会得到不同模型。

## 5. 刻意偏离（我们已实现，但与权威不同）

| # | 偏离 | 权威（引用） | 我们 | 理由与后果 |
|---|---|---|---|---|
| D1 | 快照写盘协议 | 见 001 §3.6：文本覆写 + `DSN` 非空时 DB `UPDATE`（002 #30） | tmp+fsync、回读校验、`.prev`、原子替换、meta（sha256 + 交易日 + 消费标记）（`StateSnapshotStore.java:48-94`、`DailyInitProvider.java:26-69`） | 理由：权威只有「覆盖写」，写到一半崩溃会留下半个文件，次日按半个文件恢复仓位。后果：权威的 `daily_init` 没有 meta，我们直接读会拒绝，必须先用 `--bootstrap` 生成（`TradeBotMain.java:222-249`） |
| D2 | `2day != 0` | 见 001 §3.6：叠加到腿 A 净仓 | 拒绝启动（`DailyInitFormat.java:76-84`） | 理由：两日仓位迁移未实现，猜错方向比不启动更贵。后果：真实旧文件（`2day != 0`）会挡住启动 |
| D3 | 交易所白名单 | 见 001 §3.5：六个所同权 | `Exchange.QUOTABLE` 只允许 SHFE/DCE/CZCE/CFFEX，INE/GFEX 启动失败（`leg/Exchange.java:31`、`:47-54`） | 理由：INE 的平今/平昨与部分撤单语义未实现。后果：INE/GFEX 组合直接起不来（与 G7 无关，G7 是 ORS 侧限制） |
| D4 | 「在途单」计数口径 | 提交即计数、终结才减（`ExtraStrategy.cpp:215-225`、`ExecutionStrategy.cpp:1183-1193`） | 只统计 `ACKED/PARTIALLY_FILLED`（`QuotePlanner.java:231-233`） | 理由：对未确认单发撤单会被拒（RMS 100109）只增噪声。后果：ack 窗口内我们可能比权威多挂一张 |
| D5 | 合约规格与费率来源 | 见 001 §3.4/§3.5：`contractfile` + `fee.csv`，两腿共用 leg A 费率 | product-master `instruments.csv` + `fee.csv` 列名匹配，两腿各查一次，并与 control 交叉校验（`ConfigRepository.java:115-161`） | 理由：单一数据源、字段命名稳定。后果：数据管道未产出该行时我们起不来，权威只需 `contractfile` 有行；两腿费率可能不同（G16） |
| D6 | 模型与 control 的腿交叉校验 | 无（腿名只来自 control，见 001 §3.1） | 两条腿的首 token 必须在模型合约行里，且与 control 符号逐字相等（不分大小写）（`ConfigRepository.java:119-125`） | 理由：防止「看的是 A 合约、交易的是 B 合约」。后果：模型只写指标行、不写合约行时会拒绝启动；合约行首 token 的形态见 §6 #6 |
| D7 | 一个进程一个策略 | `--controlList` 是 control 列表，可多策略（`main/main.cpp:644-658`）；`--controlFile` 只装 `simConfig[0]`（`:638-642`） | 单 control 文件、单行、单策略（`ControlFile.java:68-71`） | 理由：工作区约定 `1 strategy = 1 runner`。后果：多策略要靠多进程 |
| D8 | 回撤告警频率 | 见 001 §5.5：每次更新都刷一条 | 每段越界只报一条 `fasttrade.risk.drawdown`，恢复后重新布防（`PairArbStrategy.java:502-526`） | 理由：行情级刷屏会淹没事实流。后果：告警次数不可用于统计，只能看首次越界时间 |
| D9 | 模型文件的行级解析 | 见 001 §3.2：`#` 行只认少数、空行即停止解析、行尾注释会被当成指标/腿定义行 | 剥掉 `#` 注释、跳过空行继续解析（`ModelFile.java:42-67`） | 理由：运维习惯写行内注释。后果：我们接受的文件权威不接受；同一份文件中间有空行时两侧读到的键集不同，反向迁移要先洗文件 |

## 6. 无法从源码验证，需实测

| # | 项 | 为什么不能从静态源码定论 | 怎么验 |
|---|---|---|---|
| 1 | control/model/fee/daily_init 的具体内容 | 文件实体不在仓库，`001` 只覆盖读取逻辑 | 取生产样本跑 `--check`，比对模型键分类结果 |
| 2 | `tValue` 外部价差偏移 | 权威从共享内存 `tvar` 读（见 001 §4「TVAR_KEY」），生产者是外部进程；我们的 `SetExternalOffset` 无生产者 | 明确该偏移的生产方与取值范围 |
| 3 | flow-control 窗口的真实行为 | 时间戳存 `int`（`PairwiseArbStrategy.h:109`），`+NANOS_PER_SEC` 可能溢出 | 实测旧系统是「不生效」还是「永久抑制」 |
| 4 | 旧 ORS 对 FAK 的交易所支持 | `CommonClient` 只写 `Duration`（见 001 §4「对冲成交方式」），交易所适配不在 tbsrc | 查旧 ORS 源码或实盘回报；我们侧限制见 G7 |
| 5 | CTP 撤单确认是否可能带部分数量 | 响应语义在 CTP/适配器，不在 tbsrc | 我们按「撤单拒 + 数量 0」合成成交（`leg/LegLedger.java:88-108`），该分支是否会在实盘触发需实测 |
| 6 | 生产模型文件的合约行首 token 形态 | 仓库只有样例（`ModelFile.java:20` 的 `ag_F_8_SFE` 形式）与权威样例模型，没有生产模型文件 | 取生产模型核对首 token 是否与 control 符号逐字一致（D6） |
| 7 | 我们的 ORS 与旧 ORS 在 `MinVolume`/`TimeCondition` 上是否等价 | 旧 ORS 不在本文范围 | 用同一 `Duration` 组合在两个 ORS 上各发一笔，比对回报 |
