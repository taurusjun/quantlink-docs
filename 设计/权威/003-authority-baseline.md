# 003 权威基线：TB_PAIR_STRAT 的输入与语义

- 状态：current
- 日期：2026-12-09
- 基准（只读）：`/Volumes/DevDisk/git/quantlink-legacy/company/tb_origin/tbsrc`；正文 `file:line` 均相对该目录
- 用途：本文件是「权威在对照涉及的这些点上怎么做」的唯一 owner，只写权威。方法是否存在、是否可达见 `002`，业务项与配置值域见 `001`；本章的事实本身自足，交叉引用只用于补充判断依据。

判定口径：

1. 只认执行路径与字段赋值，不认注释与枚举名。`CROSS` 到传输层被 `main/CommonClient.cpp:998-1001` 映射成 `Duration = FAK`，决定行为的是这个字段。
2. 「权威不做」给出「没有读取点」或「读取点不可达」的依据，可达性判定按 `002`。
3. 本文件不出现实现侧的命名、编号与结论；对照见 `004`。

## 1. 输入文件与读取语义

### 1.1 control 文件

`LoadControlFile` 只读第一行（`main/TradeBotUtils.cpp:1916`），按空格分词（`:1918`），token 数 < 7 直接 `exit(1)`（`:1919-1924`）。

| token | 字段 | 语义与去向 |
|---|---|---|
| 0 | `m_baseName` | A 腿 base name，`AddInstrument` 按运行日解析成合约（`main/TradeBotUtils.cpp:2101`） |
| 1 | `m_modelFile` | 模型文件路径，原样 `open`，不拼目录（`:2079`） |
| 2 | `m_exchange` | 交易所名，映射成连接器 `m_exchangeType`（`main/CommonClient.cpp:877-935`）；腿合约自身的交易所来自 contractfile（§1.4） |
| 3 | `m_id` | 策略标签，只进告警文本（`main/CommonClient.cpp:388`），与 `daily_init` 文件名无关 |
| 4 | `m_execStrat` | 执行标签，`TB_PAIR_STRAT` 构造 `PairwiseArbStrategy`（`main/main.cpp:859-862`） |
| 5 | `m_startTime` | 开始时间 `HHMM` |
| 6 | `m_endTime` | 结束时间 `HHMM` |
| 7 | `m_secondName` | B 腿 base name；出现即 `pairStrat = true`（`main/TradeBotUtils.cpp:1933-1937`） |
| 8 | `m_secondExchange` | B 腿交易所，只赋值、全树无读取点（`:1942`） |

- 8 个 token 即双腿（`:1933-1937`）；9 个 token 才带 B 腿交易所（`:1938-1943`）。
- 时间换算 `HHMM → ((HHMM/100)*3600 + (HHMM%100)*60)*1000` 毫秒（`:2689-2690`）。
- 收盘阈值由 token 6 派生：`m_endTime = 收盘 − 180000`、`m_endTimeAgg = 收盘 − 60000` 毫秒，两个 epoch 由当日零点加出（`Strategies/ExecutionStrategy.cpp:44-47`）；与交易所日历无关。`useDSTShift` 打开时会按 `../data/DSTFile` 调整起止时间（`main/TradeBotUtils.cpp:2568-2596`、`:2664-2667`）。
- 腿合约由 `AddInstrument(baseName)` 按运行日解析（`main/TradeBotUtils.cpp:2098-2106`），B 腿随之赋给 `m_secondStrat->m_instru`（`Strategies/PairwiseArbStrategy.cpp:14`）。具体是哪个月份合约取决于运行日期与 instrument 配置，源码不可证。

### 1.2 模型文件

- 启动解析 `LoadModelFile`（`main/TradeBotUtils.cpp:2065-2380`）逐行 `getline`：
  - `#` 开头的行只处理 `#DEP_STD_DEV`/`#LOOKAHEAD`/`#TRGT_STD_DEV`（`:2160-2162`）与 `#STD`（`:2171-2174`），其它 `#` 行跳过（`:2175-2177`）。
  - 非 `#` 行按 token 数分流：`TokenCount <= 0` 即 `break`（`:2181-2185`）——空行终止解析，其后的键被静默忽略；`> 2` 视为指标/腿定义行（`:2187-2287`）；`<= 2` 进 `ThresholdSet::AddThreshold`（`:2289-2295`）。
- 未知键终止进程：`AddThreshold` 的 else 分支打印 `Unknown Threshold Type` 后 `exit(1)`（`:3255-3260`）。
- 行尾注释改变行类：`MAX_SIZE 100 # note` 有 4 个 token，按指标/腿定义行解析，`AddInstrument("MAX_SIZE")` 在 contractfile 找不到行，tick/lot 仍为 -1，`exit(1)`（`common/Instrument.cpp:51-52`、`:1678-1682`）。
- `SIGUSR2` 重载走 `LoadThresholds`（`main/TradeBotUtils.cpp:2382-2426`）：跳过所有 `#` 行（`:2406-2409`），只解析 ≤2 token 的行（`:2415-2420`），未知键同样 `exit(1)`（`:2419`）——对运行中的进程是致命错误；`#DEP_STD_DEV` 等只在启动时生效。重载不是完整模型替换：删除的键保留旧值；`TVAR_KEY`/`TCACHE_KEY` 不重建通道；多策略下每个策略分支各调一次全量 `LoadThresholds`（`main/main.cpp:169-171`）。
- 键序敏感，两个键带副作用：
  - `SIZE` 同时写 `BEGIN_SIZE`，并在 `BID_SIZE`/`ASK_SIZE` 仍为 0 时取 `SIZE`（`:2767-2774`）。
  - `MAX_SIZE` 算 `SMS_RATIO = int(MAX_SIZE/(SIZE?SIZE:1))`，并在 `BID_MAX_SIZE`/`ASK_MAX_SIZE` 仍为 0 时取 `MAX_SIZE`（`:2779-2787`）。
  - 因此 `ASK_MAX_SIZE 0` 只有写在 `MAX_SIZE` 之后才保持 0；写在前面会被覆盖。完全省略时若当前值为 0 则继承 `MAX_SIZE`，但 SIGUSR2 重载可能保留旧值。
- `MAX_QUOTE_LEVEL` 解析后若大于 A 腿 `m_level` 则抬高它（`:2293-2294`，重载 `:2423-2424`）；指标行也可能先把它抬高（`:2224-2226`）。`m_level` 默认 3（`common/Instrument.cpp:57`）。
- 两腿共用同一份 `ThresholdSet`（`Strategies/ExecutionStrategy.cpp:41`），模型参数对两腿同值。

### 1.3 fee.csv

