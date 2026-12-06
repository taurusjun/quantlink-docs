# TradeBot 可视化与控制面调研

- 日期：2026-12-04
- 状态：REFERENCE（方向已确认）
- 定位：本文放在 `ref/`，不属于 v4 主设计序列。
- 目标：TradeBot 专注交易；可视化与控制由独立服务承担；采集和控制都不能进入交易主链路。
- 已确认方向：
  - 三个平面：Trading Plane / Observability Plane / Control Plane
  - 可视化读链路只读
  - 控制走独立 Control Plane，不经过可视化读模型
  - 第一版控制范围：策略激活/停止、撤单、平仓
  - 参数修改、手工单后置，单独设计

## 0. 源码与文档核对

### 0.1 146

```text
DataService 源码：
  /Volumes/DevDisk/146/3/dalong/infrastructure/DataService

Streaming 源码：
  /Volumes/DevDisk/146/3/dalong/infrastructure/StreamingDataService

部署配置：
  /Volumes/DevDisk/146/3/infra/dataservice_deploy/configStream_CTP.xml
  /Volumes/DevDisk/146/3/infra/dataservice_deploy/configService.xml

ZMQ 策略面文档：
  /Volumes/DevDisk/git/quantlink-legacy/146/docs/FAQ/004-why-dataservice-and-zmq.md
  /Volumes/DevDisk/git/quantlink-legacy/146/docs/FAQ/003-gui-functions-data-source-enableflag.md

ZMQ 源码：
  /Volumes/DevDisk/146/3/dalong/FromDaya/SkylineFL_GUI/GuiMsgHub.cpp
  /Volumes/DevDisk/146/3/leon/CL/SHSHFAK/SHSHFAKAutoFrog/StrategyMsgHub.cpp
```

关键证据：

```text
configStream_CTP.xml
  ServerPort 1732
  StreamingMdDataSource: 872
  StreamingOrsDataSource: ORSREQ 3872 / ORSRES 4872 / ClientStoreKey 727272

configService.xml
  ServerPort 20000
  China 127.0.0.1:1732
  CME 127.0.0.1:1733
```

### 0.2 公司 tbadmin / tb_origin

```text
tbadmin：
  /Users/wangjun/PG/RD/backup/home/hft/tbadmin

tbadmin_agent：
  /Users/wangjun/PG/RD/backup/home/hft/tbadmin_agent

tb_origin：
  /Volumes/DevDisk/git/tb_origin
```

关键证据：

```text
tbadmin_agent/cfg/agent.cfg
  MEMLOG_LIST=789
  MD_LIST=872
  ORS_REQUEST_SHMKEY=3872
  ORS_RESPONSE_SHMKEY=4872
  CLIENT_STORE_KEY=727272

tbadmin_agent/admin.cpp
  ProcessLog
  ProcessRsp
  ProcessMd
  ToAdmin
  接收中央控制命令
  读写 tbhft_strategy

tb_origin/tbsrc/Strategies/ExecutionStrategy.cpp
  SendMonitorStratPos
  SendMonitorStratDetail
  SendMonitorStratPNL
  SendMonitorStratStatus
  SendMonitorStratCancelSts
  写入 tbadmin::memlog

tb_origin/tbsrc/hftbase/memlog
  SlotData / MemLogType / MWMRQ 共享内存队列
```

## 1. 调研结论

### 1.1 146 是两条数据路径，不是一条

```text
DataService
  公共交易事实：
    行情
    持仓
    挂单
    订单回报
    成交
    PnL
    手工单

ZMQ 策略遥测/控制面
  策略私有状态：
    Connect / Start / Stop
    策略参数
    FairValue
    bid/ask 报价
    bid/ask 成交计数
    心跳
    Console 消息
```

146 的 ZMQ 拓扑：

```text
策略 StrategyMsgHub --PUSH--> GUI GuiMsgHub :15213
GUI --PUSH--> 策略 :15300+row
```

特点：

```text
每个策略一个端口
ASCII 小消息
PUSH/PULL
fire-and-forget
无 ACK、无查询、无历史
```

146 的 DataService：

```text
GUI
  -> DataCollector / MDCollector / PNLCollector / OrdersCollector
  -> TCP DataService
  -> ORS / 行情 / 账户 / 订单
```

自动策略单不经过 DataService：

