# 2026-12-09 权威文档审查（001/002/003/README）

## 任务

审查 `quantlink-docs/设计/权威/` 下除 `ref/` 外的全部文档（`README.md`、`001`、`002`、`003`），对照权威源码 `tb_origin/tbsrc`、我们当前 HEAD 代码（fasttrade `tradebot`、ORS `src/execution`）与 v4 设计证据，给出分级、可定位的问题与修正建议。**本次不修改设计正文**。

## 分支 / 提交

```text
quantlink-docs:      main @ 8a626b5（被审文档提交 777a6fe）
quantlink-fasttrade: @ 41f6a4d
quantlink-ors:       @ d597d6d（OrderService.cpp 最后改动 8538636）
权威基准（只读）:    /Volumes/DevDisk/git/quantlink-legacy/company/tb_origin/tbsrc
```

## 文档

```text
被审: 设计/权威/README.md、001-pairwise-business-tb-mapping.md、002-method-coverage.md、003-authority-baseline.md / 004-gaps-and-deviations.md
关联: 设计/v4/010-pairarb-strategy-java-design.md、INDEX.md、设计/v4/README.md、STATUS.md
```

## 写作用域

只新增本文件。设计正文、代码均未改动。

## 方法

- 4 个独立只读 agent 并行核验：`001` 全文、`002` 全表、`003` 权威侧与跨文档一致性、`003` 我们侧（当前 HEAD）。
- 主审对全部 S1 和部分 S2 亲自抽检源码复核（下表「复核」列标 ✔）；其余为单个 agent 逐条读源码确认的结论。
- 多个 agent 报告同一问题时合并为一条。

### 严重级别

| 级别 | 含义 |
|---|---|
| S1 阻断 | 事实错误；照文档实现会做出错误行为，或差距/门禁分类错误 |
| S2 重要 | 缺关键条件、部分错误、跨文档矛盾、引用指向无关代码、越权复述 |
| S3 一般 | 行号偏差、计数、措辞不精确，不改变结论 |
| S4 提示 | 格式、引用方式、可读性 |

### 统计（去重后）

| 文档 | S1 | S2 | S3 | S4 |
|---|---|---|---|---|
| `001` | 2 | 10 | 16 | 4 |
| `002` | 1 | 9 | 12 | 5 |
| `003` | 7 | 17 | 15 | 7 |
| README / 关联设计 | 0 | 5 | 2 | 0 |

最需要先修的是：`003` 有 4 条差距（G6、G9、G10，以及 §2 未实现键的分类）把权威行为写反了；另有 2 个真实差距没有列出（对冲在途单计数方向反了、`HEDGE_THRES` 被截成整数）。`001` 的对冲触发和拒单计数两条主路径描述不完整。

---

## 1. S1 汇总（先修）

