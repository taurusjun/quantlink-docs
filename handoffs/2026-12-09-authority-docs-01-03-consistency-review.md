# 2026-12-09 权威文档 01–03 与权威代码一致性审查

## 任务

审查 `quantlink-docs/设计/权威/` 下 `001`、`002`、`003` 三份文档是否与权威代码一致（`tb_origin/tbsrc`、公司 ORS China），给出成立的问题与证据。**本次只读，不改文档与代码**。

## 分支 / 提交

```text
quantlink-docs:      main @ 1bd4e19（被审文档提交本身）
quantlink-fasttrade: 未涉及
quantlink-ors:       未涉及
权威（只读）:        /Volumes/DevDisk/git/quantlink-legacy/company/tb_origin/tbsrc
公司 ORS（只读）:    /Volumes/DevDisk/fin/fromCompany/gitrepo/ors/China
```

## 文档

```text
被审: 设计/权威/001-pairwise-business-tb-mapping.md
      设计/权威/002-method-coverage.md
      设计/权威/003-authority-baseline.md
关联: 设计/权威/README.md、004-gaps-and-deviations.md（编号/引用交叉检查用）
```

## 写作用域

只新增本文件；未改三份被审文档、未改代码。

## 方法

- 每份文档 3 个独立只读审查（行为语义 / 可达性与边界 / 引用计数与交叉一致），按固定行段拆分以避开容量失败；首批 8 个 agent 因任务过大未完成，其未完成输出全部作废、未计入结论。
- 主审逐条对照源码复核审查结论，只采纳亲自确认或证据链完整的条目；候选误报直接剔除。
- 判定纪律同 `设计/权威/README.md`：不信注释、追到字段、可达性按实际调用链；运行时数据（`fee.csv`、`contractfile`、`daily_init`）源码不可证。

## 已完成

### 结论

三份文档与权威代码**并非完全一致**：主框架与多数核心结论正确，但存在 7 组高影响事实错误、若干重要条件遗漏、模型键分类不完整与引用行号错误。**修完前不宜当作实现基线。**

已核实一致的主结论：

- 正常对冲单 `CROSS → FAK`；被动报价 `STANDARD → DAY`。
- 对冲有「报价尾直接 `Hedge()`」和「回报路径 `ShouldHedge`」两条路径。
- `ShouldHedge` 中的枚举值 7 实际对应 B 腿撤单拒绝，不是撤单确认。
- `Flat()` 在敞口为负时传负数量，最终不发买 leg A 单。
- 基础 Pairwise 不执行基类 `CheckSquareoff`，相关亏损/订单数/持仓限额主链不生效。
- 收盘只撤单、停策略、存恢复文件，不保证平仓。
- fee 按 leg A 前缀匹配、最后命中生效，两腿共用 leg A 费率。
- CTP 快照帧不产生 `SetQuantAhead` 所需增删改；`002` #14 结论成立。
- 仓库内 day/night control 与 model 样例与文档摘录逐键一致。

### 高影响事实错误（需修）

