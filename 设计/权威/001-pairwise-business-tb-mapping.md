# 001 Pairwise 业务表与 tb_origin 映射（v4）

- 状态：current
- 日期：2026-12-09
- 基准路径：`/Volumes/DevDisk/git/quantlink-legacy/company/tb_origin/tbsrc`（只读）；本文所有 `file:line` 均相对该目录
- 用途：Pairwise 业务表 ↔ tb_origin 映射，配置语义的唯一 owner——回答「业务上这个参数，代码实际怎么用它」

## 1. 结论

`tb_origin` 没有集中式的业务表。Pairwise 的参数分布在 7 类输入文件 + 代码：

| 输入 | 提供什么 | 读取点 |
|---|---|---|
| control 文件 | A/B 腿 base name、模型文件路径、执行标签、起止时间 | `main/TradeBotUtils.cpp:1902-1947` |
| model 文件 | 价差阈值、报价量、仓位上限、风控、EMA/深度参数（>2 token 的行是指标定义） | 启动 `main/TradeBotUtils.cpp:2065-2380`；SIGUSR2 重载 `:2382-2426` → `ThresholdSet::AddThreshold`（`:2765` 起） |
| `config/StrategyConfig.cfg` | `ACCOUNT`、`MAX_POS_SIZE`、`MAX_ORDERS`、`DSN` | `Strategies/ExecutionStrategy.cpp:65-70` |
| 启动参数 `--configFile` 指定的连接器配置 | `PRODUCT`、`MONITORSHMKEY`、`MONITORSHMSIZE` | `main/main.cpp:443-455` 加载；`Strategies/ExecutionStrategy.cpp:95-98` 读取 |
| `contractfile` | tickSize、lotSize、交易所 | `common/Instrument.cpp:1574-1609` |
| `fee.csv` | 买卖费率、按手费用 | `main/TradeBotUtils.cpp:2460-2495` |
| `daily_init.<strategyID>` | 平均价差、两腿净仓、成本价、PnL | `Strategies/PairwiseArbStrategy.cpp:24-105` |

代码侧硬编码的有：保护腿对冲触发与价格、拒单上限、收盘前撤单、停止信号处理。

三条最容易误读的语义，都由代码决定，不由配置文件决定：

1. `ASK_MAX_SIZE = 0` 不是「ask 禁用」，而是「腿一不允许净开空，只能卖出已有净多」（§4）。
2. `UPNL_LOSS / STOP_LOSS / MAX_LOSS` 在基础 `PairwiseArbStrategy` 主链上不执行（§5.2）。
3. 模型键 `CROSS` 与对冲单的成交方式无关。`CROSS` 在代码里是订单命中类型 `OrderHitType`，`main/CommonClient.cpp:1005-1008` 把它映射成 `FAK`；模型键 `CROSS` 在基础 Pairwise 链路上参与定价：只在 `Strategies/ExecutionStrategy.cpp:1260/1391` 的 `GetBidPrice/GetAskPrice` level 0 分支被读，被动报价价在 `level=0` 时已被 `Strategies/PairwiseArbStrategy.cpp:275` 排除为 0 不会进入，但主动价路径（`Hedge`/`Flat`/waiting-stop 补敞口）以 `level=0` 调用且价格可能算出 0，此时进入该分支并读取 `CROSS`/`CLOSE_CROSS`。基础 Pairwise 的被动价由 `GetBidPrice_first/GetAskPrice_first` 定。

`ACCOUNT` 是 tb 侧执行标签：它被逐字写进报单的 `AccountID` 字段（`main/CommonClient.cpp:964-965`），不是 CTP 账户。CTP 账户、BrokerID/InvestorID、RMS、账户持仓都在 ORS 侧；TradeBot 不读账户持仓与资金。

## 2. 源码树里的实际样例

以下文件都在 tbsrc 树内，可直接核对。生产实际用哪套 control/model 由启动参数 `--controlFile` 决定，源码不可证；`config/StrategyConfig.cfg` 固定从进程工作目录的 `./config/` 取（§3.3），`--configFile` 是另一份连接器配置。

### 2.1 control

```text
controls/day/control.TB_PAIR_STRAT.92201
ag_F_6_SFE /home/hft/TB.ax3.SFE/bin/models/model.ag2506.ag2508.par.txt.92201 SFE 16 TB_PAIR_STRAT 0100 0700 ag_F_8_SFE
```

```text
controls/night/control.TB_PAIR_STRAT.92201
ag_F_6_SFE /home/hft/TB.ax3.SFE/bin/models/model.ag2506.ag2508.par.txt.92201 SFE 16 TB_PAIR_STRAT 1300 1830 ag_F_8_SFE
```

两行只差 token 5、6（时段）。token 0 是 A 腿 base name `ag_F_6_SFE`，token 7 是 B 腿 `ag_F_8_SFE`；token 3 是 control 内的策略标签 `m_id`（`16`），**不是** daily_init 文件名用的 strategyID（§3.1）。

### 2.2 model

```text
models/model.ag2506.ag2508.par.txt.92201
ag_F_6_SFE FUTCOM Dependant 0 MID_PX
ag_F_8_SFE FUTCOM Dependant 0 MID_PX
MAX_QUOTE_LEVEL 3   SIZE 3   MAX_SIZE 60
BID_SIZE 3   BID_MAX_SIZE 60   ASK_SIZE 3   ASK_MAX_SIZE 0
BEGIN_PLACE 4.5   LONG_PLACE 9.0   SHORT_PLACE 2.0
BEGIN_REMOVE 2.5  LONG_REMOVE 7.5  SHORT_REMOVE 0.5
CROSS 2   SUPPORTING_ORDERS 2
UPNL_LOSS 100000  STOP_LOSS 100000  MAX_LOSS 100000
PIL_FACTOR 0   OPP_QTY 1000   PRICE_RATIO 1
HEDGE_THRES 0.5   HEDGE_SIZE_RATIO 1
ALPHA 0.0000240672   AVG_SPREAD_AWAY 20
MAX_DRAWN_DOWN 100000   FIX_SIZE 10   SLOP 1
```

（原文件一行一个键；此处仅为压缩排版。）前两行 token 数 >2，会被当成指标/腿定义行处理，不进入阈值解析（§3.2）。

### 2.3 全局配置

```text
config/StrategyConfig.cfg
ACCOUNT=OWN
MAX_POS_SIZE=1000
MAX_ORDERS=5000
```

该文件还含日志/DSN 等键，本文不复制凭据。

### 2.4 fee.csv / contractfile / daily_init

这三个数据文件不在 tbsrc 源码树内，代码硬编码的运行时路径分别是 `/home/hft/tbdata/fee.csv`、`/home/hft/tbdata/contractfile`、`../data/daily_init.<strategyID>`。本地备份位于 `/Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/`，可直接核对格式与样例取值；生产实际取值以运行时文件为准。列语义见 §3.4–§3.6。

## 3. 输入文件的格式与读取语义

### 3.1 control

`LoadControlFile` 只读第一行（`main/TradeBotUtils.cpp:1916`），空格分词，token 数 < 7 直接 `exit(1)`（`:1919-1924`）。

| token | 字段 | 语义 / 后续去向 |
|---|---|---|
| 0 | `m_baseName` | A 腿 base name，`AddInstrument` 解析为合约（`main/TradeBotUtils.cpp:2101`） |
| 1 | `m_modelFile` | 模型文件路径，原样 `open`，不拼接目录（启动 `main/TradeBotUtils.cpp:2079`；重载 `:2394`） |
| 2 | `m_exchange` | 交易所名，映射成连接器的 `m_exchangeType`（`main/CommonClient.cpp:876-935`）；合约自身的交易所来自 contractfile（§3.5） |
| 3 | `m_id` | 策略标签，只进告警文本（`main/CommonClient.cpp:388`、`common/include/deque.h:84`） |
| 4 | `m_execStrat` | 执行标签，`TB_PAIR_STRAT` 构造 `PairwiseArbStrategy`（`main/main.cpp:859-862`） |
| 5 | `m_startTime` | 开始时间 `HHMM` |
| 6 | `m_endTime` | 结束时间 `HHMM` |
| 7 | `m_secondName` | B 腿 base name；出现即 `pairStrat = true`（`main/TradeBotUtils.cpp:1933-1937`、`:2104-2106`） |
| 8 | `m_secondExchange` | B 腿交易所，只存不用（全树只有赋值，`main/TradeBotUtils.cpp:1942`） |