```text
策略 -> ORS -> 交易所
             |
             +-> DataService 旁路读 Request/Response
                  -> 订单/成交/持仓/PNL 读模型
                  -> GUI 查询
```

手工单才走：

```text
GUI -> DataService -> ORS
```

DataService 挂了，策略继续交易，只是 GUI 看不到最新数据。

### 1.2 公司 tbadmin_agent 是另一套做法

`tbadmin_agent` 不是交易进程，而是本机采集器：

```text
读本机共享内存：
  MD
  ORS Request
  ORS Response
  memlog
  PyBot log

转 protobuf：
  MdMsg
  ResponseMsg
  StrategyStatusMsg
  StrategyDetail
  StrategyPNL
  Position
  OrderCancel
  Account

通过 ZMQ 发到中央 tbadmin
同时接收中央控制命令
读写 tbhft_strategy 配置表
```

`tb_origin` 策略侧则通过 `ExecutionStrategy` 直接写 `tbadmin::memlog`：

```text
StrategyStatus
StrategyDetail
PNL
Position
CancelSts
```

### 1.3 对新系统的结论

保留：

```text
公共交易事实与策略私有状态分开
采集旁路，不进入交易主链路
本机 agent 负责本机数据汇聚
中央服务负责聚合展示
控制能力必须保留
```

不保留：

```text
memlog 作为公共接口
每策略一个 ZMQ 控制端口
fire-and-forget 控制命令
agent 同时承担采集、控制、配置、DB 写入
把 ORS Request/Response 原样当可视化模型
```

替换为：

```text
显式 Fact 模型
统一 FactEnvelope + seq
TradeBot TelemetryPort + ControlPort
本机 Telemetry Agent + Control Agent
中央可视化服务 + 独立控制服务
```

## 2. 职责边界

### 2.1 TradeBot 负责

```text
交易决策
订单/撤单
策略订单视图
策略成交账本/仓位
策略 PnL
策略状态/健康
策略遥测
控制命令执行
```

TradeBot 对外只提供两个端口：

```text
TelemetryPort
  只出不进
  发布策略事实

ControlPort
  只进不出
  接收控制命令
  返回 CommandResult
```

发布失败：

```text
丢弃/采样遥测
交易继续
```

控制失败：

```text
命令拒绝或超时
交易状态不被破坏
```

### 2.2 可视化服务负责

```text
采集
存储
读模型
查询 API
WebSocket/SSE 推送
Web UI 展示
告警展示
历史回放（后续）
```

可视化 Read API 只读，不负责：

```text
下单
撤单
修改策略参数
修改账户
修改 TradeBot 状态
```

### 2.3 控制服务负责

```text
操作员认证
RBAC
命令校验
命令审计
命令幂等
命令状态跟踪
调用本机 Control Agent
```

控制服务不直接写 TradeBot 状态，也不直接写策略配置表。

### 2.4 ORS 负责

```text
CTP 账户
订单状态权威
订单/成交/账户/持仓 facts
RMS
```

可视化服务可以直接消费 ORS facts；不需要 TradeBot 复制账户数据。

### 2.5 行情服务负责

```text
行情快照/盘口
行情序列
```

可视化如果需要盘口/买卖价，直接读行情服务；不要从 TradeBot 复制行情。

## 3. 三个平面

```text
Trading Plane
  TradeBot（组合根 + 事件循环）
  Strategy（策略实例，自持账本）
  OrderRouter
  ORS

Observability Plane
  TradeBot TelemetryPort
  Local Telemetry Agent
  Visualization Service
  Read Models
  UI 只读查询

Control Plane
  UI 操作按钮
  Control API
  Control Service
  Local Control Agent
  TradeBot ControlPort
  Strategy
```

原则：

```text
控制命令不经过可视化读模型
控制命令不经过 TelemetryPort
控制命令不直接写数据库
可视化服务挂了不影响控制
控制服务挂了不影响看盘
```

### 3.1 控制链路

```text
操作员
  -> UI
    -> Control API
      -> Control Service
        -> Local Control Agent
          -> TradeBot ControlPort
            -> Strategy.onControl
```

执行结果：

```text
TradeBot -> CommandResultFact
TradeBot -> StrategyStatusFact
```

UI 不能点完按钮就当成功，必须等：

```text
CommandAccepted
  -> CommandCompleted
  -> StrategyStatusFact
```

### 3.2 控制命令

统一命令信封：