| # | 文档位置 | 问题 | 源码证据 |
|---|---|---|---|
| 1 | `002` #22、#23/#25（`002:142-145`）；`001:309`；`003:164`、`003:202` | 双参 `CalculatePNL(buy,sell)` 判 `dead` 不成立；「零价重取仍为 0」「只有 invisible-book 才发单」「基础 Pairwise 不消费 `CROSS/CLOSE_CROSS`」均不成立。主动价 `bid/ask ± k*SLOP*tick` 算出 0 时会进基类，`level==0` 重取非零顶档后继续 CROSS/IMPROVE 分支 | `Strategies/ExtraStrategy.cpp:140-183`；`Strategies/ExecutionStrategy.cpp:1228-1311`、`:1360-1443` |
| 2 | `003:83-85` | 连接器 `ACCOUNT` 覆盖范围写宽：只覆盖外层 `PairwiseArbStrategy::m_account`；正常两腿报单仍用各自 `StrategyConfig.cfg` 账户，仅 deactive 外层反向单用覆盖值 | `main/main.cpp:1008-1011`；`Strategies/ExtraStrategy.cpp:202-232` |
| 3 | `002:148`、`002:155`、`002:209` | 「下单/撤单全部走 ExtraStrategy」不成立：deactive 反向单与撤单直接调 `CommonClient`，不经 `OrderStats`/`m_ordMap` 建立及腿版撤单状态门 | `Strategies/PairwiseArbStrategy.cpp:448-471`、`:498-506` |
| 4 | `003:209` | `m_*OpenQty` 不是「终结移除时才减」：成交、撤单确认、新单拒单均即时扣减，`RemoveOrder` 只减张数 | `Strategies/ExecutionStrategy.cpp:1178-1193`、`:1811-1831`、`:1918-1968`、`:1985-2039` |
| 5 | `003:201` | 「撤最远一单后重发」在所在分支不存在，两分支只撤单；新单发送在另一分支 | `Strategies/PairwiseArbStrategy.cpp:299-328`、`:329-335`、`:357-392` |
| 6 | `003:248`、`003:255` | 拒单自减错误码写大：实际只有 `E_RMS_ORDER_FREQUENCY_LIMIT_BREACHED`（100107）与 `E_RMS_UNEXPECTED_ORDERID` 自减；`79`/`100052`/`100065` 属流控但不自减。`001:262` 写法正确 | `Strategies/ExecutionStrategy.cpp:1157-1160`；`Strategies/PairwiseArbStrategy.cpp:733-739` |
| 7 | `001:218` | 「两腿净仓始终相抵」不成立；正确说法是「按 1:1 数量计算并对冲敞口」 | `Strategies/PairwiseArbStrategy.cpp:49-56`、`:641-645` |

### 重要条件与行为遗漏

- 流控时间门：`uint64_t → int` 窄化 + `int + 1000000000` 有符号溢出属未定义行为，只能写「不是可靠 1 秒窗口」，不能写成「要么不生效、要么长期抑制」两种确定结果（`001:215`、`002:83-86`、`003:273`）。
- 三个对象共用同一 `ThresholdSet`，构造期 `MAX_PRICE/MIN_PRICE` 原地乘三次，满足条件时 `AHEAD_SIZE` 也乘三次（`002:121`；`Strategies/ExecutionStrategy.cpp:41`、`:60-76`）。SFE `priceFactor=1`，样例不受影响。
- `daily_init` 不是「只取首行」，取 `std::map` 的 `begin()` 即数值最小 StrategyID（`002:69`；`001`/`003` 已写对）。
- 收盘时间不止由 control 决定：`useDSTShift` 会按 `../data/DSTFile` 调整（`001:104`、`003:34`；`main/TradeBotUtils.cpp:2568-2593`、`:2651-2667`）。
- `SMS_RATIO` 实为 `int(MAX_SIZE / (SIZE ? SIZE : 1))`；「省略 `ASK_MAX_SIZE` 即继承 `MAX_SIZE`」只适用于当前值为 0，SIGUSR2 重载可能保留旧值（`001:115-116`、`003:47-48`）。
- SIGUSR2 不是完整模型替换：删除的键保留旧值；`TVAR_KEY/TCACHE_KEY` 不重建通道；多策略下每个策略分支各调一次全量 `LoadThresholds`（`003:44`、`:101-102`）。
- waiting-stop 补敞口只在 `TRADE_CONFIRM` 下执行；另有 leg A `CANCEL_ORDER_CONFIRM` 且敞口为 0 的独立收尾出口（`002:79`、`001:297`、`003:260`；`PairwiseArbStrategy.cpp:529-563`）。
- 插值分母不是无条件 `max(BID_MAX_SIZE,ASK_MAX_SIZE)`，需两腿都 `sendInLots`，否则 `MAX_SIZE * lotSize`（`001:194`；`PairwiseArbStrategy.cpp:1266-1277`）。
- 成交分流读的是 `iter->second->m_ordType`，不是策略成员 `m_ordType`（`002:161`；`ExecutionStrategy.cpp:2043-2059`）。
- 快照保存不是必然「文件 + UPDATE」：空 DSN 不执行 SQL；文件打不开整个写入块被跳过、无退出无告警（权威自身失败处理缺陷，文档需如实覆盖）（`001:176`、`003:279-282`；`PairwiseArbStrategy.cpp:1095-1145`）。
- 拒单恢复后不一定仍用旧合计值重停：恢复后若先收到成功回报，腿计数清零并由 Pair 重算（`003:254`；`001:269` 已保留该条件）。
- 不是每条 A 腿行情都更新 EMA：脏数据与 `AVG_SPREAD_AWAY` 分支提前返回（`001:203`；`PairwiseArbStrategy.cpp:842-889`）。
- `HasPendingOrder` 只认 `NEW_ORDER`；收盘「第 11 次」只累计无挂单且净仓非零分支，`static uint8_t` 全实例共享且会回绕（`001:284-286`、`003:264`；`PairwiseArbStrategy.cpp:931-947`、`:982-1018`）。
- 模型键集合不完整：`003` §2.5 至少漏 `HEDGE_SIZE_RATIO`、模型键 `MAX_ORDERS`；构造期键 `MAX_PRICE/MIN_PRICE/AHEAD_SIZE` 未纳入；`MAX_DRAWN_DOWN` 只告警，按本文口径不应列「参与决策」，且 `<=0` 都关闭；缺省值表非完整表（`003:106-183`）。
- 审计输出仍是「无结构化事件流（仍成立）」，但遗漏 `TCACHE_KEY>0` 时的 TCache 共享内存仓位写入（`001:226`、`003:283`）；`PRICE_RATIO` spread 也进监控消息。
- 顺带发现（`001`/`003` 未写，属权威代码自身）：`CheckLastUpdate` 在实时行情超时（`m_updateInterval` 默认 120s，`main/include/TradeBotUtils.h:675`，可由 `--updateInterval` 改，`main/main.cpp:468-473`）时给外层策略置 `m_onExit/m_onCancel/m_onFlat` + 邮件告警，但不调用 `HandleSquareoff`，也不撤单/不平仓（`main/CommonClient.cpp:360-364`、`:379-399`）。