- 时间换算：`HHMM → ((HHMM/100)*3600 + (HHMM%100)*60)*1000` 毫秒（`main/TradeBotUtils.cpp:2689-2690`）。
- 收盘阈值由 token 6 派生：`m_endTime = 收盘 − 180000` 毫秒、`m_endTimeAgg = 收盘 − 60000` 毫秒（`Strategies/ExecutionStrategy.cpp:44-47`）。即「收盘前 3 分钟 / 1 分钟」只跟 control 写的收盘时间有关，与交易所日历无关。`useDSTShift` 打开时会按 `../data/DSTFile` 调整起止时间（`main/TradeBotUtils.cpp:2568-2596`、`:2664-2667`）。
- 腿合约：`AddInstrument(baseName)` 按运行日解析成具体合约（`main/TradeBotUtils.cpp:2098-2106`）。具体是哪个月份合约取决于运行日期与 instrument 配置文件，源码不可证。

### 3.2 model

- 解析入口：启动时 `LoadModelFile`（`main/TradeBotUtils.cpp:2065-2380`）解析全部行；`SIGUSR2` 重载时 `LoadThresholds`（`:2382-2426`）只解析 token 数 ≤2 的非 `#` 行（`:2403-2420`），并跳过所有 `#` 行（`:2406-2409`）——所以 `#DEP_STD_DEV`/`#LOOKAHEAD`/`#TRGT_STD_DEV`/`#STD` 只在启动时生效，不随重载更新。重载不是完整模型替换：删除的键保留旧值；`TVAR_KEY`/`TCACHE_KEY` 不重建通道；多策略下每个策略分支各调一次全量 `LoadThresholds`（`main/main.cpp:169-171`）。
- 按 token 数分流（启动入口）：`#` 行只认 `#DEP_STD_DEV` / `#LOOKAHEAD` / `#TRGT_STD_DEV`（`main/TradeBotUtils.cpp:2160-2162`）与 `#STD` 映射（`:2171-2174`），其它 `#` 行跳过；非 `#` 行中，token 数 ≤ 2 的是 `key value` 阈值（`:2289-2295`），token 数 > 2 的是指标/腿定义行（如 `ag_F_6_SFE FUTCOM Dependant 0 MID_PX`，`:2187-2287`）。重载入口不重建指标。
- 未知键直接终止进程：`AddThreshold` 的 else 分支打印 `Unknown Threshold Type` 后 `exit(1)`（`main/TradeBotUtils.cpp:3255-3260`）。所以 model 文件非 `#` 行里写错/写多的键会让进程起不来，不存在「忽略未知键」的宽松行为。两个例外：空行会停止解析——`Tokenizer` 返回 `TokenCount <= 0` 即 `break`（`:2181-2185`、`:2411-2415`），空行之后的键被静默忽略；`SIGUSR2` 重载同样走 `AddThreshold`（`:2419`），遇到未知键会杀掉运行中的进程。
- 值解析：整数键用 `atoi`、浮点键用 `atof`，同一键的类型由解析代码决定，不能按业务直觉假设；各键属于哪一类见 §4 的「代码实际行为」列。
- **键序敏感**，因为两个键带副作用：
  - `SIZE` 会同时写 `BEGIN_SIZE`，并在 `BID_SIZE`/`ASK_SIZE` 仍为 0 时把它们设为 `SIZE`（`main/TradeBotUtils.cpp:2767-2774`）。
  - `MAX_SIZE` 会算 `SMS_RATIO = int(MAX_SIZE / (SIZE ? SIZE : 1))`，并在 `BID_MAX_SIZE`/`ASK_MAX_SIZE` 仍为 0 时把它们设为 `MAX_SIZE`（`main/TradeBotUtils.cpp:2779-2787`）。
  - 因此 `ASK_MAX_SIZE 0` 只有在它出现在 `MAX_SIZE` **之后**才保持 0；写在前面会被 `MAX_SIZE` 覆盖。完全省略时若当前值为 0 则继承 `MAX_SIZE`，但 SIGUSR2 重载可能保留旧值（`LoadThresholds` 只覆盖出现的键，不重置未出现的键）。
- `MAX_QUOTE_LEVEL` 解析后抬高 leg A 的盘口档位：`MAX_QUOTE_LEVEL > simConfig.m_instru->m_level` 时把 `simConfig.m_instru->m_level` 设为该值（启动 `main/TradeBotUtils.cpp:2293-2294`、重载 `:2423-2424`），只作用 A 腿；`m_level` 默认 3（`common/Instrument.cpp:57`），指标行也可能先把它抬高（`main/TradeBotUtils.cpp:2224-2226`）。
- 两腿共用同一个 `ThresholdSet`（`Strategies/ExecutionStrategy.cpp:41`，两个 `ExtraStrategy` 用同一份 `simConfig`），model 参数对两腿同值；只是价格/数量用途不同。

### 3.3 StrategyConfig.cfg

- 相对路径硬编码 `./config/StrategyConfig.cfg`（`Strategies/ExecutionStrategy.cpp:65`），格式 `key=value`，`#` 与 `;` 为注释（`common/ConfigfileReader.cpp:39-53`）；文件打不开直接 `exit(1)`。
- `ACCOUNT` → `m_account`（`Strategies/ExecutionStrategy.cpp:66`），进报单 `AccountID`。
- `MAX_POS_SIZE` → `m_maxPosSize`，再换算 `m_maxTradedQty`：按手数报单时为手数，否则 × `lotSize`（`Strategies/ExecutionStrategy.cpp:67`、`:70`）。
- `MAX_ORDERS` → `m_maxOrderCount`（`Strategies/ExecutionStrategy.cpp:68`）。
- `DSN` → `m_dsn`（`Strategies/ExecutionStrategy.cpp:69`），只用于 daily_init 落库（`Strategies/PairwiseArbStrategy.cpp:1065`、`:1133`）。
- `MAX_POS_SIZE` / `MAX_ORDERS` 的比较点只在 `CheckSquareoff`（`Strategies/ExecutionStrategy.cpp:2188`），基础 Pairwise 不执行该函数（§5.2）。

### 3.4 fee.csv

- 路径 `/home/hft/tbdata/fee.csv`（`main/TradeBotUtils.cpp:2463`），逗号分隔。备份文件 `/Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/fee.csv` 共 1510 行（含表头），表头与列号对应：

```text
exchange,instrument,fee_money_buy,fee_money_sell,fee_volume_buy,fee_volume_sell,multiplier,prevSettle
SFE,ag2610,5.005e-05,5.005e-05,0.0,0.0,15,14874.267204728883
SFE,ag2611,5.005e-05,5.005e-05,0.0,0.0,15,14906.869168877856
```

| 列 | 列名 | 含义 |
|---|---|---|
| 0 | `exchange` | 交易所 |
| 1 | `instrument` | 合约代码（具体合约，如 `ag2610`，非 base name） |
| 2 | `fee_money_buy` | 买手续费率（× 成交金额） |
| 3 | `fee_money_sell` | 卖手续费率（× 成交金额） |
| 4 | `fee_volume_buy` | 买按手费用 |
| 5 | `fee_volume_sell` | 卖按手费用 |
| 6 | `multiplier` | 合约乘数（代码不读） |
| 7 | `prevSettle` | 前结算价（代码不读） |

