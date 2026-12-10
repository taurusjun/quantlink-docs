# 002 权威方法可达性：`PairwiseArbStrategy` / `ExecutionStrategy`

- 状态：current
- 日期：2026-12-09
- 基准：`/Volumes/DevDisk/git/quantlink-legacy/company/tb_origin/tbsrc`
- CTP 行情产出（公司 ORS）：`/Volumes/DevDisk/fin/fromCompany/gitrepo/ors/China`
- 用途：本文件是「方法是否存在、在 PairArb 路径上是否可达」的唯一 owner。回答的是「这段代码到底会不会执行」；行为语义与配置值域见 `001`，我们与权威的差距见 `004`。

## 0. 口径

### 0.1 路径定义

「PairArb 路径」= control 文件里 `execStrat == "TB_PAIR_STRAT"` 时的那条链：

```text
main.cpp:859-862      new PairwiseArbStrategy(client, simConfig+i)，并置 useArbStrategy = 1
Pair.cpp:11-18        构造两条腿 ExtraStrategy；leg B 的 m_instru 取 m_instru_sec
main.cpp:1056         client->Initialize(&MDcallback, &ORScallback, &IndicatorCallBack, &AuctionCallBack, ...)
main.cpp:378-381      IndicatorCallBack → SetTargetValue（arb 分支跳过 CalculateTargetPNL）
Exec.cpp:480          SetTargetValue → SendOrder()（虚）→ Pair.cpp:204
main.cpp:281-295      ORScallback：useArbStrategy 时不分订单归属，一律 configParams->m_simConfig->m_execStrategy->ORSCallBack
main.cpp:257-270      MDcallback → MDCallBack（虚）
main.cpp:142-158      SIGTSTP 或 SIGTERM（符号命中）→ HandleSquareoff；SIGUSR1 或 SIGRTMIN（符号命中）→ HandleSquareON
main.cpp:160-167      37 或 36（符号命中）→ 置 m_aggFlat 后 HandleSquareoff
main.cpp:169-178      SIGUSR2 → 重载阈值
```

两条腿是独立的 `ExtraStrategy` 对象，各自持 `m_ordMap`/`m_bidMap`/`m_askMap`；本表判定「某个方法是否执行」时，必须区分**基类版本**与**腿上的 `ExtraStrategy` 版本**，二者同名不同体（见附录 A）。

### 0.2 缩写

| 缩写 | 文件 |
|---|---|
| `Pair.h` / `Pair.cpp` | `Strategies/include/PairwiseArbStrategy.h` / `Strategies/PairwiseArbStrategy.cpp` |
| `Exec.h` / `Exec.cpp` | `Strategies/include/ExecutionStrategy.h` / `Strategies/ExecutionStrategy.cpp` |
| `Extra.h` / `Extra.cpp` | `Strategies/include/ExtraStrategy.h` / `Strategies/ExtraStrategy.cpp` |
| `main.cpp` | `main/main.cpp` |
| `CC.cpp` | `main/CommonClient.cpp` |
| `TBU.h` | `main/include/TradeBotUtils.h` |
| `TBU.cpp` | `main/TradeBotUtils.cpp` |
| `Instr.cpp` | `common/Instrument.cpp` |
| `orderresponse.h` | `hftbase/CommonUtils/include/orderresponse.h` |

### 0.3 状态

| 状态 | 含义 |
|---|---|
| `ported` | 在 PairArb 路径上执行，且 `010` 里有对应设计元素（注明节号；`009` 的节写全 `009 §x`） |
| `implicit` | 在路径上执行，但没有同名设计元素，行为由别的机制覆盖（注明覆盖者） |
| `monitor` | 在路径上执行，只上报/打印/写外部槽位，不参与决策 |
| `dead` | 不执行，或执行也不产生行为：无调用点、调用点被注释、只有声明无定义、函数体为空、返回值被丢弃且无副作用、分支在当前数据形态下永不命中 |
| `unreachable` | 有调用点，但在 PairArb 路径上走不到（虚覆写、静态绑定、类型/字段不符、前置门禁） |
| `out-of-scope` | 触发源在 PairArb 上不存在：属其它策略、改单、期权、外盘交易所专用 |
| `gap` | 行为存在，但默认配置下不触发/不改变结果；写明开关与默认值 |

判定纪律：

- 有调用点不等于可达：虚函数按实际覆写判定，非虚函数按静态绑定判定，`m_firstStrat->X()` 的解析结果按 `ExtraStrategy` 是否声明 `X` 判定；
- 开关一律写默认值与开启方式；默认值来自 `TBU.h` 构造期赋值；
- 节号引用：无前缀一律指 `010`；`009` 的节写全 `009 §x`；
- 注释不作为依据；本表只写代码事实。

## 1. `PairwiseArbStrategy`（41 个方法）

40 个有定义 + 1 个只有声明（`SendHedgeOrder`）。按定义行排列。

