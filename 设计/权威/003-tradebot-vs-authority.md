# 003 TradeBot 与权威对照

- 状态：current
- 日期：2026-12-09
- 权威基准（只读）：`/Volumes/DevDisk/git/quantlink-legacy/company/tb_origin/tbsrc`
- 我们（只读）：`quantlink-new/quantlink-fasttrade/tradebot/src/main/java/com/quantlink/fasttrade/tradebot`、`quantlink-new/quantlink-ors/src/execution`
- 边界：本文只回答「我们与权威差在哪」——差距清单、模型键覆盖分类、未实现项与 fail-closed 门禁的唯一 owner。权威侧的完整业务说明在 `001`，方法可达性在 `002`，此处不复述。

判定口径：

1. 只认执行路径与字段赋值，不认注释与枚举名。`CROSS` 是策略层的 `OrderHitType`，到传输层被 `main/CommonClient.cpp:998-1001` 映射成 `Duration = FAK`，决定行为的是这个字段。
2. 「权威不做」必须给出「没有读取点」或「读取点不在 pair 可达路径上」的证据，不能因为某个策略没用过就断言。
3. 我们侧的行号指 fasttrade 的 `tradebot` 包，或 ORS 的 `src/execution`，均在文件头标注。

## 1. 输入文件对照

| 输入 | 权威读取点 | 我们的读取点 | 是否等价 |
|---|---|---|---|
| 全局 INI | `main/main.cpp:443-455`（`--configFile` → `Configfile::LoadCfg`），键 `PRODUCT`/`ACCOUNT`/`MONITORSHMKEY` | `app/IniConfig.java:41-89`、`app/ConfigRepository.java:33-53`，键 `EXCHANGES`/`ACCOUNT_ID`/`AERON_DIR`/`*_STREAM`/`MASTER_DIR`/`FEE_FILE` | 否，传输层不同（共享内存 vs Aeron 流号）；文件形状（`EXCHANGES` + 每交易所段）保留。权威另有 `./config/StrategyConfig.cfg` 的 `MAX_POS_SIZE`/`MAX_ORDERS`/`DSN`（`Strategies/ExecutionStrategy.cpp:65-70`），我们无对应物；这三项只进 `CheckSquareoff`，pair 路径不调用它（见 §2.2），故无行为影响 |
| control 行 | `main/TradeBotUtils.cpp:1902-1943`（`LoadControlFile`，≥7 token；8 token 即双腿） | `app/ControlFile.java:57-100`（单文件单行，`MIN_TOKENS=7`、`PAIR_TOKENS=9`） | 否：8 token 权威视为双腿、我们视为单腿（§4 G12）；相对模型路径基准不同（G15）；我们的 `token[3]` 必须是整数（`:111-118`），权威只做字符串拷贝 |
| 模型文件 | `main/TradeBotUtils.cpp:2065`（`LoadModelFile`），2 token 行 → `AddThreshold`（`:2292`），未知键 → `exit(1)`（`:3253-3257`） | `app/ModelFile.java:36-76` + `app/ModelParams.java:102-157` | 否：行尾注释我们剥掉（`ModelFile.java:44-47`）、权威会因 token 数变多当成指标行并 `exit(1)`；未知键两侧都 fail-closed（我们抛异常） |
| 手续费 `fee.csv` | `main/TradeBotUtils.cpp:2460-2496` `LoadTCost2`：固定路径 `/home/hft/tbdata/fee.csv`，按位置取 `[1]..[5]`，`strncmp` 前缀匹配（`:2480`），最后一条匹配行生效，无匹配 `exit(1)` | `app/FeeFile.java:37-76`：路径来自 `FEE_FILE`，按列名取值、要求表头、精确匹配（`putIfAbsent`，首行生效）、缺行抛错 | 否（G13） |
| 合约规格 | `common/Instrument.cpp:1577-1618`：`/home/hft/tbdata/contractfile`，`[0]` baseName 前缀匹配，`[1]` tick、`[2]` lot、`[3]` 交易所，并按交易所置 `m_sendInLots` | `app/InstrumentMaster.java:31-76`：product-master `instruments.csv`，按列名取 `price_tick`/`volume_multiple`/`exchange_id`，并与 control 的交易所交叉校验（`ConfigRepository.java:139-151`） | 否，来源不同；tick/乘数/交易所三项语义相同，且我们多一道交叉校验 |
| `daily_init.<id>` | `Strategies/PairwiseArbStrategy.cpp:24`（`../data/daily_init.<sid>`）、`:45-57` 按列名取 `avgPx/ytd1/2day/ytd2`、`:64-105` 取 `px1/px2/max_pnl/pnl`，缺列 `exit(-1)` | `snapshot/DailyInitFormat.java:44-73`（固定 11 列表头，整行数组相等）、`snapshot/DailyInitProvider.java:26-69` | 部分：列集合一致，但我们要求列顺序与数量完全一致（权威按列名取值），且多一道 meta/sha256/交易日校验（§5 D1） |
| 运行时开关 | 命令行：`--useInvisibleBook`（`main/main.cpp:525-531`）、`--selfBook`（`:479-484`）、`--squareOff`（`:495-501`） | INI 段：`USE_INVISIBLE_BOOK`，置 1 直接拒绝启动（`app/ConfigRepository.java:173-180`）；无 selfBook/squareOff 对应物 | 否（G8） |
| 运营信号 | `SIGTSTP`/`SIGTERM`/`SIGRTMIN` → `HandleSquareoff`；`SIGUSR1` → `HandleSquareON`；`SIGUSR2` → `LoadThresholds`（`main/main.cpp:142-149`、`:150-159`、`:169-175`）、`./config/signal.txt`（`:114`） | `ControlEvent`（`strategy/ControlEvent.java`），生产者只有进程下线与策略失败两处（`app/TradeBotMain.java:175`、`app/TradeBotApp.java:332`） | 否（G17） |

## 2. 模型键覆盖

`Strategies/PairwiseArbStrategy.cpp`、`Strategies/ExtraStrategy.cpp` 及其头文件里被 pair 路径读取的 `m_thold->XXX` 共 **30** 个（`tools/extract-authority-keys.sh` 机械提取，`tradebot/src/test/resources/authority-pair-model-keys.txt`）。分类结果：