- 表头不跳过：`LoadTCost2` 逐行处理，表头行的 `Tokens[1]` 为 `"instrument"`，与合约代码前缀不匹配而被 `continue` 跳过；仅当合约代码以 `"instrument"` 开头时才会误匹配（`main/TradeBotUtils.cpp:2476-2488`）。
- 匹配：循环逐行对第 1 列与 leg A 的 `m_instru->m_instrument` 做前缀比较 `strncmp(..., strlen(Tokens[1]))`（`main/TradeBotUtils.cpp:2479-2488`），没有 `break`，**最后一条命中行生效**；只按 leg A 查一次，两腿在 `Strategies/ExecutionStrategy.cpp:391-394` 复制同一组费率，所以腿 B 用的是 leg A 的费率。全表不命中 `exit(1)`（`:2490-2494`）。
- `Tokenizer` 用 `strtok`，连续逗号时空字段被吞掉，后面的列整体前移（`common/Tokenizer.cpp:4-13`）。
- 第 6 列（索引 5，卖按手费用）仍被读取；索引 6 及以后不读（`main/TradeBotUtils.cpp:2482-2485` 只取 2–5 列）。
- 消费点：成交与行情走无参 `ExecutionStrategy::CalculatePNL()`（`Strategies/ExecutionStrategy.cpp:2126-2152`；调用点 `:2095`、腿上 `Strategies/ExtraStrategy.cpp:506`），算每腿 `m_unrealisedPNL / m_netPNL`，Pair 在 `UpdateNetPnl` 合计两腿（`Strategies/PairwiseArbStrategy.cpp:1422-1450`）。双参 `CalculatePNL(buy, sell)`（`Strategies/ExecutionStrategy.cpp:1218-1226`）出现在 `GetBidPrice/GetAskPrice` 的 level 0 分支（`:1262/1282/1299/1393/1413/1430`），PairArb 的被动报价价在 `level=0` 时已被 `Strategies/PairwiseArbStrategy.cpp:275` 排除为 0 不会进入，但主动价路径（`Hedge`/`Flat`/waiting-stop 补敞口）以 `level=0` 调用且价格可能算出 0，此时进入该分支并调用双参版本；`ExtraStrategy::GetRealPnl`（`Strategies/ExtraStrategy.cpp:627-636`）只用于 `SaveMatrix2` 的 `pnl` 列（`Strategies/PairwiseArbStrategy.cpp:1118`）。因此费率只影响 PnL 数值与基于 PnL 的告警，不影响报价、对冲与下单价格。
- 合约乘数不在 fee.csv，见 §3.5。

### 3.5 contractfile

- 路径 `/home/hft/tbdata/contractfile`（`common/Instrument.cpp:1577`），空格分隔；打不开 `exit(1)`（`:1579-1583`）。备份文件 `/Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/contractfile` 共 26382 行（含表头），表头与列号对应：

```text
INSTRUMENT TICKSIZE LOTSIZE EXCHANGE PRICEFACTOR CONTRACTFACTOR
ag_F_0_SFE 1.0 15 SFE 0 FUTCOM
ag_F_4_SFE 1.0 15 SFE 0 FUTCOM
ag_F_6_SFE 1.0 15 SFE 0 FUTCOM
```

- 列：0 base name（`INSTRUMENT`）、1 tickSize（`TICKSIZE`）、2 lotSize（`LOTSIZE`）、3 交易所（`EXCHANGE`）、5 类型（`CONTRACTFACTOR`，值为 `FUTCOM`/`OPTCOM`）；索引 4（表头 `PRICEFACTOR`）实际是期权行权价间距，只有 `FillOptionStrikeSpread` 读作 `m_strikeSpread`（`:1568`），表头命名与代码语义不符。
- 读取时先 `getline` 跳过首行表头（`common/Instrument.cpp:1589`）；匹配：`m_exchFlag != '0'` 时 base name 全等，否则前缀相等（`:1594`）；循环没有 `break`，多条命中时最后一条命中行生效（`:1590-1609`）。
- 读到后仍为 `-1` 的 tickSize/lotSize 也 `exit(1)`（`common/Instrument.cpp:1678-1682`）。
- 交易所决定 `m_sendInLots`：SFE/INE/DCE/CFFEX/ZCE/GFEX 等为 true（`common/Instrument.cpp:1617-1618`、`:1665-1670`），SH/SZ 为 false（`:1620-1621`）。乘数 `m_priceMultiplier = (m_sendInLots ? m_lotSize : 1) * m_contractFactor / m_priceFactor`（`:428-429`）；默认 `m_priceFactor = 100`、`m_contractFactor = 1`（`:62-63`），上列期货交易所把 `m_priceFactor` 置 1（`:1614-1615`），乘数因此是 `m_lotSize * m_contractFactor`（默认即 `m_lotSize`）。ag 样例 tickSize=1.0、lotSize=15，乘数=15。
- tickSize 的消费点：`SLOP × tick`（`Strategies/PairwiseArbStrategy.cpp:805/824`）、`AVG_SPREAD_AWAY × tick`（`:872`）、`FADE_TICKS × tick`（`:1314/1333`）。

### 3.6 daily_init

- 路径 `../data/daily_init.<m_strategyID>`（`Strategies/PairwiseArbStrategy.cpp:24`）。`m_strategyID` 来自命令行 `--strategyID`（`main/main.cpp:702-706`），与 control 的 `m_id` 无关。备份目录 `/Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/` 内有多个 `daily_init.<id>` 样例，`daily_init.92201` 内容：

```text
StrategyID 2day avgPx m_origbaseName1 m_origbaseName2 ytd1 ytd2
92201 0 -19.020929 ag_F_4_SFE ag_F_6_SFE 17 -17
```

- **备份文件均为旧格式**：表头只有 7 列，没有 `px1`/`px2`/`max_pnl`/`pnl`。当前版本策略用其启动会在构造时因缺必需列 `exit(-1)`（`:64-105`）；生产实际使用的文件格式以运行时为准。
- 读取时取 `StrategyID` 数值最小的数据行：`LoadMatrix2` 返回 `std::map<int32_t, ...>`，键为 `atoi(Tokens[0])`（`Strategies/PairwiseArbStrategy.cpp:170-199`），构造函数取 `begin()`（`:44`）；不与当前 `m_strategyID` 比较。
- 列（写：`SaveMatrix2`，`Strategies/PairwiseArbStrategy.cpp:1102-1119`；读：构造函数，`:45-105`）：

| 列 | 读入变量 | 语义 |
|---|---|---|
| `StrategyID` | 作 map 排序键（`atoi`） | 保存时写 `m_strategyID`（`:1107`）；不与当前策略比较 |
| `2day` | `netpos_2day1` | 叠加到 A 腿净仓 |
| `avgPx` | `avgSpreadRatio_ori`、`avgSpreadRatio` | 平均价差初值（`:47-48`） |
| `m_origbaseName1` / `m_origbaseName2` | 不读 | 只写（`:1109-1110`） |
| `ytd1` | `netpos_ytd1` | A 腿历史净仓 |
| `ytd2` | `netpos_agg2` | B 腿历史净仓 |
| `px1` / `px2` | 各腿持仓成本价 | 用于初始化腿的 buy/sell 价格与数量（`:69-99`） |
| `max_pnl` / `pnl` | `m_maxPNL` / `m_pnl` | 累计 PnL 与峰值（`:67-68`） |

- 净仓映射：A 腿 `m_netpos = m_netpos_pass = ytd1 + 2day`，`m_netpos_pass_ytd = ytd1`（`:52-54`）；B 腿 `m_netpos = m_netpos_agg = ytd2`（`:55-56`）。
- `2day` 语义：代码里唯一作用是「叠加到 A 腿净仓」。保存时该列恒写 `0`（`:1108`），软件自己写出的恢复文件里 2day 永远为 0；非 0 只能由外部写入。
- 保存时机：只在 `HandleSquareoffNow`（`:1066`）——写文件 + `UPDATE tbhft_strategy SET posdetail = ...`（`:1133`）。盘中异常退出不会更新恢复文件。文件打不开时整个写入块被跳过，无退出无告警；`DSN` 为空时不执行 SQL（`:1065`、`:1126-1143`）。
- 文件缺失、两腿 base name 相同、缺必需列，均 `exit(-1)`（`:25-33`、`:34-42`、`:58-62`、`:101-105`）。其中 `px1/px2/max_pnl/pnl` 是必需列，不是可选列。

