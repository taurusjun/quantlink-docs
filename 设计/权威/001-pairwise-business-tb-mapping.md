# 001 Pairwise 业务表与 tb_origin 映射（v4）

- 状态：current
- 日期：2026-12-09
- 基准路径：`/Volumes/DevDisk/git/quantlink-legacy/company/tb_origin/tbsrc`（只读）；本文所有 `file:line` 均相对该目录
- 用途：Pairwise 业务表 ↔ tb_origin 映射，配置语义的唯一 owner——回答「业务上这个参数，代码实际怎么用它」

## 1. 结论

`tb_origin` 没有集中式的业务表。Pairwise 的参数分布在 6 类输入文件 + 代码：

| 输入 | 提供什么 | 读取点 |
|---|---|---|
| control 文件 | A/B 腿 base name、模型文件路径、执行标签、起止时间 | `main/TradeBotUtils.cpp:1902-1947` |
| model 文件 | 价差阈值、报价量、仓位上限、风控、EMA/深度参数（>2 token 的行是指标定义） | 启动 `main/TradeBotUtils.cpp:2065-2297`；SIGUSR2 重载 `:2382-2426` → `ThresholdSet::AddThreshold`（`:2765` 起） |
| `config/StrategyConfig.cfg` | `ACCOUNT`、`MAX_POS_SIZE`、`MAX_ORDERS`、`DSN` | `Strategies/ExecutionStrategy.cpp:65-70` |
| `contractfile` | tickSize、lotSize、交易所 | `common/Instrument.cpp:1574-1609` |
| `fee.csv` | 买卖费率、按手费用 | `main/TradeBotUtils.cpp:2460-2495` |
| `daily_init.<strategyID>` | 平均价差、两腿净仓、成本价、PnL | `Strategies/PairwiseArbStrategy.cpp:24-105` |

代码侧硬编码的有：保护腿对冲触发与价格、拒单上限、收盘前撤单、停止信号处理。

三条最容易误读的语义，都由代码决定，不由配置文件决定：

1. `ASK_MAX_SIZE = 0` 不是「ask 禁用」，而是「腿一不允许净开空，只能卖出已有净多」（§4）。
2. `UPNL_LOSS / STOP_LOSS / MAX_LOSS` 在基础 `PairwiseArbStrategy` 主链上不执行（§5.2）。
3. 模型键 `CROSS` 与对冲单的成交方式无关。`CROSS` 在代码里是订单命中类型 `OrderHitType`，`CommonClient::SendNewOrder` 把它映射成 `FAK`（`main/CommonClient.cpp:999-1001`）；模型键 `CROSS` 只被 `ExecutionStrategy::GetBidPrice/GetAskPrice` 读（`:1260/1391`），基础 Pairwise 不读（§6）。

`ACCOUNT` 是 tb 侧执行标签：它被逐字写进报单的 `AccountID` 字段（`main/CommonClient.cpp:964-965`），不是 CTP 账户。CTP 账户、BrokerID/InvestorID、RMS、账户持仓都在 ORS 侧；TradeBot 不读账户持仓与资金。

## 2. 源码树里的实际样例

以下文件都在 tbsrc 树内，可直接核对。生产实际用哪套由启动参数 `--controlFile` / `--configFile` 决定，源码不可证。

### 2.1 control

```text
controls/day/control.TB_PAIR_STRAT.92201
ag_F_6_SFE /home/hft/TB.ax3.SFE/bin/models/model.ag2506.ag2508.par.txt.92201 SFE 16 TB_PAIR_STRAT 0100 0700 ag_F_8_SFE
```

```text
controls/night/control.TB_PAIR_STRAT.92201
ag_F_6_SFE /home/hft/TB.ax3.SFE/bin/models/model.ag2506.ag2508.par.txt.92201 SFE 16 TB_PAIR_STRAT 1300 1830 ag_F_8_SFE
```

两行只差第 6、7 个 token（时段）。A 腿 base name 是 `ag_F_6_SFE`，B 腿是 `ag_F_8_SFE`（第 8 个 token）。第 4 个 token 是 `16`，它是 control 内的策略标签 `m_id`，**不是** daily_init 文件名用的 strategyID（§3.1）。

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

仓库内没有这三个数据文件，运行时分别位于 `/home/hft/tbdata/fee.csv`、`/home/hft/tbdata/contractfile`、`../data/daily_init.<strategyID>`。列语义见 §3.4–§3.6；具体取值由运行时文件提供，源码不可证。

## 3. 输入文件的格式与读取语义

### 3.1 control

`LoadControlFile` 只读第一行（`TradeBotUtils.cpp:1916`），空格分词，token 数 < 7 直接 `exit(1)`（`:1919-1924`）。