| ID | 位置 | 问题 | 源码证据 | 修正建议 | 复核 |
|---|---|---|---|---|---|
| A-01 | 001:207、213 | 对冲只写了回报路径（`ShouldHedge`：阈值、10ms、流控窗口），漏了报价循环尾部的对冲 | `PairwiseArbStrategy.cpp:406-408`：`SendOrder` 正常走完时 `m_agg_repeat=0; Hedge();`；`Hedge`（`:797-829`）只看敞口符号与同向在途 `<2`，不看阈值、10ms 或流控 | 写成两条路径：①每轮报价正常走完必调 `Hedge()`，敞口≠0 即对冲；②回报路径由 `ShouldHedge` 门控。`HEDGE_THRES` 只门控②；§4「HEDGE_THRES」行的「敞口需到 2 才触发」同步改 | ✔ |
| A-02 | 001:257、360（§5.3、§8） | 拒单计数只写了增量点，`:1160` 被当成增量 | `ExecutionStrategy.cpp:997/1034/1039/1061` 在新单确认/改单确认/撤单确认/成交时清零；`:1075/1108/1120/1128` 累加；`:1160` 自减（`E_RMS_ORDER_FREQUENCY_LIMIT_BREACHED`/`E_RMS_UNEXPECTED_ORDERID`）；`:1112` 自减只在 `WIN32` 下编译 | 改为：每腿统计「两次成功回报之间的拒单数」，清零点 `:997/1034/1039/1061`，增量点 `:1075/1108/1120/1128`，减量点 `:1160`；Pair 在 `:616` 合计两腿后与 200 比较 | ✔ |
| B-01 | 002:77（Pair #14 `Flat`） | 写成两个方向都会反向平 leg A | `PairwiseArbStrategy.cpp:677`：敞口 <0 时 `SendBidOrder2(..., CROSS, exposure)` 传负数；`ExtraStrategy.cpp:144-149` 中 `qty=quantity`，`qty>0` 不成立，返回 false，只打日志和告警（`:678-682`）。`:662` 传的是 `abs(exposure)` | 改为：敞口 >0 时卖 leg A（`bidPx[0]-SLOP*tick`，量 `abs`）；敞口 <0 时因数量为负不发单，只告警。001:206、003 G3、010 §7.1 `LEG2_REJECT` 行同步改 | ✔ |
| C-01 | 003:142、200-204（§3 价差偏离、G9） | 说权威每次行情（不论哪条腿）都判 `AVG_SPREAD_AWAY` | `CommonClient.cpp:756-759` 只在符号等于 `simConfig->m_instru`（leg A）时置 `isStratSymbol`，`:780-781` 才调 `m_MDCallBack`；leg B 行情只走 IND → `SendOrder` | 权威同样只在 leg A 行情判定，与我们等价；删除 G9，§3 该行改为「等价」，引用 `002` #20 | ✔ |
| C-02 | 003:134、206-210（§3 对冲触发、G10） | 说权威「腿 A 部分成交不触发」「腿 B 撤单确认」 | `PairwiseArbStrategy.cpp:769`：`(leg2 && Response_Type == CANCEL_CONFIRM) \|\| Response_Type == TRADE_CONFIRM`，任一腿任意成交都置 `check`；`CANCEL_CONFIRM` 是 `OrderStatus` 的 7（`ExecutionStrategyStructs.h:29`），与 `CANCEL_ORDER_REJECT`（`orderresponse.h:388`）同值 | 权威：leg A 全成直接对冲；leg B **撤单拒绝**或任一腿任意成交后，按阈值或 10ms 判定。G10「部分成交」这条差距不成立；只保留我们侧真实差异（见 C-12） | ✔ |
| C-03 | 003:144、184、186（§3 收盘停机、G6） | 说 `endTime-1min`「强平」，影响写「不强平」 | `EndTimeAggEpich`（`PairwiseArbStrategy.cpp:963-980`）→ `HandleSquareoffNow`（`:1051-1068`）只撤单、置 deactive、写快照，不发平仓单；001 §5.6 也是这么写的 | 改为「撤两腿挂单、deactive、写 daily_init，不平仓」；影响里删去「不强平」，避免实现被引向收盘强平。语义引用 `001` §5.6 | ✔ |
| C-04 | 003:36、69-77、109（§2 分类、§2.1 #25-#30、§2.4） | 6 个「未实现」键被写成「权威会据此改变交易行为」「`PERCENT_SIZE` 会真的按百分比下单」 | `PERCENT_SIZE/USE_PERCENT/PERCENT_LEVEL` 只服务 `ExtraStrategy::SendBidOrder/SendAskOrder`（`ExtraStrategy.cpp:44-51/97-104/516-530`），Pair 只调 2 号变体；`USE_AHEAD_PERCENT` 只驱动 `SetQuantAhead`（002 #14 判 dead）；`AGGFLAT_*` 只在 `ExtraStrategy::HandleSquareoff(Instrument*)`（`:544-625`），Pair 不调，且 `AddThreshold` 无入口 | 重分类为「pair 路径不可达 / 无模型入口 → 无行为影响」，删除「会真的按百分比下单」；拒绝启动是我们的保守选择，单列为门禁并写明理由。可达性引用 `002` | ✔（`SendBidOrder2` 不读 PERCENT） |
| C-05 | 003:30、38、42（§2 清单「30 个、逐条对应」） | 把两文件文本提取当成 pair 路径读取全集 | `ExecutionStrategy.cpp:101/109` 读 `TVAR_KEY`/`TCACHE_KEY`；`TVAR_KEY>0` 时 `tValue` 直接平移 `avgSpreadRatio`（`PairwiseArbStrategy.cpp:851-860/888`）；真正的模型键是 `AHEAD_PERCENT`（`TradeBotUtils.cpp:2932-2936`），`USE_AHEAD_PERCENT`、`USE_PERCENT` 是派生项；`extract-authority-keys.sh:7-12` 提取的是任意 `->[A-Z]...` | 写明口径是「两文件文本提取」；补 `TVAR_KEY`（改变报价）、`TCACHE_KEY`（只写 tcache）；用 `AHEAD_PERCENT` 替换 `USE_AHEAD_PERCENT`，`USE_PERCENT` 标为派生项 | — |
| C-06 | 003:137（§3 对冲在途上限） | 判为「等价」 | `pairarb/PairArbStrategy.java:380` 传 `legB.openCount(HEDGE_LEG_B, exposure.value() > 0)`，第二参是 `buy`（`leg/OrderBook.java:50-58`）；对冲方向 `buy = exposure < 0`（`hedge/HedgePlanner.java:61`）。要卖时数的是在途买单，反之亦然 | 结论改为「不同」：同向上限 2 实际不生效；§4 新增一条差距（风险高：对冲单可以无上限叠加） | ✔ |
| C-07 | 003:64（§2.1 #19 `HEDGE_THRES` 「已实现」） | 漏了一条差距 | 权威 `HEDGE_THRES` 是 double（`TradeBotUtils.h:497`），仓库样例 0.5 → 阈值 1.5；我们 `ModelParams.java:153` 用 `model.integer("HEDGE_THRES",0)`，`ModelFile.java:122-123` 是 `(int)` 截断 → 0；`HedgeParams.thresholdQty()=0` 时 `HedgePlanner.java:55` 的 `sizeHit` 恒真 | #19 改为「已实现（类型不同）」，§4 新增差距：非整数 `HEDGE_THRES` 被截断，样例模型下我们对任何敞口立即对冲 | ✔ |

---

## 2. `001-pairwise-business-tb-mapping.md`

S1 见 A-01、A-02。