- 路径硬编码 `/home/hft/tbdata/fee.csv`（`main/TradeBotUtils.cpp:2463`），打不开 `exit(1)`（`:2465-2469`）。备份文件 `/Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/fee.csv` 共 1510 行（含表头），表头为 `exchange,instrument,fee_money_buy,fee_money_sell,fee_volume_buy,fee_volume_sell,multiplier,prevSettle`。
- 按列号取：0 交易所（`exchange`）、1 合约代码（`instrument`，具体合约如 `ag2610`）、2/3 买卖手续费率（`fee_money_buy`/`fee_money_sell`）、4/5 买卖按手费用（`fee_volume_buy`/`fee_volume_sell`）（`:2482-2485`）；索引 6（`multiplier`）及以后不读。
- 表头不跳过：表头行 `Tokens[1]` 为 `"instrument"`，与合约代码前缀不匹配而被 `continue` 跳过（`:2476-2488`）。
- 匹配：对第 1 列与 A 腿 `m_instru->m_instrument` 做前缀比较 `strncmp(..., strlen(Tokens[1]))`（`:2479-2480`），循环无 `break`，**最后一条命中行生效**；全表不命中 `exit(1)`（`:2487-2494`）。
- `Tokenizer` 用 `strtok`，连续逗号吞掉空字段，后续列整体前移（`common/Tokenizer.cpp:4-13`）。
- 只按 A 腿查一次，结果写进 `simConfig`；两条腿的 `ExecutionStrategy` 各自从 `simConfig` 拷同一组费率（`Strategies/ExecutionStrategy.cpp:391-394`），所以 B 腿用 A 腿费率。
- 消费点是 `CalculatePNL()`（`Strategies/ExecutionStrategy.cpp:2126-2152`）与 `GetRealPnl()`（`Strategies/ExtraStrategy.cpp:627-636`）：费率只影响 PnL 与基于 PnL 的告警，不影响报价、对冲与下单价格。

### 1.4 contractfile

- `/home/hft/tbdata/contractfile`（`common/Instrument.cpp:1577`），空格分隔；打不开 `exit(1)`（`:1579-1583`）。备份文件 `/Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/contractfile` 共 26382 行（含表头），表头为 `INSTRUMENT TICKSIZE LOTSIZE EXCHANGE PRICEFACTOR CONTRACTFACTOR`。
- 先 `getline` 跳首行表头（`:1589`）；列：0 base name（`INSTRUMENT`）、1 tickSize（`TICKSIZE`）、2 lotSize（`LOTSIZE`）、3 交易所（`EXCHANGE`）、5 类型（`CONTRACTFACTOR`，值为 `FUTCOM`/`OPTCOM`）（`:1595-1603`）；索引 4（表头 `PRICEFACTOR`）实际是期权行权价间距，只有 `FillOptionStrikeSpread` 读作 `m_strikeSpread`（`:1568`），表头命名与代码语义不符。
- 匹配：`m_exchFlag != '0'` 时 base name 全等，否则前缀相等（`:1594`）；无 `break`，多条命中时最后一条生效（`:1591-1609`）。
- 读到后 tickSize/lotSize 仍为 -1 也 `exit(1)`（`:1678-1682`）。
- 交易所决定 `m_sendInLots`：SFE/INE/DCE/CFFEX/ZCE/GFEX 为 true（`:1617-1618`、`:1665-1670`），SH/SZ 为 false（`:1620-1621`）。乘数 `m_priceMultiplier = (sendInLots ? lotSize : 1) * m_contractFactor / m_priceFactor`（`:428-429`）；期货六所把 `m_priceFactor` 置 1（`:1614-1615`），`m_contractFactor` 默认 1（`:62-63`）。ag 样例 tickSize=1.0、lotSize=15，乘数=15。
- 六个所在权威侧同权：没有交易所白名单，也没有「某所不支持某订单类型」的前置检查。
- tickSize 的消费点：`SLOP × tick`（`Strategies/PairwiseArbStrategy.cpp:805`、`:824`）、`AVG_SPREAD_AWAY × tick`（`:872`）、`FADE_TICKS × tick`（`:1314`、`:1333`）。

### 1.5 daily_init

- 路径 `../data/daily_init.<m_strategyID>`（`Strategies/PairwiseArbStrategy.cpp:24`）；`m_strategyID` 来自命令行 `--strategyID`（`main/main.cpp:702-706`），与 control 的 `m_id` 无关。备份目录 `/Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/` 内有多个 `daily_init.<id>` 样例，`daily_init.92201` 表头为 `StrategyID 2day avgPx m_origbaseName1 m_origbaseName2 ytd1 ytd2`，数据行为 `92201 0 -19.020929 ag_F_4_SFE ag_F_6_SFE 17 -17`。
- **备份文件均为旧格式**：没有 `px1`/`px2`/`max_pnl`/`pnl` 列，当前版本策略用其启动会在构造时 `exit(-1)`；生产实际使用的文件格式以运行时为准。
- 文件缺失 → `exit(-1)`（`:26-33`）；两腿 base name 相同 → `exit(-1)`（`:34-42`）。
- 读取 `LoadMatrix2`（`:170-199`）以数据行首 token（`atoi`）为 map 键，构造函数取 `begin()`（`:44`）：即取 StrategyID 数值最小的数据行，不与当前 `m_strategyID` 比较。
- 必需列两组，缺任一组 `exit(-1)`：`avgPx`/`ytd1`/`2day`/`ytd2`（`:46-58`）、`px1`/`px2`/`max_pnl`/`pnl`（`:64-105`）。
- 列语义：`avgPx` → `avgSpreadRatio_ori` 与 `avgSpreadRatio` 初值（`:47-48`）；`ytd1`/`2day` → A 腿净仓 `ytd1+2day`，`ytd1` 另存历史净仓（`:52-54`）；`ytd2` → B 腿净仓（`:55-56`）；`px1`/`px2` → 两腿成本价（`:69-99`）；`max_pnl`/`pnl` → `m_maxPNL`/`m_pnl`（`:67-68`）。`m_origbaseName1`/`m_origbaseName2` 只写不读（`:1109-1110`）。
- `2day` 的唯一作用是「叠加到 A 腿净仓」；保存时该列恒写 `0`（`:1108`），所以软件自己写出的恢复文件里它永远是 0，非 0 只能由外部写入。
- 保存只在 `HandleSquareoffNow`（`:1066`）：文本覆写 + `DSN` 非空时 `UPDATE tbhft_strategy SET posdetail = ...`（`:1126-1143`）。盘中异常退出不更新恢复文件。

### 1.6 全局配置与命令行开关