| # | 方法 | 声明 | 定义 | 状态 | 依据（调用点 / 门禁） |
|---|---|---|---|---|---|
| 1 | `PairwiseArbStrategy`（构造） | `Pair.h:19` | `Pair.cpp:9` | `ported`（§9.2、§9.5） | `main.cpp:861` 构造。构造期即 `LoadMatrix2(daily_init.<id>)`（`:24`）；缺文件/缺列/两腿同名 `exit(-1)`（`:32`、`:41`、`:61`、`:104`）；取 `std::map` 的 `begin()` 即数值最小 StrategyID 的数据行（`:44`）；`m_hedge_thres_qty = HEDGE_THRES * max(SIZE,BID_SIZE,ASK_SIZE)`（`:130-131`）；`:134-141` 上报 STATUS/POS/DETAIL 并写 tcache |
| 2 | `LoadMatrix<T>` | `Pair.h:21` | `Pair.cpp:145` | `dead` | 模板，全仓无调用点；构造用 `LoadMatrix2`、保存用 `SaveMatrix2` |
| 3 | `LoadMatrix2` | `Pair.h:22` | `Pair.cpp:170` | `ported`（§9.2） | `Pair.cpp:24`。列名取自表头、`TokenCount` 取自数据行（`:184`、`:190-196`），数据行 token 多于表头时 `mx_header[i]` 越界；不做 strategyID 匹配（调用侧只取 `begin()->second`，`:44`） |
| 4 | `SendOrder` | `Pair.h:26` | `Pair.cpp:204` | `ported`（§6.1、§6.2） | `Exec.cpp:480`（`SetTargetValue` 内虚调用）。`m_wating_stop` 时只做 `Exposure()==0 → HandleSquareoffNow`（`:207-214`）；`SetThresholds`（`:226`）、撤 CROSS/MATCH（`:228-243`）、`calculate_vwap_px`（`:245`）、报价循环（`:280-405`）、尾部 `Hedge()`（`:408`） |
| 5 | `HandlePassOrder` | `Pair.h:28` | `Pair.cpp:412` | `dead` | 函数体整段注释（`:414-424`）；唯一调用点 `:585` 已注释 |
| 6 | `HandleAggOrder` | `Pair.h:29` | `Pair.cpp:427` | `monitor` | `Pair.cpp:608`，且在 leg 的 `ORSCallBack`（`:609`）之前，读的是成交前 `m_openQty`。只做 `buyAggOrder--` / `sellAggOrder--`（`:431`）；这两个计数在 PairArb 内无自增点（只在 `PairwiseArbETFStrategy.cpp:313/511` 等自增）、无读点。`TRADE_CONFIRM` 分支只写日志 + `SendMonitorStratDetail`（`:432-443`） |
| 7 | `SendNewOrderOnDeactiveTrade` | `Pair.h:44` | `Pair.cpp:448` | `ported`（§7.1） | `:482`、`:488`。只处理 `TRADE_CONFIRM`（`:450`）；反向 `CROSS`，价 `askPx[0] + SLOP*tick` / `bidPx[0] - SLOP*tick`（`:458-471`）；直接调 `m_client->SendNewOrder`（`:471`），不经 `ExtraStrategy::SendNewOrder`，不建 `OrderStats`、不写 `m_ordMap` |
| 8 | `ORSCallBackDeactive` | `Pair.h:62` | `Pair.cpp:476` | `ported`（§7.1） | `:517`（`!m_Active`）。按 `m_ordMap1`/`m_ordMap2` 归属分派（`:480-490`）：`SendNewOrderOnDeactiveTrade` 只在 `TRADE_CONFIRM` 上发反向 `CROSS`（`:450`、`:458-471`），`SendCancelOrderOnDeactiveConfirm` 只在 `NEW_ORDER_CONFIRM` 上撤单（`:500`、`:506`），其余回报只打日志（`:491-494`） |
| 9 | `SendCancelOrderOnDeactiveConfirm` | `Pair.h:46` | `Pair.cpp:498` | `ported`（§7.1） | `:483`、`:489`。只处理 `NEW_ORDER_CONFIRM`（`:500`）；撤单走 `m_client->SendCancelOrder`（`:506`），不经 `ExtraStrategy::SendCancelOrder`，无腿版状态门 |
| 10 | `ORSCallBack` | `Pair.h:31` | `Pair.cpp:512` | `ported`（§7） | `main.cpp:286`（arb 分支直接分发到本覆写）。`!m_Active` 早退到 `ORSCallBackDeactive`（`:515-519`）；否则先执行 `ORSCallBackNomal`（`:521`），`m_wating_stop` 时再叠加 `ORSCallBackOnWaingStop`（`:523-526`） |
| 11 | `ORSCallBackOnWaingStop` | `Pair.h:58` | `Pair.cpp:529` | `ported`（§7.1） | `:523-526`。`m_lastTradeTime = GetTradeTime()`（`:547`）；敞口 >0 补卖、<0 补买、=0 退（`:548-563`） |
| 12 | `ORSCallBackNomal` | `Pair.h:60` | `Pair.cpp:569` | `ported`（§6.2） | `:521`。leg A 分支调 `m_firstStrat->ORSCallBack`（`:588`）、leg B 分支调 `HandleAggOrder` + `m_secondStrat->ORSCallBack`（`:608-609`）；`m_rejectCount` 归并（`:616`）；`UpdateNetPnl`（`:622`）；`ShouldHedge/Hedge`、`ShouldFlat/Flat`（`:634-637`） |
| 13 | `Exposure` | `Pair.h:115` | `Pair.cpp:641` | `ported`（§6.2） | 调用点 `:209`、`:531`、`:658`、`:779`、`:799`、`:1040`。`legA.net + legB.net - legB.sellOpenQty + legB.buyOpenQty`（`:644`） |
| 14 | `Flat` | `Pair.h:114` | `Pair.cpp:648` | `ported`（§7.1、§6.3） | `:637`（`ShouldFlat` 门）。先撤两腿全部挂单（`:650-657`）；敞口 >0 时按 `bidPx[0] - SLOP*tick` 以 `CROSS` 卖 leg A，量 `abs(exposure)`（`:659-672`）；敞口 <0 时把负数 `exposure` 当数量传给 `SendBidOrder2`（`:677`），`Extra.cpp:144-149` 的 `qty > 0` 不成立 → 返回 false，`:677-682` 只打日志与 DETAIL，不发单；敞口 =0 只撤单；`Flat` 不改 `m_Active` |
| 15 | `ShouldFlat` | `Pair.h:113` | `Pair.cpp:689` | `ported`（§6.3） | `:636`。流控时间门 `now < m_last_flow_control_time + NANOS_PER_SEC`（`:697-701`）：按截断的 `int` 比较，不构成 1s 窗口（见 #18）；leg B 身份用 `m_secondStrat->m_totalOrderMap`（`:702`）；只认 `ORDER_ERROR`/`ORS_REJECT`/`RMS_REJECT`/`ORDERS_PER_DAY_LIMIT_REJECT` 且非流控（`:705`）。`ORDERS_PER_DAY_LIMIT_REJECT` 在腿的 `ORSCallBack` 里先 `exit(1)`（`Exec.cpp:1138-1143`），只有已从 `m_ordMap` 移除的 leg B 迟到回报能走到 `:705` |
| 16 | `IsLeg1FullTraded` | `Pair.h:116` | `Pair.cpp:714` | `ported`（§6.2） | `:575`。`m_openQty == response->Quantity`（`:719`） |
| 17 | `IsFlowControl` | `Pair.h:118` | `Pair.cpp:733` | `ported`（§6.3） | `:626`、`:705`。`79`、`E_ORS_ExchangeConnectionSendError`、`E_ORS_InsertOrderTooFast`、`E_RMS_ORDER_FREQUENCY_LIMIT_BREACHED`（`:736`） |
| 18 | `ShouldHedge` | `Pair.h:111` | `Pair.cpp:741` | `ported`（§6.2） | `:634`。时间门 `now < m_last_flow_control_time + NANOS_PER_SEC`（`:749-753`）：`m_last_flow_control_time` 是 `int`（`Pair.h:109`），`getcurtime()` 的纳秒值截断后与 `int` 的 `NANOS_PER_SEC`（`Exec.h:19`）相加可能溢出为负、再转成极大 `uint64_t`，因此该门要么不成立，要么（和为负时）长期抑制回调路径的对冲/Flat，直到下一次流控回报改写该值；`Pair.cpp:408` 的 `Hedge()` 不经过此门。leg A 全成（`m_status == TRADED`）直接返回 true（`:758-767`）；否则 leg B 的 `Response_Type == 7`（`CANCEL_CONFIRM`，`ExecutionStrategyStructs.h:29`，与 `Response_Type` 的 `CANCEL_ORDER_REJECT` 同值，`orderresponse.h:388`）或任一腿 `TRADE_CONFIRM`（`:768-774`）→ 敞口 ≥ `m_hedge_thres_qty`（`:780`）或（敞口 ≠0 且 `now > m_lastTradeTime` 且间隔 ≥ 10ms）（`:786`） |
| 19 | `Hedge` | `Pair.h:112` | `Pair.cpp:797` | `ported`（§6.2） | `:408`、`:635`。`exposure>0` 且 leg B 卖在途 <2 → `bidPx[0] - (++m_agg_repeat)*SLOP*tick` 卖（`:802-810`）；`exposure<0` 且买在途 <2 → `askPx[0] + (++m_agg_repeat)*SLOP*tick` 买（`:820-829`）。`m_rmsQty` 在 `Exec.cpp:1087` 写，读点只有基类 `HandleSquareoff:2437-2438` 与 `ExtraStrategy::HandleSquareoff(Instrument*)`（`Extra.cpp:604-606`）（另有 `MMFPassiveStrategy.cpp:113`，属其它策略），都不在 PairArb 路径上 |
| 20 | `MDCallBack` | `Pair.h:32` | `Pair.cpp:839` | `ported`（§6.1、§6.3） | `main.cpp:263` 虚分派；`CC.cpp:756-781` 只在 `simConfig->m_instru`（leg A）符号上触发。脏数据过滤（`:842-849`）；`m_onFlat` 取两腿与（`:861`）；两腿 `ExtraStrategy::MDCallBack`（`:863-864`）；`UpdateNetPnl`（`:866`）；`AVG_SPREAD_AWAY` → `HandleSquareoffNow`（`:872-883`）；只在 leg A 帧更新 `avgSpreadRatio_ori`（`:885-889`）；1s 门内 `calculate_vwap_px` + 打印（`:894-914`）；收盘检查（`:915-916`） |
| 21 | `HasUnTradedOrder` | `Pair.h:48` | `Pair.cpp:919` | `ported`（§7.1） | `:988`、`:1040`。查两腿 bid/ask 四个 map（`:921`） |
| 22 | `HasPendingOrder` | `Pair.h:50` | `Pair.cpp:931` | `ported`（§6.3） | `:991`。只认 `m_status == NEW_ORDER`（`:935`、`:942`） |
| 23 | `CancelAllUnTradeOrders` | `Pair.h:52` | `Pair.cpp:950` | `ported`（§7.1） | `:994`、`:1047`、`:1061` |
| 24 | `EndTimeAggEpich` | `Pair.h:56` | `Pair.cpp:963` | `ported`（§6.4） | `:915`。门：`m_endTimeAggEpoch`（= `endTime - 60000`，`Exec.cpp:46-47`）、`m_aggFlat`、`!m_Active`（`:965`）；命中即置 `m_Active=false` + 三 flag 并 `HandleSquareoffNow`（`:969-979`） |
| 25 | `EndTimeEpoch` | `Pair.h:54` | `Pair.cpp:982` | `ported`（§6.3、§6.4） | `:916`。门：`m_endTimeEpoch`（= `endTime - 180000`，`Exec.cpp:44-45`）、`m_onExit`（`:984`）。有挂单：无在途则撤（`:988-997`）；无挂单：`netpos==0` 直接收（`:1002-1005`），否则 `m_Active=false`，靠函数内 `static cnt`（`++cnt > 10` 即第 11 次调用，且不复位）执行 `HandleSquareoffNow`（`:1008-1015`） |
| 26 | `HandleSquareON` | `Pair.h:33` | `Pair.cpp:1021` | `ported`（§6.5） | `main.cpp:150-158`（SIGUSR1，或 SIGRTMIN 且符号命中）。`:1023` 基类限定调用（只上报 STATUS）；`m_agg_repeat=1`（`:1024`）；清两腿三 flag（`:1026-1031`）；`:1032-1033` 调 `ExtraStrategy::HandleSquareON`，该函数是空体（`Extra.h:24`） |
| 27 | `HandleSquareoff` | `Pair.h:34` | `Pair.cpp:1036` | `ported`（§7.1） | `main.cpp:142-149`、`main.cpp:160-167`（SIGTSTP、SIGTERM 且符号命中、37、36 且符号命中）。`Exposure()==0 && !HasUnTradedOrder()` → 收尾，否则 `m_wating_stop=true` + 撤单（`:1040-1048`） |
| 28 | `HandleSquareoffNow` | `Pair.h:42` | `Pair.cpp:1051` | `ported`（§7.1、§9.4） | 调用点 `:211`、`:539`、`:562`、`:879`、`:979`、`:1004`、`:1012`、`:1042`。置两腿三 flag（`:1054-1059`）、撤单（`:1061`）、`m_Active=false`（`:1063`）、`SaveMatrix2`（`:1066`）、上报 STATUS（`:1067`） |
| 29 | `SaveMatrix<T>` | `Pair.h:24` | `Pair.cpp:1071` | `dead` | 模板，全仓无调用点；`:1066` 调的是 `SaveMatrix2` |
| 30 | `SaveMatrix2` | `Pair.h:25` | `Pair.cpp:1095` | `ported`（§9.4） | `:1066`（唯一调用点）。先写文件（`:1097-1125`）再写 DB（`:1126-1143`）；`m_dsn` 为空时 `db == nullptr`（`:1065`），只落文件 |
| 31 | `CalcPendingNetposAgg` | `Pair.h:30` | `Pair.cpp:1147` | `dead` | `:643` 调用，返回值赋给局部 `pending_netpos_agg2` 后不再使用；函数只累加本地量（`:1149-1157`），无副作用 |
| 32 | `GetBidPrice_first` | `Pair.h:35` | `Pair.cpp:1160` | `gap` | `:353`。默认 `m_bUseInvisibleBook=false`（`TBU.h:658`；`main.cpp:525-531` 由 `useInvisibleBook=1` 打开）时，函数只剩 `price = bidPx[level]`（`:1162`），与调用点 `:352` 的赋值等价；开启后还得 `level != 0` 且本档与上一档有空隙、`bidInv <= avgSpreadRatio - BEGIN_PLACE`、`quantAhead > lotSize` 才上抬一个 tick（`:1164-1177`） |
| 33 | `GetAskPrice_first` | `Pair.h:36` | `Pair.cpp:1180` | `gap` | `:292`。同 32 的门（`m_bUseInvisibleBook`、`level != 0`、`askInv >= avgSpreadRatio + BEGIN_PLACE`、`quantAhead > lotSize`，`:1184-1197`）；关闭时退化为 `price = askPx[level]`（`:1182`），与 `:291` 等价 |
| 34 | `GetBidPrice_second` | `Pair.h:37` | `Pair.cpp:1200` | `dead` | 全仓无调用点 |
| 35 | `GetAskPrice_second` | `Pair.h:38` | `Pair.cpp:1221` | `dead` | 全仓无调用点 |
| 36 | `SendTCacheLeg1Pos` | `Pair.h:39` | `Pair.cpp:1243` | `monitor` | `:141`（构造）、`:603`（leg A 成交）。`m_tcache` 为空即返回（`:1245`）；默认 `TCACHE_KEY=-1`（`TBU.h:319`）不创建 |
| 37 | `SetThresholds` | `Pair.h:27` | `Pair.cpp:1260` | `ported`（§6.1.1） | `:226`。不调基类；`m_tholdBidSize/AskSize/MaxPos` 取自 `m_thold`（`:1262-1265`）；`sendInLots` 决定 M 的单位（`:1266-1277`）；`m_netpos` 三分支线性偏斜 place/remove（`:1283-1303`） |
| 38 | `calculate_vwap_px` | `Pair.h:99` | `Pair.cpp:1307` | `ported`（§6.1） | `:245`（每次报价周期）、`:899`（leg A 帧 1s 门内）。先无条件 `printLeg2Orderbook()`（`:1309`）；凑够 `FIX_SIZE` 的档价，凑不够取最后一档 ∓ `FADE_TICKS`（`:1312-1347`） |
| 39 | `printLeg2Orderbook` | `Pair.h:100` | `Pair.cpp:1354` | `monitor` | `:1309`。纯 `TBLOG`，无决策、无状态写 |
| 40 | `UpdateNetPnl` | `Pair.h:103` | `Pair.cpp:1422` | `ported`（§5.5、§5.6） | `:622`、`:866`。`m_netPNL = m_pnl + 两腿 m_netPNL`（`:1424`）；`MAX_DRAWN_DOWN > 0` 且回撤越限时告警（`:1427-1437`）；刷新峰值（`:1438-1441`）；`mlog` 每 60s 上报持仓与 PNL（`:1443-1449`） |
| 41 | `SendHedgeOrder` | `Pair.h:119` | — | `dead` | 只有声明，全仓无定义、无调用 |