| ID | 级别 | 位置 | 问题 | 源码证据 | 修正建议 |
|---|---|---|---|---|---|
| A-03 | S2 | 001:262、287 | 「拒单停牌后靠 `SIGUSR1` 恢复」 | `HandleSquareON`（Pair `:1021-1034`、`ExecutionStrategy.h:58-62`、Extra 空体）都不清 `m_rejectCount`；`Reset()` 只在构造时调用（`ExecutionStrategy.cpp:78`）；合计值只在 active 时 `:616` 重算 | 补充：`SIGUSR1` 不清计数，下一次 `SetTargetValue` 发一轮单后（`:480`）在 `:483` 再次停牌，单靠 `SIGUSR1` 不能真正恢复 |
| A-04 | S2 | 001:230、287、284 | 「`SIGUSR1` 是唯一入口」；停止信号只列 SIGTSTP/SIGTERM | `main.cpp:150-157`：`SIGUSR1 \|\| (SIGRTMIN && isSymbol)` 都会 `HandleSquareON`；`:160-167`：`37 \|\| (36 && isSymbol)` 置 `m_aggFlat` 后 `HandleSquareoff` | 写全四个信号分支 |
| A-05 | S2 | 001:223、280（§4 隔夜、§5.6） | 收盘前 1 分钟检查被写成必然执行 | `EndTimeAggEpich:965` 门控含 `\|\| !m_Active`；3 分钟检查无挂单时两支都会让 `m_Active=false`（`:1004`→`:1063`、`:1008`）；`HandleSquareoffNow` 只置两腿 `m_onExit`（`:1054-1059`），而 `EndTimeEpoch` 门控的是 Pair 自身 `m_onExit`（`:984`） | 改为：1 分钟检查只在当时仍 active 才执行（正常情况下 3 分钟检查已停掉策略）；3 分钟检查一旦执行 `HandleSquareoffNow`，之后每个 leg A 行情都会再执行一次（反复撤单、重写 daily_init、DB UPDATE） |
| A-06 | S2 | 001:207 | 「敞口需到 2 才触发」 | `:786`：敞口≠0 且距上次 ≥10ms 的回报也触发；另有 A-01 的报价尾路径 | 敞口 ≥2 回报即冲；敞口 1 时在下一个满足 10ms 的回报或下一轮报价时冲 |
| A-07 | S2 | 001:205 | 「该侧盘口为空」也取最末档 ∓ `FADE_TICKS` | `:1325-1328`、`:1344-1347`：`m_validBids/m_validAsks==0` 时深度价置 0 | `FADE_TICKS` 只用于「有档但累计不足 `FIX_SIZE`」；空侧深度价为 0 |
| A-08 | S2 | 001:141-143（§3.4） | 未写多行命中谁生效；默认两腿各用各自费率 | `TradeBotUtils.cpp:2476-2488` 循环无 `break`，最后一条命中生效；匹配键只有 `simConfig->m_instru`（leg A），费率在 `ExecutionStrategy.cpp:391-394` 拷给两腿 | 补「最后一条前缀命中行生效」「只按 leg A 查一次，leg B 用 leg A 费率」；`Tokens[1]` 为空串时匹配一切 |
| A-09 | S2 | 001:158、163；002:64 同 | 「只取第一条数据行」「`StrategyID` 不读」 | `LoadMatrix2`（`:170-199`）返回 `std::map<int32_t,…>`，键为 `atoi(StrategyID)`，`:44` 取 `begin()` | 改为「取 StrategyID 数值最小的那一行；`StrategyID` 被读作排序键，但不与当前 `m_strategyID` 比较」 |
| A-10 | S2 | 001:299（§6） | `LEG1_MULTI/LEG2_MULTI`「全树只有解析」 | `PairwiseArbStrategyMN.cpp:153/553/665`、`PairwiseArbCSOStrategyMN.cpp:165/508/729` 读取 | 改为「只在 MN 变体读，基础 Pairwise 不读」；全树无读取点的只有 `HEDGE_RATIO` |
| A-11 | S2 | 001:252 | 进入 waiting_stop 后平仓「靠 waiting_stop 的对冲与 `Flat()`」 | `:631` 的门控 `m_Active && !m_wating_stop` 在 waiting_stop 期间挡住 `ShouldHedge/Hedge/ShouldFlat/Flat`；只有 `ORSCallBackOnWaingStop` 用 leg B 补敞口（`:548-559`） | 改为「waiting_stop 只把敞口补到 0，不平净仓，不调 `Flat()`」 |
| A-12 | S2 | 001:109-110 | 「不存在忽略未知键的宽松行为」 | `Tokenizer`（strtok）跳过空 token；`TokenCount<=0` 即 `break`（`TradeBotUtils.cpp:2181-2185`、`:2411-2415`）；重载遇未知键同样 `exit(1)`（`:3259`） | 补：遇到空行即停止解析，其后的键被静默忽略；`SIGUSR2` 重载遇未知键会杀掉运行中的进程 |
| A-13 | S3 | 001:143 | fee 消费点含两参 `CalculatePNL` 与 `GetRealPnl`，「合计进 `m_netPNL`」 | 两参版只在 `GetBid/AskPrice` 的 level 0 分支（002 #22 dead）；`GetRealPnl` 只进 `SaveMatrix2:1118` | 实际消费点是无参 `CalculatePNL()`（`ExtraStrategy.cpp:506`、`ExecutionStrategy.cpp:2095`）→ 腿 `m_netPNL` → `UpdateNetPnl:1424`；`GetRealPnl` 只进 pnl 列 |
| A-14 | S3 | 001:93 | 模型文件 open 引用 `:1927`、`:2389-2392` | `:1927` 是 `strcpy`；open 在 `TradeBotUtils.cpp:2079`、`:2394` | 改行号 |
| A-15 | S3 | 001:152 | 交易所 `sendInLots` 引 `:1614-1618`；乘数 = lotSize | `:1614-1615` 是 `m_priceFactor=1`；`sendInLots` 在 `:1617-1618`、`:1665-1667`；乘数 = `lotSize × m_contractFactor / m_priceFactor`（`:428-429`，默认 100/1，`:62-63`） | 改引用，写明前提 |
| A-16 | S3 | 001:222 vs 149 | lotSize「第 3 列」 vs「2 lotSize」 | `Instrument.cpp:1597` `atof(Tokens[2])` | 统一 0 基「索引 2」 |
| A-17 | S3 | 001:230 | 「报价入口只有一个」 | `CommonClient.cpp:354` 在 `m_bUseEndPkt` 下也调 `m_INDCallBack`；同一帧 IND（`:772`）先于 MD（`:781`） | 补 endPkt 入口与执行顺序（`SendOrder` 用更新前的 `avgSpreadRatio`） |
| A-18 | S3 | 001:219 | 「净仓触到上限时撤该侧全部」；CROSS/MATCH 撤单写在报价腿 | 只在 place 条件成立分支内（`:289→:340-346`、`:350→:397-403`）；`:236-243` 撤的是 leg B 对冲单 | 补条件，并注明每轮也撤 leg B 未终结的 CROSS 单 |
| A-19 | S3 | 001:260 | >100「只告警」 | `:441` 还要求 `m_onFlat==false && m_Active`，每次 `SetTargetValue` 重复告警 | 补条件 |
| A-20 | S3 | 001:292 vs 175 | `m_test_pnl` 决定是否写 4 列 | 缺列即 `exit(-1)`（`:101-105`），`m_test_pnl` 恒真 | 写明按 `m_test_pnl` 的分支是死分支 |
| A-21 | S3 | 001:10-19、33 | 输入只有 6 类；样例由 `--configFile` 决定 | `StrategyConfig.cfg` 硬编码 `./config/`（`ExecutionStrategy.cpp:65`）；`--configFile` 是另一份配置（`main.cpp:443-455`），提供 `PRODUCT/MONITORSHMKEY/MONITORSHMSIZE`（`ExecutionStrategy.cpp:95-98`） | §1 补第 7 类输入；001:33 改为「`StrategyConfig.cfg` 按工作目录取」 |
| A-22 | S3 | 001:27、298 | `CROSS/CLOSE_CROSS`「只被」基类 `GetBid/AskPrice` 读 | Bonds/MMF/Twap/FAK/Hit 等策略也读（如 `HitStrategy.cpp:93`） | 限定为「在基础 Pairwise 链路上只……」；另注明 Pairwise 在 `price==0` 时确实会进入 `GetBid/AskPrice`（`ExtraStrategy.cpp:151-152/182-183`，见 002 #23） |
| A-23 | S3 | 001:302、310 | `OPP_QTY`、`CONST` 读取点不全 | `ModifyStrategy.cpp:19/35`；`CONST` 在 `TradeBotUtils.cpp:3958` 读入，另有 `PassiveHedgingStrategy.cpp:312`、`PassiveHedgingETFStrategy.cpp:328` | 补全 |
| A-24 | S3 | 001:149-150 | contractfile 规则 | 跳过首行表头（`Instrument.cpp:1589`）；无 `break`，最后命中生效（`:1590-1609`） | 补充 |
| A-25 | S3 | 001:141 | fee「按列号取」 | strtok 合并空字段，空列导致后续列前移 | 注明 |
| A-26 | S3 | 001:206 | 平仓价按「第 n 次 × SLOP」 | 只有 `Hedge` 用 `++m_agg_repeat`（`:805/824`）；`Flat`、waiting_stop、deactive 都是 1×SLOP | 分开写两种价格公式，并记 B-01 缺陷 |
| A-27 | S3 | 001:336、351、358、384（§8） | 行号区间 | 构造 `9-142`；`UpdateNetPnl` `1422-1450`；`LoadModelFile` 止于 `2380`；fee 字段 `391-394` | 按实际区间改 |
| A-28 | S3 | 001:15、108 | 两个解析入口规则「一致」 | 重载跳过所有 `#` 行（`:2406-2409`） | 注明 `#DEP_STD_DEV` 等三键不随 `SIGUSR2` 重载 |
| A-29 | S4 | 多处 | `:NNN` 简写按「最近出现的文件」解析会指错（27、99、122、203、205、213、232、257、260、261、274、276、285-287、299-311 行） | — | 这些位置写全文件名 |
| A-30 | S4 | 001:202、204、205、208 | 头文件路径不完整 | `main/include/TradeBotUtils.h`、`Strategies/include/PairwiseArbStrategy.h` | 写全相对路径 |
| A-31 | S4 | 001:298 | `MAX_LONG_CROSS/MAX_SHORT_CROSS` 对应 `:2955/2957` 顺序反 | `MAX_SHORT_CROSS` 在 `:2955` | 对调 |
| A-32 | S4 | 001:47 vs §3.1；95；194；354 | 1 基/0 基 token 混用；`m_id` 还进 `common/include/deque.h:84`；`MAX_QUOTE_LEVEL` 抬档只作用 A 腿、条件是大于当前 `m_level`；「头文件常量」实为 `.cpp` 内 `#define` | — | 统一 0 基，补细节 |

