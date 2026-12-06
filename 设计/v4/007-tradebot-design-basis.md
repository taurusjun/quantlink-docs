# TradeBot 设计依据（v4）

- 状态：DRAFT / design basis
- 日期：2026-11-30
- 范围：TradeBot 设计前需要固定的接口、订单生命周期、状态所有权、策略边界和验收依据
- 不是：TradeBot 的最终实现方案

## 1. 结论

接口、订单生命周期、状态边界和验收材料已经存在，但分散在多个文档。`quantlink-ors` 的 v1/v2/v3 已归档，TradeBot 设计以 v4 文档为唯一当前基线：

```text
设计/v4/001-v4-architecture.md
设计/v4/002-contract-v4.md
设计/v4/003-ors-v4.md
设计/v4/004-ors-sdk.md
```

`quantlink-ors` 当前只引用 `quantlink-ors/docs/v4/`；`docs/v1`、`docs/v2`、`docs/v3` 全部是历史设计，不作为 TradeBot 或 ORS 当前设计依据。

## 2. 当前分层边界

v4 架构：

```text
TradeBot + 多策略（L3）
  -> ORS SDK（L1）
  -> Aeron
  -> ORS（公司 ORS 核心）
  -> CTP
```

关键决定：

- v4 **取消 v3 的 L2**。
- 不再有 `TradingChannel`、`OrderRegistry`、`FillLedger`、平仓预扣。
- **ORS 是订单状态权威**。
- SDK 只做 Aeron、消息关联和 OrderID 分配，不维护订单状态。
- TradeBot 保留策略级订单视图、`OrderIDStrategyMap`、`OrderStats` 和策略 PnL。
- LocalAgent 数据源/保留策略尚未确认，不进入交易主链路。

来源：`001-v4-architecture.md` §3、§6、§7、§9。

## 3. 接口依据

### 3.1 Contract

当前 contract：**1.0.0**

```text
quantlink-venue-contract/docs/contract-fields.md
quantlink-venue-contract/abi/sbe/quantlink-fin-sbe.xml
设计/v4/002-contract-v4.md
```

消息：

```text
OrsRequest
OrsResponse
AccountQuery
AccountSnapshot
MarketUpdate
SessionEvent
ClientRegister
ClientRegisterResponse
```

TradeBot 设计主要使用：

```text
OrsRequest  -> 新单/撤单（accountId 由 AccessClient 填充）
OrsResponse -> 确认、成交、拒绝、错误
ClientRegister -> clientId 注册（AccessClient 内部）
SessionEvent -> ORS 会话状态
```

TradeBot 不消费：

```text
AccountQuery
AccountSnapshot
PositionSnapshot
```

### 3.2 OrsRequest 关键字段

```text
contractDescription:
  instrumentName / symbol / expiryDate / strikePrice / optionType / caLevel
requestType / orderType / duration / priceType
positionDirection / orderId / token
quantity / quantityFilled / disclosedQty / price / timestamp
accountId / transactionType / exchangeType / strategyId
```

`OrderID` 是 ORS 订单关联键，不是 v3 的 `orderRef`。

`accountId` 只由 `AccessClient` 填入 ORS 请求；Strategy / `OrderIntent` 不携带账户字段。`accountLabel` 是 TradeBot 执行标签，不是 CTP 账户。

TB 领域统一使用 `clientOrderId`；wire 字段是 `OrsRequest.orderId`；不新增 `orsOrderId`。

### 3.3 `strategyId` 归属（已决）

SBE schema 有 `strategyId` 字段，`contract-fields.md` 定义为：

```text
strategyId int32 // TB 策略实例 ID；0 表示无策略/外部订单
```

已决语义（`002-contract-v4.md` 已同步）：

- `strategyId` 是 `OrsRequest` 的 contract 字段，不另走 Aeron envelope；
- 随请求上行，只用于归属和日志，ORS 不用它做路由或风控；
- `OrsResponse` 不回填 `strategyId`；
- TradeBot 的订单归属只靠 `clientOrderId -> strategyId` 路由表（见 `009` §3.4），不依赖回报字段。

## 4. 订单生命周期依据

v4 ORS 设计：

- `003-ors-v4.md` §4.5 保留公司 ORS 订单行为
- `003-ors-v4.md` §8 订单/RMS/撤单/终态验收
- `quantlink-venue-contract/abi/sbe/quantlink-fin-sbe.xml` 的 `ResponseType`

当前 `ResponseType` 至少覆盖：

```text
NEW_ORDER_CONFIRM / NEW_ORDER_FREEZE
MODIFY_ORDER_CONFIRM / MODIFY_ORDER_PENDING / MODIFY_ORDER_REJECT
CANCEL_ORDER_CONFIRM / CANCEL_ORDER_PENDING / CANCEL_ORDER_REJECT
TRADE_CONFIRM
ORDER_ERROR / ORS_REJECT / RMS_REJECT / SIM_REJECT / BUSINESS_REJECT
ORDER_EXPIRED / STOP_LOSS_WARNING
```

订单生命周期设计必须明确：

- 新单请求到 `NEW_ORDER_CONFIRM`/`TRADE_CONFIRM` 的路径
- 部分成交、撤单请求、撤单拒绝、终态清理
- `CANCEL_ORDER_REJECT` 不能降级成普通拒绝
- 成交回报先于终态时的处理
- 旧 front/session 回报丢弃
- 断线重连后 ORS 的订单恢复行为
- SDK 是否自动重发（v4 SDK 默认不自动重发已提交订单）