| 分类 | 数量 | 含义 |
|---|---|---|
| 已实现 | 21 | 映射到策略字段并参与决策 |
| 无行为影响 | 3 | 权威读了但值不影响任何决策（日志文本、只写不读、注释） |
| 未实现 | 6 | 权威会据此改变交易行为；我们的模型出现即拒绝启动 |

21 + 3 + 6 = 30，与清单逐条对应。

### 2.1 完整清单

「我们」一列给出 `app/ModelParams.java` 的目标字段名；`1..21` 为已实现，`22..24` 为无行为影响，`25..30` 为未实现。

| # | 键 | 权威读取点 | 权威语义 | 我们 | 处置 |
|---|---|---|---|---|---|
| 1 | `SIZE` | `:130-131`、`:1271`、`:1277` | 对冲阈值基数 `max(SIZE,BID_SIZE,ASK_SIZE)`；同时回填 `BID_SIZE`/`ASK_SIZE`（`TradeBotUtils.cpp:2767-2774`） | `size`（`ModelParams.java:130,138`） | 已实现 |
| 2 | `MAX_SIZE` | `:1275`、`:1277` | 仅非 sendInLots 分支的分母/起点；同时回填两个 `*_MAX_SIZE`（`:2779-2788`） | `maxSize`（`:131,139`） | 已实现（作为 `BID_MAX_SIZE`/`ASK_MAX_SIZE` 的兜底） |
| 3 | `BID_SIZE` | `:299`、`:331`、`:388`、`:1262` | 买向单层量 | `bidSize` | 已实现 |
| 4 | `ASK_SIZE` | `:331`、`:1264` | 卖向单层量 | `askSize` | 已实现 |
| 5 | `BID_MAX_SIZE` | `:1263`、`:1269`、`:389` | 买向持仓上限，并进偏斜分母 | `bidMaxSize` | 已实现 |
| 6 | `ASK_MAX_SIZE` | `:1265`、`:1269`、`:332` | 卖向持仓上限，并进偏斜分母 | `askMaxSize` | 已实现 |
| 7 | `BEGIN_PLACE` | `:1168`、`:1188`、`:1209`、`:1231`、`:1285-1301` | place 基准（偏斜零点） | `beginPlace` | 已实现 |
| 8 | `LONG_PLACE` | `:1279`、`:1292`、`:1301` | 多头端偏斜 | `longPlace` | 已实现 |
| 9 | `SHORT_PLACE` | `:1280`、`:1294`、`:1299` | 空头端偏斜 | `shortPlace` | 已实现 |
| 10 | `BEGIN_REMOVE` | `:1286-1302` | remove 基准 | `beginRemove` | 已实现 |
| 11 | `LONG_REMOVE` | `:1281`、`:1293`、`:1302` | 多头端撤单偏斜 | `longRemove` | 已实现 |
| 12 | `SHORT_REMOVE` | `:1282`、`:1295`、`:1300` | 空头端撤单偏斜 | `shortRemove` | 已实现 |
| 13 | `MAX_QUOTE_LEVEL` | `:280` | 报价层数（默认 3，`TradeBotUtils.h:295`） | `maxQuoteLevel` | 已实现（默认值不同，G11） |
| 14 | `SUPPORTING_ORDERS` | `:299`、`:357` | 同向在途单上限（默认 0，`TradeBotUtils.h:300`） | `supportingOrders` | 已实现（默认值不同，G11） |
| 15 | `ALPHA` | `:887` | 价差 EWMA 系数 | `alpha` | 已实现（缺键即启动失败，§2.4） |
| 16 | `AVG_SPREAD_AWAY` | `:872` | 偏离平均停机的 tick 倍数（默认 20，`TradeBotUtils.h:316`） | `avgSpreadAway` | 已实现（默认值不同，G11） |
| 17 | `FIX_SIZE` | `:1318`、`:1337` | 深度价累计量阈值 | `fixSize` | 已实现 |
| 18 | `SLOP` | `:460`、`:467`、`:550`、`:557`、`:661`、`:676`、`:805`、`:824` | 对冲/平仓的让价跳数 | `slopTicks` | 已实现 |
| 19 | `HEDGE_THRES` | `:131` | 对冲触发量 = `HEDGE_THRES * max(SIZE,BID_SIZE,ASK_SIZE)` | `hedgeThresholdLots` | 已实现 |
| 20 | `FADE_TICKS` | `:1314`、`:1333`、`:1351` | 簿深不足时深度价外推的跳数（`atof`，`:3247-3250`） | `fadeTicks`（int） | 已实现（非整数会被截断，整数模型无差） |
| 21 | `MAX_DRAWN_DOWN` | `:1427-1431` | 回撤告警阈值（默认 -1 关闭，`TradeBotUtils.h:321`） | `maxDrawdown` | 已实现 |
| 22 | `PRICE_RATIO` | `:434`、`:439` | 只出现在 `TBLOG`/监控文本的价差算式里 | 未映射，`INERT` | 无行为影响 |
| 23 | `BEGIN_SIZE` | `:1270`、`:1276` | 只写入 `m_tholdBeginPos`；该字段的读者是 `SetLinearThresholds`（`ExecutionStrategy.cpp:562,572`），而它只被 `ModifyStrategy.cpp:13`、`PassiveStrategy.cpp:13`、`AntiDimeStrategy.cpp:16` 调用，pair 不调用 | 未映射，`INERT` | 无行为影响 |
| 24 | `QUOTE_MAX_QTY` | 仅注释 `ExtraStrategy.cpp:61`、`:113` | 无执行点（`AddThreshold` 认识该键，`:2808-2812`，但 pair 路径不读） | 未映射，`INERT` | 无行为影响 |
| 25 | `PERCENT_SIZE` | `ExtraStrategy.cpp:44-48`、`:97-101`；同时置位 `USE_PERCENT`（`TradeBotUtils.cpp:2833-2837`） | 百分比下单量 = `(avgQty/lotSize*PERCENT_SIZE/100+1)*lotSize` | 非 0 即拒绝启动（`ModelParams.java:167-168`） | 未实现 |
| 26 | `USE_PERCENT` | `ExtraStrategy.cpp:44`、`:97`、`:516` | 由 `PERCENT_SIZE` 置位的派生开关，本身不是模型键（模型里出现会走 `exit(1)`，`TradeBotUtils.cpp:3253-3257`） | 读不到就视为未启用（`ModelParams.java:118-121`） | 未实现 |
| 27 | `PERCENT_LEVEL` | `ExtraStrategy.cpp:519`、`:524` | 估算平均盘口量所用的档位数 | 未映射（`ModelParams.java:169-171` 视为随 `USE_PERCENT` 生效） | 未实现 |
| 28 | `USE_AHEAD_PERCENT` | `ExtraStrategy.cpp:513` | 盘前量估算开关；由模型键 `AHEAD_PERCENT` 置位（`TradeBotUtils.cpp:2933-2937`） | 置 1/true 即拒绝启动（`ModelParams.java:172-173`） | 未实现 |
| 29 | `AGGFLAT_BOOKSIZE` | `ExtraStrategy.cpp:564`、`:566` | 只对 `DI1F`/`DI1N` 且非 aggFlat 生效；`AddThreshold` 无该键入口（`TradeBotUtils.h:259-260` 恒 0） | 未映射 | 未实现（权威侧该键无模型入口） |
| 30 | `AGGFLAT_BOOKFRAC` | `ExtraStrategy.cpp:564`、`:566` | 同上 | 未映射 | 未实现（权威侧该键无模型入口） |