已核无误：§2 样例文件 4 个与仓库逐键一致；§3.2 键序副作用、`ASK_MAX_SIZE 0` 推导、`m_level` 默认 3、两腿共用 `ThresholdSet`；§3.3；§3.6 净仓映射；§4 中 `SUPPORTING_ORDERS` 最多 +1 张、`HEDGE_THRES` 阈值 1.5、插值公式、`PRICE_RATIO` 仅日志、`FIX_SIZE/FADE_TICKS/MAX_DRAWN_DOWN` 默认值；§5.1 `m_Active` 初值；§5.2 `CheckSquareoff` 调用点清单；§5.4、§5.5；§5.6 `static cnt` 第 11 次触发。

---

## 3. `002-method-coverage.md`

S1 见 B-01。方法清单（41/57）、全部声明/定义行号、原文小计均核对无误。

| ID | 级别 | 位置 | 问题 | 源码证据 | 修正建议 |
|---|---|---|---|---|---|
| B-02 | S2 | 002:81（#18 `ShouldHedge`） | 读起来像 leg A 全成也要过敞口检查；「撤单拒绝」与 §4.2 一致 | `:762-765` leg A 全成直接 `return true`；时间分支还要求 `exposure!=0 && now>m_lastTradeTime`（`:786`） | 拆成两条：全成直接 true；leg B `Response_Type==7`（即 `CANCEL_ORDER_REJECT`）或任一 `TRADE_CONFIRM` → 阈值或 10ms |
| B-03 | S2 | 002:78、81（#15/#18 流控窗口） | 写成「流控后 1s 内」 | `PairwiseArbStrategy.h:109` `int m_last_flow_control_time`；`:628` 存截断的纳秒；`NANOS_PER_SEC` 为 int 字面量（`ExecutionStrategy.h:19`），int 加法可能溢出，再与 uint64 `now` 比较 | 改为：窗口不按 1s 生效——要么不生效，要么（和为负时）永久抑制回调路径的对冲/Flat，直到下次流控事件；`SendOrder:408` 的 `Hedge()` 不受此门控。实测项见 003 §6 #3 |
| B-04 | S2 | 002:122、217（#7、§4.4） | 判 `gap`；夹带我们侧 `LegLedger`/`ExecutionEvent` 描述 | `Exec.cpp:82` 构造时无条件执行，不符合 §0.3 对 gap 的定义；`Pair.cpp:14` 在基类构造后才改 leg B 的 `m_instru`，两腿的 `m_checkCancelQuantity` 都按 leg A 交易所判定 | 改为 `implicit`（覆盖者 #40）；注明两腿都按 leg A 判定；我们侧描述移到 003。计数随之变为 Exec implicit 5 / gap 3，合计 implicit 5 / gap 5 |
| B-05 | S2 | 002:133（#18 `ProcessSelfTrade`） | 「开启后触发一轮 `SetTargetValue/SendOrder`」 | 在腿上执行（`Exec.cpp:1052-1053`，`this` 是 `ExtraStrategy`），`:957/:960` 落到 `ExtraStrategy::SendOrder` 空体（`Extra.cpp:9-11`）；实际效果只有改 strat book、置 `m_bUseStratBook`（`:865`） | 按实际效果改写 |
| B-06 | S2 | 002:138-140（#23-#26） | 列 8 参 `ExtraStrategy::SendBidOrder` 及 `Extra.cpp:69-70/121-122` 为 PairArb 进入点 | Pair 只调 2 号变体；8 参版只被其它策略调用 | #24/#26 删 8 参那句；#23/#25 进入点只写 `Extra.cpp:151-152/182-183` |
| B-07 | S2 | 002:75（#12 引 §6.7） | RMS 折半被当作生效行为引用 | `m_rmsQty`（`Exec.cpp:1087`）只在基类 `HandleSquareoff:2437-2438` 和 `ExtraStrategy::HandleSquareoff(Instrument*)` 读，二者在 PairArb 上都不执行 | #12 去掉 §6.7；#19 补「`m_rmsQty` 在 PairArb 上写而不读」 |
| B-08 | S2 | 002:153（#38 引 010 §6.6） | 被引用节的内容与本表 #35 冲突 | 010 §6.6（010:1039）写「权威 `SendCancelOrder` 是唯一入口，所有撤单受退避控制」；PairArb 撤单走 `Extra.cpp:403`，无退避 | 002 结论不改；换成不冲突的引用，冲突交给 010（见 X-03） |
| B-09 | S2 | 002:192-218（§4 实现边界） | 「撤单要按 `Extra.cpp:403` 实现」「不要照抄」等实现指令越出 README 给 002 的事实范围 | README:46 | §4 只保留可达性事实，实现指令移到 003 |
| B-10 | S2 | 002:44 及各行 `§x.y` | `ported` 依赖「已写进 010/009」，多数引用没写是哪份；§7 在 009/010 含义不同；「是否已覆盖」属于 003 的事实 | 抽查到的节号都存在 | 约定无前缀即 010、009 一律写「009 §x」；覆盖与否的判断移交 003 |
| B-11 | S3 | 002:112 | 「`ExtraStrategy` 覆写 `HandleSquareoff/HandleSquareON`」 | `Extra.h:24-25` 带 `Instrument*` 参数，是隐藏基类的重载；真覆写是 `MDCallBack`、`SendOrder`（空体） | 改措辞 |
| B-12 | S3 | 002:134（#19） | 「静态绑定到本函数」 | `ORSCallBack` 是虚函数，经 `ExtraStrategy*` 调用，Extra 未覆写所以落到基类 | 改为「虚调用，Extra 未覆写，解析到本函数」 |
| B-13 | S3 | 002:151（#36） | 进入点只写 `:1107` | ORS/RMS/SIM 拒单在状态不属 `CANCEL_ORDER/TRADED/MODIFY_ORDER` 时从 `:1072-1103` 落到 `:1104-1107`（一次拒单计数 +2） | 补 fall-through 路径 |
| B-14 | S3 | 002:78（#15） | 认 `ORDERS_PER_DAY_LIMIT_REJECT` | 腿的 `ORSCallBack` 对它直接 `exit(1)`（`Exec.cpp:1138-1142`），只有迟到回报能走到 `:705` | 注明几乎走不到 |
| B-15 | S3 | 002:124（#9） | `SET_HIGH` 只在 `:426/:428` 写 | `Exec.cpp:403`（`Reset`）也写 | 补 `:403` |
| B-16 | S3 | 002:118、120（#3、#5） | 调用点不全 | Detail 漏 `Pair.cpp:39/681/1435`、`Exec.cpp:1173`；Status 漏 `Exec.cpp:451` | 补全 |
| B-17 | S3 | 002:155（#40） | `:1971-1981` 被说成改写盘口 | 那段是 `CalculatePrices`、指标更新与腿的 `SetTargetValue`（空 `SendOrder`）；开关在 `Instr.cpp:1649-1650` | 分开描述 |
| B-18 | S3 | 002:22、205 | 信号映射不全；「`HandleSquareoff` 只能由信号触发」 | `main.cpp:150` `SIGRTMIN&&isSymbol`→`HandleSquareON`；`:160` 36/37；`Exec.cpp:776` `AuctionCallBack`（仅 BOVESPA）也调 | 补全条件 |
| B-19 | S3 | 002:129（#14） | 依据引自 010 §6.1.2（设计文档） | tbsrc 内无 CTP 行情生产代码；`CrossBook.h:63/315` 在 cross-book 下合成 `MDUPDTYPE_TRADE` | 待确认：改引 ORS MdSpi 源码行号，并注明 cross-book 例外 |
| B-20 | S3 | 002:71（#8） | 「反向单 + 撤单确认」 | `:498-509` 是收到 `NEW_ORDER_CONFIRM` 即发撤单 | 改措辞 |
| B-21 | S3 | 002:138、216 vs 001:27、298 | 001 写 Pairwise 不经过 `GetBid/AskPrice`，002 写 `price==0` 时进入 | `Extra.cpp:151-152/182-183` | 以 002 为准，001 改（见 A-22） |
| B-22 | S3 | 002:88（#25） | 「等 10 次」 | `++cnt > 10` 即第 11 次；`static` 不复位 | 改为第 11 次 |
| B-23 | S4 | 002:20 | `simConfig[0].m_execStrategy` | `main.cpp:286` 是 `configParams->m_simConfig` | 改 |
| B-24 | S4 | 002:110 | 「inline 纯虚」 | 纯虚无函数体 | 改措辞 |
| B-25 | S4 | 002:73（#10） | 「三分支」 | `:521` 执行后 `:523` 仍会执行，并不互斥 | 改措辞 |
| B-26 | S4 | 002:153、129 | 开关的开启方式缺失 | `m_fillOnCxlReject`：`main.cpp:490-496` 的 `fillReject 1`；`USE_AHEAD_PERCENT`：模型键 `AHEAD_PERCENT` | 补 |
| B-27 | S4 | 002:161、217 | `RoundWorse` 漏 `SuppTailStrategy.cpp:664`；§4.4 false 名单漏 ZCE/GFEX | — | 补 |