- `./config/StrategyConfig.cfg`（`Strategies/ExecutionStrategy.cpp:65`）：`ACCOUNT` → `m_account`，逐字进报单 `AccountID`（`main/CommonClient.cpp:964-965`）；`MAX_POS_SIZE` → `m_maxPosSize`/`m_maxTradedQty`（`:67`、`:70`）；`MAX_ORDERS` → `m_maxOrderCount`（`:68`）；`DSN` → `m_dsn`（`:69`，只用于 daily_init 落库）。
- `MAX_POS_SIZE`/`MAX_ORDERS` 的比较点只在 `CheckSquareoff`（`Strategies/ExecutionStrategy.cpp:2188`），pair 路径不调用该函数（002 #45），因此这两项对 pair 无行为影响。
- `--configFile` 指定的连接器配置另提供 `PRODUCT`/`MONITORSHMKEY`/`MONITORSHMSIZE`（`main/main.cpp:443-455`、`Strategies/ExecutionStrategy.cpp:95-99`）；其中的 `ACCOUNT` 只覆盖外层 `PairwiseArbStrategy::m_account`（`main/main.cpp:1008-1011`），正常两腿报单仍用各自 `StrategyConfig.cfg` 账户，仅 deactive 外层反向单用覆盖值（`Strategies/PairwiseArbStrategy.cpp:471`、`:506`）。
- `StrategyConfig.cfg` 由 `ConfigfileTB` 逐行写入 `m_content[name] = value`，重复键后值覆盖（`common/ConfigfileReader.cpp:39-53`）。
- 连接器的 `EXCHANGES` 按逗号拆分后插入 `INTERESTED_EXCHANGES`，一个进程可挂多所（`hftbase/Connector/include/connectorconfig.h:283-289`）。
- 命令行开关（`main/main.cpp`）：
  - `--controlFile`：只装 `simConfig[0]`，一个进程一个策略（`:638-642`）。
  - `--controlList`：control 列表，可多策略（`:644-658`）；与 `--squareOff` 同用时改读 `../controls/control.squareoff.list` 与 `../models/model.squareoff.list`（`:648-658`）。
  - `--selfBook`（`:474-482`）、`--selfTrade`（`:483-490`）、`--fillReject`（`:490-496`）、`--squareOff`（`:498-504`）：分别打开自建簿、自成交处理、撤单拒补记成交、停机控制；默认全关（`main/include/TradeBotUtils.h:653`、`:654`、`:657`、`:668`）。
  - `--useInvisibleBook`（`:525-531`）：打开 `m_bUseInvisibleBook`，默认 false（`main/include/TradeBotUtils.h:658`），语义见 §3.5。
  - `--strategyID`（`:702-706`）：daily_init 文件名用的策略号。
- `m_currDate` 的来源：`--dateFile` 存在时取日期文件的第一行；否则 Live 模式取系统日历日，其它模式取 `--startDate`（`main/TradeBotUtils.cpp:2598-2648`）。起止时间都直接用同一个 `m_currDate` 拼 epoch（`:2672-2687`），跨午夜不做调整；夜盘必须由调用方传入正确的交易日，否则结束时间会落在过去。
- 运行模式：Live 构造后 `m_Active = false`（`Strategies/ExecutionStrategy.cpp:386-389`），要靠信号放行报价；Sim 模式构造即 true。

### 1.7 运营信号

- 分发在 `main/main.cpp:142-171`，对每个策略逐个处理。`isSymbol` = 该策略 A 腿合约的 `m_instru->m_origbaseName` 出现在 `./config/signal.txt` 的行内（`:110-137`）；文件打不开时 SIGTERM/SIGRTMIN/36 分支直接返回（`:113-120`）。备份文件 `/Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/bin/config/signal.txt` 内容为 `NIFTY_O_C_0_11`、`NIFTY_O_C_0_12`（印度合约，非中国合约，说明该文件是模板/旧文件）。
- 四个分支：
  - `SIGTSTP`，或 `SIGTERM` 且符号命中：置 `m_onExit/m_onCancel/m_onFlat = true` 并 `HandleSquareoff()`（`:142-149`）。
  - `SIGUSR1`，或 `SIGRTMIN` 且符号命中：清三个 flag、`m_Active = true` 并 `HandleSquareON()`（`:150-158`）。
  - `37`，或 `36` 且符号命中：置三个 flag 与 `m_aggFlat = true` 后 `HandleSquareoff()`（`:160-167`）。
  - `SIGUSR2`：`LoadThresholds(simConfig)` 重载模型（`:169-171`），运行期改参数不用重启。
- 运行期只改模型：`SIGUSR2` 重载后 `m_hedge_thres_qty` 不跟着变（构造时算好的副本，`Strategies/PairwiseArbStrategy.cpp:130-131`）。

## 2. 模型键

pair 路径涉及的模型键分三类：参与决策（§2.1）、读入但不影响决策（§2.2）、没有模型入口（§2.3）。两个派生标志 `USE_PERCENT`、`USE_AHEAD_PERCENT` 不是模型键，单独列在 §2.2 以说明来源；`TVAR_KEY`、`TCACHE_KEY` 的读取点在基类 `ExecutionStrategy` 的构造函数里，也一并列出。另有 10 个键 `AddThreshold` 认识、但 pair 路径没有读取点（§2.5）。构造期键 `MAX_PRICE`/`MIN_PRICE`/`AHEAD_SIZE` 在 `ExecutionStrategy` 构造函数里被原地乘 `priceFactor`/`lotSize`（`Strategies/ExecutionStrategy.cpp:60-76`），三个对象共用同一 `ThresholdSet` 会乘三次，SFE `priceFactor=1` 样例不受影响。

### 2.1 参与决策的键（31 个）