## 4. 业务表：每个参数由谁读、怎么用

「来源」列指该值的输入文件；标「代码」的项是硬编码行为，没有配置项。

| 参数 | 业务含义 | 代码实际行为（file:line） | 来源 |
|---|---|---|---|
| A 腿 | 报价腿 | `AddInstrument` 解析后作为 `simConfig.m_instru`（`main/TradeBotUtils.cpp:2101`）；被动报价只发在 `m_firstStrat`（`Strategies/PairwiseArbStrategy.cpp:335/392`） | control token 0 |
| B 腿 | 保护腿 | 作为 `m_instru_sec` 赋给 `m_secondStrat->m_instru`（`Strategies/PairwiseArbStrategy.cpp:14`）；只做对冲（`:805/824`）和提供深度价（`:1314/1333`），不发被动报价 | control token 7 |
| 策略类型 | 执行标签 | `TB_PAIR_STRAT` → `new PairwiseArbStrategy`（`main/main.cpp:859-862`） | control token 4 |
| 交易时段 | 起止 | `HHMM → ms`（`main/TradeBotUtils.cpp:2689-2690`）；收盘前 3 分钟/1 分钟阈值由结束时间派生（`Strategies/ExecutionStrategy.cpp:44-47`） | control token 5/6 |
| `SIZE` | 单次报价基准量 | 读入即 `BEGIN_SIZE = SIZE`；`BID_SIZE`/`ASK_SIZE` 仍为 0 时取 `SIZE`（`main/TradeBotUtils.cpp:2767-2774`）；参与对冲阈值 `max(SIZE,BID_SIZE,ASK_SIZE)`（`Strategies/PairwiseArbStrategy.cpp:130-131`） | model |
| `BEGIN_SIZE` | 起始仓位分档 | 只写 `m_tholdBeginPos`（`Strategies/PairwiseArbStrategy.cpp:1270/1276`），Pairwise 主链不再读 | model |
| `MAX_SIZE` | 单边仓位缺省上限 | `SMS_RATIO = MAX_SIZE/SIZE`，并给 `BID_MAX_SIZE`/`ASK_MAX_SIZE` 兜底（`main/TradeBotUtils.cpp:2779-2787`）；按手数报单时 `m_tholdMaxPos` 取 `max(BID_MAX_SIZE,ASK_MAX_SIZE)` 而非 `MAX_SIZE`（`Strategies/PairwiseArbStrategy.cpp:1266-1278`） | model |
| `BID_SIZE` | 买单笔量 | `bid_qty = BID_SIZE`，再被 `BID_MAX_SIZE - netpos - buyOpenQty` 截断（`Strategies/PairwiseArbStrategy.cpp:388-390`） | model |
| `ASK_SIZE` | 卖单笔量 | `ask_qty = ASK_SIZE`，再被 `ASK_MAX_SIZE + netpos - sellOpenQty` 截断（`Strategies/PairwiseArbStrategy.cpp:331-333`） | model |
| `BID_MAX_SIZE` | 净多上限 | 买分支门 `netpos < BID_MAX_SIZE`（`Strategies/PairwiseArbStrategy.cpp:355`）、发单上限（`:357/389`）；同时是 place/remove 插值分母 `max(BID_MAX_SIZE,ASK_MAX_SIZE)`（`:1269`），但需两腿都 `sendInLots`，否则分母为 `MAX_SIZE * lotSize`（`:1266-1277`） | model |
| `ASK_MAX_SIZE` | 净空上限；`0` = 不允许净开空 | 卖分支门 `-netpos < ASK_MAX_SIZE`（`Strategies/PairwiseArbStrategy.cpp:295`）。为 0 时：净空 `-netpos>0` 不成立、空仓 `0<0` 不成立，只有净多才允许卖，且卖量 `ASK_MAX_SIZE + netpos - sellOpenQty = netpos - sellOpenQty`，只减多不新开空（`:331-333`） | model |
| `MAX_QUOTE_LEVEL` | 报价档位数 | 档位循环上界（`Strategies/PairwiseArbStrategy.cpp:280`）；`MAX_QUOTE_LEVEL > m_level` 时抬高 A 腿的 `simConfig.m_instru->m_level`（`main/TradeBotUtils.cpp:2293-2294`、`:2423-2424`；默认 3，`common/Instrument.cpp:57`） | model |
| `SUPPORTING_ORDERS` | 同向在途单上限 | 判据是 `openOrders > SUPPORTING_ORDERS` 才停发，并转为「目标价更优且该价位无单则撤最远一单」（`Strategies/PairwiseArbStrategy.cpp:299-328`、`:357-384`）；该分支只撤单不重发，新单发送在另一分支（`:329-335`、`:386-395`）。因此 A 腿被动报价同向最多同时挂 `SUPPORTING_ORDERS + 1` 张；B 腿对冲单另有硬编码在途上限 2（`:802`、`:820`） | model |
| `BEGIN_PLACE` | 空仓时的入场阈值 | 净仓为 0 时 bid/ask place 均取它（`Strategies/PairwiseArbStrategy.cpp:1283-1289`）；卖门 `ShortSpreadRatio > avg + place`（`:289`）、买门 `LongSpreadRatio < avg - place`（`:350`） | model |
| `LONG_PLACE` | 净多端买侧阈值端点 | 净多时 `bidPlace = BEGIN_PLACE + (LONG_PLACE-BEGIN_PLACE)*netpos/maxPos`（`Strategies/PairwiseArbStrategy.cpp:1292`）；净空时同一插值用于 `askPlace`（`:1301`） | model |
| `SHORT_PLACE` | 净空端卖侧阈值端点 | 净多时 `askPlace = BEGIN_PLACE - (BEGIN_PLACE-SHORT_PLACE)*netpos/maxPos`（`Strategies/PairwiseArbStrategy.cpp:1294`）；净空时用于 `bidPlace`（`:1299`） | model |
| `BEGIN_REMOVE` | 空仓时的撤单阈值 | 净仓为 0 时 bid/ask remove 均取它（`Strategies/PairwiseArbStrategy.cpp:1286-1288`）；命中只撤单（`:258/269`） | model |
| `LONG_REMOVE` / `SHORT_REMOVE` | 撤单阈值端点 | 与 place 同构的线性插值（`Strategies/PairwiseArbStrategy.cpp:1293/1295/1300/1302`）；命中只撤单，不平仓 | model |
| `ALPHA` | 平均价差 EMA 系数 | 只在 A 腿行情上更新：`avgSpreadRatio_ori = (1-ALPHA)*avg + ALPHA*curr`，`avgSpreadRatio = avgSpreadRatio_ori + tValue`（`Strategies/PairwiseArbStrategy.cpp:885-889`）。不是每条 A 腿行情都更新：脏数据过滤（`:842-849`）与 `AVG_SPREAD_AWAY` 分支（`:872-883`）会提前返回。半衰期精确为 `ln(0.5)/ln(1-ALPHA)` 次 A 腿更新，`ln2/ALPHA` 仅小系数近似（仓库 model 的 0.0000240672 约 2.9 万次） | model |
| `TVAR_KEY` | 运行时价差偏移开关 | >0 时初始化 `tvar` 并从共享内存读 `tValue`（`Strategies/ExecutionStrategy.cpp:101-107`；`Strategies/PairwiseArbStrategy.cpp:851-860`）；不配置时 `tValue` 恒 0（`Strategies/include/PairwiseArbStrategy.h:76`） | model |
| `AVG_SPREAD_AWAY` | 价差偏离失效阈值 | `abs(currSpread - avgSpread) > tickSize * AVG_SPREAD_AWAY` → `HandleSquareoffNow()`：撤全部挂单、置 deactive、写 daily_init（`Strategies/PairwiseArbStrategy.cpp:872-883`、`:1051-1068`） | model |
| `FIX_SIZE` | 深度价累计量 | `calculate_vwap_px` 从最优档累加，累计量首次 ≥ `FIX_SIZE` 的档位价作为 `vwap_bid`/`vwap_ask`（`Strategies/PairwiseArbStrategy.cpp:1311-1347`）；未配置时 1（`main/include/TradeBotUtils.h:518`） | model |
| `FADE_TICKS` | 深度不足时的退档数 | 该侧有档但累计量始终不足 `FIX_SIZE` 时，取最末有效档 ∓ `FADE_TICKS × tick` 作深度价（`Strategies/PairwiseArbStrategy.cpp:1314/1333`）；该侧盘口为空（`m_validBids/m_validAsks == 0`）时深度价直接置 0（`:1325-1328/1344-1347`）。未配置时 1.0（`main/include/TradeBotUtils.h:534`） | model |
| `SLOP` | 追价斜率（tick） | 对冲价 = 腿二对手价 ∓ `(++m_agg_repeat) × SLOP × tick`（`Strategies/PairwiseArbStrategy.cpp:805/824`）；`m_agg_repeat` 在报价循环走完时归零（`:407`）、信号恢复置 1（`:1024`）。平仓（`:662/677`）、waiting_stop 对冲（`:550/557`）、deactive 反向单（`:460/467`）都固定 1×SLOP。敞口 <0 时 `Flat` 把负数当数量传给 `SendBidOrder2`（`:677`），`ExtraStrategy` 判 `qty > 0` 不成立而不发单，只打日志和告警（`:678-682`、`Strategies/ExtraStrategy.cpp:144-149`） | model |
| `HEDGE_THRES` | 敞口对冲阈值 | `m_hedge_thres_qty = HEDGE_THRES × max(SIZE,BID_SIZE,ASK_SIZE)`（`Strategies/PairwiseArbStrategy.cpp:130-131`），构造时算一次；`HEDGE_THRES` 是 double（`main/include/TradeBotUtils.h:497`）。只门控回报路径：`abs(Exposure()) >= m_hedge_thres_qty - 1e-9` 即对冲（`:780`）。整数敞口、`HEDGE_THRES=0.5, SIZE=3` 时阈值 1.5：敞口 ≥2 的回报立即对冲，敞口 1 要等距上次成交/对冲 ≥10ms 的回报（`:786`）或下一轮报价走完后的 `Hedge()`（`:407-408`） | model |
| `MAX_DRAWN_DOWN` | 回撤告警阈值 | `maxPNL - netPNL ≥ 阈值` → 只写日志 + 监控告警（`Strategies/PairwiseArbStrategy.cpp:1427-1437`）；不改状态、不撤单、不平仓。未配置为 -1（`main/include/TradeBotUtils.h:521`），条件不成立 | model |
| `PRICE_RATIO` | 腿二价格换算 | 只出现在腿二成交日志的 spread 计算（`Strategies/PairwiseArbStrategy.cpp:434/439`），不参与下单、对冲数量与 PnL | model |
| `QUOTE_MAX_QTY` | 反手报价量取持仓量 | 只在 `ExecutionStrategy::SendBidOrder/SendAskOrder` 里读（`Strategies/ExecutionStrategy.cpp:1334/1464`）；Pairwise 走 `ExtraStrategy::SendBidOrder2/SendAskOrder2`，不读（§6） | model |
| `USE_PERCENT` / `PERCENT_SIZE` | 按盘口均量百分比报单 | 出现 `PERCENT_SIZE` 即置 `USE_PERCENT = true`（`main/TradeBotUtils.cpp:2833-2837`）；只在 `SendBidOrder/SendAskOrder`（`Strategies/ExtraStrategy.cpp:44-51/97-104`、`Strategies/ExecutionStrategy.cpp:1317-1323`）里算量，Pairwise 的 2 号变体不读 | model |
| `UPNL_LOSS` / `STOP_LOSS` / `MAX_LOSS` | 亏损/止损限额 | 只在 `ExecutionStrategy::CheckSquareoff` 比较（`Strategies/ExecutionStrategy.cpp:2188/2306`），而该函数在 Pairwise 主链不被调用（§5.2） | model |
| 对冲触发 | — | 两条路径。①报价路径：腿一四个 place/remove 阈值均非 -1 且两腿 `bidPx[0]/askPx[0]` 非 0 时，报价循环走完执行 `m_agg_repeat = 0; Hedge();`（`Strategies/PairwiseArbStrategy.cpp:248-276`、`:407-408`）；`Hedge` 只看 `Exposure()` 的符号（`>0` 卖腿二、`<0` 买腿二）与腿二同向在途 `< 2`（`:797-838`），不看阈值、10ms 和流控。②回报路径：在 `m_Active && !m_wating_stop` 内由 `ShouldHedge` 门控（`:631-638`），腿一全成直接触发（`:759-767`）；腿二撤单拒绝（代码写 `CANCEL_CONFIRM`，该枚举值与 `ResponseType::CANCEL_ORDER_REJECT` 同为 7）或任一腿成交后，`abs(Exposure()) >= m_hedge_thres_qty - 1e-9`（`:780`）或 `abs(Exposure()) != 0 && now - m_lastTradeTime >= 10ms`（`:786`）才触发；流控时间门 `now < m_last_flow_control_time + NANOS_PER_SEC`（`:749-753`，时间戳在 `:626-629`）把纳秒截断进 `int`，加法可能溢出为负，因此它不构成稳定的 1 秒窗口：要么不生效，要么长期抑制回调路径的对冲（详见 `002` #15/#18） | 代码 |
| 对冲成交方式 | — | 对冲单以 `CROSS` 类型发出，`CommonClient::SendNewOrder` 把 `CROSS` 映射为 `FAK`、其余 `DAY`（`main/CommonClient.cpp:1005-1008`）；所以对冲单是「立即成交否则撤销」，不挂单 | 代码 |
| 对冲在途上限 | — | 硬编码 2：腿二 `sellOpenOrders < 2`（`Strategies/PairwiseArbStrategy.cpp:802`）、`buyOpenOrders < 2`（`:820`） | 代码 |
| 数量比例 | 1:1 | `Exposure() = A.netpos + B.netpos - B.sellOpenQty + B.buyOpenQty`（`Strategies/PairwiseArbStrategy.cpp:641-646`），对冲量直接取 `Exposure()`（`:805/824`），按 1:1 数量计算并对冲敞口；`PRICE_RATIO`、`LEG1_MULTI`、`LEG2_MULTI` 不参与数量 | 代码 |
| 正常差价 | `mid(A) − mid(B)` | `currSpreadRatio`（`Strategies/PairwiseArbStrategy.cpp:868`）；`expectedRatio` 同值，仅用于日志 | 代码 |
| 平均差价初值 | — | `daily_init` 的 `avgPx` → `avgSpreadRatio_ori` 与 `avgSpreadRatio`（`Strategies/PairwiseArbStrategy.cpp:47-48`） | daily_init |
| 撤单 | — | 每轮 `SendOrder` 先无条件撤两腿所有 `CROSS/MATCH` 未成交单（`Strategies/PairwiseArbStrategy.cpp:228-243`，含腿二对冲单）；价差越过 remove 阈值即撤（`:258/269`）；place 条件成立且净仓已到该侧上限时撤该侧全部（`:340-346/397-403`） | 代码 |
| 拒单上限 | 200 | 见 §5.3 | 代码 |
| 手续费 | — | `fee.csv` → PnL（§3.4），不影响下单 | fee.csv |
| 合约乘数 | — | `contractfile` 索引 2 → `m_lotSize` → `m_priceMultiplier`（`common/Instrument.cpp:1597`、`:428-429`） | contractfile |
| 隔夜 | — | 没有强制平仓：收盘前 3 分钟撤单，净仓为 0 时 `HandleSquareoffNow()`（停策略、存恢复文件）；净仓不为 0 时只停策略、不平仓，第 11 次检查才 `HandleSquareoffNow()`（`Strategies/PairwiseArbStrategy.cpp:982-1019`）。收盘前 1 分钟检查只在策略仍 active 时执行（`:963-980`），同样只撤单/停策略/存文件，不下平仓单。持仓留给次日从 daily_init 读回。`HasPendingOrder` 只认 `NEW_ORDER` 状态（`:931-947`）；收盘计数器是函数内 `static uint8_t`，全实例共享且会回绕（`:1009-1015`） | 代码 |
| 审计 | — | 状态变化只出现在 `TBLOG`、监控共享内存（`SendMonitor*`）、daily_init 文件与 DB 行；`TCACHE_KEY>0` 时另有 TCache 共享内存仓位写入（`Strategies/PairwiseArbStrategy.cpp:1243-1258`）；没有结构化事件流 | 代码 |