```text
commandId          幂等键
tbId
strategyId
commandType
params
operator
reason
expectedConfigVersion
createdAt
```

TradeBot 侧校验：

```text
目标策略是否存在
当前状态是否允许该操作
配置版本是否过期
commandId 是否重复
操作员权限
```

命令结果：

```text
ACCEPTED
REJECTED
COMPLETED
FAILED
TIMEOUT
```

所有命令必须审计：

```text
谁
什么时候
对哪个 tbId / strategyId
发了什么命令
参数是什么
结果是什么
```

### 3.3 第一版控制范围

做：

```text
策略激活/停止
撤单
平仓
查询命令结果
```

后置：

```text
策略参数修改
配置重载
策略重启
手工单
```

### 3.4 手工单单独设计

手工单不是策略控制，是交易动作：

```text
UI
  -> Manual Order Service
    -> ORS / OrderGateway
      -> 交易所
```

手工单不能走可视化读模型，也不能直接写 `OrderRouter` 的订单表。

## 4. TradeBot 要发布哪些数据

TradeBot 发布 **策略事实**，不发布账户事实。

### 4.1 统一 FactEnvelope

```text
schemaVersion
factId
factType
tbId
strategyId?
seq
occurredAt
payload
```

规则：

```text
seq 按 producer/stream 单调递增
factId 用于幂等
agent 检测 seq gap
同一事实可以重复投递，消费者按 factId 去重
```

### 4.2 StrategyStatusFact

```text
tbId
strategyId
instanceId
strategyType
displayName
state
health
heartbeatAt
updatedAt
reason
active
running
onExit
onCancel
onFlat
configVersion
```

用途：

```text
策略列表
运行状态
健康状态
启停状态
操作告警
```

### 4.3 StrategyTelemetryFact

```text
strategyId
key
value
info
occurredAt
source
```

适合：

```text
spread
EWMA
z-score
阈值
leg imbalance
hedge timeout
queue position
fair value
任何策略自定义指标
```

规则：

```text
高频值由 agent 采样/合并
可视化不能按每个 tick 全量存
```

### 4.4 StrategyPositionFact

```text
strategyId
legId
instrument
quantity
averagePrice
realizedPnl
unrealizedPnl
asOf
```

这是策略仓位，不是账户仓位。

### 4.5 StrategyPnlFact

```text
strategyId
realizedPnl
unrealizedPnl
grossPnl
fees
netPnl
asOf
```

### 4.6 StrategyOrderBindingFact

TradeBot 需要让可视化把 ORS 订单关联到策略：

```text
clientOrderId
strategyId
legId
groupId
purpose
decisionId
createdAt
```

订单状态本身仍以 ORS 为准。

### 4.7 StrategyFillBindingFact

如果 ORS 成交事实不能直接带回 strategyId，TradeBot 需要补一条绑定：

```text
clientOrderId
strategyId
legId
groupId
```

或者由可视化服务从 `StrategyOrderBindingFact` join。

### 4.8 SpreadTradeFact

PairArb 的价差成交不应从文本日志解析：

```text
spreadTradeId
strategyId
legA
legB
side
quantity
spread
tradedAt
```

### 4.9 OperationalEventFact

```text
severity
source
strategyId
code
message
occurredAt
```

用于：

```text
策略告警
对冲超时
订单拒绝
数据过期
连接异常
```

### 4.10 不发布

```text
CTP 账户信息
账户资金/保证金
账户持仓
账户级 PnL
账户级风险
```

这些由 ORS 提供，可视化服务直接消费 ORS facts。

## 5. TradeBot 如何发布与接收

### 5.1 遥测发布原则

```text
异步
有界队列
不阻塞订单路径
失败可丢
可采样
可检测缺口
```

### 5.2 TelemetryPort

```text
TelemetryPort
  publish(StrategyStatusFact)
  publish(StrategyTelemetryFact)
  publish(StrategyPositionFact)
  publish(StrategyPnlFact)
  publish(StrategyOrderBindingFact)
  publish(StrategyFillBindingFact)
  publish(SpreadTradeFact)
  publish(OperationalEventFact)
```

实现可以是：

```text
本地 Unix Domain Socket
本地 Aeron IPC stream
本地共享内存 ring
```

第一版建议：

```text
Unix Domain Socket + 长度前缀 protobuf/JSON
或 Aeron IPC telemetry stream
```

不跨机。

