# 2026-12-10 一天两段与回报链路

## 任务

夜盘→日盘连续运营暴露出的问题：日盘起不来、快照归属日错误、停机不写快照、在途单卡启动门禁、客户端看不到回报。

## 分支 / 提交

```text
quantlink-fasttrade  dev @ （交易日归属、跨零点快照、resign、snapshotNow）
quantlink-ors        dev @ （在途单会话排除、启动覆盖、响应丢弃诊断）
quantlink-ors-sdk    dev @ 88c3487（回报被过滤时的证据）
quantlink-data       dev @ 1330a67（忽略 egg-info）
quantlink-deploy     dev @ （会话测试、输入随发布、按时间选控制行、停止等待）
quantlink-docs       dev @ 本文件
```

## 写作用域

- `quantlink-fasttrade/tradebot/src/main/java/.../{app,TradingDay,pairarb,risk,leg,quotearb,snapshot}`
- `quantlink-ors/src/{execution,session,query,config}`、`quantlink-ors/docs/v3/l0-ors-design.md`
- `quantlink-ors-sdk/src/main/java/.../OrsClient.java`、README
- `quantlink-deploy/{deploy.sh,scripts,session-test,README,versions/1.0.0.env}`
- `quantlink-docs/设计/v4/010`、`设计/权威/004`、`STATUS.md`

## 已完成

### 1. 一天两段：三个连锁缺陷

一夜之间发现的是同一条链上的三个错误判断：

| # | 缺陷 | 现场证据 | 修复 |
|---|---|---|---|
| 1 | 交易日取日历日 | 22:05 启动 0.3 秒即 `strategy.stop reason=END_OF_DAY` | `app/TradingDay.java`：跨零点窗口取日历日 +1；收盘窗口、`--bootstrap`、快照归属日统一 |
| 2 | 夜盘收尾把快照写成次日 | 09:05 日盘启动读 `forTradingDay=2026-12-11`，判为错日 | 归属日按窗口形状：跨零点（夜盘段）写当日，否则写次日 |
| 3 | 停机不写快照 + `--resign` 不清 `consumedFor` | 23:24 停机后 `stop_timeout`，meta 仍 `consumedFor=2026-12-10`；09:05 `--resign` 后 meta 未变 | 超时调 `snapshotNow()` 强制落盘（默认 60 秒）；`--resign` 同时清 `dirty` 与 `consumedFor` |

### 2. 一个 control 文件装不下一天两段

cron 在 08:50 与 20:50 各起一次，但只有一份 `control.cfg`。用夜盘窗口起日盘场，结果是"起来即收盘"。部署改为：`control.day.cfg` / `control.night.cfg` 由启动脚本按本地时钟选（20:00–03:00 用夜盘），`control.cfg` 作回退；发布包由 `FASTTRADE_CONFIG_DIR` 携带三份。010 §9.6 记录契约。

### 3. 在途单卡住启动门禁

CTP 对上一进程报的单返回 `NoTradeQueueing`，`ReqOrderAction` 不生效（`cancel-live-orders` 一直报 `STUCK`，8 笔），ORS 每次启动 `ors.startup.blocked`。加显式运营开关 `STARTUP_LIVE_ORDER_OVERRIDE=1`：启动继续、P1 日志 `ors.startup.live_orders_override` 留在日志里；默认仍阻断。

该开关必须写进 `ORS_CONFIG_SOURCE`，否则每次 `deploy.sh install` 会用发布包的实例配置覆盖掉 `/etc` 下的手工修改——本次就是这么被覆盖回来的。

### 4. 日志与状态目录属主

`session-test.sh` 以 root 运行时重建状态/日志目录，属主变成 root，服务用户写不进去：
- `tradebot.log` 停在昨夜，今日事实全落到 `tradebot-supervisor.log`（stdout）；
- `--resign` 报 `AccessDeniedException`。脚本重建后 `chown` 回服务用户；`deploy.sh install` 的停止预算从 20 秒提到 75 秒，与进程内 60 秒超时对齐，避免把正在写盘的进程 SIGKILL。

### 5. 两端回报诊断