| 键 | 权威行为 | 位置 |
|---|---|---|
| `SIZE` | 读入即 `BEGIN_SIZE = SIZE`；`BID_SIZE`/`ASK_SIZE` 为 0 时取它；参与对冲阈值 `max(SIZE,BID_SIZE,ASK_SIZE)` | `main/TradeBotUtils.cpp:2767-2774`、`Strategies/PairwiseArbStrategy.cpp:130-131` |
| `MAX_SIZE` | `SMS_RATIO = int(MAX_SIZE/(SIZE?SIZE:1))`；`BID_MAX_SIZE`/`ASK_MAX_SIZE` 为 0 时取它；非按手数分支的偏斜分母是 `MAX_SIZE × lotSize` | `main/TradeBotUtils.cpp:2779-2787`、`Strategies/PairwiseArbStrategy.cpp:1275` |
| `BID_SIZE` | 买单笔量，再被 `BID_MAX_SIZE − netpos − buyOpenQty` 截断 | `Strategies/PairwiseArbStrategy.cpp:388-390` |
| `ASK_SIZE` | 卖单笔量，再被 `ASK_MAX_SIZE + netpos − sellOpenQty` 截断 | `Strategies/PairwiseArbStrategy.cpp:331-333` |
| `BID_MAX_SIZE` | 净多门 `netpos < BID_MAX_SIZE`；到上限撤该侧全部；偏斜分母 | `Strategies/PairwiseArbStrategy.cpp:355`、`:397-403`、`:1269` |
| `ASK_MAX_SIZE` | 净空门 `−netpos < ASK_MAX_SIZE`；`0` 表示不允许净开空（只有净多才卖，卖量 `ASK_MAX_SIZE + netpos − sellOpenQty`） | `Strategies/PairwiseArbStrategy.cpp:295`、`:340-346`、`:331-333` |
| `BEGIN_PLACE` | 净仓 0 时 bid/ask place 都取它；卖门 `ShortSpread > avg + askPlace`、买门 `LongSpread < avg − bidPlace` | `Strategies/PairwiseArbStrategy.cpp:1283-1289`、`:289`、`:350` |
| `LONG_PLACE` | 净多时 `bidPlace = BEGIN_PLACE + (LONG_PLACE − BEGIN_PLACE) × netpos / maxPos`；净空时参与 `askPlace` | `Strategies/PairwiseArbStrategy.cpp:1292`、`:1301` |
| `SHORT_PLACE` | 净多时 `askPlace = BEGIN_PLACE − (BEGIN_PLACE − SHORT_PLACE) × netpos / maxPos`；净空时参与 `bidPlace` | `Strategies/PairwiseArbStrategy.cpp:1294`、`:1299` |
| `BEGIN_REMOVE` | 净仓 0 时 bid/ask remove 都取它；撤单判据的两端 | `Strategies/PairwiseArbStrategy.cpp:1286-1288`、`:258`、`:269` |
| `LONG_REMOVE` | 净多的 bidRemove、净空的 askRemove 端点 | `Strategies/PairwiseArbStrategy.cpp:1293`、`:1302` |
| `SHORT_REMOVE` | 净多的 askRemove、净空的 bidRemove 端点 | `Strategies/PairwiseArbStrategy.cpp:1295`、`:1300` |
| `MAX_QUOTE_LEVEL` | 报价档位循环上界，不按盘口有效档数夹逼；大于 A 腿 `m_level` 时抬高该腿盘口档数 | `Strategies/PairwiseArbStrategy.cpp:280`、`main/TradeBotUtils.cpp:2293-2294` |
| `SUPPORTING_ORDERS` | 同向在途单门限：`openOrders > SUPPORTING_ORDERS` 停发，转「目标价更优且该价无单则撤最远一单」；该分支只撤单不重发，新单发送在另一分支 | `Strategies/PairwiseArbStrategy.cpp:299-328`、`:357-384`、`:329-335`、`:386-395` |
| `ALPHA` | 只在 A 腿行情上更新 `avgSpreadRatio_ori`；`avgSpreadRatio = ori + tValue` | `Strategies/PairwiseArbStrategy.cpp:885-889` |
| `TVAR_KEY` | `>0` 时建共享内存 `tvar` 通道，行情回调里读 `tValue`，参与 `avgSpreadRatio`；缺省 -1 不建 | `Strategies/ExecutionStrategy.cpp:101-107`、`Strategies/PairwiseArbStrategy.cpp:851-860` |
| `AVG_SPREAD_AWAY` | `abs(currSpread − avgSpread) > tick × 该值` → 置 invalid 并 `HandleSquareoffNow()` | `Strategies/PairwiseArbStrategy.cpp:872-883` |
| `FIX_SIZE` | 深度价累计量：从最优档累加数量，首次 ≥ `FIX_SIZE` 的档价就是深度价 | `Strategies/PairwiseArbStrategy.cpp:1311-1347` |
| `SLOP` | 对冲价 = 对手价 ∓ `(++repeat) × SLOP × tick` | `Strategies/PairwiseArbStrategy.cpp:805`、`:824` |
| `HEDGE_THRES` | 构造时 `hedge_thres_qty = HEDGE_THRES × max(SIZE,BID_SIZE,ASK_SIZE)`；回报路径 `abs(exposure) >= hedge_thres_qty - 1e-9` 即对冲 | `Strategies/PairwiseArbStrategy.cpp:130-131`、`:780` |
| `FADE_TICKS` | 该侧有档但累计不足时取最末有效档 ∓ `FADE_TICKS × tick`；该侧无档则深度价为 0 | `Strategies/PairwiseArbStrategy.cpp:1314`、`:1333` |
| `CROSS` | 模型键 `CROSS` 在 `GetBidPrice`/`GetAskPrice` 的 `level == 0` 分支被读（`:1260`、`:1391`）；被动报价价在四本盘口任一为 0 时已被 `Strategies/PairwiseArbStrategy.cpp:275` 排除，不会进入，但主动价路径（`Hedge`/`Flat`/waiting-stop）以 `level=0` 调用且价格可能算出 0，此时进入该分支并读取 `CROSS`/`CLOSE_CROSS` | `Strategies/ExecutionStrategy.cpp:1260`、`:1391` |
| `CLOSE_CROSS` | 净空方向的交叉阈值：`netpos < 0` 时判据是 `bidCross > place + CLOSE_CROSS`（卖侧对称）；`CLOSE_CROSS` 未被解析时 `CROSS` 会覆盖它（键序敏感，`TBU.cpp:2891-2892`） | `main/TradeBotUtils.cpp:2894`、`Strategies/ExecutionStrategy.cpp:1260`、`:1391` |
| `MAX_CROSS` | 无直接读点，但会**覆盖** `MAX_SHORT_CROSS` 与 `MAX_LONG_CROSS`（键序敏感：`MAX_LONG_CROSS 5` 后跟 `MAX_CROSS 1e9` 会把 5 抹掉） | `main/TradeBotUtils.cpp:2926-2930` |
| `MAX_LONG_CROSS` | 交叉分支的价差上限：`spread <= MAX_LONG_CROSS` | `main/TradeBotUtils.cpp:2957`、`Strategies/ExecutionStrategy.cpp:1260`、`:1391` |
| `MAX_SHORT_CROSS` | 净空方向交叉分支的价差上限：`spread <= MAX_SHORT_CROSS` | `main/TradeBotUtils.cpp:2955`、`Strategies/ExecutionStrategy.cpp:1260`、`:1391` |
| `CROSS_TICKS` | 交叉价的加跳数：`> 0` 时 `price = askPx + CROSS_TICKS × tick`（卖侧为 `bidPx − CROSS_TICKS × tick`），优先于 `CROSS_TARGET` 与 `askPx` | `main/TradeBotUtils.cpp:2901`、`Strategies/ExecutionStrategy.cpp:1265`、`:1396` |
| `CROSS_TARGET` | `== 1` 时交叉价取 `targetPrice` 取整到 tick：买侧 `(int)(target/tick)×tick`（向零截断）、卖侧 `ceil(target/tick)×tick`，**不对称** | `main/TradeBotUtils.cpp:2899`、`Strategies/ExecutionStrategy.cpp:1267`、`:1398` |
| `IMPROVE` | 让一 tick 分支的阈值：`bidImprove > place + IMPROVE` 时进改进分支，要求该价位在簿且 `quantAhead > 0`（无「不在簿上」的放行） | `main/TradeBotUtils.cpp:2880`、`Strategies/ExecutionStrategy.cpp:1297`、`:1428` |
| `CLOSE_IMPROVE` | 净空方向的让价系数：`netpos < 0` 且 `CLOSE_IMPROVE ∈ (0,1]` 时按 `spread × CLOSE_IMPROVE / 2` 计算让价 tick 数，要求 `ticks >= 1`；该分支允许「价位不在簿上」 | `main/TradeBotUtils.cpp:2905`、`Strategies/ExecutionStrategy.cpp:1276-1278`、`:1407-1409` |
| `CLOSE_PNL` | 让价分支是否用双参 `CalculatePNL` 判盈亏：为真时判，为假时直接放行。解析是 `if (atoi(value) == 0) CLOSE_PNL = false;`，默认 `true`，所以 `CLOSE_PNL 1` 是 no-op | `main/TradeBotUtils.cpp:2813`、`Strategies/ExecutionStrategy.cpp:1281`、`:1412` |