| token | 字段 | 语义 / 后续去向 |
|---|---|---|
| 0 | `m_baseName` | A 腿 base name，`AddInstrument` 解析为合约（`:2101`） |
| 1 | `m_modelFile` | 模型文件路径，原样 `open`，不拼接目录（`:1927`、`:2389-2392`） |
| 2 | `m_exchange` | 交易所名，映射成连接器的 `m_exchangeType`（`main/CommonClient.cpp:876-935`）；合约自身的交易所来自 contractfile（§3.5） |
| 3 | `m_id` | 策略标签，只进告警文本（`main/CommonClient.cpp:388`） |
| 4 | `m_execStrat` | 执行标签，`TB_PAIR_STRAT` 构造 `PairwiseArbStrategy`（`main/main.cpp:859-862`） |
| 5 | `m_startTime` | 开始时间 `HHMM` |
| 6 | `m_endTime` | 结束时间 `HHMM` |
| 7 | `m_secondName` | B 腿 base name；出现即 `pairStrat = true`（`:1933-1937`、`:2104-2106`） |
| 8 | `m_secondExchange` | B 腿交易所，只存不用（全树只有赋值，`TradeBotUtils.cpp:1942`） |

- 时间换算：`HHMM → ((HHMM/100)*3600 + (HHMM%100)*60)*1000` 毫秒（`:2689-2690`）。
- 收盘阈值由 token 6 派生：`m_endTime = 收盘 − 180000` 毫秒、`m_endTimeAgg = 收盘 − 60000` 毫秒（`ExecutionStrategy.cpp:44-47`）。即「收盘前 3 分钟 / 1 分钟」只跟 control 写的收盘时间有关，与交易所日历无关。
- 腿合约：`AddInstrument(baseName)` 按运行日解析成具体合约（`:2098-2106`）。具体是哪个月份合约取决于运行日期与 instrument 配置文件，源码不可证。

### 3.2 model

- 两个解析入口对阈值行的规则一致：启动时 `LoadModelFile` 解析（`TradeBotUtils.cpp:2065-2297`），`SIGUSR2` 重载时 `LoadThresholds` 解析（`:2382-2426`）。
- 按 token 数分流（启动入口）：`#` 行只认 `#DEP_STD_DEV` / `#LOOKAHEAD` / `#TRGT_STD_DEV`（`:2160-2162`）与 `#STD` 映射（`:2171-2174`），其它 `#` 行跳过；非 `#` 行中，token 数 ≤ 2 的是 `key value` 阈值（`:2289-2295`），token 数 > 2 的是指标/腿定义行（如 `ag_F_6_SFE FUTCOM Dependant 0 MID_PX`，`:2187-2287`）。重载入口只处理 ≤2 的阈值行（`:2417-2420`），不重建指标。
- 未知键直接终止进程：`AddThreshold` 的 else 分支打印 `Unknown Threshold Type` 后 `exit(1)`（`:3255-3260`）。所以 model 文件里写错/写多的键会让进程起不来，不存在「忽略未知键」的宽松行为。
- 值解析：整数键用 `atoi`、浮点键用 `atof`，同一键的类型由解析代码决定，不能按业务直觉假设；各键属于哪一类见 §4 的「代码实际行为」列。
- **键序敏感**，因为两个键带副作用：
  - `SIZE` 会同时写 `BEGIN_SIZE`，并在 `BID_SIZE`/`ASK_SIZE` 仍为 0 时把它们设为 `SIZE`（`:2767-2774`）。
  - `MAX_SIZE` 会算 `SMS_RATIO = MAX_SIZE/SIZE`，并在 `BID_MAX_SIZE`/`ASK_MAX_SIZE` 仍为 0 时把它们设为 `MAX_SIZE`（`:2779-2787`）。
  - 因此 `ASK_MAX_SIZE 0` 只有在它出现在 `MAX_SIZE` **之后**才保持 0；写在前面会被 `MAX_SIZE` 覆盖，完全省略则继承 `MAX_SIZE`。
- `MAX_QUOTE_LEVEL` 解析后还会抬高盘口档位：`m_instru->m_level = max(m_level, MAX_QUOTE_LEVEL)`（启动 `:2293-2294`、重载 `:2423-2424`）；`m_level` 默认 3（`common/Instrument.cpp:57`）。
- 两腿共用同一个 `ThresholdSet`（`ExecutionStrategy.cpp:41`，两个 `ExtraStrategy` 用同一份 `simConfig`），model 参数对两腿同值；只是价格/数量用途不同。

### 3.3 StrategyConfig.cfg

- 相对路径硬编码 `./config/StrategyConfig.cfg`（`ExecutionStrategy.cpp:65`），格式 `key=value`，`#` 与 `;` 为注释（`common/ConfigfileReader.cpp:39-53`）；文件打不开直接 `exit(1)`。
- `ACCOUNT` → `m_account`（`:66`），进报单 `AccountID`。
- `MAX_POS_SIZE` → `m_maxPosSize`，再换算 `m_maxTradedQty`：按手数报单时为手数，否则 × `lotSize`（`:67`、`:70`）。
- `MAX_ORDERS` → `m_maxOrderCount`（`:68`）。
- `DSN` → `m_dsn`（`:69`），只用于 daily_init 落库（`PairwiseArbStrategy.cpp:1065`、`:1133`）。
- `MAX_POS_SIZE` / `MAX_ORDERS` 的比较点只在 `CheckSquareoff`（`ExecutionStrategy.cpp:2188`），基础 Pairwise 不执行该函数（§5.2）。

### 3.4 fee.csv