**小计**：41 个 —— `ported` 29、`monitor` 3、`dead` 7、`gap` 2。

## 2. `ExecutionStrategy`（57 个方法）

49 个有定义（含构造）+ 1 个类内定义的虚函数（`HandleSquareON`，`Exec.h:58-62`）+ 1 个类内空体（`OnTradeUpdate`，`Exec.h:43`）+ 1 个纯虚声明（`SendOrder`，`Exec.h:41`，无定义）+ 5 个只有声明（`RemoveOpenDelta`、`SendInLots`、`CancelPassiveHedgeOrders`、`CancelIOCHedgeOrders`、`eraseFromOrderMap`）。按定义行排列。

判定前提：PairArb 的两条腿是 `ExtraStrategy`，它覆写了 `MDCallBack` 与 `SendOrder`（空体）；`HandleSquareON(Instrument*)` / `HandleSquareoff(Instrument*)`（`Extra.h:24-25`）是带 `Instrument*` 参数的重载，隐藏基类同名无参函数而不是覆写，PairArb 上只调前者（`Pair.cpp:1032-1033`），后者无调用点。**没有**覆写 `ORSCallBack`（`Extra.h:11` 那行声明是注释）。它的 `SendNewOrder`/`SendModifyOrder`/`SendCancelOrder`/`SendBidOrder`/`SendAskOrder` 与基类同名但不同签名，PairArb 上调用的都是腿上那份 —— 由此产生的可达性差别在「依据」列逐条写明。