### 2.2 读入但不参与决策的键（10 个）

| 键 | 权威行为 | 位置 |
|---|---|---|
| `PRICE_RATIO` | 只出现在 B 腿成交日志的 spread 计算，不参与下单、数量与 PnL | `Strategies/PairwiseArbStrategy.cpp:434`、`:439` |
| `BEGIN_SIZE` | 被 `SIZE` 写入，只进 `m_tholdBeginPos`，主链不再读 | `Strategies/PairwiseArbStrategy.cpp:1270`、`:1276` |
| `QUOTE_MAX_QTY` | 只在基类 `SendBidOrder`/`SendAskOrder` 读；pair 走 2 号报单变体 | `Strategies/ExecutionStrategy.cpp:1334`、`:1464` |
| `PERCENT_SIZE` | 置 `USE_PERCENT = true`；只有 1 号报单变体据此算量 | `main/TradeBotUtils.cpp:2833-2837` |
| `USE_PERCENT`（派生） | 不是模型键，由 `PERCENT_SIZE` 置位；读点在 1 号报单变体（算量）与 `ExtraStrategy::MDCallBack`（只更新无人消费的 `m_avgQty`） | `Strategies/ExtraStrategy.cpp:44`、`:97`、`:516-530` |
| `PERCENT_LEVEL` | 只在 `USE_PERCENT` 打开时参与 `m_avgQty` 估算，后者无人消费 | `Strategies/ExtraStrategy.cpp:516-530` |
| `AHEAD_PERCENT` | 置 `USE_AHEAD_PERCENT = true`，驱动 `SetQuantAhead`；该函数在 CTP 帧上不可达（002 #14） | `main/TradeBotUtils.cpp:2932-2936` |
| `USE_AHEAD_PERCENT`（派生） | 不是模型键，由 `AHEAD_PERCENT` 置位；读点是 `ExtraStrategy::MDCallBack` 里的 `SetQuantAhead`，该函数在 CTP 帧上不可达（002 #14） | `Strategies/ExtraStrategy.cpp:513-514`、`main/TradeBotUtils.cpp:2932-2936` |
| `TCACHE_KEY` | 只决定是否建 tcache，写缓存在 `SendTCacheLeg1Pos`，不影响决策（002 #36） | `Strategies/ExecutionStrategy.cpp:110-115`、`Strategies/PairwiseArbStrategy.cpp:1243` |
| `MAX_DRAWN_DOWN` | `maxPNL − netPNL ≥ 该值` 只写日志 + 监控告警，不改状态；`<=0` 都关闭 | `Strategies/PairwiseArbStrategy.cpp:1427-1437` |

### 2.3 没有模型入口的键（2 个）

| 键 | 权威行为 | 位置 |
|---|---|---|
| `AGGFLAT_BOOKSIZE` / `AGGFLAT_BOOKFRAC` | `AddThreshold` 没有分支，模型里出现即 `Unknown Threshold Type` + `exit(1)`；唯一读取点在 `ExtraStrategy::HandleSquareoff(Instrument*)`，pair 路径不调用该重载 | `main/TradeBotUtils.cpp:3255-3260`、`Strategies/ExtraStrategy.cpp:564-566` |

### 2.4 派生关系与键序副作用

- `USE_PERCENT`、`USE_AHEAD_PERCENT` 是派生标志，不是模型键，只由 `PERCENT_SIZE`、`AHEAD_PERCENT` 置位。
- `SIZE` → `BEGIN_SIZE`，并给 `BID_SIZE`/`ASK_SIZE` 兜底；`MAX_SIZE` → `SMS_RATIO`，并给 `BID_MAX_SIZE`/`ASK_MAX_SIZE` 兜底。两个兜底都只看「当前是否仍为 0」，所以同一份文件的键顺序会改变结果。
- `MAX_QUOTE_LEVEL` 除了做循环上界，还会抬高 A 腿的盘口档数；指标行的档位（`indicator->level`）也可能先抬高它。
- `TVAR_KEY` 只决定是否建共享内存通道（`Strategies/ExecutionStrategy.cpp:101-107`），真正的价差偏移是运行时从共享内存读到的 `tValue`（`Strategies/PairwiseArbStrategy.cpp:851-860`）；不配置时 `tValue` 恒 0（`Strategies/include/PairwiseArbStrategy.h:76`）。

### 2.5 解析但不读的其它 10 个键

`AddThreshold` 接受、pair 路径没有读取点的 10 个键：`UPNL_LOSS`、`STOP_LOSS`、`MAX_LOSS`、`PIL_FACTOR`、`OPP_QTY`、`MIN_TRADE_TICK`、`DELTA_HEDGE_THRES`、`DELTA_REMOVE_THRES`、`HEDGE_SIZE_RATIO`、`MAX_ORDERS`（模型键）。前三者只在本路径不可达的 `CheckSquareoff` 里比较（`Strategies/ExecutionStrategy.cpp:2188`、`:2306`；002 #45）；`HEDGE_SIZE_RATIO` 只在 ETF 变体读（`Strategies/PairwiseArbETFStrategy.cpp:120`），基础 Pairwise 用 `Exposure()`；模型键 `MAX_ORDERS` 只有 `EquityQuotingStrategy` 读（`Strategies/EquityQuotingStrategy.cpp:100/155`），与 `StrategyConfig.cfg` 的 `MAX_ORDERS` 不同。

### 2.6 缺省值

模型缺键时的取值（`main/include/TradeBotUtils.h` 的构造期赋值，除最后一行）：

| 键 | 缺省值 | 位置 |
|---|---|---|
| `MAX_QUOTE_LEVEL` | 3 | `main/include/TradeBotUtils.h:295` |
| `SUPPORTING_ORDERS` | 0 | `:300` |
| `AVG_SPREAD_AWAY` | 20 | `:316` |
| `SLOP` | 1 | `:508` |
| `FIX_SIZE` | 1 | `:320`、`:518` |
| `HEDGE_THRES` | 0（double） | `:497` |
| `FADE_TICKS` | 1.0 | `:534` |
| `MAX_DRAWN_DOWN` | -1（关闭） | `:521` |
| `TVAR_KEY` / `TCACHE_KEY` | -1（不建通道） | `:318-319` |
| `PERCENT_LEVEL` | 1 | `:270` |
| `AHEAD_PERCENT` | 100（同时 `USE_AHEAD_PERCENT = false`） | `:245`、`:255` |
| `CROSS` / `IMPROVE` | 1e9 | `:279`、`:282` |
| `CLOSE_CROSS` | 1e11 | `:278` |
| `MAX_CROSS` / `MAX_LONG_CROSS` / `MAX_SHORT_CROSS` | 1e9 | `:286-288` |
| `CROSS_TARGET` / `CROSS_TICKS` | 0 | `:280-281` |
| `CLOSE_IMPROVE` | -1 | `:290` |
| `CLOSE_PNL` | true | `:250` |
| `BEGIN_PLACE`、`LONG_PLACE`、`SHORT_PLACE`、`BEGIN_REMOVE`、`LONG_REMOVE`、`SHORT_REMOVE`、`ALPHA` | 0 | 无显式初值，靠 `simConfig` 是全局数组的静态零初始化（`main/main.cpp:80`）；`ALPHA = 0` 时 EMA 不更新 |