6 个未实现里，真正可能被模型打开并改变交易行为的是 `PERCENT_SIZE`、`PERCENT_LEVEL`、`AHEAD_PERCENT`（→`USE_AHEAD_PERCENT`）三个；`AGGFLAT_*` 在权威侧没有 `AddThreshold` 分支，`USE_PERCENT` 是派生标志，两者在权威侧都没有模型入口——分类仍按代码走 `UNSUPPORTED`，效果是「模型出现即拒绝启动」，与权威的 `exit(1)` 同向。

### 2.2 权威 pair 路径无读取点的其余 9 个键

这 9 个键 `AddThreshold` 认识、模型文件里可能出现，但 pair 路径没有读取点或读取点不可达（我们一律报一条 `config_notice` 后忽略，`ModelParams.java:59-76`、`ConfigRepository.java:126-129`）：

| 键 | 权威侧的读取点 | 为什么对 pair 无影响 |
|---|---|---|
| `UPNL_LOSS`、`STOP_LOSS`、`MAX_LOSS` | 行为读取点只有 `ExecutionStrategy::CheckSquareoff`（`:2188`、`:2306`；构造函数 `:72` 只打印） | 该方法只被 `ExecutionStrategy::MDCallBack:809` 调用，而 pair 覆写了 `MDCallBack`（`:839`），腿的 `ExtraStrategy::MDCallBack` 里 `CheckSquareoff` 已被注释（`:511`） |
| `PIL_FACTOR`、`OPP_QTY`、`MIN_TRADE_TICK`、`DELTA_HEDGE_THRES`、`DELTA_REMOVE_THRES` | 在 pair 与 `ExecutionStrategy.cpp` 内均无读取点 | 期权/篮子策略使用 |
| `CROSS` | `AddThreshold` 写入 `ThresholdSet::CROSS`（`:2888-2892`） | pair 里的 `CROSS` 是 `OrderHitType` 枚举，与本键无关 |

### 2.3 缺省值差异

模型缺键时两侧取值不同（权威默认值取自 `main/include/TradeBotUtils.h` 构造函数与成员初始化）：

| 键 | 权威默认 | 我们默认 | 影响 |
|---|---|---|---|
| `MAX_QUOTE_LEVEL` | 3（`TradeBotUtils.h:295`） | 1（`ModelParams.java:147`） | 缺键时权威报 3 层，我们只报 1 层 |
| `SUPPORTING_ORDERS` | 0（`:300`） | 1（`ModelParams.java:148`） | 缺键时权威在已有 1 张同向挂单后就转「撤最远单重挂」，我们允许 1 张在途再挂 |
| `AVG_SPREAD_AWAY` | 20（`:316`） | 4（`ModelParams.java:150`） | 缺键时我们的偏离停机阈值严 5 倍 |
| `SLOP` | 1（`:508`） | 1（`:152`） | 一致 |
| `FIX_SIZE` | 1（`:320`） | 1（`:151`） | 一致 |
| `HEDGE_THRES` | 0（`:497`） | 0（`:153`） | 一致（阈值 0 时尺寸分支恒真） |
| `FADE_TICKS` | 1.0（`:534`） | 1（`:154`） | 一致 |
| `MAX_DRAWN_DOWN` | -1（`:321`，关闭） | 0（`:155`，`limit<=0` 关闭，`PairArbStrategy.java:507-510`） | 一致 |
| `BEGIN_PLACE`、`LONG_PLACE`、`SHORT_PLACE`、`BEGIN_REMOVE`、`LONG_REMOVE`、`SHORT_REMOVE`、`ALPHA` | 未初始化（`TradeBotUtils.h:372-374` 等无初值，构造函数也不赋值） | 必填/缺 `ALPHA` 由 `SpreadState` 拒绝（`quotearb/SpreadState.java:17-21`） | 权威在缺键时是未定义行为；我们 fail-closed |

### 2.4 fail-closed 门禁（我们主动拒绝启动的条件）

| 条件 | 位置 | 权威对应行为 |
|---|---|---|
| 模型出现未实现的 6 个键之一且被启用 | `ModelParams.java:114-125` | `PERCENT_SIZE` 会真的按百分比下单；`AGGFLAT_*`/`USE_PERCENT` 无模型入口 |
| 模型出现 `AddThreshold` 不认识的键 | `ModelParams.java:174-175` → `ConfigRepository.java:101-107` | `exit(1)`（`TradeBotUtils.cpp:3253-3257`），同向 |
| `EXCHANGES` 不是恰好一个交易所 | `IniConfig.java:121-131` | 权威一个进程可挂多所；我们按「1 strategy = 1 runner」限制为一所 |
| 缺 `ACCOUNT_ID`/`MASTER_DIR`/`FEE_FILE` | `ConfigRepository.java:35,55-77,187-193` | 权威缺 ACCOUNT 时回落到 `StrategyConfig.cfg`/`PRP05`（`ExecutionStrategy.cpp:59-66`） |
| control 与 product-master 的交易所不一致、tick/乘数非正 | `ConfigRepository.java:139-151` | 权威只读 contractfile，不做交叉校验 |
| control 的两条腿不在模型文件的合约行里 | `ConfigRepository.java:119-125` | 权威不校验（腿名只来自 control，`TradeBotUtils.cpp:1933-1942`） |
| `USE_INVISIBLE_BOOK=1` | `ConfigRepository.java:173-180` | 权威等价开关是命令行 `--useInvisibleBook`（`main.cpp:525-531`） |
| 交易所是 INE/GFEX | `leg/Exchange.java:31,47-54` | 六个所在 `m_sendInLots` 上同权（`Instrument.cpp:1617-1618`），权威可交易 |
| `2day != 0` | `DailyInitFormat.java:76-84` → `DailyInitProvider.java:59-63` | 权威把它加进腿 A 净仓（`:53-54`），见 §5 D2 |
| 快照缺 meta、哈希不符、非当日、当日已消费、dirty | `DailyInitProvider.java:29-58` | 权威没有这些概念（§5 D1） |