| # | 方法 | 声明 | 定义 | 状态 | 依据（调用点 / 门禁） |
|---|---|---|---|---|---|
| 1 | `ExecutionStrategy`（构造） | `Exec.h:35` | `Exec.cpp:20` | `ported`（§4.1） | 每条腿与主策略各构造一次（`Pair.cpp:11-12`）。读 `./config/StrategyConfig.cfg`（`ACCOUNT`/`MAX_POS_SIZE`/`MAX_ORDERS`/`DSN`，`:65-69`）；收盘时点（`:44-47`）；`Reset()`（`:78`）；`SetCheckCancelQuantity()`（`:82`）；`m_tvar`/`m_tcache` 按 `TVAR_KEY`/`TCACHE_KEY` 建（`:101-115`）；`m_bUseArbStrat` 时跳过基类的两条上报（`:126-130`） |
| 2 | `SendMonitorStratPos` | `Exec.h:92` | `Exec.cpp:145` | `monitor` | memlog POSITION 槽位；`Pair.cpp:135-136`、`:600`、`:612`、`:1445-1446`；`Exec.cpp:1066` 被 `!m_bUseArbStrat` 挡住 |
| 3 | `SendMonitorStratDetail` | `Exec.h:90` | `Exec.cpp:173` | `monitor` | memlog DETAIL 槽位；`Pair.cpp:30`、`:39`、`:139`、`:441`、`:599`、`:666`、`:681`、`:857`、`:880`、`:912`、`:972`、`:1013`、`:1256`、`:1435`；`Exec.cpp:1173` |
| 4 | `SendMonitorStratPNL` | `Exec.h:91` | `Exec.cpp:203` | `monitor` | memlog PNL 槽位；`Pair.cpp:1447` |
| 5 | `SendMonitorStratStatus` | `Exec.h:93` | `Exec.cpp:235` | `monitor` | memlog STATUS 槽位；`Pair.cpp:134`、`:1067`；`Exec.cpp:451`、`:1174`；基类 `HandleSquareON`（`Exec.h:58-62`） |
| 6 | `SendMonitorStratCancelSts` | `Exec.h:94` | `Exec.cpp:256` | `monitor` | 撤单计数槽位；`Extra.cpp:537`（每 60s）；`Exec.cpp:1068` 被 arb 门挡住 |
| 7 | `SetCheckCancelQuantity` | `Exec.h:75` | `Exec.cpp:276` | `implicit` | 构造期无条件调用（`Exec.cpp:81-82`）。名单在 `:278`：`FORTS`/`KRX`/`INE`/`SFE`/`SGX` → true，其余 false（`DCE`/`ZCE`/`CZCE`/`CFFEX`/`GFEX` 等）；两腿各构造一次（`Pair.cpp:11-12`），leg B 的 `m_instru` 到 `Pair.cpp:14` 才被赋为 `m_instru_sec`，因此两腿都按 leg A 的交易所判定。命中 true 时 `ProcessCancelConfirm` 用 `response.Quantity` 而非 `order.openQty`（`Exec.cpp:1921-1929`）。覆盖者：#40 |
| 8 | `Reset` | `Exec.h:37` | `Exec.cpp:286` | `ported`（§7） | 构造期调用（`Exec.cpp:78`）。计数器/flag/`MAX_LOSS` 相关量归零（`:288-403`）；`m_Active` 仅在 `ModeType_Sim` 置 true，其余模式为 false（`:386-389`）—— 实盘必须等 SIGUSR1（`main.cpp:150-158`）；`m_optionStrategy` 从配置拷贝（`:367`） |
| 9 | `GetInstrumentStats` | `Exec.h:316` | `Exec.cpp:407` | `unreachable` | 调用点只有 `:545`（`SetLinearThresholds`）与 `:641`（基类 `SetThresholds`），且都要 `STAT_DURATION_SMALL > 0`（默认 0，`TBU.h:309`）；这两个函数在 PairArb 上都不执行（见 #12、#13）。`SET_HIGH` 写点在 `:403`（`Reset`）与 `:426`/`:428`，读点只在 `:549-594` 与 `:645-690`，读写两端都在同一批不执行的代码里（极性：`volume_ewa` 高于阈值写 0，即**量低才用 `*_HIGH`**） |
| 10 | `SetTargetValue` | `Exec.h:74` | `Exec.cpp:431` | `ported`（§6.1） | `main.cpp:380`（arb 分支直接调，不算 target）。存价与 PNL 指针（`:433-436`）；Sim 下更新 `m_localTS`（`:438-439`）；`m_rejectCount > REJECT_LIMIT-100` 只告警（`:441-445`）；每 120s 上报（`:449-459`）；`!m_onFlat && m_Active` 且过 `m_bCrossBook*` 组合门 → `SendOrder()`（`:463-482`）；`m_rejectCount > 200` → 置 `m_onCancel/m_onFlat/m_Active=false`（`:483-490`） |
| 11 | `GetOptionType` | `Exec.h:80` | `Exec.cpp:493` | `implicit` | 腿上每单都调（`Extra.cpp:232`、`:322`、`:433`）以及 `Pair.cpp:471`、`:506`；`'C'`→`CALL`、`'P'`→`PUT`，其余一律 `NILL`（期货）。覆盖者：contract 编码（009 §7、§8） |
| 12 | `SetLinearThresholds` | `Exec.h:78` | `Exec.cpp:509` | `out-of-scope` | 只有 `ModifyStrategy.cpp:13`、`PassiveStrategy.cpp:13`、`AntiDimeStrategy.cpp:16` 调用；PairArb 不调 |
| 13 | `SetThresholds` | `Exec.h:77` | `Exec.cpp:604` | `unreachable` | PairArb 的 `SendOrder` 里 `SetThresholds()`（`Pair.cpp:226`）解析到 `Pair.cpp:1260` 的覆写，且该覆写不调基类；腿上无人调用；全仓无 `ExecutionStrategy::SetThresholds()` 限定调用。所以基类语义（`MAX_SIZE*lotSize`、`*_PLACE_HIGH`、`SET_HIGH`）在 PairArb 上不生效 |
| 14 | `SetQuantAhead` | `Exec.h:56` | `Exec.cpp:700` | `dead` | 调用点 `:812`（基类 `MDCallBack`，不可达，见 #16）与 `Extra.cpp:513-514`（`m_thold->USE_AHEAD_PERCENT`，默认 false，`TBU.h:245`；模型键 `AHEAD_PERCENT` 置 true，`TBU.cpp:2932-2936`）。打开后三个分支仍要求 `MDUPDTYPE_TRADE/TRADE_IMPLIED`（`:717`）、`DELETE/MODIFY`（`:723`）、`ADD`（`:759`）：CTP 行情帧由公司 ORS 产出，启动时把 `m_updateType` 置 `'O'`、深度回调不再改（`src/main.cpp:77`、`src/MdSpi.cpp:222-315`），CTP 快照帧不产生增删改。`CrossBook.h:63/99` 会合成 `MDUPDTYPE_TRADE`，但入口 `OnCrossBook` 要求 `m_exchangeName` 为 `MCASTNSE_FO/CDS/CM`（`:384`），`m_isCrossBook` 只在该分支置位（`:305`），CTP 上不成立 |
| 15 | `AuctionCallBack` | `Exec.h:40` | `Exec.cpp:768` | `out-of-scope` | `main.cpp:272-278` 无条件分发；函数体要求 `ModeType_Live` 且 `m_exchange == "BOVESPA"`（`:771`），CTP 上是空操作 |
| 16 | `MDCallBack` | `Exec.h:39` | `Exec.cpp:783` | `unreachable` | PairArb 覆写（`Pair.cpp:839`）且不调基类；`main.cpp:263` 的虚分派落到覆写；腿上走 `Extra.cpp:489`。基类体里的 `CheckSquareoff`（`:809`）与 `SetQuantAhead`（`:812`）因此都进不去 |
| 17 | `AddtoCache` | `Exec.h:52` | `Exec.cpp:834` | `unreachable` | 只被基类 `SendNewOrder:1594`、`SendModifyOrder:1705` 调，两者在 PairArb 上不执行（见 #28）；腿上是 `ExtraStrategy::AddtoCache`（`Extra.cpp:20`，调用点 `:261`、`:361`）。`m_bSelfBook` 默认 false（`TBU.h:653`） |
| 18 | `ProcessSelfTrade` | `Exec.h:65` | `Exec.cpp:848` | `gap` | 在腿上执行（`:1052-1053`），门是 `m_configParams->m_bSelfTrade`；默认 false（`TBU.h:654`），由 `main.cpp:483-490` 的 `selfTrade 1` 打开。开启后只有 `response->Price` 越出当前盘口才动作（`:851`）：重建 strat book（`:855-951`）、置 `m_bUseStratBook`（`:865`）；随后 `SetTargetValue`（虚函数，`ExtraStrategy` 未覆写，落到基类，改的是腿自己的状态）里的 `SendOrder()`（`:480`）落到 `Extra.cpp:9-11` 空体，不发单 |
| 19 | `ORSCallBack` | `Exec.h:38` | `Exec.cpp:964` | `ported`（§5.3、§5.4、§7） | 腿未覆写（`Extra.h:11` 是注释），`Pair.cpp:588`/`:609` 虚调用解析到本函数；`main.cpp:286` 的 arb 分支也直接分发到 PairArb 的覆写。整段回报分发：`:994`、`:1031`、`:1037`、`:1043`、`:1072-1103`、`:1104`、`:1116`、`:1122`；`ORDERS_PER_DAY_LIMIT_WARNING` 置三 flag + 告警（`:1130-1137`）；`ORDERS_PER_DAY_LIMIT_REJECT` → `exit(1)`（`:1138-1143`） |
| 20 | `SendAlert` | `Exec.h:76` | `Exec.cpp:1164` | `monitor` | 告警 + DETAIL/STATUS 上报；PairArb 路径上的调用点：`:443`、`:488`、`:1081`、`:1136`、`:1141` |
| 21 | `RemoveOrder` | `Exec.h:72` | `Exec.cpp:1178` | `implicit` | `:1831`（新单拒绝）、`:1968`（撤单确认且 `openQty<=0`）、`:2111`（全成）。覆盖者：§5.3 订单终态与移除策略 |
| 22 | `CalculatePNL(buy, sell)` | `Exec.h:54` | `Exec.cpp:1218` | `gap` | 调用点全在 `GetBidPrice`/`GetAskPrice` 的 `level == 0` 分支（`:1262`、`:1282`、`:1299`、`:1393`、`:1413`、`:1430`）。PairArb 的被动报价价在 `level=0` 时已被 `Pair.cpp:275` 排除为 0，不会因此进入；但主动价路径（`Hedge`/`Flat`/waiting-stop 补敞口，`Pair.cpp:550/557/662/677/805/824`）以 `level=0` 调用，价格由 `bidPx[0] - k*SLOP*tick` 或 `askPx[0] + k*SLOP*tick` 算出，可能为 0，此时进入 `level==0` 分支并读取 `CROSS`/`CLOSE_CROSS` 后调用本函数。成交与费用公式走 `ProcessTrade:1985` + `CalculatePNL():2126` |
| 23 | `GetBidPrice` | `Exec.h:44` | `Exec.cpp:1228` | `gap` | 只在 `price == 0` 时由 `Extra.cpp:151-152` 调。PairArb 的价来源为 `bidPx[0] - k*SLOP*tick`（`Pair.cpp:550/557/662/677/805/824`）与 `GetBidPrice_first` 赋的 `bidPx[level]`（`Pair.cpp:1162`）；只有请求档位无报价（快照缺档被填 0，`Instr.cpp:2154-2163`）或主动价恰好算出 0 时才会出现 0。进入后先重取 `price = bidPx[level]`（`:1234`）：若该档有报价则非 0，继续走 `level==0` 的 CROSS/IMPROVE 分支；若该档确实无报价（`bidPx[level]=0`）则仍为 0，回到 `Extra.cpp:154-158` 直接 return，不发单。`m_bUseInvisibleBook=true`（默认 false，`main.cpp:525-531`）时额外覆盖为 `bidPx[0] - level*tick`（`:1245-1249`） |
| 24 | `SendBidOrder`（6 参） | `Exec.h:46` | `Exec.cpp:1314` | `unreachable` | PairArb 只调 `ExtraStrategy::SendBidOrder2`（`Pair.cpp:392`、`:557`、`:677`、`:824`）；基类 6 参版本与 `ExtraStrategy::SendBidOrder`（8 参、带 `Instrument*`，`Extra.cpp:34`）只有其它策略调用 |
| 25 | `GetAskPrice` | `Exec.h:45` | `Exec.cpp:1360` | `gap` | 同 #23：只在 `price == 0` 时由 `Extra.cpp:182-183` 调。进入后先重取 `price = askPx[level]`（`:1366`）：若该档有报价则非 0，继续走 `level==0` 的 CROSS/IMPROVE 分支；若该档确实无报价则仍为 0，回到 `Extra.cpp:185-189` 直接 return，不发单。`m_bUseInvisibleBook=true` 时额外覆盖为 `askPx[0] + level*tick`（`:1377-1381`） |
| 26 | `SendAskOrder`（6 参） | `Exec.h:47` | `Exec.cpp:1445` | `unreachable` | 同 #24；PairArb 只走 `ExtraStrategy::SendAskOrder2`（`Pair.cpp:335`、`:550`、`:662`、`:805`） |
| 27 | `fillFixedFields` | `Exec.h:36` | `Exec.cpp:1490` | `dead` | 无有效调用点：构造期那行（`:80`）与 `Extra.cpp:204`、`:285`、`:405` 都已注释。请求字段由 `CommonClient::SendNewOrder` 按参数重填 |
| 28 | `SendNewOrder` | `Exec.h:51` | `Exec.cpp:1525` | `unreachable` | 非虚；PairArb 与两条腿调的是 `ExtraStrategy::SendNewOrder`（`Extra.cpp:202`，由 `:162`/`:193` 进入，`m_client->SendNewOrder` 在 `:232`）。基类版本只被基类 `SendBidOrder:1354`、`SendAskOrder:1484`、`HandleSquareoff:2445/2452`、`HandleTimeLimitSquareoff` 调用，这些在本路径上都不可达 |
| 29 | `DumpOurBook` | `Exec.h:81` | `Exec.cpp:1613` | `dead` | 全仓无有效调用点（仅出现在注释里） |
| 30 | `DumpIndicators` | `Exec.h:84` | `Exec.cpp:1634` | `dead` | 同上 |
| 31 | `DumpMktBook` | `Exec.h:82` | `Exec.cpp:1644` | `dead` | 同上 |
| 32 | `DumpStratBook` | `Exec.h:83` | `Exec.cpp:1651` | `dead` | 同上 |
| 33 | `SendModifyOrder` | `Exec.h:48` | `Exec.cpp:1658` | `out-of-scope` | PairArb 不发改单：`SendBidOrder2`/`SendAskOrder2` 的 `reqType` 恒为 `NEWORDER`（`Pair.cpp:335/392/550/557/662/677/805/824`），腿上的 `SendModifyOrder`（`Extra.cpp:282`、`:322`）因此也不进 |
| 34 | `SendCancelOrder(price, side)` | `Exec.h:50` | `Exec.cpp:1721` | `unreachable` | 只被基类 `SendBidOrder:1350`、`SendAskOrder:1480` 调用（二者不可达）；腿上是 `ExtraStrategy::SendCancelOrder` 的两个重载（`Extra.cpp:377`、`:403`） |
| 35 | `SendCancelOrder(orderID)` | `Exec.h:49` | `Exec.cpp:1747` | `unreachable` | PairArb 的撤单全部走 `ExtraStrategy::SendCancelOrder(Instrument*, uint32_t)`（`Pair.cpp:233/241/260/271/324/344/381/401/652/656/955/959` → `Extra.cpp:403`）。注意腿版**没有**基类 `:1768-1771` 的 CROSS 早退（`Extra.cpp:426-428` 已注释），也不读 `m_lastCancelReqRejectSet` 退避（`:1772`） |
| 36 | `ProcessNewReject` | `Exec.h:70` | `Exec.cpp:1811` | `ported`（§5.3） | `:1107`（`NEW_ORDER_FREEZE`/`ORDER_ERROR`），由腿的 `ORSCallBack` 进入；`ORS_REJECT`/`RMS_REJECT`/`SIM_REJECT` 在状态不属 `CANCEL_ORDER`/`TRADED`/`MODIFY_ORDER` 时从 `:1090-1103` 落到 `:1104-1107`（`m_rejectCount` 在 `:1075` 与 `:1108` 各加一次，流控与 `E_RMS_UNEXPECTED_ORDERID` 在 `:1157-1160` 再减一次）。扣减对应方向 `m_*OpenQty` 并 `RemoveOrder`（`:1817`、`:1824`、`:1831`） |
| 37 | `ProcessModifyReject` | `Exec.h:69` | `Exec.cpp:1837` | `out-of-scope` | 触发源（`MODIFY_ORDER_REJECT`、改单超时转 reject）在 PairArb 上不存在 |
| 38 | `ProcessCancelReject` | `Exec.h:71` | `Exec.cpp:1861` | `ported`（§6.6） | `:1095`（RMS reject 且状态为 `CANCEL_ORDER`）、`:1126`（`CANCEL_ORDER_REJECT`）。写 `m_lastCancelReqRejectSet/m_lastCancelRejectTime/m_lastCancelRejectOrderID`（`:1876-1878`）；`response->Quantity == 0 && m_fillOnCxlReject` 时按成交入账（`:1880-1886`，`m_fillOnCxlReject` 默认 false，`TBU.h:668`；`main.cpp:490-496` 的 `fillReject 1` 打开） |
| 39 | `ProcessModifyConfirm` | `Exec.h:68` | `Exec.cpp:1894` | `out-of-scope` | `:1033` 只在 `MODIFY_ORDER_CONFIRM` 时进入，PairArb 无改单行为 |
| 40 | `ProcessCancelConfirm` | `Exec.h:67` | `Exec.cpp:1918` | `ported`（§5.3） | `:1038`。数量二择：`m_checkCancelQuantity ? response.Quantity : order.openQty`（`:1921-1929`，见 #7）；`openQty<=0` 才 `RemoveOrder`（`:1966-1969`，部分撤则保留）。`m_adjustBookWithAggCxl && ordType == CROSS` 时改写 `bidPx[0]/askPx[0]` 与量（`:1934-1955`）；`:1971-1981` 只重算价格/指标并调 `SetTargetValue`（腿的 `SendOrder` 为空体，见 #52）。该开关对 `SFE`/`INE`/`SH`/`SZ` 置 true（`Instr.cpp:1649-1650`） |
| 41 | `ProcessTrade` | `Exec.h:66` | `Exec.cpp:1985` | `ported`（§5.4、§5.5） | `:1051`（每条腿的成交回报）。按方向累加量/额/均价（`:2000-2041`）；按 `iter->second->m_ordType` 分流 `m_netpos_agg`/`m_netpos_pass`（`:2043-2059`）；净仓归零时结算已实现 PnL 与总费用并清空当期量（`:2069-2093`）；`CalculatePNL()`（`:2095`）；`openQty==0` → `TRADED` + `RemoveOrder`（`:2103-2112`） |
| 42 | `CalculatePNL()` | `Exec.h:53` | `Exec.cpp:2126` | `ported`（§5.5） | `:2095`（每笔成交）、`Extra.cpp:506`（每条腿，价格变化时）。算未实现、gross、net、峰值、回撤（`:2128-2151`） |
| 43 | `CalcStopSignalValue` | `Exec.h:85` | `Exec.cpp:2153` | `out-of-scope` | 只有 `MMFPassiveStrategy.cpp:742` 调用 |
| 44 | `GetTradeTime` | `Exec.h:57` | `Exec.cpp:2169` | `implicit` | `Pair.cpp:547`（waiting-stop 的补敞口间隔）。Live 取 `getcurtime()`、其余取 `m_localTS`（`:2171-2175`）；覆盖者：事件时间戳（009 §6、§9） |
| 45 | `CheckSquareoff` | `Exec.h:55` | `Exec.cpp:2177` | `unreachable` | 唯一调用点 `:809` 在基类 `MDCallBack` 内（不被调用，见 #16）；腿上 `Extra.cpp:511` 那行已注释。因此 `MAX_LOSS`/`UPNL_LOSS`/`STOP_LOSS`（`:2188-2199`、`:2306-2329`）、`MAX_ORDERS`/`MAX_TRADED`（`:2196-2199`）、`USE_PRICE_LIMIT`（`:2254-2304`）在 PairArb 上全部不生效；收盘时点改由 `EndTimeEpoch`/`EndTimeAggEpich` 承担，回撤只在 `UpdateNetPnl` 告警 |
| 46 | `RoundWorse` | `Exec.h:86` | `Exec.cpp:2370` | `out-of-scope` | 只有 `HedgingStrategy.cpp:211/212/295`、`OptionQuotingStrategy.cpp:341-342`、`SuppTailStrategy.cpp:177-178/540/664` 调用 |
| 47 | `HandleSquareoff` | `Exec.h:63` | `Exec.cpp:2382` | `unreachable` | PairArb 覆写（`Pair.cpp:1036`）；`main.cpp:148`/`:167` 是虚分派，落到覆写；基类体内的 `SendCancelOrder(iter->second->m_orderID)`（`:2420`/`:2429`）与 `SendNewOrder`（`:2445`/`:2452`）因此都不执行 |
| 48 | `SendSweepOrder` | `Exec.h:42` | `Exec.cpp:2458` | `dead` | 空体（`:2458-2460`）；调用点 `:1049`，还要 `m_sweepStrategy`（默认 0，`TBU.h:670`；`main.cpp:601-608` 由 `sweepStrategy 1` 打开）且 `m_ordType == STANDARD` 且 `!m_onExit` |
| 49 | `HandleTimeLimitSquareoff` | `Exec.h:64` | `Exec.cpp:2462` | `out-of-scope` | 只有 `FAKStrategy.cpp:19`、`AggressiveStrategy.cpp:18`、`PassiveStrategy.cpp:21`、`SweepStrategy.cpp:13` 的 `SendOrder` 调用 |
| 50 | `HandleSquareON`（inline） | `Exec.h:58` | `Exec.h:58-62` | `monitor` | `Pair.cpp:1023` 基类限定调用；只调 `SendMonitorStratStatus` |
| 51 | `OnTradeUpdate`（inline） | `Exec.h:43` | `Exec.h:43` | `dead` | 空体；调用点 `:958` 在 `ProcessSelfTrade` 内（默认关，见 #18），腿上未覆写 |
| 52 | `SendOrder`（纯虚） | `Exec.h:41` | — | `implicit` | 无基类实现；实体是 `Pair.cpp:204`，由 `Exec.cpp:480` 调 |
| 53 | `RemoveOpenDelta` | `Exec.h:73` | — | `dead` | 只有声明，全仓无定义、无调用 |
| 54 | `SendInLots` | `Exec.h:79` | — | `dead` | 只有声明，全仓无定义、无调用（同名的是 `Instrument::m_sendInLots` 字段，不是本函数） |
| 55 | `CancelPassiveHedgeOrders` | `Exec.h:87` | — | `dead` | 只有声明，全仓无定义、无调用 |
| 56 | `CancelIOCHedgeOrders` | `Exec.h:88` | — | `dead` | 只有声明，全仓无定义、无调用 |
| 57 | `eraseFromOrderMap` | `Exec.h:315` | — | `dead` | 只有声明，全仓无定义、无调用 |

