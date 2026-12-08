# 2026-12-08 ORS 手工撤单工具（不依赖 SimNow 客户端）

- 背景：夜盘验证留下 2 笔在途单，ORS 启动门禁 `live orders at startup` 拒绝启动；需要一个在服务器上就能撤单的工具
- 现状：`StartupQuery::onOrders` 已经能列出在途单的 `order_refs`（`ors.startup.live_orders` 的字段），ORS 也已有 `ReqOrderAction` 能力（`ORSServer::SendCancelOrder`、`:1080`）

## 方案对比

| 方案 | 形态 | 优点 | 代价 |
|---|---|---|---|
| **A. ORS 加 `--cancel-live-orders`** | 同一个二进制，多一个启动参数 | 复用 CTP 登录、会话锁、日志、订单查询；改动小 | 要动启动状态机（在 query 回调线程里发撤单需谨慎） |
| B. 独立 `ors_cancel_live` 二进制 | 新工具 | 完全不碰交易路径；ORS 停着也能跑 | 新增二进制 + 部署项 + 重复登录代码 |

**推荐 A**：它本质上就是"带撤单的启动"，工具属性靠参数表达；而且撤单后要立刻回查确认，正好复用 startup 的订单查询。

## A 的语义（建议）

```text
ors_ctp --config ors.cfg --cancel-live-orders
  1. 登录、结算确认、查询订单（现有流程）
  2. 若有在途单：
       - 逐笔 ReqOrderAction（用订单里的 ExchangeID/OrderSysID/InstrumentID）
       - 每 1s 重新查询一次，最多 30s
       - 全部终态 -> 记 ors.startup.live_orders_canceled，继续正常启动
       - 仍有在途 -> 记 ors.startup.live_orders_stuck（含剩余 order_refs），block（fail-closed）
  3. 若无在途单：行为与现在完全一致
```

要点：

- **默认关闭**：不加参数时行为不变（现有 fail-closed 不受影响）；
- **只撤不改**：不处理改单，不碰持仓；
- **可审计**：撤单前后各记一条事件，含 `count` / `order_refs`；
- **超时即失败**：30s 内没撤干净就 block，不猜"应该撤掉了"；
- **线程安全**：`ReqOrderAction` 从主线程发送（不在 OnRspOrder 回调里直接发），用现有请求序号。

## 风险

| 风险 | 处理 |
|---|---|
| CTP 撤单被拒（已成交/已撤） | 视为终态，继续查下一轮；最终以查询结果为准 |
| 撤单后立刻又成交 | 30s 窗口结束后再查一次，仍有在途则 block |
| 与交易 ORS 抢同一账户 | 复用 `/var/run/quantlink/ctp-session.lock`，拿不到锁就退出 |
| 误用（生产上随手加参数） | 参数名显式、日志标 `action=cancel_live_orders`；部署脚本不写这个参数 |

## 工作量

```text
StartupQuery：加一个 cancel 分支 + 重查循环（约 80 行）
ORSServer：把 trade API 的 ReqOrderAction 暴露给 query 层（约 20 行）
main：解析 --cancel-live-orders（约 10 行）
测试：单测覆盖"有在途 -> 全撤 -> flat"和"撤不掉 -> block"（用 fake trade api）
```

## 验收

```text
1. 人工造 1 笔在途单（限价远离市价）
2. 停 ORS，用 --cancel-live-orders 启动
3. 断言：日志出现 live_orders_canceled、账户无在途、ORS 正常 ready
4. 断言：不加参数时仍然 block（回归）
```