## 3. 语义对照

| 行为 | 权威 | 我们 | 结论 |
|---|---|---|---|
| 价差基准 | 腿 B 的深度价 `vwap_bid/vwap_ask`：从最优档向簿内累计到 `FIX_SIZE` 的那一档价；簿不够时用最差档 ± `FADE_TICKS` 外推（`:1307-1352`），`SendOrder` 与 `MDCallBack`（每秒一次）各算一次（`:245`、`:899`） | `quotearb/DepthPrice.java:28-43`，按 `fixSize`/`fadeTicks` 逐档累计，`NaN` 表示不可用；每个报价周期算一次（`PairArbStrategy.java:181-187`） | 等价（含簿薄外推） |
| 平均价差 | 只在腿 A 行情到达时更新 EWMA：`avg_ori=(1-ALPHA)*avg_ori+ALPHA*curr`，`avg=avg_ori+tValue`（`:884-889`） | `SpreadState.updateEwma()`（`quotearb/SpreadState.java:28-30`），`effective()=ewma+externalOffset`（`:52-54`），只在腿 A 行情更新（`PairArbStrategy.java:145-154`） | 等价（外部偏移 `tValue` ↔ `ControlEvent.SetExternalOffset`） |
| 报价层与价格 | 第 0..`MAX_QUOTE_LEVEL-1` 层，价格直接取腿 A 该层 `bidPx[level]`/`askPx[level]`（`:280-285`、`:291`、`:352`） | `QuotePlanner.plan` 逐层，价格取腿 A 同层价（`quotearb/QuotePlanner.java:37-41`），层数取 `min(maxQuoteLevel, validBids, validAsks)`（`:34-35`） | 等价（权威层数不夹逼，越界时价格为 0 被 `SendBidOrder2` 丢弃，`:154-158`） |
| 放置条件 | 卖：`askPx[level]-vwap_ask > avg+askPlace`（`:289`）；买：`bidPx[level]-vwap_bid < avg-bidPlace`（`:350`） | `shortSpread > effective+askPlace`（`QuotePlanner.java:43`）；`longSpread < effective-bidPlace`（`:47`） | 等价 |
| 放置的数量与上限 | 卖：`min(ASK_SIZE, ASK_MAX_SIZE+netpos-sellOpenQty)`（`:331-333`）；买：`min(BID_SIZE, BID_MAX_SIZE-netpos-buyOpenQty)`（`:388-390`）；同向挂单数 > `SUPPORTING_ORDERS` 或已达上限时，不新挂，只在「目标价无挂单且优于最远挂单」时撤那一张（`:299-328`、`:357-384`） | 同式（`QuotePlanner.java:83-95`、`:109-121`），「最远挂单」= 同向最差价（`:184-195`） | 等价（在途单计数口径不同，见 §5 D4） |
| 撤单条件 | 逐单比较：买单价差 `> avg-bidRemove`（`:258`）、卖单价差 `< avg+askRemove`（`:269`），状态限 `NEW_CONFIRM/MODIFY_CONFIRM/MODIFY_REJECT` | `cancelStale`：买 `price-depthBid > effective-bidRemove`、卖 `price-depthAsk < effective+askRemove`，状态限 `ACKED/PARTIALLY_FILLED`（`QuotePlanner.java:55-70`、`:231-233`） | 等价 |
| 每轮先撤 CROSS/MATCH 残单 | 先遍历两腿订单撤掉 `m_ordType==CROSS||MATCH`（`:228-243`） | 无对应动作 | 无实际差异：pair 的 CROSS 单只来自平仓/对冲，且 `CROSS→FAK`（`CommonClient.cpp:998-1001`）不会停留；`SendCancelOrder` 也只处理 `NEW_CONFIRM` 等状态（`ExtraStrategy.cpp:430`） |
| 库存偏斜 | `SetThresholds` 三个分支（net=0 / net>0 / net<0），按 `netpos/maxPos` 线性插值（`:1283-1303`） | `InventorySkew.of` 同三支同式（`quotearb/InventorySkew.java:9-32`） | 等价 |
| 偏斜分母（两支） | 两支：双腿 `m_sendInLots` 时 `max(BID_MAX_SIZE,ASK_MAX_SIZE)`（`:1266-1272`）；否则 `MAX_SIZE*lotSize`（`:1273-1278`） | 单支：`max(bidMaxSize,askMaxSize)`（`PairArbConfig.java:90-96`） | 在我们支持的交易所上等价：`Exchange` 只有 SHFE/CFFEX/CZCE/DCE（`leg/Exchange.java:31`），`Instrument.cpp:1617-1618` 对这些所全部 `m_sendInLots=true`；非 sendInLots 分支不可达 |
| 盘前量让价 | `--useInvisibleBook` 打开后，对 level≠0 且该层有跳空、价差仍达标、且该价位挂单的 `m_quantAhead > lotSize` 时，卖价降一 tick / 买价升一 tick（`:1160-1197`） | 分支写在 `QuotePlanner.java:129-159`，但 `QuoteContext.queue` 恒为 `Map.of()`（`PairArbStrategy.java:204`）、`useInvisibleBook` 无来源（`PairArbConfig.java:74`），`queueAt` 恒返回 null（`:161-174`） | 未接线：分支永不触发（G8）。让价判据我们还用了偏斜后的 `askPlace`/`bidPlace`，权威用未偏斜的 `BEGIN_PLACE`（`:1188`、`:1231`） |
| 对冲触发 | 报价循环末尾无条件调 `Hedge()`（`:408`）；回调路径 `ShouldHedge`：flow-control 窗口内不冲、腿 A 全成即冲、腿 B 撤单确认或成交后按「敞口≥阈值」或「敞口非 0 且距上次成交 ≥10ms」冲（`:741-795`） | `HedgePlanner.decide`（`hedge/HedgePlanner.java:32-58`）：cycleEnd 直接冲，回调路径按 flow-control / 腿 A 全成 / check / 阈值 / 间隔 | 结构等价，触发口径有差（G10、G5） |
| 对冲价格 | 卖 `bidB - (++m_agg_repeat)*SLOP*tick`、买 `askB + (++m_agg_repeat)*SLOP*tick`，`m_agg_repeat` 每轮报价清零（`:407`、`:805`、`:824`），`HandleSquareON` 置 1（`:1024`） | 同式，`repeat+1`，每个报价周期清零（`HedgePlanner.java:60-67`、`PairArbStrategy.java:192,208`），Resume 置 1（`:296`） | 等价 |
| 对冲时长 | `CROSS` → `Duration=FAK`（`main/CommonClient.cpp:998-1001`），即「立即成交、余量撤销」 | `OrderDuration.FAK`（`PairArbStrategy.java:400`）；我们 ORS 把 FAK 翻成 `VC_AV + MinVolume=1`（`quantlink-ors/src/execution/OrderService.cpp:163-173`） | 等价（IOC 会是 `VC_CV + MinVolume=数量`，即全成或全撤，`:152-162`，**不是**权威语义） |
| 对冲在途上限 | 同向腿 B 未终结挂单 `< 2` 才发（`:802`、`:820`） | `inFlightSameSide >= 2` 返回 null（`HedgePlanner.java:36-38`），计数取腿 B 同向未终结单（`Exposure` 构造处 `PairArbStrategy.java:376-381`、`leg/OrderBook.java:50-58`） | 等价 |
| 敞口定义 | `腿A净仓 + 腿B净仓 - 腿B卖在途 + 腿B买在途`（`:641-646`） | `hedge/Exposure.java:6-8` 同式 | 等价 |
| 拒单上限 | 计数在 `ExecutionStrategy`：成交/改单确认/撤单确认清零（`:1034`、`:1039`、`:1061`），ORS/RMS/SIM/ORDER_ERROR/改单拒/撤单拒累加（`:1075`、`:1108`、`:1120`、`:1128`），频率类错误码自减（`:1157-1161`）；超 `REJECT_LIMIT=200`（`:19`）后 `m_onCancel/m_onFlat=true`、`m_Active=false`（`:483-490`） | 单一计数器，任何 `Rejected` 都 +1（`PairArbStrategy.java:258,371`），永不重置；`>rejectLimit` 即 `stop(StopReason.RISK)`（`risk/RiskPolicy.java:46-48`） | 不同（G1、G2） |
| 拒单超限后的动作 | 不撤挂单、不落快照；`m_Active=false` 后走 `ORSCallBackDeactive`：每笔成交反向按 `对手价 ± SLOP` 发 CROSS 单（`:448-474`、`:515-519`），已报单收到回报即撤（`:498-509`） | 撤两腿全部挂单、等全部终结、写快照、置 `STOPPED`（`PairArbStrategy.java:404-421,443-452`），不平仓 | 不同（G2） |
| 腿 B 非 flow 拒单 | `ShouldFlat`（`:689-713`）→ `Flat()`：撤两腿全部挂单，按 `Exposure` 以 `bidPx-SLOP*tick`/`askPx+SLOP*tick` 发腿 A CROSS 平仓单（`:648-688`） | `stop(StopReason.LEG2_REJECT)`；`StopPlan.flattenLegA=true` 但 `stop()` 只消费 `cancelOrders`（`PairArbStrategy.java:411-419`、`risk/StopPlan.java:21`） | 不同（G3） |
| 价差偏离停机 | 每次行情都重算 `currSpreadRatio`，`abs(curr-avg) > tick*AVG_SPREAD_AWAY` 即 `HandleSquareoffNow`（撤单+快照+deactive），并 `return`（`:866-883`） | 只在腿 A 行情更新 `current` 并判停（`PairArbStrategy.java:145-154`、`SpreadState.awayFromAverage:57-59`），腿 B 行情不判 | 不同（G9） |
| 回撤 | `UpdateNetPnl` 每次行情/成交都跑；`MAX_DRAWN_DOWN>0` 且 `max_pnl-netpnl>=阈值` 时只记日志 + 监控告警，不改变策略状态（`:1422-1441`） | 同判据，每段越界只报一条 `fasttrade.risk.drawdown` 事实（`PairArbStrategy.java:497-526`） | 语义等价（告警频率见 §5 D8） |
| 收盘停机 | `endTime-1min` 起 `EndTimeAggEpich`：`m_Active=false`、`m_aggFlat=true`、强平并落快照（`:963-980`）；`endTime-3min` 起 `EndTimeEpoch`：有挂单则撤、无挂单且净仓 0 则收尾、否则 deactive 并计 10 次后强退（`:982-1019`）；`endTime` 取 control `token[6]`（`TradeBotUtils.cpp:1932`、`:2654`），两个窗口在 `ExecutionStrategy.cpp:44-47` | 无：`risk/CloseSchedule.java` 全仓无调用点，`onTimer` 只做退出期对冲（`PairArbStrategy.java:284-287`），control 的 `token[5]/[6]` 解析后丢弃（`ControlFile.java:91-99`） | 不同（G6） |
| 快照 | 只写 `../data/daily_init.<sid>`（覆盖写，`:1095-1145`）并 `UPDATE tbhft_strategy`（`:1133`）；`2day` 恒写 0（`:1108`）；`pnl` 列 = `m_pnl + 腿A.GetRealPnl() + 腿B.GetRealPnl()`（`:1118`）；只在 `HandleSquareoffNow` 里写（`:1066`） | 原子写 + `.prev` + meta/sha256（`snapshot/StateSnapshotStore.java:48-94`），`pnl` 列 = `carry.pnl + legARealized + legBRealized`（`DailySnapshot.java:41-43`），但调用处传 0/0（`PairArbStrategy.java:466-473`） | 结构增强（§5 D1），`pnl` 列少算当日已实现（G7） |
| 日志与监控 | `TBLOG` 文本 + 共享内存 `SendMonitorStrat*` | JSONL 事实流（`app/TradeBotApp.java:243-249`） | 设计选择，不属缺陷 |

