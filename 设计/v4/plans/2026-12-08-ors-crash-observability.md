# 2026-12-08 日志能否复原 ORS 段错误现场

- 结论：**能复原"发生了什么"，不能定位"崩在哪里"**
- 证据：`ors-supervisor.log` 记录 `Segmentation fault (core dumped)`、`ors.process.exit code 139`；`ors.log` 在崩溃前无 ERROR/WARN，最后一条是 `ors.order.accepted`；无 core 文件、无 backtrace

## 1. 现在能复原到什么程度

| 问题 | 现在能否回答 | 依据 |
|---|---|---|
| 什么时候崩的 | ✅ | supervisor `ors.process.exit` 时间戳 |
| 崩之前业务上发生了什么 | ✅ 部分 | TradeBot 侧 12 笔 `quote_submitted`/10 笔 `quote_cancel`；ORS 侧 `order.submitted/accepted/canceled` 计数 |
| 崩溃是哪个线程/函数 | ❌ | 无 backtrace、无 core |
| 崩之前最后处理的是哪条报文 | ❌ | 没有"最后一条消息"上下文 |
| 崩溃时的内存/队列状态 | ❌ | 无心跳快照 |
| 崩溃前是否有异常征兆 | ❌ | 崩溃前没有任何 WARN/ERROR，也没有计数器趋势 |

## 2. 缺什么（按定位价值排序）

| # | 缺失 | 为什么关键 |
|---|---|---|
| L1 | **崩溃处理（signal handler）** | SIGSEGV 时直接在进程内记录 `ors.process.crash` + `backtrace_symbols_fd`，是最快的定位手段；现在只知道"段错误" |
| L2 | **core dump 未启用** | 有 core 就能 gdb 全线程 bt；现在 `coredumpctl` 为空 |
| L3 | **最后一条处理中的报文** | 崩在回报/撤单路径时，需要知道线程当时在处理的 `template_id`/`order_id`/`request_type` |
| L4 | **周期性心跳事件** | 每 N 秒一条 `ors.heartbeat`：在途订单数、响应队列深度、publication 背压、活跃客户端；崩溃前的趋势能指向泄漏或队列爆掉 |
| L5 | **stderr 未并入 ors.log** | 段错误的 shell 提示只进了 supervisor log，主日志里断档，排障时要跨两个文件 |
| L6 | **订单状态机缺少逐条事件** | `ors.order.status` 有，但不含"响应类型 + 请求关联"；11 笔委托的完整生命周期只能靠计数推断 |

## 3. 建议的补法（小步、可验证）

```text
P0（当天可做）
1. 装 SIGSEGV/SIGABRT/SIGBUS handler：
   写 ors.process.crash（event/level=FATAL/signal/fault_addr/thread）
   并 backtrace_symbols_fd 到独立 crash 文件
2. 打开 core：core_pattern 指向 /var/lib/quantlink/coredumps，或装 systemd-coredump
3. run.sh 把 stderr 并入 ors.log（2>&1）

P1（下一个迭代）
4. 每 10s 一条 ors.heartbeat：orders_open/inflight_responses/queue_depth/
   backpressure_events/connected_clients/uptime_s
5. 响应处理入口记 debug 级 ors.response.handled（template_id/order_id/type），
   崩溃时用 P0 的 handler 把最近 N 条上下文 dump 出来
```

## 4. 与现有日志规范的契合

ORS 日志的**结构**已经合格（`schema_version/service/instance/host/pid/thread/event/type/fields`），缺的是**覆盖面**，不是格式：

- 不需要改 Vector/解析；
- `ors.heartbeat` 与 `ors.process.crash` 都按现有 `logEvent` 输出即可，`type` 用 `system`；
- 崩溃文件单独落盘（signal handler 里不能依赖异步 logger 的锁），但内容格式仍用同一套字段，供事后合并。

## 5. 一句话判断

**日志够用来写事故报告，不够用来做故障定位。** 补上 L1/L2 之后，下一次崩溃就能直接给出函数栈；补上 L3/L4 之后，才能回答"为什么会崩"而不只是"在哪里崩"。
