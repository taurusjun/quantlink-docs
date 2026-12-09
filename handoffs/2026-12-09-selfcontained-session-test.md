# 2026-12-09 自包含会话测试与夜盘复验

## 任务

让部署后的目标机不依赖手拷脚本就能跑一场会话测试，并用它复验夜盘链路；顺带修掉复验中暴露的三个真实缺陷。

## 分支 / 提交

```text
quantlink-ors        main @ e422cd6  启动在途单门禁
quantlink-fasttrade  main @ 2c4737e  交易日归属与快照归属日
quantlink-deploy     main @ 9c023d1 + 本次  会话测试、输入随发布、版本锁
quantlink-java-logging main @ b38e71e  service/instance 在线程建立后仍正确（此前已在用但未提交）
quantlink-simvenue   main @ 812241e  依赖 logging 1.0.2
quantlink-docs       main @ 本次提交  010 §6.3、ORS 启动章节、004、本文件、STATUS
```

## 文档

```text
Spec:   quantlink-docs/设计/v4/010-pairarb-strategy-java-design.md §6.3、§9.4
        quantlink-ors/docs/v3/l0-ors-design.md §4 后的启动查询与门禁
设计:   quantlink-docs/设计/权威/003-authority-baseline.md（权威事实，本次未改）
```

## 写作用域

- `quantlink-deploy/scripts/session-test.sh`（新）、`deploy.sh`、`README.md`、`deploy.env.example`、`versions/1.0.0.env`
- `quantlink-fasttrade/tradebot/src/main/java/.../app/TradingDay.java`（新）、`app/TradeBotMain.java`、`pairarb/PairArbStrategy.java`
- `quantlink-ors/src/execution/OpenOrderGuard.{h,cpp}`、`src/query/StartupQuery.{h,cpp}`、`src/session/ORSServer.cpp`
- `quantlink-docs/设计/v4/010...`、`设计/权威/004...`、`STATUS.md`、本文件

## 已完成

### 1. 会话测试随发布安装

原来的 `pm-session-test.sh` / `night-session-test.sh` 是 190 上的手拷副本（调用 `tb.properties`、不传 `--control`），与仓库里的版本已经分叉：夜盘那场整场没起来，`bootstrap` 直接报 `--control <file> is required`。两个脚本删除，改成一个 `scripts/session-test.sh`，由 `deploy.sh` 打包并安装为 `$TARGET_ROOT/fasttrade/bin/quantlink-session-test.sh`。

脚本按顺序做：等（或起）ORS → 用 ORS 配置里的 CTP 凭据调 `cancel-live-orders` 清遗留挂单 → `--bootstrap` 建干净快照 → 跑 `--duration` 秒 → 只筛本次 ORS pid 的回报写 `summary.txt`。缺任一输入直接报错并指明路径。

### 2. TradeBot 输入随发布落地

新增 `FASTTRADE_CONFIG_DIR`：构建时把一个目录（`tradebot.cfg`、control 行、模型文件、`fee.csv`）打进 release，安装时落到 `/etc/quantlink/fasttrade/`，**已存在则不覆盖**。之前 `MASTER_DIR`/`FEE_FILE` 指向 `/home/hft/tbdata/fee.csv`，那是 legacy 路径，190 上靠软链侥幸能用；现在发布自带费率文件。

### 3. 夜盘交易日归属错误

`--trading-day` 默认取日历日。夜盘 21:00 属于次一交易日，于是 02:30 的收盘窗口落在过去，策略一启动就 `END_OF_DAY` 进 `EXITING`（2026-12-09 22:05 实测：`strategy.started` 0.3 秒后 `strategy.stop reason=END_OF_DAY`）。`--bootstrap` 当时还把快照写成日历日 + 1，与运行时实际使用的交易日不一致。

新增 `app/TradingDay.java`：窗口的结束时刻不晚于开始时刻即跨零点，此时若当前本地时间已过窗口开始则取日历日 + 1。收盘窗口、`--bootstrap`、快照的 `forTradingDay` 三条路径统一用它，时刻一律按 `Asia/Shanghai` 解释；`PairArbStrategy` 记住 `ctx.tradingDay()`，快照等于它 + 1。

### 4. ORS 被自己的订单阻断启动

`StartupQuery` 在登录后查当日订单，任何非终态订单即 `ors.startup.blocked`（退出码 78）。但它没排除本会话自己刚提交的单：订单查询在开始交易之前发出，结果回来时可能已经含本进程 15ms 前发出的报价（22:51:30 实测 `order_refs=000000000001`、`count=60`，而 `cancel-live-orders` 当时报 `remaining=0`）。正常启动因此被自己的单阻断。

`hasLiveOrders` 改为排除本会话 `SessionID` 的行，日志的 `count`/`order_refs` 只统计真正在途的行；修好后同一场景 `ors.startup.orders_flat`，38 笔报价全部接受。

## 测试证据

```text
190 /root/tbtest/src/quantlink-fasttrade: ./gradlew :tradebot:test
  tests=179 failures=0 errors=0（新增 TradingDayTest 4 例）
190 /root/tbtest/src/quantlink-ors: cmake --build build && ctest
  20/20 passed（ctp_open_order_guard 覆盖本会话排除、ctp_startup_query 覆盖自有订单不阻断）
190 deploy.sh build（不跳过 ref 校验）: 七个源仓逐个 `@ <commit>` 校验通过
190 deploy.sh install: contract-…_20261209T151717Z；MANIFEST 的 source.* 为 git 提交
190 /opt/quantlink/fasttrade/bin/quantlink-session-test.sh --duration 420
  cancel pass rc=0
  ORS: ors.startup.orders_flat
  44 quote_submitted / 44 accepted / 0 order rejected
  9 × "New not found for Cancel request"（撤单时机，见 004 §3 第 5 项）
  16 × RMS 100107（撤单+新单突发，见 004 §3）
  fills=0（静默行情，被动价未被吃到）
  health: ready=true, orphanResponses=0, factDropped=0
```

## 未决问题

- 撤单拿到 `New not found`：撤单判据里对「已提交未确认」的单仍会发撤单请求（D4 已记录取舍）。目前每场 3–8 笔，只增噪声不阻断。
- RMS `100107` 在撤单与新单突发时出现（本场 16 次）。一轮报价是撤+发两笔单，限流窗口比 1 秒策略周期更紧；是否合并成「先撤后发」的单批节奏待定。
- 本场 0 成交：静默行情下被动价没被吃到，不是缺陷，但夜盘成交链路因此仍未在 190 上验过。
- 账户持有昨仓，38 笔报价全被 ORS 归为 `CLOSE_YESTERDAY`（平昨），说明 `PositionTable` 启动时已按 CTP 持仓建立；要验开仓路径需要先把账户仓位清零。

## 下一步

1. 用清零后的账户再跑一场，验证 `OPEN` 报价与成交、以及成交后的对冲。
2. 决定撤单时机：`ACKED` 之后才发撤单，或按 D4 保留现状。
3. 评估报价节奏与 RMS 限流的关系（是否把撤单与新单合成一次提交）。

## 阻塞

- 无。190 上 ORS/TradeBot 当前均为本次提交的构建。