---

## 4. `003-authority-baseline.md / 004-gaps-and-deviations.md`

S1 见 C-01 至 C-07。

### 4.1 权威侧

| ID | 级别 | 位置 | 问题 | 源码证据 | 修正建议 |
|---|---|---|---|---|---|
| C-08 | S2 | 003:139、154（§3 拒单上限、G1） | 漏了新单确认清零；清零行号与事件对应错 | `Exec.cpp:997` 新单确认清零（最频繁）；1034=改单确认、1039=撤单确认、1061=成交；ORS/RMS/SIM 拒单可 +2（B-13）；`:1112` 只在 WIN32 编译 | 写成「每腿计数，新单确认/撤单确认/成交清零；Pair 合计两腿 >200 停」；语义引用 001 §5.3（001 先按 A-02 修） |
| C-09 | S2 | 003:140、160（G2） | 「不落快照」 | 超限不置 Pair 的 `m_onExit`（`Exec.cpp:486-489`），收盘前 3 分钟 `EndTimeEpoch` 仍撤单并 `HandleSquareoffNow` 写 daily_init | 改为「超限当下不落快照；进入收盘前 3 分钟窗口后仍会撤单落快照」 |
| C-10 | S2 | 003:141、166（G3） | `Flat()` 按敞口平 leg A | 见 B-01；`Flat` 之后策略仍 active，下一轮继续报价 | 「仅敞口 >0 时卖 leg A；敞口 <0 时不发单；`Flat` 后不停机」，引用 002 #14 |
| C-11 | S2 | 003:178-180、274（G5、§6 #3） | 「窗口实际不成立」 | 见 B-03：和为负时永久抑制回调对冲/Flat | 写两种结局；G5 的对比改为「权威也可能永久停掉回调路径对冲（报价尾 `Hedge()` 仍在跑）」 |
| C-13 | S2 | 003:130（§3 每轮撤 CROSS/MATCH） | 「无实际差异」 | FAK 单在 `NEW_CONFIRM` 状态时被 `:228-243` 撤（`Extra.cpp:430` 放行）；撤单拒绝使计数 +1（`Exec.cpp:1128`），leg B 上还命中 `:769` 同值条件 | 改为「有副作用」，与 002 §4.2 一致 |
| C-14 | S2 | 003:103、277（§2.3、§6 #6） | `BEGIN_PLACE` 等缺键是「未定义行为」 | `SimConfig simConfig[MAX_SIM_CONFIG]` 是全局数组（`main.cpp:80`），静态零初始化；成员在 `TradeBotUtils.h:372-377`，`ALPHA` 在 `:499` | 改为「权威缺键取 0（`ALPHA=0` 即 EWMA 不动）」；删 §6 #6 |
| C-15 | S2 | 003:19（§1 全局 INI） | `MAX_POS_SIZE/MAX_ORDERS/DSN` 三项「无行为影响」 | `DSN` 决定是否 `UPDATE tbhft_strategy`（`PairwiseArbStrategy.cpp:1065/1126-1143`） | 只有前两项无影响；`DSN` 控制快照落库（对应 D1） |
| C-16 | S2 | 003:26、250（§1 运营信号、G17） | `SIGRTMIN` → `HandleSquareoff` | `main.cpp:150` `SIGRTMIN&&isSymbol` → `HandleSquareON`（恢复）；`:142` 是 `SIGTSTP \|\| (SIGTERM&&isSymbol)`；`:160` 是 36/37 | 按四个分支重写，改为引用 001 §5.7 |
| C-17 | S2 | 003:22、226-228（§1 fee、G13） | 缺「leg B 用 leg A 费率」 | 见 A-08 | 补进 G13/D5（我们按腿分别查，是差距） |
| C-18 | S2 | 003:133、196-198（G8） | `m_quantAhead` 只在发单时取 | 新单确认时重算（`Exec.cpp:999-1028`）；让价判据用 leg B 最优价 `bidPx[0]/askPx[0]`（`Pair.cpp:1166/1186`） | 补两点，引用 002 #32/#33 |
| C-19 | S2 | 003:7 及 §1、§2.1、§2.2、§2.3、§3、G1-G10「权威」列/小节 | 越权复述 001/002 的事实，违反 README 的事实归属；C-01~C-05、C-08~C-16 的错误都出在这些复述里，而 001/002 对应处多数正确 | README:40-55 | 「权威」列改为「见 001 §x / 002 #n」，只保留我们侧与差距 |
| C-20 | S2 | 003:21、71、110 | 未知键 exit 行号 `:3253-3257` | else 在 `TradeBotUtils.cpp:3255`，`exit(1)` 在 `:3259` | 改为 `:3255-3260`（与 001 一致） |
| C-21 | S3 | 003:47（#2） | `:1277` 是 `SIZE`；「起点」指 `BEGIN_SIZE` | `MAX_SIZE` 读点只有 `:1275`；副作用 `SMS_RATIO`（`TradeBotUtils.cpp:2782`） | 改为 `:1275`，删「起点」 |
| C-22 | S3 | 003:48-49（#3、#4） | `:299/:331` 不是 `BID_SIZE` | 实际 `:130/:388/:1262`；`ASK_SIZE` 缺 `:130` | 改行号 |
| C-23 | S3 | 003:52（#7） | `:1209/:1231` 在 dead 函数里 | 002 #34/#35 | 删除或标 dead |
| C-24 | S3 | 003:73、103、277 | 行号 | `AHEAD_PERCENT` 在 `2932-2936`；未初始化成员 `372-377`、`ALPHA` `:499` | 改 |
| C-25 | S3 | 003:25 | `--selfBook`、`--squareOff` 行号 | `main.cpp:474-482`、`:498-504` | 改 |
| C-26 | S3 | 003:19 | INI 读点 | `PRODUCT/MONITORSHMKEY/MONITORSHMSIZE` 在 `Exec.cpp:95-98`；`ACCOUNT` 在 `main.cpp:1008-1011` 覆盖 StrategyConfig | 补 |
| C-27 | S3 | 003:23 | contractfile 规则 | 见 A-24；`m_exchFlag` 决定全等/前缀（`Instrument.cpp:1594`） | 引用 001 §3.5 |
| C-28 | S3 | 003:134 | 报价尾「无条件」调 `Hedge()` | 在四阈值 `!=-1` 块内，且有 `:275-276` 零价早退 | 改为「报价循环正常走完时」 |
| C-29 | S3 | 003:264（D7） | 多策略列表是 `--controlFile` | `--controlFile` 只装 `simConfig[0]`（`main.cpp:638-642`）；列表是 `--controlList`（`:644-658`） | 改 |
| C-30 | S3 | 003:228（G13）、D9 | 未写空行截断 | 见 A-12 | 补入 G13/D9 |
| C-31 | S3 | 003:126 | 「越界价 0 被丢弃」 | 开 `--useInvisibleBook` 时基类 `GetBidPrice` 合成 `bidPx[0]-level*tick`（`Exec.cpp:1245-1249`） | 补例外，引用 002 #23 |
| C-32 | S4 | 003:11、130、136、244、275 vs 001:27、214、374 | CROSS→FAK 行号写法不一 | `:998` if、`:999` FAK、`:1001` DAY | 统一 `998-1001` |
| C-33 | S4 | 003:66、102 vs 001:208 | `MAX_DRAWN_DOWN` 默认行号 `:321` vs `:521` | 两处都是 -1 | 统一引用一处 |
| C-34 | S4 | 003:112 | 账户回落 | INI `ACCOUNT` 还会覆盖（`main.cpp:1008-1011`） | 补 |