- 路径 `/home/hft/tbdata/fee.csv`（`TradeBotUtils.cpp:2463`），逗号分隔，按列号取：

| 列 | 含义 |
|---|---|
| 0 | 交易所 |
| 1 | 合约代码 |
| 2 | 买手续费率（× 成交金额） |
| 3 | 卖手续费率（× 成交金额） |
| 4 | 买按手费用 |
| 5 | 卖按手费用 |

- 匹配：第 1 列与 `m_instru->m_instrument` 做前缀比较 `strncmp(..., strlen(Tokens[1]))`（`:2480`）；全表不命中 `exit(1)`（`:2490-2494`）。
- 第 6 列及以后不读（`:2482-2485` 只取 2–5 列）。
- 消费点：`ExecutionStrategy::CalculatePNL`（`ExecutionStrategy.cpp:1218-1226`、无参版本 `:2126-2152`）与 `ExtraStrategy::GetRealPnl`（`ExtraStrategy.cpp:627-636`），合计进 `m_unrealisedPNL / m_netPNL`。因此费率只影响 PnL 数值与基于 PnL 的告警，不影响报价、对冲与下单价格。
- 合约乘数不在 fee.csv，见 §3.5。

### 3.5 contractfile

- 路径 `/home/hft/tbdata/contractfile`（`Instrument.cpp:1577`），空格分隔；打不开 `exit(1)`（`:1579-1583`）。
- 列：0 base name、1 tickSize、2 lotSize、3 交易所、5 类型；索引 4 是期权行权价间距，只有 `FillOptionStrikeSpread` 读（`:1568`）。
- 匹配：`m_exchFlag != '0'` 时 base name 全等，否则前缀相等（`:1594`）。
- 读到后仍为 `-1` 的 tickSize/lotSize 也 `exit(1)`（`:1678-1682`）。
- 交易所决定 `m_sendInLots`：SFE/INE/DCE/CFFEX/ZCE/GFEX 等为 true（`:1614-1618`、`:1665-1670`），SH/SZ 为 false（`:1620-1621`）。`m_sendInLots = true` 时 `m_priceMultiplier = m_lotSize`（`:428-429`），即 PnL 按「价差 × 乘数」计算。
- tickSize 的消费点：`SLOP × tick`（`PairwiseArbStrategy.cpp:805/824`）、`AVG_SPREAD_AWAY × tick`（`:872`）、`FADE_TICKS × tick`（`:1314/1333`）。

### 3.6 daily_init

- 路径 `../data/daily_init.<m_strategyID>`（`PairwiseArbStrategy.cpp:24`）。`m_strategyID` 来自命令行 `--strategyID`（`main/main.cpp:703-706`），与 control 的 `m_id` 无关。
- 读取时只取第一条数据行（`:44` `mx_daily_init2.begin()->second`），不校验行内 `StrategyID` 是否等于当前策略。
- 列（写：`SaveMatrix2`，`:1102-1119`；读：构造函数，`:45-105`）：

| 列 | 读入变量 | 语义 |
|---|---|---|
| `StrategyID` | 不读 | 保存时写 `m_strategyID`（`:1107`） |
| `2day` | `netpos_2day1` | 叠加到 A 腿净仓 |
| `avgPx` | `avgSpreadRatio_ori`、`avgSpreadRatio` | 平均价差初值（`:47-48`） |
| `m_origbaseName1` / `m_origbaseName2` | 不读 | 只写（`:1109-1110`） |
| `ytd1` | `netpos_ytd1` | A 腿历史净仓 |
| `ytd2` | `netpos_agg2` | B 腿历史净仓 |
| `px1` / `px2` | 各腿持仓成本价 | 用于初始化腿的 buy/sell 价格与数量（`:69-99`） |
| `max_pnl` / `pnl` | `m_maxPNL` / `m_pnl` | 累计 PnL 与峰值（`:67-68`） |

- 净仓映射：A 腿 `m_netpos = m_netpos_pass = ytd1 + 2day`，`m_netpos_pass_ytd = ytd1`（`:52-54`）；B 腿 `m_netpos = m_netpos_agg = ytd2`（`:55-56`）。
- `2day` 语义：代码里唯一作用是「叠加到 A 腿净仓」。保存时该列恒写 `0`（`:1108`），软件自己写出的恢复文件里 2day 永远为 0；非 0 只能由外部写入。
- 保存时机：只在 `HandleSquareoffNow`（`:1066`）——写文件 + `UPDATE tbhft_strategy SET posdetail = ...`（`:1133`）。盘中异常退出不会更新恢复文件。
- 文件缺失、两腿 base name 相同、缺必需列，均 `exit(-1)`（`:25-33`、`:34-42`、`:58-62`、`:101-105`）。其中 `px1/px2/max_pnl/pnl` 是必需列，不是可选列。

## 4. 业务表：每个参数由谁读、怎么用

「来源」列指该值的输入文件；标「代码」的项是硬编码行为，没有配置项。