默认值下主动价的 0 价交叉/改进分支不命中：交叉判据需要 `bidCross > place + CROSS`（或对应的 `CLOSE_CROSS`），改进判据需要 `bidImprove > place + IMPROVE`，默认阈值都远大于正常价差；`CLOSE_IMPROVE = -1` 也过不了 `> 0`（分支条件见 §2.1）。

## 3. 语义

### 3.1 价差基准与深度价

- 价差：`currSpreadRatio = mid(A) − mid(B)`（`Strategies/PairwiseArbStrategy.cpp:868`），`expectedRatio` 同值，只用于日志（`:869`）。
- 深度价 `calculate_vwap_px()`（`:1307-1352`）从 B 腿盘口按档累加数量：累计量首次 ≥ `FIX_SIZE` 的档价作为 `vwap_bid`/`vwap_ask`（`:1315-1321`、`:1334-1340`）；该侧有档但累计不足时取最末有效档 ∓ `FADE_TICKS × tick`（`:1314`、`:1333`）；该侧无档则置 0（`:1327`、`:1346`）。名字叫 vwap，实际不是加权均价。
- 每个报价周期算一次（`:245`）；另外每 1 秒的行情日志分支里再算一次（`:899`）。
- 平均价差只在 A 腿行情上更新：`avgSpreadRatio_ori = (1−ALPHA)×ori + ALPHA×curr`，`avgSpreadRatio = ori + tValue`（`:885-889`）。不是每条 A 腿行情都更新：脏数据过滤（`:842-849`）与 `AVG_SPREAD_AWAY` 分支（`:872-883`）会提前返回。与墙钟无关，半衰期按 A 腿行情条数算，精确为 `ln(0.5)/ln(1-ALPHA)`。
- 报价前置门：两腿任一 `bidPx[0]`/`askPx[0]` 为 0 时本轮在撤单判据之后 `return`、不发新报价（`:275-276`）；行情回调另有脏数据过滤（`:842-849`）。深度价被置 0 会让撤单判据退化：买侧 `price − 0 > avg − bidRemove` 几乎必成立，卖侧 `price − 0 < avg + askRemove` 几乎必不成立。

### 3.2 报价：档位与放置

- 档位循环 `level < MAX_QUOTE_LEVEL`（`:280`），不按有效档数夹逼；`LongSpreadRatio1 = bidPx[level] − vwap_bid`、`ShortSpreadRatio1 = askPx[level] − vwap_ask`（`:283-285`）。
- 卖门 `ShortSpreadRatio1 > avgSpreadRatio + askPlace`（`:289`），买门 `LongSpreadRatio1 < avgSpreadRatio − bidPlace`（`:350`）。
- 净仓门：卖要求 `−netpos < ASK_MAX_SIZE`（`:295`），买要求 `netpos < BID_MAX_SIZE`（`:355`）；到上限时撤该侧全部（`:340-346`、`:397-403`）。
- 笔量：`ask_qty = min(ASK_SIZE, ASK_MAX_SIZE + netpos − sellOpenQty)`（`:331-333`）、`bid_qty = min(BID_SIZE, BID_MAX_SIZE − netpos − buyOpenQty)`（`:388-390`）；结果 `<= 0` 不发。
- 同向在途：`openOrders > SUPPORTING_ORDERS` 或量已到上限时不新发；若目标价在该侧簿上无单且优于最远一单（卖比最高卖价低、买比最低买价高），撤最远一单（`:299-328`、`:357-384`）；新单发送在另一分支（`:329-335`、`:386-395`）。因此 A 腿被动报价同向最多同时挂 `SUPPORTING_ORDERS + 1` 张；B 腿对冲单另有硬编码在途上限 2（`:802`、`:820`）。
- 被动报价的订单类型是 `STANDARD`（即 `DAY`），不是 `CROSS`；档位价直接取 A 腿同档（`GetBidPrice_first`/`GetAskPrice_first`，`:1160-1198`），除 §3.5 的让价分支外不改价。

### 3.3 撤单与在途单

- 每轮报价先无条件撤两腿所有 `CROSS`/`MATCH` 未成交单（`:228-243`），再算深度价（`:245`）。该动作针对的是以 `CROSS`/`MATCH` 类型发出的未成交单。
- 价差越过 remove 阈值即撤：买 `price − vwap_bid > avg − bidRemove`（`:253-263`）、卖 `price − vwap_ask < avg + askRemove`（`:266-274`），且只对状态 `NEW_CONFIRM`/`MODIFY_CONFIRM`/`MODIFY_REJECT` 的单生效。撤单与放置都在「四个插值后的阈值任一为 -1 就整轮跳过」的门内（`:248-252`）。
- 撤单走腿的 `SendCancelOrder(Instrument*, orderID)`（`Strategies/ExtraStrategy.cpp:403`）：没有 CROSS 早退，也不读撤单退避；状态门只要求 `NEW_CONFIRM`/`MODIFY_CONFIRM`/`MODIFY_REJECT`（`:426-430`）。
- 在途单计数：提交即 `m_*OpenOrders++`、`m_*OpenQty += qty`（`Strategies/ExtraStrategy.cpp:215-225`），成交、撤单确认、新单拒单均即时扣减（`Strategies/ExecutionStrategy.cpp:1817/1824`、`:1933/1948`、`:2018/2039`），`RemoveOrder` 只减张数（`:1183/1193`）。因此「open」= 已提交未终结，包含尚未收到确认的单。
- 撤单被拒：写退避三字段（`Strategies/ExecutionStrategy.cpp:1876-1878`）；`response->Quantity == 0` 且 `m_fillOnCxlReject` 为真时按成交入账（`:1880-1887`）。该开关默认 false（`main/include/TradeBotUtils.h:668`），只能由 `fillReject 1` 打开（`main/main.cpp:490-496`）。

### 3.4 库存偏斜与分母分支

- `SetThresholds`（`:1260-1304`）先取四个 place/remove 端点与量，再定分母 `m_tholdMaxPos`：两腿都 `m_sendInLots` 时 `max(BID_MAX_SIZE, ASK_MAX_SIZE)`（`:1266-1271`），否则 `MAX_SIZE × lotSize`（`:1273-1277`）。
- 净仓 0：bid/ask place 都取 `BEGIN_PLACE`、remove 都取 `BEGIN_REMOVE`（`:1283-1289`）。
- 净多：`bidPlace = BEGIN_PLACE + (LONG_PLACE − BEGIN_PLACE) × netpos / maxPos`、`askPlace = BEGIN_PLACE − (BEGIN_PLACE − SHORT_PLACE) × netpos / maxPos`，remove 同构（`:1290-1296`）。
- 净空：把 `SHORT_PLACE`/`LONG_PLACE` 的角色对调（`:1297-1303`）。
- 中国期货六所都是 `sendInLots`（§1.4），所以非手数分支在对照范围内不可达。