`sendResponse` 返回 false（无人订阅）时所有调用点都在丢弃结果，客户端于是看不见成交与拒单而两端日志都"正常"。现在：
- ORS：`publishResponse()` 覆盖普通回报、RMS 拒单、RMS 警告三个出口，失败记 `ors.response.dropped`（P1，带 `source`/`response_type`/`order_id`）；
- SDK：被归属过滤丢掉的回报，首条与之后每第 100 条记 `ors.response.filtered`（带期望账户、实际账户、`order_id`、累计数）。

### 6. 会话测试与输入随发布

`scripts/session-test.sh` 合并原 `pm-`/`night-session-test.sh` 并随发布安装为 `/opt/quantlink/fasttrade/bin/quantlink-session-test.sh`；TradeBot 输入（`tradebot.cfg`、control 行、模型、`fee.csv`）由 `FASTTRADE_CONFIG_DIR` 打进 release，首次安装落地、已存在不覆盖。`versions/1.0.0.env` 补齐 `quantlink-data`，190 上的 data 工具不再停留在 11-30 的旧包（旧包连 `cancel-live-orders` 都没有）。

## 测试证据

```text
190 fasttrade :tradebot:test        179 tests / 0 failures
190 ors ctest                        20/20 passed（open_order_guard、startup_query 增加用例）
190 deploy.sh build（不跳过 ref）    七个源仓逐个 @ <commit> 校验通过
190 deploy.sh install                contract-…_20261210T035757Z
190 ORS 启动（STARTUP_LIVE_ORDER_OVERRIDE=1）
   ors.startup.live_orders (ERROR) + ors.startup.live_orders_override (ERROR)
   TradeBot 注册成功、phase=QUOTING、health ready=true
190 日盘收尾                          daily_init.1.meta seq=6, forTradingDay=2026-12-11（日盘段写次日）
```

## 未决问题

- **回报未到达策略（已定位并修复，成交回报仍待验）**：09:08–09:33 日盘 ORS 侧 564 submitted / 214 trade / 242 rejected，策略侧 `fill`、`rejected`、`orphanFills` 全为 0。根因是 ORS 在交易所拒单、撤单拒、RMS 错误这几个手工构造 `ResponseMsg` 的出口从不设 `AccountID`（空串或栈上残留的 `"142266    "`），SDK 默认按账户过滤 → 整帧丢弃。修复后 13:30 日盘实测策略收到 112 条 `fasttrade.order.rejected`、5 条 `quote_cancel`，ORS 侧同一批回报齐全。**成交（fill）回报尚未验证**：同期 112 笔拒单全是 `CTP:平昨仓位不足`（错误码 51），报价被 ORS 判成平昨却平不动，没有成交可看。
- **账户存有非本策略持仓**：`ag2612` 空 168–185 / 多 64–97、`ag2706` 空 88。策略账本按快照为 0，早盘的成交（214 笔中 148 笔 `CLOSE_YESTERDAY`）实际在平这些遗留仓；13:30 的 112 笔 `平昨仓位不足` 是同一件事的另一面——ORS 启动时查到的持仓与 CTP 实际可平量已经不一致。需要人工确认来源并清零（或换独立账户），否则策略的每一笔被动报价都会被当成平仓单。
- **ORS 持仓表与 CTP 可平量不一致**：`PositionTable` 在启动时查一次并随成交 `applyTrade` 更新，但拒单只 `restoreOnFailure`；遗留仓被外部（人工/其他进程）平掉时它不会知道，于是持续发出平不动的平仓单。
- 每场 3–9 笔 `New not found for Cancel request`，撤单时机仍偏早（D4 取舍）。
- 撤单突发时 RMS `100107`（日盘 213 次）、`100109`（32 次）。

## 下一步

1. 清理账户遗留仓（人工平仓或换独立账户），再跑一场验证成交回报与对冲链路。
2. 决定 ORS 持仓表与 CTP 的对账策略（启动查一次 / 定期查 / 拒单后重查）。
3. 账户遗留仓处置方案（人工平仓 / 单独账户）。

## 阻塞

- 无环境阻塞；上述两项需人工决策。