| 参数 | 业务含义 | 代码实际行为（file:line） | 来源 |
|---|---|---|---|
| A 腿 | 报价腿 | `AddInstrument` 解析后作为 `simConfig.m_instru`；被动报价只发在 `m_firstStrat`（`PairwiseArbStrategy.cpp:335/392`） | control token 0 |
| B 腿 | 保护腿 | 作为 `m_instru_sec` 赋给 `m_secondStrat->m_instru`（`:14`）；只做对冲（`:805/824`）和提供深度价（`:1314/1333`），不发被动报价 | control token 7 |
| 策略类型 | 执行标签 | `TB_PAIR_STRAT` → `new PairwiseArbStrategy`（`main/main.cpp:859-862`） | control token 4 |
| 交易时段 | 起止 | `HHMM → ms`（`TradeBotUtils.cpp:2689-2690`）；收盘前 3 分钟/1 分钟阈值由结束时间派生（`ExecutionStrategy.cpp:44-47`） | control token 5/6 |
| `SIZE` | 单次报价基准量 | 读入即 `BEGIN_SIZE = SIZE`；`BID_SIZE`/`ASK_SIZE` 仍为 0 时取 `SIZE`（`TradeBotUtils.cpp:2767-2774`）；参与对冲阈值 `max(SIZE,BID_SIZE,ASK_SIZE)`（`PairwiseArbStrategy.cpp:130-131`） | model |
| `BEGIN_SIZE` | 起始仓位分档 | 只写 `m_tholdBeginPos`（`:1270/1276`），Pairwise 主链不再读 | model |
| `MAX_SIZE` | 单边仓位缺省上限 | `SMS_RATIO = MAX_SIZE/SIZE`，并给 `BID_MAX_SIZE`/`ASK_MAX_SIZE` 兜底（`TradeBotUtils.cpp:2779-2787`）；按手数报单时 `m_tholdMaxPos` 取 `max(BID_MAX_SIZE,ASK_MAX_SIZE)` 而非 `MAX_SIZE`（`PairwiseArbStrategy.cpp:1266-1278`） | model |
| `BID_SIZE` | 买单笔量 | `bid_qty = BID_SIZE`，再被 `BID_MAX_SIZE - netpos - buyOpenQty` 截断（`:388-390`） | model |
| `ASK_SIZE` | 卖单笔量 | `ask_qty = ASK_SIZE`，再被 `ASK_MAX_SIZE + netpos - sellOpenQty` 截断（`:331-333`） | model |
| `BID_MAX_SIZE` | 净多上限 | 买分支门 `netpos < BID_MAX_SIZE`（`:355`）、发单上限（`:357/389`）；同时是 place/remove 插值分母 `max(BID_MAX_SIZE,ASK_MAX_SIZE)`（`:1269`） | model |
| `ASK_MAX_SIZE` | 净空上限；`0` = 不允许净开空 | 卖分支门 `-netpos < ASK_MAX_SIZE`（`:295`）。为 0 时：净空 `-netpos>0` 不成立、空仓 `0<0` 不成立，只有净多才允许卖，且卖量 `ASK_MAX_SIZE + netpos - sellOpenQty = netpos - sellOpenQty`，只减多不新开空（`:331-333`） | model |
| `MAX_QUOTE_LEVEL` | 报价档位数 | 档位循环上界（`:280`）；大于 3 时抬高 `Instrument::m_level`（`TradeBotUtils.cpp:2293-2294`、`:2423-2424`；默认 3，`common/Instrument.cpp:57`） | model |
| `SUPPORTING_ORDERS` | 同向在途单上限 | 判据是 `openOrders > SUPPORTING_ORDERS` 才停发，改为「目标价更优且该价位无单则撤最远一单」（`:299-328`、`:357-384`）；因此同向最多同时挂 `SUPPORTING_ORDERS + 1` 张 | model |
| `BEGIN_PLACE` | 空仓时的入场阈值 | 净仓为 0 时 bid/ask place 均取它（`:1283-1289`）；卖门 `ShortSpreadRatio > avg + place`（`:289`）、买门 `LongSpreadRatio < avg - place`（`:350`） | model |
| `LONG_PLACE` | 净多端买侧阈值端点 | 净多时 `bidPlace = BEGIN_PLACE + (LONG_PLACE-BEGIN_PLACE)*netpos/maxPos`（`:1292`）；净空时同一插值用于 `askPlace`（`:1301`） | model |
| `SHORT_PLACE` | 净空端卖侧阈值端点 | 净多时 `askPlace = BEGIN_PLACE - (BEGIN_PLACE-SHORT_PLACE)*netpos/maxPos`（`:1294`）；净空时用于 `bidPlace`（`:1299`） | model |
| `BEGIN_REMOVE` | 空仓时的撤单阈值 | 净仓为 0 时 bid/ask remove 均取它（`:1286-1288`）；命中只撤单（`:258/269`） | model |
| `LONG_REMOVE` / `SHORT_REMOVE` | 撤单阈值端点 | 与 place 同构的线性插值（`:1293/1295/1300/1302`）；命中只撤单，不平仓 | model |
| `ALPHA` | 平均价差 EMA 系数 | 只在 A 腿行情上更新：`avgSpreadRatio_ori = (1-ALPHA)*avg + ALPHA*curr`，`avgSpreadRatio = avgSpreadRatio_ori + tValue`（`:885-889`）。每收到一条 A 腿行情更新一次，与墙钟无关；半衰期 = ln2/ALPHA 次 A 腿更新（仓库 model 的 0.0000240672 约 2.9 万次） | model |
| `TVAR_KEY` | 运行时价差偏移开关 | >0 时初始化 `tvar` 并从共享内存读 `tValue`（`ExecutionStrategy.cpp:101-107`；`PairwiseArbStrategy.cpp:851-860`）；不配置时 `tValue` 恒 0（`PairwiseArbStrategy.h:76`） | model |
| `AVG_SPREAD_AWAY` | 价差偏离失效阈值 | `abs(currSpread - avgSpread) > tickSize * AVG_SPREAD_AWAY` → `HandleSquareoffNow()`：撤全部挂单、置 deactive、写 daily_init（`:872-883`、`:1051-1068`） | model |
| `FIX_SIZE` | 深度价累计量 | `calculate_vwap_px` 从最优档累加，累计量首次 ≥ `FIX_SIZE` 的档位价作为 `vwap_bid`/`vwap_ask`（`:1311-1347`）；未配置时 1（`TradeBotUtils.h:518`） | model |
| `FADE_TICKS` | 深度不足时的退档数 | 累计量始终不足 `FIX_SIZE`（或该侧盘口为空）时，取最末有效档 ∓ `FADE_TICKS × tick`（`:1314/1333`）；未配置时 1.0（`TradeBotUtils.h:534`） | model |
| `SLOP` | 追价斜率（tick） | 对冲/平仓价 = 对手价 ∓ 第 n 次 × `SLOP` × tick（`:805/824`）；平仓走腿一（`:661/676`）、停止态对冲（`:550/557`）、deactive 反向单（`:460/467`）。`m_agg_repeat` 每轮 `SendOrder` 归零（`:407`），信号恢复置 1（`:1024`） | model |
| `HEDGE_THRES` | 敞口对冲阈值 | `m_hedge_thres_qty = HEDGE_THRES × max(SIZE,BID_SIZE,ASK_SIZE)`（`:130-131`），构造时算一次；`abs(Exposure()) ≥ 该值` 即对冲（`:780`）。整数敞口下 `HEDGE_THRES=0.5, SIZE=3` 时阈值为 1.5，敞口需到 2 才触发 | model |
| `MAX_DRAWN_DOWN` | 回撤告警阈值 | `maxPNL - netPNL ≥ 阈值` → 只写日志 + 监控告警（`:1427-1437`）；不改状态、不撤单、不平仓。未配置为 -1（`TradeBotUtils.h:521`），条件不成立 | model |
| `PRICE_RATIO` | 腿二价格换算 | 只出现在腿二成交日志的 spread 计算（`:434/439`），不参与下单、对冲数量与 PnL | model |
| `QUOTE_MAX_QTY` | 反手报价量取持仓量 | 只在 `ExecutionStrategy::SendBidOrder/SendAskOrder` 里读（`:1334/1464`）；Pairwise 走 `ExtraStrategy::SendBidOrder2/SendAskOrder2`，不读（§6） | model |
| `USE_PERCENT` / `PERCENT_SIZE` | 按盘口均量百分比报单 | 出现 `PERCENT_SIZE` 即置 `USE_PERCENT = true`（`TradeBotUtils.cpp:2833-2837`）；只在 `SendBidOrder/SendAskOrder`（`ExtraStrategy.cpp:44-51/97-104`、`ExecutionStrategy.cpp:1317-1323`）里算量，Pairwise 的 2 号变体不读 | model |
| `UPNL_LOSS` / `STOP_LOSS` / `MAX_LOSS` | 亏损/止损限额 | 只在 `ExecutionStrategy::CheckSquareoff` 比较（`:2188/2306`），而该函数在 Pairwise 主链不被调用（§5.2） | model |
| 对冲触发 | — | 腿一订单全成即触发（`:759-767`）；腿二撤单或任一腿成交后，看敞口 ≥ `m_hedge_thres_qty`（`:780`），或敞口 ≠ 0 且距上次成交/对冲 ≥ 10ms（`:786`）；流控错误后 1 秒内不做对冲/平仓（`:749-753`，时间戳在 `:626-629`） | 代码 |
| 对冲成交方式 | — | 对冲单以 `CROSS` 类型发出，`CommonClient::SendNewOrder` 把 `CROSS` 映射为 `FAK`、其余 `DAY`（`main/CommonClient.cpp:999-1001`）；所以对冲单是「立即成交否则撤销」，不挂单 | 代码 |
| 对冲在途上限 | — | 硬编码 2：`sellOpenOrders < 2`（`:802`）、`buyOpenOrders < 2`（`:820`） | 代码 |
| 数量比例 | 1:1 | `Exposure() = A.netpos + B.netpos - B.sellOpenQty + B.buyOpenQty`（`:641-646`），对冲量直接取 `Exposure()`（`:805/824`），两腿净仓始终相抵；`PRICE_RATIO`、`LEG1_MULTI`、`LEG2_MULTI` 不参与数量 | 代码 |
| 正常差价 | `mid(A) − mid(B)` | `currSpreadRatio`（`:868`）；`expectedRatio` 同值，仅用于日志 | 代码 |
| 平均差价初值 | — | `daily_init` 的 `avgPx` → `avgSpreadRatio_ori` 与 `avgSpreadRatio`（`:47-48`） | daily_init |
| 报价腿撤单 | — | `CROSS/MATCH` 类型未成交单每轮全撤（`:228-243`）；价差越过 remove 阈值即撤（`:258/269`）；净仓触到上限时撤该侧全部（`:342-346/399-403`） | 代码 |
| 拒单上限 | 200 | 见 §5.3 | 代码 |
| 手续费 | — | `fee.csv` → PnL（§3.4），不影响下单 | fee.csv |
| 合约乘数 | — | `contractfile` 第 3 列 → `m_lotSize` → `m_priceMultiplier`（`Instrument.cpp:1597/428-429`） | contractfile |
| 隔夜 | — | 没有强制平仓：收盘前 1 分钟只撤单、停策略、存恢复文件（`:963-980`），持仓留给次日从 daily_init 读回 | 代码 |
| 审计 | — | 状态变化只出现在 `TBLOG`、监控共享内存（`SendMonitor*`）、daily_init 文件与 DB 行；没有结构化事件流 | 代码 |