**小计**：57 个 —— `ported` 9、`implicit` 5、`monitor` 7、`dead` 13、`unreachable` 11、`out-of-scope` 8、`gap` 4。

两份表合计 98 个方法：`ported` 38、`implicit` 5、`monitor` 10、`dead` 20、`unreachable` 11、`out-of-scope` 8、`gap` 6。

## 3. 附录 A：PairArb 实际进入的 `ExtraStrategy` 方法

只列本路径上**真的会走**的腿方法，不构成 `ExtraStrategy` 的方法全集；它们与 `ExecutionStrategy` 同名不同签名，是本路径最容易看错的地方。

| 方法 | 定义 | 进入点 | 与基类的差别 |
|---|---|---|---|
| `SendBidOrder2` / `SendAskOrder2` | `Extra.cpp:140` / `:171` | `Pair.cpp:335/392/550/557/662/677/805/824` | 默认量取 `m_tholdBidSize`/`m_tholdAskSize`（只有 leg A 被 `Pair.cpp:1262-1265` 赋值）；`price==0` 时调基类 `GetBidPrice`/`GetAskPrice`（`:151`/`:182`）；同价不重复发单返回 false（`:166`/`:197`） |
| `SendNewOrder` | `Extra.cpp:202` | `:162`、`:193` | 真正的下单入口：`m_client->SendNewOrder(...)`（`:232`）+ 建 `OrderStats`（`:234-250`）+ 写 `m_ordMap`/`m_totalOrderMap`/`priceMap`/`m_orderIDStrategyMap`（`:252-255`） |
| `SendCancelOrder(Instrument*, uint32_t)` | `Extra.cpp:403` | `Pair.cpp:233/241/260/271/324/344/381/401/652/656/955/959` | **无** CROSS 早退（`Extra.cpp:426-428` 已注释）、**无** 撤单拒绝退避；状态门 `NEW_CONFIRM/MODIFY_CONFIRM/MODIFY_REJECT`（`:430`） |
| `MDCallBack` | `Extra.cpp:489` | `Pair.cpp:863-864` | 不做脏数据过滤；价格变化即 `CalculatePNL()`（`:504-509`）；`CheckSquareoff` 已注释（`:511`）；`USE_AHEAD_PERCENT` 下 `SetQuantAhead`（`:513-514`）；每 60s 撤单统计（`:535-540`） |
| `AddtoCache` | `Extra.cpp:20` | `:261`、`:361` | 写腿自己的 cache；`m_bSelfBook` 为门 |
| `HandleSquareON(Instrument*)` | `Extra.h:24` | `Pair.cpp:1032-1033` | 空体，无行为 |
| `GetRealPnl` | `Extra.cpp:627` | `Pair.cpp:1118`（`SaveMatrix2` 写 `pnl` 列） | 用腿的均价与费率算已实现 PnL；`m_netpos == 0` 返回 0 |

