# 2026-12-09 SimNow 委托链路排查（交接）

## 任务

把 TradeBot 接到 ORS + SimNow 上跑通"报价 → 成交 → 对冲"，并修掉过程中发现的问题。

## 当前结论

**拒单根因已定位到代码：客户端把 `exchangeType` 传成 0，导致 ORS 把所有 ag 单当非 SHFE 处理。**
修复已提交、已构建、已安装；CTP 侧原因的最终确认（`StatusMsg` 原文）等下午盘 13:28 的自动化长测。

## 环境状态（2026-12-09 12:12，190）

```text
release      /opt/quantlink/current -> ..._20261209T041212Z（MANIFEST 带 source.* 内容摘要）
ORS          运行中 pid 1632178，登录 + 2 个合约定义 + md subscribe ack 正常
ors.cfg      RMS_PROFILE = strategy、INSTRUMENTS = ag2612,ag2706
RMS 配置     /var/lib/quantlink/data/config/rms/strategy.china.rms.xml
CTP 锁       /var/run/quantlink/ctp-session.lock  quantlink:quantlink 0660
TradeBot     已停；配置 /root/tbtest/simnow/tb.properties（单笔 1 手、minRepriceIntervalMillis=500）
构建树       /root/tbtest/{src,symlinks} -> {quantlink-ors,fasttrade,deploy,...}
下午长测     脚本 /root/tbtest/pm-session-test.sh，产物 /root/tbtest/runs/20261209-pm/
```

## 已完成

| 项 | 证据 |
|---|---|
| 段错误修复（RMS 信号未注册 + 数组未零初始化） | ors `71eb4d6` |
| RMS 回调注册（对齐公司 ORS） | ors `2529023` |
| RMS 错误码文本 | ors `bdbdbc4` |
| ORS 合约查询超时 300s 可配置 | `df7568c` |
| RMS 配置入仓 + 发布 | data `68bb5be` / `217a4ba` |
| `RMS_PROFILE` 解析到 data/config/rms | ors `7af3703` |
| RMS 加载失败 fail-closed（原 SIGABRT） | ors `7af3703` |
| 会话锁属主随安装修正 | deploy `7636900` |
| 拒单原因补 `error_code`/`error_message`/`source` | ors `6656629`（三处 CTP 路径） |
| **交易所代码解析 + SHFE 平今修正** | ors `a0ac443`，20/20 单测通过 |
| 报价节流 + 不再撤未 ack 单 | fasttrade `2664b22` |
| 部署自包含：`JAVA_HOME` 自动推导 | deploy `0283059` |
| 发布可溯源：MANIFEST 记 `source.*` | deploy `ef82027`，实测 `source.ors=content:752981d4…` |

## 拒单根因（代码证据）

TradeBot 构造委托时 `exchangeType` 传 `(short) 0`（`PairArbStrategy.java:350`）。
ORS 把它当交易所代码用，于是三处同时错：

| 位置 | 后果 | 观测 |
|---|---|---|
| `chooseOffset()` 的 SHFE 分支 | ag 平今发成 `CombOffsetFlag '1'`（SHFE 只收 '3'） | 28/28 `CLOSE_TODAY` 被拒、29/29 `OPEN` 通过 |
| `SendCancelOrder()` 的 `switch(Exchange_Type)` | `req.ExchangeID` 留空 | CTP 回 `New not found for Cancel request` |
| `exchangeName()` | 日志 `exchange_id=UNKNOWN` | 日志可见 |

另有一处独立缺陷：`OffsetPolicy.cpp` 把 SHFE 写成 `exchangeType == 49`（`'1'`），
真值是 `CHINA_SHFE = 57`，等于把 SHFE 分支整体关掉。测试里也照抄了 49，所以一直是绿的。

## 修复方式

交易所是 venue 事实，解析放在 ORS（不新增策略侧配置，避免第二个真源）：

- 请求 `Exchange_Type` 命中已知集合 → 直接用；
- 否则用 `InstrumentID` 查 ORS 自己的合约表（`OnRspQryInstrument` 写入），
  `ExchangeID` 字符串 → 代码，记 `ors.order.exchange_resolved`；
- 查不到 → 不改写，记 `ors.order.exchange_unknown`，让下游按原值失败，不猜。

设计见 `设计/v4/plans/2026-12-09-ors-exchange-type.md`。

## 测试证据（全部在 190）

| 命令 | 结果 |
|---|---|
| `ctest --test-dir build-check` | 20/20 通过（含新增 `49` 不是 SHFE 的回归断言） |
| `deploy.sh build --source-root /root/tbtest/src` | `rc=0`，4 次连续成功 |
| `deploy.sh install --host root@127.0.0.1` | `rc=0`，current 指向 `…T041212Z` |
| `ORSServer.cpp` 拒单字段 | 三处分支均带 `error_code`/`error_message`/`source` |

## 待验证（下午盘 13:28–14:00 自动执行）

脚本 `/root/tbtest/pm-session-test.sh`：清数据目录 → bootstrap → 起 TradeBot →
跑 1500s → 停 → 汇总到 `runs/20261209-pm/summary.txt`。判据：

1. `ors.order.exchange_resolved` 出现，`exchange_id=SHFE`；
2. 拒单 `error_message` 有 CTP 原文（不再是空串）；
3. 撤单不再出现 `New not found`；
4. 至少一条 `fill → hedge → snapshot`。

## 未决问题

| # | 问题 |
|---|---|
| 1 | `publish-config` 默认写 `current/config`；当前 `current` 指向 data 根，位置对，但语义耦合，应显式 `--target` |
| 2 | gate 未校验 `data/config/rms`（`quantlink-data` 的 AGENTS 要求先 spec+plan，未动） |
| 3 | 发布名写 `fasttrade=0.3.0`，实际 jar 是 `tradebot-0.2.0.jar`（gradle 版本与 `versions/current.env` 两处真源） |
| 4 | `minRepriceIntervalMillis=500` 是否合适未验证 |
| 5 | cron 与手工启动混用时的 CTP 锁冲突未复现即清理 |
| 6 | `/root/tbtest/deploy/third_party/{ctp,spdlog}` 是构建机的 vendor 副本，缺失时构建直接失败（现已恢复） |

## 复现命令

```bash
# 构建（190，非交互 ssh 也能跑）
cd /root/tbtest/deploy
ORS_CONFIG_SOURCE=/root/tbtest/ors-simnow.cfg SKIP_REF_CHECK=1 \
  ./deploy.sh build --source-root /root/tbtest/src
./deploy.sh install --host root@127.0.0.1 --tarball <dist>/<release>.tar.gz

# ORS
su -s /bin/bash quantlink -c /opt/quantlink/ors/bin/quantlink-ors-start.sh

# TradeBot：先 bootstrap 当天快照，再正常启动
/opt/quantlink/current/fasttrade/bin/fasttrade-tradebot --bootstrap \
  --config /root/tbtest/simnow/tb.properties \
  --data-dir /root/tbtest/simnow/data --log-dir /root/tbtest/simnow/logs \
  --instance simnow --trading-day 2026-12-09
```

`--bootstrap` 只写快照；当天第二次 `start` 会被 `consumedFor` 拒绝（fail-closed），
重测必须先清空 `--data-dir`。

## 写作范围

`quantlink-ors`（拒单日志、交易所解析、SHFE 平今）、`quantlink-fasttrade`（节流、撤单时机）、
`quantlink-deploy`（JAVA_HOME、MANIFEST 溯源、下午长测脚本）、`quantlink-docs`（设计/交接）。