### 5.3 背压策略

```text
队列满：
  高频 telemetry 采样/丢弃
  status/alert 保留
  order/fill binding 保留
```

规则：

```text
订单/成交绑定不能丢
告警不能丢
高频指标可以丢
每个事实带 seq
agent 检测 seq gap
```

TradeBot 不等待 ack。

### 5.4 控制接收原则

```text
ControlPort 只接收本地 Control Agent 的命令
不暴露公网
不接收任意字符串
命令必须结构化、带 commandId
命令执行不阻塞行情/订单主线程
```

## 6. 可视化服务架构

```text
每台 TradeBot 主机
  TradeBot
    -> TelemetryPort
      -> Local Telemetry Agent

  ORS / 行情
    -> Local Telemetry Agent

  Local Telemetry Agent
    -> 批量上传
      -> Central Visualization Ingest

Central Visualization Service
  Ingest API / Stream
    -> Fact Store
      -> Read Model Builder
        -> Read Models
          -> Query API
          -> WebSocket/SSE
            -> Web UI
```

### 6.1 Local Telemetry Agent

职责：

```text
订阅 TradeBot TelemetryPort
订阅本机 ORS facts
订阅本机行情 facts
采样/合并高频数据
本地有界缓冲
批量上传
断线重连
检测 sequence gap
不做交易决策
不反写 TradeBot
```

部署：

```text
和 TradeBot/ORS 同机
共享 IPC 命名空间
独立进程
一个主机一个 agent
不是每个策略一个 agent
```

### 6.2 Central Visualization Service

模块：

```text
Ingest Gateway
  HTTP / gRPC / WebSocket / Kafka

Fact Store
  PostgreSQL（第一版）
  Kafka/Redpanda（后续高吞吐）

Read Model Builder
  StrategyStatusReadModel
  StrategyOrderReadModel
  StrategyTradeReadModel
  StrategyPositionReadModel
  StrategyPnlReadModel
  SpreadReadModel
  StrategyTelemetryReadModel
  OperationalReadModel
  AccountSnapshotReadModel（来自 ORS）

Query API
  REST
  WebSocket/SSE

Web UI
```

### 6.3 读模型

| 读模型 | 来源 | 用途 |
|---|---|---|
| `StrategyStatusReadModel` | StrategyStatusFact | 策略列表、状态、健康 |
| `StrategyOrderReadModel` | ORS OrderFact + StrategyOrderBindingFact | 策略订单 |
| `StrategyTradeReadModel` | ORS TradeFact + binding | 策略成交 |
| `StrategyPositionReadModel` | StrategyPositionFact / TradeFact | 策略腿仓位 |
| `StrategyPnlReadModel` | StrategyPnlFact / TradeFact + 行情 | 策略 PnL |
| `SpreadReadModel` | SpreadTradeFact | 价差成交 |
| `StrategyTelemetryReadModel` | StrategyTelemetryFact | 最新指标/遥测 |
| `OperationalReadModel` | OperationalEventFact | 告警/操作 |
| `AccountSnapshotReadModel` | ORS AccountSnapshot/PositionSnapshot | 账户视图 |

读模型只读、可重建、可丢弃。

## 7. API

### 7.1 可视化读 API

```text
GET /api/tradebots
GET /api/strategies
GET /api/strategies/{strategyId}
GET /api/strategies/{strategyId}/orders
GET /api/strategies/{strategyId}/trades
GET /api/strategies/{strategyId}/positions
GET /api/strategies/{strategyId}/pnl
GET /api/strategies/{strategyId}/telemetry
GET /api/strategies/{strategyId}/events
GET /api/accounts/{accountId}/snapshot
WS  /api/stream
```

### 7.2 控制 API

```text
POST /api/control/strategies/{strategyId}/commands
GET  /api/control/commands/{commandId}
```

第一版命令：

```text
START
STOP
CANCEL_ALL
FLAT
```

控制 API 必须：

```text
认证
RBAC
操作员记录
reason 记录
commandId 幂等
审计
```

## 8. 部署

```text
每台 TB 主机：
  TradeBot
  ORS
  tb-telemetry-agent
  tb-control-agent

中央：
  tb-visual-ingest
  tb-visual-readmodel
  tb-visual-api
  PostgreSQL
  tb-control-api
  tb-control-service
  Control Audit Store
  Web UI
```