## 5. 风控与生命周期

### 5.1 执行链

报价入口只有一个：行情簿显著更新 → `IndicatorCallBack`（`main/CommonClient.cpp:772`）→ 对 arb 策略调用 `SetTargetValue`（`main/main.cpp:378-381`；与普通策略不同，这里不看 `CalculateTargetPNL` 的返回值）→ 受 `!m_onFlat && m_Active` 与 cross-book 条件门控后调用虚函数 `SendOrder()`（`ExecutionStrategy.cpp:463-482`）→ `PairwiseArbStrategy::SendOrder`。`m_Active` 因此是报价的总开关：Live 模式构造后它是 false（`ExecutionStrategy::Reset`，`:385-389`），Sim 模式为 true；Live 下要等 `SIGUSR1` 才置 true（`main/main.cpp:156`）。

`ExecutionStrategy::MDCallBack`（`:783-832`，内部会 `CalculatePNL` 和 `CheckSquareoff`）在 Pairwise 上不可达：`PairwiseArbStrategy::MDCallBack`（`:839-917`）是重写，只调用两腿的 `ExtraStrategy::MDCallBack`，不调用基类版本。

### 5.2 亏损类限额：配置存在，主链不执行

`ExecutionStrategy::CheckSquareoff` 是 `MAX_LOSS` / `UPNL_LOSS` / `STOP_LOSS` / `MAX_ORDERS` / `MAX_POS_SIZE` 的比较点（`ExecutionStrategy.cpp:2177-2368`）；其它策略类自己重写了同名函数，与本策略无关。全树的调用点只有：