## 4. 边界汇总

按状态横向列举，依据同 §1、§2。

### 4.1 `dead`

- `PairwiseArbStrategy`：`LoadMatrix` / `SaveMatrix`（旧矩阵格式）、`HandlePassOrder`（空体）、`CalcPendingNetposAgg`（返回值被丢弃）、`GetBidPrice_second` / `GetAskPrice_second`（无调用点）、`SendHedgeOrder`（无定义）。
- `ExecutionStrategy`：`DumpOurBook` / `DumpIndicators` / `DumpMktBook` / `DumpStratBook`（无有效调用点）、`fillFixedFields`（调用点全被注释，字段由 `CommonClient::SendNewOrder` 按参数填写）、`SendSweepOrder`（空体）、`OnTradeUpdate`（空体）、`SetQuantAhead`（CTP 帧无增删改），以及 5 个只有声明的 `RemoveOpenDelta` / `SendInLots` / `CancelPassiveHedgeOrders` / `CancelIOCHedgeOrders` / `eraseFromOrderMap`。

### 4.2 `unreachable`

- 基类 `SetThresholds`、基类 `MDCallBack`、基类 `HandleSquareoff`、`CheckSquareoff`、`GetInstrumentStats`：PairArb 侧要么被覆写、要么没有触发源。`GetInstrumentStats` 连同 `SET_HIGH` 的读写、`*_PLACE_HIGH` 分支都不在本路径上。
- 基类 `SendNewOrder` / `SendCancelOrder(price,side)` / `SendCancelOrder(orderID)` / `SendBidOrder` / `SendAskOrder` / `AddtoCache`：本路径走的是腿上同名或同义的 `ExtraStrategy` 版本。腿的 `SendCancelOrder(Instrument*, uint32_t)`（`Extra.cpp:403`）没有 CROSS 早退，也不读 `m_lastCancelReqRejectSet` 退避；状态门只要求 `NEW_CONFIRM`/`MODIFY_CONFIRM`/`MODIFY_REJECT`（`Extra.cpp:430`），不排除 CROSS，因此 leg B 的 CROSS 对冲单会被 `Pair.cpp:236-243` 尝试撤掉。
- `ShouldHedge` 的 `CANCEL_CONFIRM`（`Pair.cpp:769`）是 `OrderStatus` 的 7（`ExecutionStrategyStructs.h:29`），与 `Response_Type` 的 `CANCEL_ORDER_REJECT`（`orderresponse.h:388`）同值：命中条件是 leg B 撤单被拒，不是撤单确认。
- `CheckSquareoff` 不可达的连带后果：`MAX_LOSS` / `UPNL_LOSS` / `STOP_LOSS` / `MAX_ORDERS` / `MAX_TRADED` / `USE_PRICE_LIMIT` 这一整套判据在 PairArb 上从未执行过（只在 `Exec.cpp:2177-2368` 里读这些字段）。PairArb 只有「收盘时点」（`EndTimeEpoch`/`EndTimeAggEpich`）和「回撤告警」（`UpdateNetPnl`，`Pair.cpp:1427-1437`，只发告警不平仓）。
- 信号：`HandleSquareON` 只由 SIGUSR1 或 `SIGRTMIN`（符号命中）触发；`HandleSquareoff` 只由 SIGTSTP、`SIGTERM`（符号命中）、37、36（符号命中）触发（`main.cpp:142-167`）。符号命中 = 合约 `m_instru->m_origbaseName` 在 `./config/signal.txt` 的行内（`main.cpp:110-127`）；该文件打不开时 SIGTERM、`SIGRTMIN`、36 分支直接返回（`main.cpp:110-120`）。基类 `AuctionCallBack` 在 Live + `BOVESPA` 下也调 `HandleSquareoff`（`Exec.cpp:771-776`），CTP 上不成立。