## 5. 风控与生命周期

### 5.1 执行链

报价的 IND 回调有两个入口，回调体相同：帧内显著更新（`main/CommonClient.cpp:772`，`m_bUseEndPkt=false`）与整包结束（`:354`，`m_bUseEndPkt=true`），都由 `main/main.cpp:378-381` 对 arb 策略直接调用 `SetTargetValue`（这里不看 `CalculateTargetPNL` 的返回值）→ 受 `!m_onFlat && m_Active` 与 cross-book 条件门控后调用虚函数 `SendOrder()`（`Strategies/ExecutionStrategy.cpp:463-482`）→ `PairwiseArbStrategy::SendOrder`。同一帧里 IND（`:772`）先于 MD（`:781`），所以本轮 `SendOrder` 读到的是更新前的 `avgSpreadRatio`，MD 回调里才更新（`Strategies/PairwiseArbStrategy.cpp:885-889`）。`m_Active` 因此是报价的总开关：Live 模式构造后它是 false（`ExecutionStrategy::Reset`，`Strategies/ExecutionStrategy.cpp:386-389`），Sim 模式为 true；Live 下要等 `SIGUSR1`/`SIGRTMIN` 信号才置 true（`main/main.cpp:150-157`）。

`ExecutionStrategy::MDCallBack`（`Strategies/ExecutionStrategy.cpp:783-832`，内部会 `CalculatePNL` 和 `CheckSquareoff`）在 Pairwise 上不可达：`PairwiseArbStrategy::MDCallBack`（`Strategies/PairwiseArbStrategy.cpp:839-917`）是重写，只调用两腿的 `ExtraStrategy::MDCallBack`，不调用基类版本。