### 引用与局部表述

- `003:102/112/131/240` 的 `m_hedge_thres_qty` 引用 `138-140` 指错，实际 `130-131`。
- `003:119` 净空 `LONG_PLACE` 应引 1301（非 1299）；`003:122` `LONG_REMOVE` 应引 1302（非 1300）。
- `003:164` `CROSS` 读取行应 1260/1391；`GetBidPrice_first/GetAskPrice_first` 在 `002` 是 #32/#33（非 #22/#23/#25）。
- `003:183` 全局 `simConfig` 定义在 `main.cpp:80`（非 79）。
- 对冲阈值实为 `exposure >= threshold - 1e-9`（`PairwiseArbStrategy.cpp:779-780`），三份文档都简化成严格 `>=`。
- `001:144`、`003:55`「第 6 列及以后不读」有列号歧义：实际读索引 5（第 6 列卖按手费用），应写「索引 6 及以后不读」。
- `001:203` EMA 半衰期精确为 `ln(0.5)/ln(1-ALPHA)`，`ln2/ALPHA` 仅小系数近似（数值约 2.9 万次仍成立）。
- `001:197` 的 `SUPPORTING_ORDERS+1` 只适用于 A 腿被动报价，不是全策略上限。
- `002:7` 仍写「差距见 003」，当前应指向 `004-gaps-and-deviations.md`。
- `002` 41/57/98 计数算术正确；#22 改分类后 dead/gap 小计需同步更新。

## 测试证据

```text
不适用：只读文档审查，未构建、未运行测试（测试只在 190 执行）。
```

## 未决问题

- 运行时 `fee.csv`、`contractfile`、`daily_init` 实际内容不在源码树内，源码不可证。
- 有符号溢出、`uint64_t → int` 窄化的实际机器表现未实测；不影响「不能写成确定两种结果」的结论。
- 双参 `CalculatePNL` 路径在生产行情下是否实际命中，取决于运行时行情与阈值，源码只证明可达、不能证明必然发生。
- 权威自身的缺陷（快照写失败静默、单 token 模型行读未赋值 token、CME 五列 contractfile 越界、EOF 无换行可能重复解析末行、行情超时只置 flag 不撤单）是否需要在 `001`/`003` 正式记录，待定。

## 下一步

1. 按本文件顺序修 `002` 先（#22 分类、#69 取行、#161 分流、deactive 直连），再修 `001`（Trading 段与输入段），最后修 `003`（账户、在途量、重发、自减码、模型键表）。
2. 修完运行 `002` 计数与 `001`/`003` 交叉引用一致性检查。
3. 修完后按约定每份文档再起 3 个独立 agent 逐行复核；按硬规则 9，正文不留修订痕迹。

## 阻塞

- 无。修订需要用户确认后开工（本次范围明确只读并只产出本文件）。