```text
ExecutionStrategy.cpp:809         基类 MDCallBack（Pairwise 重写了，不走）
MultipleInstrumentExecutionStrategy.cpp:793   另一策略
HitStrategy.cpp:379               另一策略
ExtraStrategy.cpp:511             被注释掉的调用
```

两腿的 `ExtraStrategy::MDCallBack` 里 `CheckSquareoff( up ) ;` 是注释（`ExtraStrategy.cpp:511`），Pairwise 也不调用基类 `MDCallBack`。因此：

```text
UPNL_LOSS / STOP_LOSS / MAX_LOSS   配置存在，基础 Pairwise 不执行
MAX_ORDERS / MAX_POS_SIZE          同上（只在 CheckSquareoff 内比较）
```

补充一点，避免误判：这些限制一旦真的被调用，`CheckSquareoff` 会在置 `m_onExit/m_onCancel/m_onFlat` 之后调用虚函数 `HandleSquareoff()`（`:2365`）——在 Pairwise 上就是撤两腿全部挂单并进入 waiting_stop（`PairwiseArbStrategy.cpp:1036-1049`），它不平仓，平仓靠 waiting_stop 的对冲与 `Flat()`。但基础 Pairwise 主链根本不调用 `CheckSquareoff`，所以这段逻辑对 Pairwise 完全不发生。若业务需要止损，必须明确由哪一层执行。

### 5.3 拒单上限 200

- 常量 `#define REJECT_LIMIT 200`（`ExecutionStrategy.cpp:19`；`PairwiseArbStrategy.cpp:7` 还重复定义了一次但本文件未使用）。
- 计数：两腿各自在基类 `ORSCallBack` 里累加 `m_rejectCount`（`:1075/1108/1120/1128/1160`），Pairwise 每次回报后合计两腿（`PairwiseArbStrategy.cpp:616`）。
- 执行点：`ExecutionStrategy::SetTargetValue`（Pairwise 未重写该方法），由 §5.1 的 IND 回调驱动。
- 动作分两级：
  - `m_rejectCount > 100`（`REJECT_LIMIT - 100`）：只 `SendAlert` + 日志（`:441-445`），不改变状态。
  - `m_rejectCount > 200`：置 `m_onCancel = m_onFlat = true`、`m_Active = false`，发告警（`:483-490`）。本轮 `SendOrder` 已经先执行过（`:480` 在 `:483` 之前）。