### 5.2 亏损类限额：配置存在，主链不执行

`ExecutionStrategy::CheckSquareoff` 是 `MAX_LOSS` / `UPNL_LOSS` / `STOP_LOSS` / `MAX_ORDERS` / `MAX_POS_SIZE` 的比较点（`Strategies/ExecutionStrategy.cpp:2177-2368`）；其它策略类自己重写了同名函数，与本策略无关。全树的调用点只有：

```text
Strategies/ExecutionStrategy.cpp:809            基类 MDCallBack（Pairwise 重写了，不走）
Strategies/MultipleInstrumentExecutionStrategy.cpp:793   另一策略
Strategies/HitStrategy.cpp:379                  另一策略
Strategies/ExtraStrategy.cpp:511                被注释掉的调用
```

两腿的 `ExtraStrategy::MDCallBack` 里 `CheckSquareoff( up ) ;` 是注释（`Strategies/ExtraStrategy.cpp:511`），Pairwise 也不调用基类 `MDCallBack`。因此：

```text
UPNL_LOSS / STOP_LOSS / MAX_LOSS   配置存在，基础 Pairwise 不执行
MAX_ORDERS / MAX_POS_SIZE          同上（只在 CheckSquareoff 内比较）
```

补充一点，避免误判：这些限制一旦真的被调用，`CheckSquareoff` 会在置 `m_onExit/m_onCancel/m_onFlat` 之后调用虚函数 `HandleSquareoff()`（`Strategies/ExecutionStrategy.cpp:2365`）——在 Pairwise 上就是撤两腿全部挂单并进入 waiting_stop（`Strategies/PairwiseArbStrategy.cpp:1036-1049`），它不平仓。waiting_stop 期间只有成交回报会用腿二把敞口补到 0（`:529-566`），`ShouldHedge/ShouldFlat` 被 `m_Active && !m_wating_stop` 挡掉（`:631`），所以不会调用 `Flat()`。但基础 Pairwise 主链根本不调用 `CheckSquareoff`，所以这段逻辑对 Pairwise 完全不发生。若业务需要止损，必须明确由哪一层执行。

### 5.3 拒单上限 200

- 常量 `#define REJECT_LIMIT 200`（`Strategies/ExecutionStrategy.cpp:19`；`Strategies/PairwiseArbStrategy.cpp:7` 还重复定义了一次但本文件未使用）。
- 计数：两腿各自在基类 `ORSCallBack`（`Strategies/ExecutionStrategy.cpp`）里维护 `m_rejectCount`，语义是「两次成功回报之间的连续拒单数」：
  - 清零：`NEW_ORDER_CONFIRM`（`:997`）、`MODIFY_ORDER_CONFIRM`（`:1034`）、`CANCEL_ORDER_CONFIRM`（`:1039`）、`TRADE_CONFIRM`（`:1061`）。
  - 累加：`ORS_REJECT/RMS_REJECT/SIM_REJECT`（`:1075`）、`NEW_ORDER_FREEZE/ORDER_ERROR`（`:1108`）、`MODIFY_ORDER_REJECT`（`:1120`）、`CANCEL_ORDER_REJECT`（`:1128`）。
  - 自减：每次 `ORSCallBack` 末尾，`ErrorCode == E_RMS_ORDER_FREQUENCY_LIMIT_BREACHED` 或 `E_RMS_UNEXPECTED_ORDERID` 时减 1（`:1157-1160`）；`:1109-1114` 的再减 1 只在 `#ifdef WIN32` 下编译，Linux 不生效。
  - 合计：Pair 在每次活跃回报处理末尾把两腿计数相加（`Strategies/PairwiseArbStrategy.cpp:616`），后续比较用合计值。
- 执行点：`ExecutionStrategy::SetTargetValue`（Pairwise 未重写该方法），由 §5.1 的 IND 回调驱动。
- 动作分两级：
  - `m_rejectCount > 100`（`REJECT_LIMIT - 100`）：在 `m_onFlat == false && m_Active` 时只 `SendAlert` + 日志（`Strategies/ExecutionStrategy.cpp:441-445`），不改变状态；每次 `SetTargetValue` 都会重复告警，直到条件不成立。
  - `m_rejectCount > 200`：置 `m_onCancel = m_onFlat = true`、`m_Active = false`，发告警（`Strategies/ExecutionStrategy.cpp:483-490`）。本轮 `SendOrder` 已经先执行过（`:480` 在 `:483` 之前）。
- 之后的实际效果：`m_Active = false` 是真正的锁存——`SetTargetValue` 的门控因此不再调用 `SendOrder`，回报改走 `ORSCallBackDeactive`：新到的下单确认立即撤（`Strategies/PairwiseArbStrategy.cpp:498-509`），新到的成交按 `SLOP` 反向 `CROSS` 平掉（`:448-474`）。**不会**主动撤掉已挂在簿上的存量单，也不主动平掉存量持仓；`m_onFlat` 还会在下一次行情回调被两腿状态覆盖（`Strategies/PairwiseArbStrategy.cpp:861`）。
- 恢复：`SIGUSR1`（或 `SIGRTMIN` 且符号命中）会置回 `m_Active = true`（`main/main.cpp:150-157`），但 `HandleSquareON` 不清 `m_rejectCount`（`Strategies/include/ExecutionStrategy.h:58-62` 只上报状态；`Strategies/PairwiseArbStrategy.cpp:1021-1034` 也不清），且 deactive 期间的回报不再执行 `:616` 的重算。因此下一次 `SetTargetValue` 会先在 `Strategies/ExecutionStrategy.cpp:480` 发一轮单、再在 `:483` 用旧合计值重新停牌；单靠信号不能真正恢复，能否继续取决于恢复后是否先收到成功回报把两腿计数清零并重算。