来源：`003-ors-v4.md` §4.5、§8；`004-ors-sdk.md` §5、§7、§8；`quantlink-ors/docs/v4/logging.md`。

## 5. 状态存储依据

v4 状态所有权：

| 状态 | 所有者 |
|---|---|
| CTP session / 登录 | ORS |
| 账户级订单 map | ORS |
| 订单状态、撤单、终态 | ORS |
| RMS、撤单计数、预扣 | ORS |
| 账户/持仓 venue fact | ORS（TradeBot 不消费） |
| Aeron 请求/响应关联 | SDK |
| OrderID 分配 | SDK（公司 Connector 语义） |
| TB 执行标签 | TradeBotApp.accountLabel（不是 CTP 账户） |
| 策略订单视图 | TradeBot |
| 策略 PnL / 信号 | TradeBot |
| 订单历史/读模型 | LocalAgent/ReadModel（见 `ref/003`） |

重要边界：

- ORS 不读写 `position.csv` / contract 状态文件；启动时用 CTP 查询 instrument/position/account。
- ORS 的订单 map 是账户级内存状态，不是 SDK 或 TradeBot 的账本。
- SDK 不持有订单状态。
- TradeBot 只保留策略视图，不能复制一份通道订单权威。
- TradeBot 不订阅 `AccountSnapshot` / `PositionSnapshot`，不做账户持仓、资金、保证金、账户 PnL、账户风险、账户对账。
- CTP 账户级风控由 ORS RMS 负责；TradeBot 只做策略级风险。
- `accountLabel` 是 TradeBot 执行标签，不是 CTP 账户；`AccessClient` 使用自己的 ORS 注册配置，不从 `accountLabel` 推导账户。
- 状态交接只有一条：停止时策略同步调用 `StateSnapshotStore.persist(DailySnapshot)`，写 `tbhft_strategy.posdetail` + `daily_init` 文件（`010` §9）。可丢的遥测/审计事实走 `FactOutbox`；两者不能互相替代。不恢复订单、`Phase`、`clientOrderId`。

来源：`001-v4-architecture.md` §9；`003-ors-v4.md` §4.4、§4.5；`004-ors-sdk.md` §3、§5。

## 6. 策略边界

TradeBot 保留：

- 多策略运行
- `clientOrderId -> strategyId` 路由（`009` §3.4）
- 策略级 `OrderStats` / `OrderMap`
- `ORSCallBack` 状态处理
- 策略级 PnL 和信号

ORS 不负责：

- `strategyId` / 策略路由
- 订单记录/查询
- 订单状态权威
- RMS 以外的策略规则
- AUTO 开平、平仓预扣
- 策略生命周期

来源：`001-v4-architecture.md` §6、§7；`004-ors-sdk.md` §1、§5。

## 7. 验收依据

当前 v4 依据：

- `设计/v4/003-ors-v4.md` §8：订单/RMS/撤单/终态/account query 验收
- `quantlink-ors/docs/v4/logging.md`：订单/成交/持仓日志字段与事件
- `quantlink-ors/docs/v4/simnow-normal-order-smoke.md`：normal 下单 smoke
- `quantlink-venue-contract/docs/contract-fields.md`：字段字典
- `设计/v4/002-contract-v4.md`：版本矩阵和 contract cutover

历史材料（不得作为当前设计依据）：

- `quantlink-ors/docs/v1/`
- `quantlink-ors/docs/v2/2026-11-24-ctp-acceptance.md`
- `quantlink-ors/docs/v3/`

尚缺 TradeBot 自己的：

- 策略输入/时钟/交易日边界
- 多策略隔离
- OrderID 分配与进程重启
- 订单恢复/对账
- 策略订单视图恢复
- PnL/仓位口径
- 行情中断、ORS 不可用、重复/乱序回报
- 验收命令和 E2E 场景

## 8. 设计前必须决策

1. ~~`strategyId` 的归属~~ 已决：`OrsRequest` 字段，request-only，不回流；路由靠 `clientOrderId`（见 §3.3、`009` §3.4）。
2. `OrderID` 在进程重启和交易日切换时是否重置；与原始 `tb_origin` 语义如何对齐。
3. ORS 订单 map 的恢复策略：完全依赖公司 ORS，还是需要 TradeBot 读模型补偿。
4. TradeBot 策略状态是否持久化；持久化到哪里，是否允许反写交易状态。
5. 多策略隔离级别：已决定一进程一 ORS 实例；同进程 N 个策略实例、各自持有账本；多账户 = 多进程；不做账户级聚合。
6. LocalAgent/ReadModel 是否进入首版；不进入时如何保证运维可见性。
7. v3 L2 文档全部标记为历史，禁止作为当前实现基线。
8. TradeBot 不消费 `AccountSnapshot` / `PositionSnapshot`；CTP 账户级风控由 ORS RMS 负责。

## 9. 来源索引

```text
设计/v4/001-v4-architecture.md
设计/v4/002-contract-v4.md
设计/v4/003-ors-v4.md
设计/v4/004-ors-sdk.md
设计/v4/venue-contract/contract-fields.md

quantlink-venue-contract/docs/contract-fields.md
quantlink-venue-contract/abi/sbe/quantlink-fin-sbe.xml

quantlink-ors/docs/v4/logging.md
quantlink-ors/docs/v4/simnow-normal-order-smoke.md

# 历史，不得作为当前设计依据
quantlink-ors/docs/v1/
quantlink-ors/docs/v2/
quantlink-ors/docs/v3/

quantlink-fasttrade/docs/v3/                  # Access/策略边界参考
quantlink-fasttrade/docs/superpowers/specs/   # 旧 MVP，仅参考
```