- 之后的实际效果：`m_Active = false` 是真正的锁存——`SetTargetValue` 的门控因此不再调用 `SendOrder`，回报改走 `ORSCallBackDeactive`：新到的下单确认立即撤（`:498-509`），新到的成交按 `SLOP` 反向 `CROSS` 平掉（`:448-474`）。**不会**主动撤掉已挂在簿上的存量单，也不主动平掉存量持仓；`m_onFlat` 还会在下一次行情回调被两腿状态覆盖（`:861`）。恢复靠 `SIGUSR1` 置回 active（`main/main.cpp:151-158`）。

### 5.4 价差偏离 AVG_SPREAD_AWAY

`abs(currSpreadRatio - avgSpreadRatio) > tickSize * AVG_SPREAD_AWAY` → 置 `is_valid_mkdata = false`，若当前 active 则 `HandleSquareoffNow()` 并发监控告警，然后 `return`（不更新 EMA、不推收盘检查）（`PairwiseArbStrategy.cpp:872-883`）。`HandleSquareoffNow` 的动作：撤两腿全部挂单、置 `m_Active = false`、写 daily_init（文件 + DB）、上报策略状态（`:1051-1068`）。这是「策略退出」，不是「暂停报价」。

### 5.5 回撤 MAX_DRAWN_DOWN

`maxPNL - netPNL ≥ MAX_DRAWN_DOWN` 时只写日志、发监控告警（`mlog` 存在时），不改状态、不下单（`:1427-1437`）。`maxPNL` 在同函数里随 `netPNL` 新高更新（`:1438-1441`）。默认 -1 关闭。

### 5.6 收盘：3 分钟与 1 分钟

两个阈值都从 control 的结束时间派生（`ExecutionStrategy.cpp:44-47`），并只在 `PairwiseArbStrategy::MDCallBack` 尾部检查（`:915-916`），所以只在有行情回调时推进。

- `EndTimeEpoch`（收盘前 3 分钟，`:982-1019`）：
  - 还有未成交挂单：若所有挂单都已确认，`CancelAllUnTradeOrders()` 全撤；仍有在途单则等下一轮。
  - 无挂单且 `A.netpos + B.netpos == 0`：`HandleSquareoffNow()`。
  - 无挂单但净仓不平：置 `m_Active = false`（不发新单、不平仓），并用函数内 `static` 计数器累计调用次数，超过 10 次才 `HandleSquareoffNow()` + 告警（`cnt` 不复位）。
- `EndTimeAggEpich`（收盘前 1 分钟，`:963-980`）：置 `m_aggFlat = true`、`m_onExit/m_onCancel/m_onFlat = true`，然后 `HandleSquareoffNow()`。函数名与注释写的是「aggressive flat」，但 `HandleSquareoffNow` 只撤单、置 deactive、存恢复文件，**不下平仓单**；因此收盘不保证平仓。

### 5.7 停止信号与 waiting_stop

- `SIGTSTP`（或 `SIGTERM` 且符号命中）→ `Strategy->HandleSquareoff()`（`main/main.cpp:142-148`）。
- `PairwiseArbStrategy::HandleSquareoff`（`:1036-1049`）：`Exposure() == 0` 且无未成交挂单 → 直接 `HandleSquareoffNow()`；否则置 `m_wating_stop = true` 并全撤。
- waiting_stop 期间：`SendOrder` 只在敞口为 0 时退出，不发新报价（`:207-214`）；成交回报触发的处理里，敞口为正用腿二卖 `CROSS`、为负用腿二买 `CROSS` 补齐，敞口归零即退出（`:529-566`）。
- `SIGUSR1` → 置 `m_Active = true` 并 `HandleSquareON()`（`:151-158`），Pairwise 在此把 `m_agg_repeat` 复位为 1（`:1024`）。这是 Live 模式下从「不报价」进入「报价」的唯一入口——启动、拒单上限停牌、收盘停牌之后都靠它放行。
- `SIGUSR2` → `LoadThresholds(simConfig)` 重载 model 文件（`main/main.cpp:169-171`），运行期改参数不用重启；但 `m_hedge_thres_qty` 是构造时算好的副本（`PairwiseArbStrategy.cpp:130-131`），重载后不会跟着变。

### 5.8 恢复文件与重启

daily_init 只在 `HandleSquareoffNow` 时更新（§3.6）。次日起动时读回 `avgPx`、两腿净仓、成本价与 PnL；文件缺失或缺列直接 `exit(-1)`，不会带着空状态启动。策略的 `m_test_pnl` 由「是否读到 `px1 px2 max_pnl pnl`」决定（`:64-68`），保存时据此决定是否写出这 4 列（`:1103-1119`）。

## 6. 解析但在基础 Pairwise 主链没有消费者的键