### 4.3 属其它策略（`out-of-scope`）

- 改单链：`SendModifyOrder` / `ProcessModifyConfirm` / `ProcessModifyReject`。
- 其它策略专用：`SetLinearThresholds`（Modify/Passive/AntiDime）、`HandleTimeLimitSquareoff`（FAK/Aggressive/Passive/Sweep）、`CalcStopSignalValue`（MMF）、`RoundWorse`（Hedging/OptionQuoting/SuppTail）。
- 外盘专用：`AuctionCallBack`（Live + `BOVESPA`）。

### 4.4 默认关（`gap`）

- `GetBidPrice_first` / `GetAskPrice_first`：`m_bUseInvisibleBook`，默认 false（`TBU.h:658`，`main.cpp:525-531` 的 `useInvisibleBook=1` 打开）。关闭时二者只把档价原样赋回，等价于没有调用。
- 基类 `GetBidPrice` / `GetAskPrice`：只在传入价为 0 时进入；进入后先重取档价，若该档有报价则非 0 并继续走 `level==0` 的 CROSS/IMPROVE 分支，若该档确实无报价则仍为 0、不发单。`m_bUseInvisibleBook=true` 时额外覆盖为 `bidPx[0] - level*tick` / `askPx[0] + level*tick`。
- `ProcessSelfTrade`：`m_bSelfTrade`，默认 false（`TBU.h:654`，`main.cpp:483-490` 的 `selfTrade 1` 打开）。