### 4.2 我们侧（当前 HEAD）

近期提交 `1cf88b9`、`0244377`、`41f6a4d`、`30b56f4` 都早于 003 提交，相关陈述与 HEAD 一致，没有因代码变化而过时的条目。

| ID | 级别 | 位置 | 问题 | 代码证据 | 修正建议 |
|---|---|---|---|---|---|
| C-12 | S2 | 003:134、206-210（§3 对冲触发、G10） | 「`legAFullyTraded` 一旦置真再无清除」；漏了我们侧另两处差异 | `PairArbStrategy.java:242` 每次 leg A 成交重新赋值（部分成交会置回 false），只在 leg B 事件间保持旧值；leg B 撤单确认（`:250-253`）不调 `hedge()`；间隔从上次**对冲发单**起算（`HedgePlanner.java:56`，赋值 `PairArbStrategy.java:387`） | G10 重写为这三点真实差异（leg B 撤单拒绝不触发 / 间隔基准不同 / `legAFullyTraded` 跨 leg B 事件沿用） |
| C-35 | S2 | 003:36、71、73、77 | 「未实现键出现即拒绝启动」 | `ModelParams.java:163-177`：`PERCENT_SIZE`/`AGGFLAT_*` 只在 >0 时拒绝；`PERCENT_LEVEL` 静默接受（无 notice）；`USE_AHEAD_PERCENT` 只拒 1/true；`USE_PERCENT` 落 default，任何值都拒；`AHEAD_PERCENT` 按未知键拒绝 | 逐键写真实条件（与 C-04 一起改） |
| C-36 | S2 | 003:110（§2.4） | 拒绝条件写成「`AddThreshold` 不认识的键」 | `ModelParams.java:105-117/174-175` 拒绝所有未登记键，含 `AddThreshold` 认识的 `AHEAD_PERCENT` | 改为「未在我们登记集合内的键」；对应关系改为「比权威严」 |
| C-37 | S2 | 003:105-118（§2.4 门禁清单不全） | 003 自称门禁唯一 owner | 未列：control token >9（`ControlFile.java:87-90`）、非恰好一行（`:68-71`）、`token[3]` 非整数（`:111-118`）；模型缺参数/合约行（`ModelFile.java:69-74`）、参数无值（`:55-63`）；6 个 place/remove 必填（`ModelParams.java:141-146`）；`ALPHA∉(0,1]`（`SpreadState.java:17-21`）；合约在 master/fee 无行（`InstrumentMaster.java:70-75`、`FeeFile.java:78-84`）；INI 重复键（`IniConfig.java:83-86`） | 逐条补进表格 |
| C-38 | S2（待确认） | 003:114、263（D6） | 合约行首 token 与 control 符号逐字比较 | `ConfigRepository.java:119-125`；`ModelFile.java:20` 示例是 `ag_F_8_SFE ...`，权威样例模型的腿行也是 base name 形式 | 后果补「首 token 必须与 control 符号逐字相等（不分大小写）」；仓库无生产模型样本，列入 §6 实测 |
| C-39 | S3 | 003:132 | 「`Exchange` 只有 4 个所」 | 枚举 6 值（`Exchange.java:18-23`）；`:31` 是 `QUOTABLE` 白名单，`ConfigRepository.java:112-113` 强制 | 改为 `Exchange.QUOTABLE` |
| C-40 | S3 | 003:142、203 | 「腿 B 行情不判」 | leg B 行情触发 `quoteCycle` 也判（`PairArbStrategy.java:167` → `RiskPolicy.java:43-44`），但 `current` 只随 leg A 更新 | 随 C-01 改写，结论等价 |
| C-41 | S3 | 003:179（G5） | 「`:270` 唯一写入、无清除」 | 后续 leg B 非 flow 拒单会写回 false，但那时已 `stop`；`legBReject` 停留 `FLOW_CONTROL` 也使 `RiskPolicy.java:37` 返回 PAUSE；`risk/FlowControl.java` 生产代码无调用方 | 补这两点，结论不变 |
| C-42 | S3 | 003:146 | `TradeBotApp.java:243-249` | `drainFacts` 在 `:245-252` | 改行号 |
| C-43 | S4 | 003:30 | 「`m_thold->XXX`」 | 脚本提取 `->` 后任意大写标识符 | 改措辞（并入 C-05） |
| C-44 | S4 | 003:144、185 | `CloseSchedule`「全仓无调用点」 | 测试 `CloseScheduleTest` 使用 | 改为「生产代码无调用点」 |
| C-45 | S4 | 003:251（G17） | 三个控制事件都有消费者 | `ReloadThresholds` 消费者是空实现（`PairArbStrategy.java:302-304`） | 注明空操作 |
| C-46 | S4 | 003:19、22 | INI 键与 fee 匹配细节 | 还读 `BOT_ID/ACCOUNT_LABEL/ENVIRONMENT/REQUEST_TIMEOUT_MILLIS`；fee 是大写归一后精确匹配（`FeeFile.java:62,79`） | 可选补充 |

