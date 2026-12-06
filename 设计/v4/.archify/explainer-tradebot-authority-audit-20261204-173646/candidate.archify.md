# TradeBot 第一版：先按权威做减法 {#tradebot-authority-filter}

第一版以公司 ORS 和 tb_origin 为权威：**权威没有的，默认不加**；只保留支撑 N 策略隔离和最小恢复的骨架。

- 公司 ORS 已负责 CTP 账户、订单状态和 RMS。
- tb_origin 已证明单进程多策略、订单路由和策略仓位。
- 新增对象越多，第一版越多双份状态。
- 先做减法，再按真实需求加回。

@answer scope="第一版 TradeBot · PairArb · 公司 ORS + tb_origin 为权威"
@meta locale=zh-CN

## 怎么判断一个设计项要不要留？ {#filter}

@workflow id=authority-filter title="按权威做减法"
| lane judge | 先判断 |
| lane decide | 再决定 |
| q1 | 权威里有对应? | backend | judge |
| keep | 保留，允许换名字 | backend | judge |
| q2 | 支撑 N 策略或恢复? | backend | decide |
| add | 保留，标成新增 | backend | decide |
| drop | 第一版砍掉 | backend | decide |
| q1 > keep | 有 | emphasis |
| q1 > q2 | 没有 | |
| q2 > add | 是 | emphasis |
| q2 > drop | 否 | |

@callout id=no-duplicate level=warning title="不要双份权威"
公司 ORS 已经有订单状态。TradeBot 再建一份“通道订单权威”，就是双份真相。

## 权威里已经有什么？ {#authority}

| 权威 | 已经有的能力 | 新设计不要重复 |
| --- | --- | --- |
| 公司 ORS | CTP 登录、账户、订单 map、订单终态、RMS、撤单语义 | CTP 账户数据、账户风险、账户持仓 |
| company ORS | RequestMsg / ResponseMsg、ClientStore、`m_ordLocalMap` | 另一套通道订单状态 |
| tb_origin | 单进程多策略、Connector/CommonClient、`m_ordMap`、`m_orderIDStrategyMap` | 另一套策略路由和策略订单台账 |
| tb_origin 状态 | `m_netpos`、`daily_init`、model/control 配置 | 新的 PairArb 配置形式 |

## 我们加上去的：纯新增 {#added}

| 新增项 | 权威里的对应 | 初判 |
| --- | --- | --- |
| `StrategyDecision` | 无；tb_origin 策略直接下单 | {caution:待定} |
| `StrategyContext` | 无；只有全局 `m_simConfig` | {caution:待定} |
| `OrderIntent` | 无；`RequestMsg` 是执行层对象 | {caution:待定} |
| `OrderPurpose` | 无 | {caution:待定} |
| `Dependency` | 无 | {bad:先砍} |
| `FillLedger` | 无逐笔账本 | {caution:待定} |
| `StrategyRisk` | 风控散在 `ExecutionStrategy` | {caution:待定} |
| `StrategyState` | `daily_init` + 内存状态 | {good:保留} |
| `StrategyHealth` / `BotHealth` | TBLOG / monitor | {bad:先砍} |
| `AuditSink` | TBLOG / `SendMonitorStrat*` | {bad:先砍} |
| `InstanceLease` | 无 | {bad:先砍} |
| `StrategyRegistry` | `main.cpp` 的策略数组 | {good:保留} |
| `TradeBotApp` | `main.cpp` / `CommonClient` | {good:保留} |
| PostgreSQL repositories | `daily_init` 文件 | {caution:待定} |
| 终态订单保留 | 无 | {caution:待定} |
| `eventSequence` 幂等 | 无可靠 tradeId | {caution:待定} |
| `strategy_versions` / config hash | 无 | {bad:先砍} |
| `daily_init` 迁移 | 只有 `daily_init` 文件 | {good:保留} |
| `PairArbConfigLoader` | `TradeBotUtils` 解析 model/control | {good:保留} |

## 旧机制的显式化，不算新能力 {#explicit}

| 新设计 | 权威对应 | 性质 |
| --- | --- | --- |
| `AccessClient` | `Connector` / `CommonClient` | 包装 |
| `OrderManager` | `m_ordMap` / `CommonBook` | 显式化 |
| `OrderGateway` | `CommonClient::SendNewOrder` | 接口化 |
| `OrderRouter` | `m_orderIDStrategyMap` | 显式化 |
| `MarketDataRouter` | `CommonClient` 行情分发 | 显式化 |
| `PositionBook` | `m_netpos` | 结构化 |
| `Strategy` | `ExecutionStrategy` | 接口化 |
| `StrategyRuntime` | `ExecutionStrategy` + 回调 | 部分新增 |
| `TradeBotApp` | `main.cpp` | 组合根 |
| `accountLabel` | `ACCOUNT` | 重命名 |
| `clientOrderId` | `OrderID` | 重命名 |
| `PairArbConfigLoader` | model/control 解析 | 重写加载器 |

## 第一版建议 {#first-version}

@comparison id=first-cut columns="先保留,先砍,待你定" label="第一版取舍"
| 订单与执行 | `AccessClient` `OrderManager` `OrderRouter` | `StrategyHealth` `BotHealth` `AuditSink` | `StrategyDecision` `StrategyContext` `OrderIntent` |
| 状态 | `StrategyState` `daily_init` 迁移 | `strategy_versions` `config hash` | `FillLedger` `PostgreSQL` |
| 运行 | `StrategyRuntime` `PositionBook` `旧配置` | `InstanceLease` | `StrategyRisk` `终态订单保留` |
| 边界 | 一进程一 ORS、无账户数据、ORS RMS | `Dependency` 运行时执行 | `eventSequence` 幂等 |

@callout id=decision-needed level=open-question title="需要你决定"
先标“保留/砍掉”，再收敛 009 和 PairArb skeleton。不要先写代码，再回头拆这些层。

## 你只需要回答这几个问题 {#checklist}

- [ ] 保留 `StrategyDecision` / `StrategyContext` / `OrderIntent`，还是回到 tb_origin 直接下单？
- [ ] `Dependency` 是运行时执行，还是只做审计描述？
- [ ] `FillLedger` 第一版就逐笔持久化，还是先用聚合仓位？
- [ ] 第一版是否上 PostgreSQL，还是先沿用 `daily_init` 文件？
- [ ] `StrategyHealth` / `AuditSink` / `InstanceLease` 是否第一版就要？
- [ ] 终态订单保留和 `eventSequence` 幂等是否第一版就要？

## 依据 {#evidence}

```text
quantlink-docs/设计/v4/009-tradebot-strategy-runtime-design.md
quantlink-fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md
quantlink-docs/设计/v4/008-pairwise-arb-strategy-research.md
/Volumes/DevDisk/fin/fromCompany/gitrepo/ors/China
/Volumes/DevDisk/git/tb_origin/tbsrc
```