### 5.4 价差偏离 AVG_SPREAD_AWAY

`abs(currSpreadRatio - avgSpreadRatio) > tickSize * AVG_SPREAD_AWAY` → 置 `is_valid_mkdata = false`，若当前 active 则 `HandleSquareoffNow()` 并发监控告警，然后 `return`（不更新 EMA、不推收盘检查）（`Strategies/PairwiseArbStrategy.cpp:872-883`）。`HandleSquareoffNow` 的动作：撤两腿全部挂单、置 `m_Active = false`、写 daily_init（文件 + DB）、上报策略状态（`:1051-1068`）。这是「策略退出」，不是「暂停报价」。

### 5.5 回撤 MAX_DRAWN_DOWN

`maxPNL - netPNL ≥ MAX_DRAWN_DOWN` 时只写日志、发监控告警（`mlog` 存在时），不改状态、不下单（`Strategies/PairwiseArbStrategy.cpp:1427-1437`）。`maxPNL` 在同函数里随 `netPNL` 新高更新（`:1438-1441`）。默认 -1 关闭。

### 5.6 收盘：3 分钟与 1 分钟

两个阈值都从 control 的结束时间派生（`Strategies/ExecutionStrategy.cpp:44-47`），并只在 `PairwiseArbStrategy::MDCallBack` 尾部检查（`Strategies/PairwiseArbStrategy.cpp:915-916`），所以只在 leg A 行情回调时推进。

- `EndTimeEpoch`（收盘前 3 分钟，`Strategies/PairwiseArbStrategy.cpp:982-1019`）：门控是 `now >= m_endTimeEpoch && !m_onExit`（`:984`）。
  - 还有未成交挂单：若所有挂单都已确认，`CancelAllUnTradeOrders()` 全撤；仍有在途单则等下一轮。
  - 无挂单且 `A.netpos + B.netpos == 0`：`HandleSquareoffNow()`（它只置两条腿的 `m_onExit`，不回写 Pair 自己的 `m_onExit`，`:1054-1059`），下一根 leg A 行情会再次进入本函数、再次撤单/写 daily_init/DB UPDATE。
  - 无挂单但净仓不平：置 `m_Active = false`（不发新单、不平仓），并用函数内 `static` 计数器累计调用次数，第 11 次（`++cnt > 10`）才 `HandleSquareoffNow()` + 告警（`cnt` 不复位），之后每根 leg A 行情都会再执行一次。
- `EndTimeAggEpich`（收盘前 1 分钟，`Strategies/PairwiseArbStrategy.cpp:963-980`）：门控含 `m_aggFlat` 与 `!m_Active`（`:965`），所以只在策略到点仍 active 时执行（正常情况下 3 分钟检查已把它置 false）。执行时置 `m_aggFlat = true`、`m_onExit/m_onCancel/m_onFlat = true`，然后 `HandleSquareoffNow()`。函数名与注释写的是「aggressive flat」，但 `HandleSquareoffNow` 只撤单、置 deactive、存恢复文件，**不下平仓单**；因此收盘不保证平仓。

### 5.7 停止信号与 waiting_stop

- 信号分发在 `main/main.cpp:142-171`，四个分支（`isSymbol` 指 control 符号命中）：
  - `SIGTSTP`，或 `SIGTERM` 且符号命中：置 `m_onExit/m_onCancel/m_onFlat = true`，调 `HandleSquareoff()`（`:142-148`）。
  - `SIGUSR1`，或 `SIGRTMIN` 且符号命中：清三个 flag、`m_Active = true`，调 `HandleSquareON()`（`:150-157`）。
  - `37`，或 `36` 且符号命中：置三个 flag 与 `m_aggFlat = true`，调 `HandleSquareoff()`（`:160-167`；源码注释：36 单进程、37 整组激进撤退）。
  - `SIGUSR2`：`LoadThresholds(simConfig)` 重载 model 文件（`:169-171`），运行期改参数不用重启。
- `PairwiseArbStrategy::HandleSquareoff`（`Strategies/PairwiseArbStrategy.cpp:1036-1049`）：`Exposure() == 0` 且无未成交挂单 → 直接 `HandleSquareoffNow()`；否则置 `m_wating_stop = true` 并全撤。
- waiting_stop 期间：`SendOrder` 只在敞口为 0 时退出，不发新报价（`Strategies/PairwiseArbStrategy.cpp:207-214`）；成交回报触发的处理里，敞口为正用腿二卖 `CROSS`、为负用腿二买 `CROSS` 补齐，敞口归零即退出（`:529-566`）；`ShouldHedge/ShouldFlat` 被 `m_Active && !m_wating_stop` 挡掉（`:631`）。
- `SIGUSR1` 与 `SIGRTMIN`（仅符号命中）是同一个恢复分支的两个触发条件；Pairwise 在此把 `m_agg_repeat` 复位为 1（`:1024`），但不清 `m_rejectCount`（§5.3）。Live 模式下启动、拒单上限停牌、收盘停牌之后都靠它放行。
- `SIGUSR2` 重载后 `m_hedge_thres_qty` 不会跟着变：它是构造时算好的副本（`Strategies/PairwiseArbStrategy.cpp:130-131`）。

### 5.8 恢复文件与重启

daily_init 只在 `HandleSquareoffNow` 时更新（§3.6）。次日起动时读回 `avgPx`、两腿净仓、成本价与 PnL；文件缺失或缺列直接 `exit(-1)`，不会带着空状态启动。策略构造时必须读到 `px1/px2/max_pnl/pnl`，否则 `exit(-1)`（`Strategies/PairwiseArbStrategy.cpp:64-68`、`:101-105`）；读到即 `m_test_pnl = true`（`:66`）。`SaveMatrix2` 里按 `m_test_pnl` 决定是否写这 4 列的分支（`:1103-1119`）中，false 分支不可达——恢复文件总会写这 4 列。

## 6. 解析但在基础 Pairwise 主链没有消费者的键