代码注释问题（不属文档，转实现侧）：`ControlFile.java:102` 注释称模型路径「像权威一样相对 control 文件」，与 G15 结论相反；`ModelParams.java:136-137` 注释仍写按 `MAX_SIZE` 偏斜（`0244377` 后已过时）。

已核无误：§1 全部我们侧读取点；§2.3 默认值表；INERT 12 键与 notice 路径；§2.4 其余门禁；§3 DepthPrice/SpreadState/QuotePlanner/InventorySkew/对冲价格/FAK/Exposure/RiskPolicy/快照/回撤；G1-G4、G6-G8、G11-G17 的我们侧行为；ORS `OrderService.cpp:163-173` 对 CFFEX/ZCE 的 FAK 拒单；D1-D5、D7-D9；§6 #5。

---

## 5. README 与关联设计证据

| ID | 级别 | 位置 | 问题 | 证据 | 修正建议 |
|---|---|---|---|---|---|
| X-01 | S2 | `INDEX.md:34` | 仍用旧编号：「002 配置语义 / 003 方法可达性 / 004 差距」 | 现编号为 001/002/003 | 改为当前编号 |
| X-02 | S2 | `设计/v4/README.md:12` | 仍写「`001` ORS 基线、`002` 业务表…`004` 差距、`005` 已归档」 | 现在 ORS 基线是 `ref/001`，研究是 `ref/002` | 改为当前编号 |
| X-03 | S2 | `010`:1039（§6.6）、1153（§7.1 RISK 行） | 1039 写「权威 `SendCancelOrder` 是唯一入口，所有撤单受退避控制」；1153 写 RISK「经 `CheckSquareoff:2365 → HandleSquareoff` 撤单+平仓」，与 010:1090 自身以及 002 #35/#45 矛盾 | PairArb 撤单走 `Extra.cpp:403`（无退避）；`CheckSquareoff` 在 PairArb 不可达 | 010 按 002 修正；DECISIONS 第 353 行的定性（「修正权威的不可达路径」）是对的 |
| X-04 | S2 | `010`:884、1579 | 「leg B 的 `CANCEL_CONFIRM`」触发 check | 见 C-02：实为 `CANCEL_ORDER_REJECT` | 010 按 002 §4.2 修正 |
| X-05 | S2 | `010`:1154（§7.1 `LEG2_REJECT`） | 「按 `Exposure()` 平 leg A」 | 见 B-01：敞口 <0 不发单 | 010 同步改 |
| X-06 | S3 | `README.md`:46-48 | 事实归属规则清楚，但 002 §4、003 全文都没遵守（B-09、C-19） | — | 修 002/003 时一并执行；README 本身不需改 |
| X-07 | S3 | `STATUS.md` 「V4 范围」 | 仍写「TradeBot 代码为 0」 | fasttrade 已有 `tradebot` 包和多次 fix 提交 | 下次更新 STATUS 时修正 |