控制与可视化可以部署在同一套机器，但必须是不同进程/端口/权限。

旧系统对照：

```text
146 DataService
  = 公共交易事实数据面

146 ZMQ StrategyMsgHub/GuiMsgHub
  = 策略私有遥测/控制面

tbadmin_agent
  = 本机旁路采集 + 控制 + 配置

新系统：
  tb-telemetry-agent
    = 只读本机旁路采集

  Visualization Service
    = 中央事实存储 + 读模型 + 读 API + UI

  tb-control-agent + Control Service
    = 独立控制面
```

## 9. 故障与一致性

```text
TradeBot 挂：
  可视化显示 stale/failed
  不影响 ORS

Telemetry Agent 挂：
  TradeBot 继续交易
  遥测丢失/延迟
  恢复后从新 seq 继续

中央可视化挂：
  agent 本地缓冲
  超过上限丢高频遥测
  不影响交易

Control Agent 挂：
  不能控制
  交易继续

Control Service 挂：
  不能控制
  看盘继续

数据库挂：
  读模型不可用
  facts 在 agent/队列中缓冲（上限内）
```

一致性：

```text
Order/Trade/Account 事实：ORS 权威
策略状态/仓位/PnL/遥测：TradeBot 发布
ReadModel：只读投影
控制：TradeBot 执行，Control Service 审计
```

不做：

```text
可视化反写 TradeBot
可视化直接读 TradeBot 内存
可视化直接读 ORS IPC 替代 agent
控制服务直接改 tbhft_strategy
控制命令走 TelemetryPort
```

## 10. 第一版范围

做：

```text
TradeBot 策略事实发布
TelemetryPort
Local Telemetry Agent
StrategyStatus/Position/PnL/Telemetry
Order/Trade binding
ORS order/trade/account facts 采集
PostgreSQL 读模型
REST + WebSocket
策略列表/详情/订单/成交/仓位/PnL/遥测
ControlPort
Local Control Agent
Control Service
策略激活/停止
撤单
平仓
控制审计
```

不做：

```text
策略参数修改
手工单
历史全量回放
多账户聚合风控
Kafka/ClickHouse 大规模存储
```

## 11. 与旧系统的取舍

保留：

```text
公共事实与策略私有状态分开
本机旁路 agent
不阻塞交易
策略状态/明细/PNL/仓位采集
中央聚合展示
控制能力
```

不保留：

```text
memlog 作为公共接口
每策略一个 ZMQ 控制端口
ZMQ protobuf topic 前缀作为长期协议
agent 同时承担控制/配置/DB 写入
把 ORS Request/Response 直接当可视化数据模型
fire-and-forget 控制命令
```

替换为：

```text
显式 Fact 模型
FactEnvelope + seq
TelemetryPort + ControlPort
本机 Telemetry Agent + Control Agent
中央读模型 + 独立控制服务
commandId + ACK + 审计
```

## 12. 验收

```text
1. TradeBot 不依赖 telemetry agent 也能交易。
2. telemetry agent 断开，TradeBot 订单路径无阻塞。
3. agent 恢复后能检测 seq gap。
4. 策略列表、订单、成交、仓位、PnL、遥测可查。
5. 多 TradeBot / 多 ORS 可按 tbId/strategyId 聚合。
6. 订单/成交以 ORS 为准，策略归属来自 TradeBot binding。
7. 可视化 Read API 只读，不能下单/改配置。
8. 控制只能走 Control API，不能走可视化读 API。
9. 控制命令有 commandId、ACK、结果和审计。
10. 控制服务/agent 挂掉，交易和看盘不受影响。
11. 旧 tbadmin_agent / ZMQ 不直接复用为运行时依赖。
```

## 13. 待确认

1. 第一版 Local Agent 与 Central 的上传协议：HTTP 批量、WebSocket、gRPC，还是 Kafka。
2. 高频 telemetry 的采样频率和保留时间。
3. 策略订单/成交 binding 是由 TradeBot 发，还是从 TradeBot 的 OrderRouter 快照生成。
4. ORS AccountSnapshot/PositionSnapshot 是否直接进可视化，还是通过独立 ORS observer。
5. 第一版控制是否只做启停/撤单/平仓，参数修改何时进入。
6. 手工单是否复用 ORS OrderGateway，还是单独 Manual Order Service。
7. 是否需要历史回放；如果需要，Fact Store 的保留周期和存储选型。