### 3.5 盘前量让价

- 开关 `m_bUseInvisibleBook`，默认 false（`main/include/TradeBotUtils.h:658`），由 `--useInvisibleBook` 打开（`main/main.cpp:525-531`）。
- 打开后 `GetBidPrice_first`/`GetAskPrice_first` 在 `level != 0` 且本档与上一档之间有空隙时，可能把报价上抬/下压一个 tick（`:1164-1177`、`:1184-1197`）：
  - 买：`bidPx[level] < bidPx[level−1] − tick`，且 `bidPx[level] − B.bidPx[0] + tick <= avgSpreadRatio − BEGIN_PLACE`，且该价位已有自己的买单、其 `m_quantAhead > lotSize` → `price = bidPx[level] + tick`。
  - 卖：`askPx[level] > askPx[level−1] + tick`，且 `askPx[level] − B.askPx[0] − tick >= avgSpreadRatio + BEGIN_PLACE`，且该价位已有自己的卖单、`m_quantAhead > lotSize` → `price = askPx[level] − tick`。
- 判据用的是未偏斜的 `BEGIN_PLACE` 与当前 `avgSpreadRatio`（含 `tValue`），不是插值后的 place。
- `m_quantAhead` 在提交时按目标档位量初始化（`Strategies/ExtraStrategy.cpp:249`），在新单确认时按当前盘口同价档位重算（`Strategies/ExecutionStrategy.cpp:994-1027`）；CTP 快照帧不产生增删改，所以之后不再更新（002 #14）。
- 开关关闭时两个函数只把档价原样赋回（`:1162`、`:1182`），等价于没有调用。

### 3.6 对冲

- 两条触发路径：
  - 报价尾：本轮报价循环走完（四个阈值非 -1 且两腿 best 非 0）执行 `m_agg_repeat = 0; Hedge();`（`:407-408`）。不看阈值、不看 10ms、不看 flow-control。
  - 回报路径：`m_Active && !m_wating_stop` 时由 `ShouldHedge` 门控（`:631-638`）：先过 flow-control 时间门（`:749-753`）；A 腿订单全成（`status == TRADED`）直接触发（`:758-767`）；否则 B 腿 `Response_Type == 7`（`CANCEL_CONFIRM`，与 `CANCEL_ORDER_REJECT` 同值，002 #18）或任一腿成交（`:768-774`）时，`abs(Exposure()) >= m_hedge_thres_qty - 1e-9`（`:780`）或（敞口 ≠ 0 且距 `m_lastTradeTime` ≥ 10ms）（`:786`）才触发。
- `Hedge()`（`:797-838`）：`exposure > 0` 且 B 腿卖在途 < 2 → 以 `B.bidPx[0] − (++m_agg_repeat) × SLOP × B.tick` 卖 `exposure`；`exposure < 0` 且买在途 < 2 → `B.askPx[0] + (++m_agg_repeat) × SLOP × tick` 买 `−exposure`；同向在途 ≥ 2 不发（`:802`、`:820`）。调用 `Send*Order2` 后无论返回真假都把 `m_lastTradeTime` 更新为当前时间（`:805-809`、`:823-827`），同价拒发也刷新。
- `m_lastTradeTime` 初值 `UINT64_MAX`（`:19`）；A 腿成交且（换了订单号 或 该单全成）时重写（`:575-582`）。
- `m_agg_repeat` 在报价尾归零（`:407`），信号恢复时置 1（`:1024`）；一个报价周期内每发一张对冲单加 1。
- 成交方式：对冲单以 `CROSS` 发出，`CommonClient::SendNewOrder` 把 `CROSS` 映射成 `Duration = FAK`、其余 `DAY`（`main/CommonClient.cpp:998-1001`）——立即成交否则撤销，不挂单。
- 数量：`Exposure() = A.net + B.net − B.sellOpenQty + B.buyOpenQty`（`:641-646`），对冲量直接取 `Exposure()`，两腿 1:1；`PRICE_RATIO`、`LEG1_MULTI`、`LEG2_MULTI` 不参与数量。
- 阈值 `m_hedge_thres_qty` 构造时算一次（`:130-131`），`SIGUSR2` 重载模型后不跟着变。

### 3.7 拒单上限与超限动作

- 常量 `REJECT_LIMIT 200`（`Strategies/ExecutionStrategy.cpp:19`）。
- 每条腿各自维护 `m_rejectCount`，语义是「两次成功回报之间的连续拒单数」：
  - 清零：`NEW_ORDER_CONFIRM`（`:997`）、`MODIFY_ORDER_CONFIRM`（`:1034`）、`CANCEL_ORDER_CONFIRM`（`:1039`）、`TRADE_CONFIRM`（`:1061`）。
  - 累加：`ORS_REJECT`/`RMS_REJECT`/`SIM_REJECT`（`:1075`）；若该单状态不在 `CANCEL_ORDER`/`TRADED`/`MODIFY_ORDER`，代码继续落进 `NEW_ORDER_FREEZE`/`ORDER_ERROR` 分支再加一次（`:1104-1108`），所以普通新单被拒一次计 +2。`MODIFY_ORDER_REJECT` +1（`:1120`）、`CANCEL_ORDER_REJECT` +1（`:1128`）。
  - 自减：每条回报末尾，`ErrorCode` 为 `E_RMS_ORDER_FREQUENCY_LIMIT_BREACHED`（100107）或 `E_RMS_UNEXPECTED_ORDERID`（100104）时减 1（`:1157-1160`）；`WIN32` 下另有「Per Sec」文本再减 1（`:1109-1114`，Linux 不编译）。`79`/`100052`/`100065` 属流控但不自减。
- 合计：每次活跃回报处理末尾 `m_rejectCount = 两腿之和`（`Strategies/PairwiseArbStrategy.cpp:616`），比较用合计值。
- 执行点在 `ExecutionStrategy::SetTargetValue`（Pairwise 未重写）：
  - `> REJECT_LIMIT − 100`（即 > 100）且 `!m_onFlat && m_Active` → 只 `SendAlert` + 日志（`:441-445`），每次调用都重复告警。
  - `> 200` → 置 `m_onCancel`/`m_onFlat = true`、`m_Active = false` 并告警（`:483-490`）；本轮 `SendOrder()` 已经先执行过（`:480` 在 `:483` 之前）。
- 超限之后：`SetTargetValue` 不再调 `SendOrder`；回报改走 `ORSCallBackDeactive`——新到的下单确认立即撤（`Strategies/PairwiseArbStrategy.cpp:498-509`），新到的成交按 `SLOP` 反向 `CROSS` 平掉（`:448-474`）。**不主动撤存量挂单，也不主动平存量持仓**；`m_onFlat` 会在下一次行情回调被两腿状态覆盖（`:861`）。
- 恢复：`SIGUSR1` 置回 `m_Active = true`（`main/main.cpp:150-158`），但不清 `m_rejectCount`（`Strategies/PairwiseArbStrategy.cpp:1021-1034`），下一次 `SetTargetValue` 会先发一轮单再用旧值重新停牌。恢复后若先收到成功回报，腿计数清零并由 Pair 重算（`Strategies/PairwiseArbStrategy.cpp:616`），可避免立即重新停牌。
- 腿 B 的流控判定见 §3.9；流控错误码在回报末尾自减，非流控拒单不会。