## 4. 差距清单

按风险排序。每条只写「权威行为 / 我们的行为 / 影响」。

### G1 拒单计数：权威是「连续」，我们是「累计」——风险：高

- 权威：每次成交确认、改单确认、撤单确认都把计数清零（`ExecutionStrategy.cpp:1034`、`:1039`、`:1061`）；只有连续被拒才累加（`:1075`、`:1108`、`:1120`、`:1128`），频率类错误码还自减（`:1157-1161`）；`>200` 才停（`:483`）。
- 我们：`rejectCount++`（`PairArbStrategy.java:258`、`:371`）后永不清零，`RiskPolicy.java:46-48` 直接比 `>200`。
- 影响：权威一天里零星被拒不会触发停机；我们会把全天拒单累加，正常运行若干小时后误停机。同一份配置下停机概率完全不同，且停得越晚越难复盘。

### G2 拒单超限后的动作：权威不撤单、按成交反向对冲；我们撤单 + 快照、不平仓——风险：高

- 权威：`m_onCancel=true`、`m_onFlat=true`、`m_Active=false`（`ExecutionStrategy.cpp:486-489`），不调用 `CancelAllUnTradeOrders`；此后每笔成交在 `ORSCallBackDeactive` 里按 `qty` 反向、`askPx+SLOP*tick`/`bidPx-SLOP*tick` 发 CROSS 单（`PairwiseArbStrategy.cpp:448-474`、`:515-519`），已报单收到 `NEW_ORDER_CONFIRM` 即撤（`:498-509`）；不写 `daily_init`。
- 我们：`stop(StopReason.RISK)` → 撤两腿全部挂单 → 等 `allTerminal` → 写快照 → `STOPPED`（`PairArbStrategy.java:404-421`、`:443-452`）。
- 影响：我们停掉后残留的净敞口没有任何平仓动作（`StopPlan.hedgeToZero/flattenLegA` 无人消费），敞口留到收盘或下一次重启；同时我们把当时仓位写进 `daily_init`，次日会按该仓位恢复并继续对冲。权威在同一场景下会持续把成交反向平掉，且不落盘。

