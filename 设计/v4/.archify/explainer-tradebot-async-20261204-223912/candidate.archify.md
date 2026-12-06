# TradeBot 第一版：交易线程只碰内存 {#tradebot-async}

TradeBot 只维护内存订单/成交/仓位/状态；持久化、可视化和控制走本机异步旁路，交易线程不调用任何同步接口。

- `OrderManager`、`FillLedger`、`PositionBook`、`StrategyState` 全部在内存。
- `FactOutbox.tryEmit` 非阻塞；Local Agent 消费事件并写 PostgreSQL/读模型。
- `ControlInbox` 由事件循环轮询；Control API 返回 `202` 和 `commandId`，结果通过事实回传。
- ORS 继续持有订单状态、账户和 RMS 权威。

@answer scope="第一版 TradeBot · PairArb · 公司 ORS 与 tb_origin 仅作参考"
@meta locale=zh-CN

## 交易线程的边界是什么？ {#boundary}

@architecture id=async-boundary title="TradeBot 异步旁路边界"
| tb | TradeBot | backend |
| outbox | FactOutbox | messagebus |
| agent | Local Telemetry Agent | backend |
| visual | Visualization Service | backend |
| pg | PostgreSQL | database |
| ca | Local Control Agent | backend |
| inbox | ControlInbox | messagebus |
| ors | ORS | external |
| ui | Operator UI | frontend |
| tb > outbox | 非阻塞事件 | emphasis |
| outbox > agent | ring 读取 | |
| ors > agent | order/trade facts | dashed |
| agent > pg | 写库/读模型 | |
| agent > visual | 批量上传 | |
| visual > ui | 查询/WS | |
| ui > ca | 控制命令 | |
| ca > inbox | 写命令 | |
| inbox > tb | 事件循环读取 | emphasis |
| tb > ors | 发单/撤单 | dashed |

@callout id=async-rule level=note title="一句话边界"
TradeBot 不调用数据库、HTTP、gRPC、UDS 请求-响应或 Local Agent RPC；它只读写本机内存 ring。

## 为什么不能同步？ {#sync-cost}

| 维度 | 同步接口 | 新设计 |
| --- | --- | --- |
| 订单线程 | 等 DB/HTTP/agent 返回 | 内存更新 + `tryEmit` |
| 持久化 | TradeBot 自己写 | Local Agent 写 |
| 可视化 | TradeBot 提供查询 | 可视化服务读模型 |
| 控制 | UI 等执行结果 | `202` + `commandId` + 事实 |
| 故障传播 | 旁路故障拖慢交易 | 交易继续，旁路降级 |

## TradeBot 发什么？ {#facts}

| 事实 | 内容 |
| --- | --- |
| `StrategyStatusFact` | 状态、健康、心跳、启停标记 |
| `StrategyTelemetryFact` | spread、EWMA、阈值、leg 状态 |
| `StrategyPositionFact` | 策略腿仓位、均价、未实现 PnL |
| `StrategyPnlFact` | realized/unrealized/gross/net/fees |
| `OrderEvent` | 每个订单的创建、发送、确认、成交、终态 |
| `StrategyOrderBindingFact` | `clientOrderId -> strategyId/leg/group` |
| `StrategyFillBindingFact` | 成交归属 |
| `SpreadTradeFact` | PairArb 价差成交 |
| `OperationalEventFact` | 拒单、告警、数据过期 |

`FactEnvelope` 统一携带 `factId`、`tbId`、`strategyId`、`seq`、`occurredAt`，消费者按 `factId` 去重并检测 `seq` 缺口。

## 控制怎么异步执行？ {#control}

@sequence id=control-flow title="异步控制命令"
| actor ui | Operator UI | frontend |
| actor api | Control API | backend |
| actor svc | Control Service | backend |
| actor ca | Local Control Agent | backend |
| actor inbox | ControlInbox | messagebus |
| actor tb | TradeBot | backend |
| actor facts | FactOutbox | messagebus |
| ui | api | POST command |
| api | ui | 202 + commandId | return |
| api | svc | enqueue command |
| svc | ca | dispatch command |
| ca | inbox | write command |
| inbox | tb | event loop poll |
| tb | facts | CommandResultFact |
| facts | ui | 经可视化服务回传 | dashed |

第一版命令：

| 命令 | 含义 |
| --- | --- |
| `START` | 激活策略 |
| `STOP` | 停止策略 |
| `CANCEL_ALL` | 撤销该策略挂单 |
| `FLAT` | 平掉策略仓位 |

命令带 `commandId`、`operator`、`reason`、`expectedConfigVersion`；TradeBot 按 `commandId` 幂等执行。

## 本机 Agent 做什么？ {#agent}

| 组件 | 职责 |
| --- | --- |
| Local Telemetry Agent | 读 FactOutbox、读 ORS facts、写 PostgreSQL/读模型、批量上传 |
| Local Control Agent | 接收 Control Service 命令，写入 ControlInbox |
| Visualization Service | 读模型、查询 API、WebSocket/SSE、UI |
| Control Service | 认证、RBAC、审计、命令状态跟踪 |

两个 Agent 独立进程；一个主机一个实例，不按策略拆分。

## 第一版验收 {#acceptance}

- [ ] TradeBot 只调用内存和非阻塞入队接口。
- [ ] TradeBot 不连接数据库、HTTP、gRPC、UDS RPC。
- [ ] Local Telemetry Agent 挂掉，订单路径不阻塞。
- [ ] Local Control Agent 挂掉，交易继续。
- [ ] Control API 返回 `202`，不等待 TradeBot 执行。
- [ ] 控制结果通过 `CommandResultFact` 和 `StrategyStatusFact` 回传。
- [ ] 策略列表、订单、成交、仓位、PnL、遥测可查。
- [ ] 订单/成交以 ORS 为准，策略归属来自 TradeBot binding。

## 依据 {#evidence}

```text
设计/v4/009-tradebot-strategy-runtime-design.md
设计/v4/010-tradebot-visualization-control-design.md
quantlink-fasttrade/docs/v4/2026-12-02-fasttrade-pairarb-skeleton-design.md
设计/v4/ref/003-tradebot-visualization-control-plane.md
```