README 本身（入口、判定纪律、事实归属、ref 说明）与目录现状一致，没有发现事实错误；基准路径都存在。

---

## 已完成

- 4 份目标文档全量核验；去重后得到 S1 10 条、S2 41 条、S3 45 条、S4 16 条（含关联设计 7 条）。
- 全部 S1 主审亲自读源码复核（C-05 依赖脚本输出，由 agent 核对）。

## 测试证据

```text
不适用：只读文档审查，未构建、未运行测试（测试只在 190 执行）。
```

## 未决问题

- B-19：`SetQuantAhead` 判 dead 的依据（CTP 帧 `updateType` 恒为 `ORDER_ENTRY`）需要改为引用 ORS MdSpi 源码行号；cross-book 合成帧是否在生产中开启，源码不可证。
- C-38：生产模型文件的合约行首 token 是合约代码还是 `ag_F_8_SFE` 形式，需要生产样本。
- B-03 / C-11：权威流控窗口在实盘中是「失效」还是「永久抑制」，取决于截断后的时间戳值，只能实测。

## 下一步（建议修订顺序）

1. 先修 owner：`001`（A-01、A-02，再 A-03~A-12）和 `002`（B-01~B-04），因为 003 应当引用它们。
2. 再改 `003`：删除 G9；重写 G6、G10、§2 分类；新增 C-06（对冲在途计数方向反）、C-07（`HEDGE_THRES` 截断）两条差距；把「权威」列改为引用（C-19），补全门禁表（C-37）。
3. 同步 `010` 的 X-03~X-05，以及 `INDEX.md`、`v4/README.md` 的编号（X-01、X-02）。
4. 实现侧（另走方案审批）：C-06、C-07 是我们代码的真实缺陷，修复前应列为高风险项。
5. 修订时遵守硬规则 9：直接写正确内容，不在正文留「复核修正」类痕迹。按用户约定，每份文档修订后仍用 3 个独立 agent 逐行复核。

## 阻塞

- 无。修订设计正文需要用户确认后再做（本次范围明确不改正文）。