### G3 腿 B 非 flow 拒单：权威平掉腿 A，我们只停机——风险：高

- 权威：`ShouldFlat` 命中 `ORDER_ERROR/ORS_REJECT/RMS_REJECT/ORDERS_PER_DAY_LIMIT_REJECT` 且非 flow-control 时（`:705`）→ `Flat()`：撤两腿全部挂单（`:650-657`），按 `Exposure` 发腿 A CROSS 单（`:658-687`）。
- 我们：`legBReject=NON_FLOW_CONTROL` → `stop(StopReason.LEG2_REJECT)`（`PairArbStrategy.java:266-274`），`StopPlan.of(LEG2_REJECT)` 的 `flattenLegA=true`（`risk/StopPlan.java:21`）没有任何消费点——`stop()` 只读 `plan.cancelOrders()`（`:416`）。
- 影响：腿 B 一次拒单就把策略停在一腿有仓、另一腿没对冲的状态，且不会再发平仓单。

### G4 退出阶段不补平敞口——风险：高

- 权威：`m_wating_stop` 期间 `SendOrder` 直接返回，但每笔成交后按 `Exposure` 重新补腿 B 单（`PairwiseArbStrategy.cpp:544-563`），只有 `Exposure()==0` 才收尾（`:560-563`）。
- 我们：`phase=EXITING` 时 `onMarketData` 直接返回（`PairArbStrategy.java:142-144`），`hedge()` 被 `hedgingEnabled = phase==QUOTING||HEDGING` 挡住（`:382`、`HedgePlanner.java:33-35`），`onTimer` 的 `runHedgeIfExiting` 因此恒不产生意图（`:454-459`）。
- 影响：停止路径上的敞口只能等市场自己回来，退出即定格。

### G5 flow-control：分类口径不同，且我们一次拒单后永久停摆——风险：高

- 权威：按错误码判定 `79`、`E_ORS_ExchangeConnectionSendError`、`E_ORS_InsertOrderTooFast`、`E_RMS_ORDER_FREQUENCY_LIMIT_BREACHED`（`:733-739`），记录时间戳（`:626-629`）用于 1 秒窗口（`:697`、`:749`）——但时间戳存进 `int`（`PairwiseArbStrategy.h:109`），`now < m_last_flow_control_time + NANOS_PER_SEC` 在 32 位上溢出，该窗口实际不成立（§6）。
- 我们：按错误消息文本是否含 `flow` 分类（`PairArbStrategy.java:267-269`），`flowControlActive` 置位后没有任何清除点（`:97`、`:270` 为唯一写入），`RiskPolicy.java:37-39` 因此永久返回 `PAUSE`。
- 影响：一次 flow-control 拒单后我们既不再报价也不再对冲，而策略不进入退出流程，敞口原地保留；同时按文本分类可能把非 flow 的拒单误判为 flow（或反之），导致该停不停、该平不平。

### G6 收盘停机完全未接线——风险：高

- 权威：`endTime-1min` 强平并落快照（`:963-980`），`endTime-3min` 撤挂单、按净仓收尾并计次强退（`:982-1019`），窗口由 control `token[6]` 推出的 `m_endTime/m_endTimeAgg` 决定（`ExecutionStrategy.cpp:44-47`、`TradeBotUtils.cpp:1932`、`:2654`）。
- 我们：`risk/CloseSchedule.java` 无任何调用点，`onTimer` 只服务退出期（`PairArbStrategy.java:284-287`），`token[5]/[6]` 在 `ControlFile.java:91-99` 里解析后丢弃。
- 影响：收盘前不撤单、不强平、不落快照；持仓会带着当日挂单过夜，次日恢复依赖上一份旧快照，偏差没有任何止损点兜。

### G7 快照 `pnl` 列漏掉当日已实现盈亏——风险：中高

- 权威：`pnl` 列 = `m_pnl + 腿A.GetRealPnl() + 腿B.GetRealPnl()`（`PairwiseArbStrategy.cpp:1118`）。
- 我们：`DailySnapshot.pnl()` 的定义正是 `carry.pnl() + legARealized + legBRealized`（`DailySnapshot.java:41-43`），但写盘时两个已实现参数传 0（`PairArbStrategy.java:466-473`）。
- 影响：每天的 `pnl` 只剩前一日结转，当日已实现盈亏在次日丢失；跨日累计 PnL 单调偏低，回撤阈值的基数也随之偏移（`max_pnl` 列走的是另一条路径 `pairNet()`，两者口径不一致）。