| 键 | 解析点 | 为什么没有消费者 |
|---|---|---|
| `CROSS`、`CLOSE_CROSS`、`MAX_CROSS`、`MAX_LONG_CROSS`、`MAX_SHORT_CROSS` | `TradeBotUtils.cpp:2888/2894/2926/2955/2957` | `m_thold->CROSS`/`CLOSE_CROSS` 只在 `ExecutionStrategy::GetBidPrice/GetAskPrice` 里读（`:1260/1391`）。Pairwise 用 `GetBidPrice_first/GetAskPrice_first`（`PairwiseArbStrategy.cpp:1160-1198`）定被动价，且走 `ExtraStrategy::SendBidOrder2/SendAskOrder2`，不经过这两个函数 |
| `LEG1_MULTI`、`LEG2_MULTI`、`HEDGE_RATIO` | `:3129/3131/3133` | 全树只有解析，无读取点 |
| `HEDGE_SIZE_RATIO` | `:3139` | 只在 ETF 变体 `PairwiseArbETFStrategy.cpp:120` 等读；基础 Pairwise 用 `Exposure()` |
| `PIL_FACTOR` | `:2886` | 只在 Bonds/MMF/Comms 被动策略读（`BondsPassiveStrategy.cpp:37` 等） |
| `OPP_QTY` | `:2907` | 只在 FAK/Aggressive/Bonds/MMF/Twap 读 |
| `QUOTE_MAX_QTY` | `:2808` | 只在 `ExecutionStrategy::SendBidOrder/SendAskOrder` 读（`:1334/1464`）；`ExtraStrategy` 里对应分支被注释（`ExtraStrategy.cpp:61/113`） |
| `PERCENT_SIZE`（连带 `USE_PERCENT`） | `:2833-2837` | 只在 `SendBidOrder/SendAskOrder` 与 `ExtraStrategy::SendBidOrder/AskOrder` 算量（`:44-51/97-104`）；Pairwise 用 2 号变体，量取 `BID_SIZE/ASK_SIZE` |
| `BEGIN_SIZE` | `:2775` | 只写 `m_tholdBeginPos`（`PairwiseArbStrategy.cpp:1270/1276`），主链无读取 |
| `MAX_SIZE` | `:2779` | 只作 `BID_MAX_SIZE`/`ASK_MAX_SIZE` 兜底，以及非按手数报单时的 `m_tholdMaxPos`（`:1275`）；SFE 期货按手数报单，走 `:1269` 分支 |
| `MAX_ORDERS` | `:2854` | 只有 `EquityQuotingStrategy.cpp:100/155` 读 |
| `BEFORE_END_TIME` | `:3137` | 只有 `TwapStrategy` / `PassiveHedging*` 的构造函数用；Pairwise 用固定的 180000/60000 毫秒 |
| `MIN_PRICE` / `MAX_PRICE` | `:2924/2919` | 只在 `ExecutionStrategy::CheckSquareoff` 的价格边界里比较（`:2272-2290`），该函数在 Pairwise 不可达 |
| `CONST` | `:3166` | 只进 `CalculatePNL` 的目标价换算（`TradeBotUtils.cpp:4070`），Pairwise 不使用 `targetPrice` |
| `UPNL_LOSS` / `STOP_LOSS` / `MAX_LOSS` | `:2911/2913/2915` | 只在 `CheckSquareoff` 比较（`:2188/2306`），主链不调用（§5.2） |
| control token 8（`m_secondExchange`） | `TradeBotUtils.cpp:1942` | 全树只有赋值，无读取点 |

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
  构造/daily_init  11-141
  SendOrder        204-410
  Exposure         641-646
  Flat / ShouldFlat 648-713
  ShouldHedge      741-795
  Hedge            797-838
  MDCallBack       839-917
  EndTimeAggEpich  963-980
  EndTimeEpoch     982-1019
  HandleSquareoff  1036-1049
  HandleSquareoffNow 1051-1068
  SaveMatrix2      1095-1145
  GetBid/AskPrice_first 1160-1198
  SetThresholds    1260-1304
  calculate_vwap_px 1307-1352
  UpdateNetPnl     1421-1449

Strategies/ExecutionStrategy.cpp
  头文件常量/账户   16-19
  收盘阈值          44-47
  StrategyConfig    65-70
  fee 字段          391-393
  SetTargetValue    431-491
  MDCallBack        783-832
  拒单计数          1075/1108/1120/1128/1160
  CalculatePNL      1218-1226 / 2126-2152
  CheckSquareoff    2177-2368

Strategies/ExtraStrategy.cpp
  SendOrder(空)     9-11
  SendBid/AskOrder2 140-200
  SendNewOrder      202-280
  MDCallBack        489-542
  GetRealPnl        627-636

main/CommonClient.cpp
  IND 回调          772
  AccountID         964-965
  CROSS → FAK       999-1001

main/main.cpp
  停止/恢复/重载    142-171
  SetTargetValue 调用 378-381
  strategyID 入参   703-706
  TB_PAIR_STRAT 构造 859-862

main/TradeBotUtils.cpp
  control 解析      1902-1947
  model 解析（启动）2065-2297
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

运行时文件（仓库内没有，值由运行时文件决定）
  /home/hft/tbdata/fee.csv
  /home/hft/tbdata/contractfile
  ../data/daily_init.<strategyID>
```