| 键 | 解析点 | 为什么没有消费者 |
|---|---|---|
| `CROSS`、`CLOSE_CROSS`、`MAX_CROSS`、`MAX_SHORT_CROSS`、`MAX_LONG_CROSS`、`CROSS_TICKS`、`CROSS_TARGET`、`IMPROVE`、`CLOSE_IMPROVE`、`CLOSE_PNL` | `main/TradeBotUtils.cpp:2888/2894/2926/2955/2957/2901/2899/2880/2905/2813` | 在基础 Pairwise 链路上参与定价：`m_thold->CROSS`/`CLOSE_CROSS` 只在 `Strategies/ExecutionStrategy.cpp:1260/1391` 的 `GetBidPrice/GetAskPrice` `level == 0` 分支读；Pairwise 的被动价走 `GetBidPrice_first/GetAskPrice_first`（`Strategies/PairwiseArbStrategy.cpp:1160-1198`）。`SendBidOrder2/SendAskOrder2` 在传入价为 0 时会调基类 `GetBidPrice/GetAskPrice`（`Strategies/ExtraStrategy.cpp:151-152/182-183`），Pairwise 的被动报价价在 `level=0` 时已被 `Strategies/PairwiseArbStrategy.cpp:275` 排除为 0 不会进入，但主动价路径（`Hedge`/`Flat`/waiting-stop 补敞口）以 `level=0` 调用且价格可能算出 0，此时进入该分支并读取 `CROSS`/`CLOSE_CROSS`。同分支还读 `CROSS_TICKS`（`:1265`/`:1396`）、`CROSS_TARGET`（`:1267`/`:1398`）、`CLOSE_IMPROVE`（`:1276-1278`/`:1407-1409`）、`CLOSE_PNL`（`:1281`/`:1412`）、`IMPROVE`（`:1297`/`:1428`）。`MAX_CROSS` 无直接读点，但会覆盖 `MAX_SHORT_CROSS`/`MAX_LONG_CROSS`（`:2929-2930`）；`CROSS` 在 `CLOSE_CROSS` 未被解析时会覆盖它（`:2891-2892`）。FAK/Hit/Bonds/MMF/Twap 等其它策略也会读这些键 |
| `LEG1_MULTI`、`LEG2_MULTI` | `main/TradeBotUtils.cpp:3129/3131` | 只在 MN 变体读（`Strategies/PairwiseArbStrategyMN.cpp:153/553/665`、`Strategies/PairwiseArbCSOStrategyMN.cpp:165/508/729`），基础 Pairwise 不读 |
| `HEDGE_RATIO` | `main/TradeBotUtils.cpp:3133` | 全树只有解析，无读取点 |
| `HEDGE_SIZE_RATIO` | `main/TradeBotUtils.cpp:3139` | 只在 ETF 变体 `Strategies/PairwiseArbETFStrategy.cpp:120` 等读；基础 Pairwise 用 `Exposure()` |
| `PIL_FACTOR` | `main/TradeBotUtils.cpp:2886` | 只在 Bonds/MMF/Comms 被动策略读（`Strategies/BondsPassiveStrategy.cpp:37` 等） |
| `OPP_QTY` | `main/TradeBotUtils.cpp:2907` | 只在 FAK/Aggressive/Modify/AntiDime/EquityQuoting/Bonds/MMF/Twap 等策略读（如 `Strategies/ModifyStrategy.cpp:19/35`） |
| `QUOTE_MAX_QTY` | `main/TradeBotUtils.cpp:2808` | 只在 `ExecutionStrategy::SendBidOrder/SendAskOrder` 读（`Strategies/ExecutionStrategy.cpp:1334/1464`）；`ExtraStrategy` 里对应分支被注释（`Strategies/ExtraStrategy.cpp:61/113`） |
| `PERCENT_SIZE`（连带 `USE_PERCENT`） | `main/TradeBotUtils.cpp:2833-2837` | 只在 `SendBidOrder/SendAskOrder` 与 `ExtraStrategy::SendBidOrder/AskOrder` 算量（`Strategies/ExtraStrategy.cpp:44-51/97-104`）；Pairwise 用 2 号变体，量取 `BID_SIZE/ASK_SIZE` |
| `BEGIN_SIZE` | `main/TradeBotUtils.cpp:2775` | 只写 `m_tholdBeginPos`（`Strategies/PairwiseArbStrategy.cpp:1270/1276`），主链无读取 |
| `MAX_SIZE` | `main/TradeBotUtils.cpp:2779` | 只作 `BID_MAX_SIZE`/`ASK_MAX_SIZE` 兜底，以及非按手数报单时的 `m_tholdMaxPos`（`Strategies/PairwiseArbStrategy.cpp:1275`）；SFE 期货按手数报单，走 `:1269` 分支 |
| `MAX_ORDERS` | `main/TradeBotUtils.cpp:2854` | 只有 `Strategies/EquityQuotingStrategy.cpp:100/155` 读 |
| `BEFORE_END_TIME` | `main/TradeBotUtils.cpp:3137` | 只有 `TwapStrategy` / `PassiveHedging*` 的构造函数用；Pairwise 用固定的 180000/60000 毫秒 |
| `MIN_PRICE` / `MAX_PRICE` | `main/TradeBotUtils.cpp:2924/2919` | 只在 `ExecutionStrategy::CheckSquareoff` 的价格边界里比较（`Strategies/ExecutionStrategy.cpp:2272-2290`），该函数在 Pairwise 不可达 |
| `CONST` | `main/TradeBotUtils.cpp:3165-3166` | 读入在 `main/TradeBotUtils.cpp:3958`、用于目标价换算 `:4070`；另有 `Strategies/PassiveHedgingStrategy.cpp:312`、`Strategies/PassiveHedgingETFStrategy.cpp:328`。基础 Pairwise 不使用 `targetPrice` |
| `UPNL_LOSS` / `STOP_LOSS` / `MAX_LOSS` | `main/TradeBotUtils.cpp:2911/2913/2915` | 只在 `CheckSquareoff` 比较（`Strategies/ExecutionStrategy.cpp:2188/2306`），主链不调用（§5.2） |
| control token 8（`m_secondExchange`） | `main/TradeBotUtils.cpp:1942` | 全树只有赋值，无读取点 |

反之，容易误判为「没用」但确实生效的键：`FIX_SIZE`（深度价累计量）、`FADE_TICKS`（退档）、`HEDGE_THRES`（对冲阈值）、`MAX_DRAWN_DOWN`（告警）、`SLOP`（追价）、`SUPPORTING_ORDERS`（在途单）、`MAX_QUOTE_LEVEL`（档位与盘口深度）。

## 7. 不能从配置还原的业务问题

以下内容不在源码里，必须由交易员/策略负责人确认：

```text
为什么选这两条腿（control 只有 base name）
ALPHA / BEGIN_PLACE 等模型取值的业务依据
ASK_MAX_SIZE=0 是否是「只做多第一条腿」的业务决定
MAX_LOSS / UPNL_LOSS / STOP_LOSS 应由谁执行（当前无人执行）
保护腿报单失败后的业务动作（代码只做腿一 CROSS 平仓）
是否允许隔夜
收盘是否必须平仓（当前只撤单停策略，不平仓）
手续费之外的实际滑点假设
审计与恢复文件的保存期限
```

## 8. 代码事实来源

```text
Strategies/PairwiseArbStrategy.cpp
  构造/daily_init  9-142
  SendOrder        204-410
  Exposure         633-638
  Flat / ShouldFlat 648-713
  ShouldHedge      741-795
  Hedge            789-830
  MDCallBack       839-917
  EndTimeAggEpich  963-980
  EndTimeEpoch     982-1019
  HandleSquareoff  1036-1049
  HandleSquareoffNow 1051-1068
  SaveMatrix2      1095-1145
  GetBid/AskPrice_first 1160-1198
  SetThresholds    1260-1304
  calculate_vwap_px 1307-1352
  UpdateNetPnl     1422-1450

Strategies/ExecutionStrategy.cpp
  文件内 #define/账户 16-19
  收盘阈值          44-47
  StrategyConfig    65-70
  fee 字段          391-394
  SetTargetValue    431-491
  MDCallBack        783-832
  拒单计数          997/1034/1039/1061 清零，1075/1108/1120/1128 累加，1160 自减（1112 仅 WIN32）
  CalculatePNL      1218-1226 / 2126-2152
  CheckSquareoff    2177-2368

Strategies/ExtraStrategy.cpp
  SendOrder(空)     9-11
  SendBid/AskOrder2 140-200
  SendNewOrder      202-280
  MDCallBack        489-542
  GetRealPnl        627-636

main/CommonClient.cpp
  IND 回调          772（另有整包结束 354）
  AccountID         964-965
  CROSS → FAK       998-1001

main/main.cpp
  停止/恢复/重载    142-171
  SetTargetValue 调用 378-381
  strategyID 入参   703-706
  TB_PAIR_STRAT 构造 859-862

main/TradeBotUtils.cpp
  control 解析      1902-1947
  model 解析（启动）2065-2380
  model 解析（重载）2382-2426
  fee.csv 读取      2460-2495
  时间换算          2689-2690
  AddThreshold      2765-3262

common/Instrument.cpp
  盘口档位默认      57
  乘数/按手数       428-431
  contractfile 读取 1574-1609
  交易所属性        1614-1681

输入文件（仓库内）
  controls/day/control.TB_PAIR_STRAT.92201
  controls/night/control.TB_PAIR_STRAT.92201
  models/model.ag2506.ag2508.par.txt.92201
  config/StrategyConfig.cfg

运行时文件（不在 tbsrc 源码树内；代码硬编码路径 → 本地备份路径）
  /home/hft/tbdata/fee.csv            → /Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/fee.csv
  /home/hft/tbdata/contractfile       → /Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/contractfile
  ../data/daily_init.<strategyID>     → /Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/data/daily_init.<strategyID>
  ../data/DSTFile                     → 备份中不存在
  ./config/signal.txt                 → /Users/wangjun/PG/RD/backup/home/hft/TradeBot_China/bin/config/signal.txt
```