### G8 盘前量让价未接线——风险：中

- 权威：`--useInvisibleBook` 打开后，`GetAskPrice_first`/`GetBidPrice_first` 依据该价位的 `m_quantAhead > lotSize` 决定是否让一 tick（`:1160-1197`），`m_quantAhead` 在发单时按「是否与 `bidPx[level]` 同价」取该档量（`ExtraStrategy.cpp:249`）。
- 我们：分支存在（`QuotePlanner.java:129-159`），但 `QuoteContext.queue` 恒为 `Map.of()`（`PairArbStrategy.java:204`）、`useInvisibleBook` 无配置来源（`PairArbConfig.java:74`），`QueuePosition` 除 `queueAt` 外无写入点；INI 里 `USE_INVISIBLE_BOOK=1` 直接拒绝启动（`ConfigRepository.java:173-180`）。
- 影响：权威打开了就改变报价价格，我们永远按该档原价挂单；打开开关的运行环境我们会起不来。备注：即使接线，判据也不同——权威用未偏斜的 `BEGIN_PLACE`（`:1188`、`:1231`），我们用偏斜后的 `askPlace/bidPlace`。

### G9 价差偏离只在腿 A 行情判定——风险：中

- 权威：每次行情都用当前双腿盘口重算 `currSpreadRatio` 并判 `AVG_SPREAD_AWAY`（`:866-883`），与行情来自哪条腿无关。
- 我们：`current` 与停机判定都在腿 A 分支里（`PairArbStrategy.java:145-154`）。
- 影响：腿 B 单边跳空（腿 A 无行情）时权威会立即停机，我们继续用旧价差报价，可能在这一侧连续成交。

### G10 部分成交即触发对冲——风险：中

- 权威：只有腿 A 单子进入 `TRADED`（全成，`:759-767`）或腿 B 撤单确认/成交（`:769-774`）才进入阈值判断；腿 A 部分成交不触发。
- 我们：任意腿 A 成交都把 `check=true` 传给 `HedgePlanner`（`PairArbStrategy.java:241-248`、`:378-382`），并且 `legAFullyTraded` 一旦置真再无清除（`:242`）。
- 影响：同等行情下我们更早发对冲单，笔数与让价成本都高于权威；`legAFullyTraded` 只增不减使后续每次回调都满足「腿 A 全成」早退条件。

### G11 三个键的缺省值不同——风险：中

- 权威：`MAX_QUOTE_LEVEL=3`、`SUPPORTING_ORDERS=0`、`AVG_SPREAD_AWAY=20`（`TradeBotUtils.h:295`、`:300`、`:316`）。
- 我们：1、1、4（`ModelParams.java:147-150`）。
- 影响：模型文件漏写这三个键时，报价层数、同向在途单上限与停机阈值全部不同；`AVG_SPREAD_AWAY` 差 5 倍会让我们在正常价差波动里停机。

### G12 control 8 token 视为单腿——风险：中

- 权威：`TokenCount == 8` 即 `pairStrat=true`，腿 B 没有独立交易所（`:1933-1937`）。
- 我们：`PAIR_TOKENS=9`，`tokens.length < 9` 返回 `legBSymbol=null` 的 `ControlFile`（`ControlFile.java:37`、`:95-99`），随后 `ConfigRepository.java:91-94` 拒绝启动。
- 影响：权威合法的 8 token 控制行在我们这里起不来，且报错指向「control file has no second leg」，不是 token 数。

### G13 模型行注释与 fee 表解析——风险：中低

- 权威：模型行按空格切词，`TokenCount>2` 一律当指标定义（`TradeBotUtils.cpp:2187`、`:2292`），未知指标 `exit(1)`（`:1864-1865`）；`fee.csv` 按位置取 `[1]..[5]`、`strncmp` 前缀匹配、最后一条匹配行生效（`:2477-2493`）。
- 我们：模型行先剥 `#` 注释再解析（`ModelFile.java:44-64`）；`fee.csv` 按表头列名取值、精确匹配、首个匹配行生效（`FeeFile.java:45-70`）。
- 影响：`MAX_SIZE 100 # note` 这类行权威会 `exit(1)`、我们能读；行里的合约名是前缀，短行会匹配长合约（行 `ag` 也匹配 `ag2612`），权威取最后一条匹配行、我们取首条精确匹配行，费率可能不同；无表头的权威 `fee.csv` 我们直接解析失败。

### G14 未校验两腿同名——风险：低

- 权威：`m_origbaseName1 == m_origbaseName2` 时 `exit(-1)`（`:34-42`）。
- 我们：`ConfigRepository.pairStrategy` 只校验两条腿在模型合约行里（`:119-125`），没有同名判断。
- 影响：误配同名腿会启动成功，敞口与对冲都算在同一合约上，结果是自成交式的空转。

### G15 模型相对路径的解析基准不同——风险：低

- 权威：`file.open(controlConfig.m_modelFile)`（`TradeBotUtils.cpp:2079`），即相对**进程工作目录**。
- 我们：相对 **control 文件所在目录**（`ControlFile.java:92`、`:103-109`）。
- 影响：同一份 control 行（`../data/model_x`）在两种基准下指向不同文件；从不同目录启动会得到不同模型。

### G16 FAK 在 CFFEX/CZCE 被我们 ORS 拒单——风险：高

- 权威：`CROSS` 一律翻成 `Duration=FAK`（`main/CommonClient.cpp:998-1001`），交易所级适配在旧 ORS 内，不在 tbsrc（§6）。
- 我们：腿 B 对冲固定 `OrderDuration.FAK`（`PairArbStrategy.java:400`），而 ORS 对 `LIMIT+FAK` 在 `CHINA_CFFEX`/`CHINA_ZCE` 直接 `RejectOrder("Order type not supported in this market")`（`quantlink-ors/src/execution/OrderService.cpp:163-173`，判断在 `:166-169`）。
- 影响：这两个所上每一笔对冲都会被 ORS 拒掉，进而按 G3 触发腿 B 非 flow 拒单停机；`Exchange.QUOTABLE` 里包含这两个所（`leg/Exchange.java:31`），启动期不会拦。

### G17 运营控制面只有 Stop，没有 Resume/Reload/外部偏移——风险：中