### 3.8 退出与收盘

- 信号退出 `HandleSquareoff`（`:1036-1049`）：`Exposure() == 0 && !HasUnTradedOrder()` → 直接 `HandleSquareoffNow()`；否则 `m_wating_stop = true` 并全撤。
- waiting_stop 期间：`SendOrder` 只在敞口为 0 时收尾、不发新报价（`:207-214`）；成交回报触发的处理用 B 腿 `CROSS` 把敞口补到 0，归零即收尾（`:529-566`）；另有 leg A `CANCEL_ORDER_CONFIRM` 且敞口为 0 的独立收尾出口（`:533-543`）；`ShouldHedge`/`ShouldFlat` 被 `m_Active && !m_wating_stop` 挡掉（`:631`）。
- `HandleSquareoffNow`（`:1051-1068`）：置两腿三 flag、撤两腿全部挂单、`m_Active = false`、`m_wating_stop = false`、`SaveMatrix2`、上报状态。**不平仓**。
- 价差偏离：`abs(currSpread − avgSpread) > tick × AVG_SPREAD_AWAY` → 置 `is_valid_mkdata = false`，active 时 `HandleSquareoffNow()` 并发告警，然后 `return`（不更新 EMA、不推收盘检查）（`:872-883`）。这是策略退出，不是暂停。
- 收盘窗口只在 A 腿行情回调尾部推进（`:915-916`）：
  - 收盘前 3 分钟 `EndTimeEpoch`（`:982-1019`）：门 `now >= m_endTimeEpoch && !m_onExit`。有挂单：无在途则全撤，有在途则等下一轮。无挂单：净仓 0 → `HandleSquareoffNow()`；净仓非 0 → `m_Active = false`（不发单、不平仓），用函数内 `static` 计数到第 11 次调用（`++cnt > 10`，不复位）才 `HandleSquareoffNow()` + 告警。
  - 收盘前 1 分钟 `EndTimeAggEpich`（`:963-980`）：门含 `m_aggFlat` 与 `!m_Active`，只在策略到点仍 active 时执行；置三个 flag 与 `m_aggFlat` 后 `HandleSquareoffNow()`。名字叫 aggressive flat，但只撤单、置 deactive、存恢复文件，不下平仓单。
  - 因此收盘不保证平仓，持仓留给次日从 daily_init 读回。
- `HandleSquareON`（`:1021-1034`）：基类限定调用只上报状态；`m_agg_repeat = 1`；清两腿三个 flag。

### 3.9 flow-control

- 判定 `IsFlowControl`（`:733-739`）：`79`、`E_ORS_ExchangeConnectionSendError`（100065）、`E_ORS_InsertOrderTooFast`（100052）、`E_RMS_ORDER_FREQUENCY_LIMIT_BREACHED`（100107）。
- 收到任意带流控错误码的回报即记时间戳（`:624-629`）。
- 门：`ShouldFlat` 与 `ShouldHedge` 开头都是 `now < m_last_flow_control_time + NANOS_PER_SEC` → 本次返回 false（`:697-701`、`:749-753`）。`m_last_flow_control_time` 是 `int`（`Strategies/include/PairwiseArbStrategy.h:109`），`getcurtime()` 的纳秒值截断后存入；与 `NANOS_PER_SEC`（`Strategies/include/ExecutionStrategy.h:19`）相加在 `int` 上可能溢出为负，再转成无符号比较——这个门要么恒不成立，要么长期抑制回调路径的对冲与 `Flat`，直到下一次流控回报改写。报价尾的 `Hedge()` 不经过此门。
- `ShouldFlat`（`:689-712`）：B 腿出现非流控的 `ORDER_ERROR`/`ORS_REJECT`/`RMS_REJECT`/`ORDERS_PER_DAY_LIMIT_REJECT` → `Flat()` 用 A 腿 `CROSS` 把敞口反向平掉（`:648-687`）；敞口为负时把负数当数量传给买腿报单函数，因 `qty > 0` 不成立而不发单，只打日志与告警。
- `ORDERS_PER_DAY_LIMIT_REJECT` 另在腿的回报处理里直接 `exit(1)`（`Strategies/ExecutionStrategy.cpp:1138-1143`）。

### 3.10 恢复文件与 pnl 列

- `SaveMatrix2`（`:1095-1145`）：`../data/daily_init.<m_strategyID>` 文本覆写；表头 `StrategyID 2day avgPx m_origbaseName1 m_origbaseName2 ytd1 ytd2`，成功读到过 `px1`/`px2`/`max_pnl`/`pnl` 时（`m_test_pnl = true`，`:66`）再加这四列（`:1102-1104`）。正常路径 `m_test_pnl` 恒真。
- 数据行：`2day` 恒 `0`、`avgPx` 写 `avgSpreadRatio_ori`，两者在同一行（`:1108`）；两腿 base name（`:1109-1110`）、两腿净仓（`:1111-1112`）；两腿成本价按净仓方向取 buy/sell（`:1115-1116`）；`max_pnl = m_maxPNL`、`pnl = m_pnl + GetRealPnl(A) + GetRealPnl(B)`（`:1117-1118`）。
- `GetRealPnl`（`Strategies/ExtraStrategy.cpp:627-636`）：`m_netpos == 0` 返回 0；否则 `qty = netpos > 0 ? sellQty : buyQty`，返回 `m_realisedPNL + qty × (sellPrice − buyPrice) × multiplier − 手续费`。即当前周期里已平掉的部分（含部分平仓）立即计入。
- 保存时机只有 `HandleSquareoffNow`（`:1066`）；`DSN` 非空时再 `UPDATE tbhft_strategy`（`:1126-1143`）。文件打不开时整个写入块被跳过，无退出无告警；`DSN` 为空时不执行 SQL。
- 审计面：状态变化只进 `TBLOG`、监控共享内存（`SendMonitor*`）、daily_init 文件与 DB 行；`TCACHE_KEY>0` 时另有 TCache 共享内存仓位写入（`Strategies/PairwiseArbStrategy.cpp:1243-1258`）；没有结构化事件流。

### 3.11 回撤告警

- `m_netPNL = m_pnl + 两腿 m_netPNL`（`:1424`），在两腿成交回报与行情回调里都会重算（`:622`、`:866`）。
- `MAX_DRAWN_DOWN > 0 && m_maxPNL − m_netPNL >= MAX_DRAWN_DOWN` → 只写日志 + 监控告警（`:1427-1437`），不改状态、不撤单、不平仓；随后把峰值刷新为较高者（`:1438-1441`）。
- 默认 -1（`main/include/TradeBotUtils.h:521`），条件不成立。每次 `UpdateNetPnl` 调用都会重新判一次，没有任何去重。