- 权威：`SIGUSR1` → `HandleSquareON` 恢复（`main/main.cpp:150-159`），`SIGUSR2` → `LoadThresholds` 重读模型参数（`:169-175`），`SIGTSTP/SIGTERM` → `HandleSquareoff`（`:142-149`），外加 `./config/signal.txt` 的按品种停机（`:114`）。
- 我们：`ControlEvent` 里 `Resume`/`ReloadThresholds`/`SetExternalOffset` 都有消费者（`PairArbStrategy.java:293-303`），但没有任何生产者——`onControl` 的调用点只有进程下线（`TradeBotMain.java:175`）与策略失败（`TradeBotApp.java:332`）。
- 影响：停一次只能重启进程；`tValue` 式的外部价差偏移没有入口，`effective()` 恒等于 `ewma`；盘中改参数也无法生效。

## 5. 刻意偏离（我们已实现，但与权威不同）

| # | 偏离 | 权威 | 我们 | 理由与后果 |
|---|---|---|---|---|
| D1 | 快照写盘协议 | 文本覆写 + DB `UPDATE`（`PairwiseArbStrategy.cpp:1095-1145`） | tmp+fsync、回读校验、`.prev`、原子替换、meta（sha256 + 交易日 + 消费标记）（`StateSnapshotStore.java:48-94`、`DailyInitProvider.java:26-69`） | 理由：权威只有「覆盖写」，写到一半崩溃会留下半个文件，次日按半个文件恢复仓位。后果：权威的 `daily_init` 没有 meta，我们直接读会拒绝，必须先用 `--bootstrap` 生成（`TradeBotMain.java:224-249`） |
| D2 | `2day != 0` | 并入腿 A 净仓：`m_netpos = ytd1 + 2day`（`PairwiseArbStrategy.cpp:53-54`） | 拒绝启动（`DailyInitFormat.java:76-84`） | 理由：两日仓位迁移未实现，猜错方向比不启动更贵。后果：真实旧文件（`2day != 0`）会挡住启动 |
| D3 | 交易所白名单 | 六个所在 `m_sendInLots` 上同权（`Instrument.cpp:1617-1618`） | 只允许 SHFE/DCE/CZCE/CFFEX，INE/GFEX 启动失败（`leg/Exchange.java:31,47-54`） | 理由：INE 的平今/平昨与部分撤单语义未实现。后果：INE/GFEX 组合直接起不来（与 G16 无关，G16 是 ORS 侧限制） |
| D4 | 「在途单」计数口径 | 提交即计数、终结才减（`ExtraStrategy.cpp:215-225`、`ExecutionStrategy.cpp:1034-1061`） | 只统计 `ACKED/PARTIALLY_FILLED`（`QuotePlanner.java:231-233`） | 理由：对未确认单发撤单会被拒（RMS 100109）只增噪声。后果：ack 窗口内我们可能比权威多挂一张 |
| D5 | 合约规格与费率来源 | `/home/hft/tbdata/contractfile`、`fee.csv` 位置匹配 | product-master `instruments.csv` + `fee.csv` 列名匹配，并与 control 交叉校验（`ConfigRepository.java:139-161`） | 理由：单一数据源、字段命名稳定。后果：数据管道未产出该行时我们起不来，权威只需 contractfile 有行 |
| D6 | 模型与 control 的腿交叉校验 | 无（腿名只来自 control） | 两条腿必须在模型合约行里（`ConfigRepository.java:119-125`） | 理由：防止「看的是 A 合约、交易的是 B 合约」。后果：模型文件只写指标行、不写合约行时会拒绝启动 |
| D7 | 一个进程一个策略 | `--controlFile` 是 control 列表，可多策略（`TradeBotUtils.cpp:1872-1898`） | 单 control 文件、单行、单策略（`ControlFile.java:68-71`） | 理由：工作区约定 `1 strategy = 1 runner`。后果：多策略要靠多进程 |
| D8 | 回撤告警频率 | 每次 `UpdateNetPnl`（每笔行情/成交）都刷一条（`:1422-1441`） | 每段越界只报一条 `fasttrade.risk.drawdown`，恢复后重新布防（`PairArbStrategy.java:502-526`） | 理由：行情级刷屏会淹没事实流。后果：告警次数不可用于统计，只能看首次越界时间 |
| D9 | 模型行尾注释 | 视为指标行并 `exit(1)` | 剥掉注释正常解析（`ModelFile.java:44-47`） | 理由：运维习惯写行内注释。后果：我们接受的文件权威不接受，反向迁移时要先洗文件 |

## 6. 无法从源码验证，需实测

| # | 项 | 为什么不能从静态源码定论 | 怎么验 |
|---|---|---|---|
| 1 | control/model/fee/daily_init 的具体内容 | 文件实体不在仓库，`001` 只覆盖读取逻辑 | 取生产样本跑 `--check`，比对模型键分类结果 |
| 2 | `tValue` 外部价差偏移 | 权威从共享内存 `tvar` 读（`PairwiseArbStrategy.cpp:851-860`），生产者是外部进程；我们 `SetExternalOffset` 无生产者 | 需要明确该偏移的生产方与取值范围 |
| 3 | flow-control 窗口的真实行为 | 时间戳存 `int`（`PairwiseArbStrategy.h:109`），`+NANOS_PER_SEC` 在 32 位溢出（`:697`、`:749`），是未定义行为 | 只有实测能判断旧系统实际有没有抑制效果 |
| 4 | 旧 ORS 对 FAK 的交易所支持 | `CommonClient` 只写 `Duration`（`main/CommonClient.cpp:998-1001`），交易所适配不在 tbsrc | 需查旧 ORS 源码或实盘回报；我们侧限制见 G16 |
| 5 | CTP 撤单确认是否可能带部分数量 | 响应语义在 CTP/适配器，不在 tbsrc | 我们按「撤单拒 + 数量 0」合成成交（`leg/LegLedger.java:88-108`），该分支是否会在实盘触发需实测 |
| 6 | 权威结构体未初始化键的真实取值 | `BEGIN_PLACE` 等无初值（`TradeBotUtils.h:372-374`），缺键时是未定义行为 | 只能实测旧系统在缺键模型下的实际报价 |
| 7 | 我们的 ORS 与旧 ORS 在 `MinVolume`/`TimeCondition` 上是否等价 | 旧 ORS 不在本文范围 | 用同一 `Duration` 组合在两个 ORS 上各发一笔，比对回报 |
