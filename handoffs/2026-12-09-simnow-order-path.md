# 2026-12-09 SimNow 委托链路排查（交接）

## 任务

把 TradeBot 接到 ORS + SimNow 上跑通"报价 → 成交 → 对冲"，并修掉过程中发现的问题。

## 当前结论

**委托能到交易所，但新单被交易所拒绝，且日志没有拒绝原因。** 下一步必须先补这个日志。

## 环境状态（2026-12-09 10:50，190）

```text
release      /opt/quantlink/current -> ..._20261209T023735Z（含 RMS fail-closed、RMS_PROFILE、锁属主修复）
ORS          运行中（pgrep -x ors_ctp），startup orders_flat / position_ready 正常
ors.cfg      RMS_PROFILE = strategy
RMS 配置     /var/lib/quantlink/data/config/rms/strategy.china.rms.xml（发布目录，非实例私有）
CTP 锁       /var/run/quantlink/ctp-session.lock  quantlink:quantlink 0660
TradeBot     已停；测试配置 /root/tbtest/simnow/tb.properties
              （ag2612/ag2706、beginPlace=2、minRepriceIntervalMillis=500、单笔 1 手）
数据目录     /root/tbtest/simnow/{data,logs}
```

## 已完成

| 项 | 证据 |
|---|---|
| 段错误修复（RMS 信号未注册 + 数组未零初始化） | `71eb4d6`，复现→修复→验证无 crash |
| RMS 回调注册（对齐公司 ORS） | `2529023`，实测 `ors.rms.error` 出现 |
| RMS 错误码文本 | `bdbdbc4`，100107/100109 可读 |
| ORS 合约查询超时 300s 可配置 | `df7568c` |
| RMS 配置入仓 + 发布 + gate 校验 | data `68bb5be` / `217a4ba` |
| `RMS_PROFILE` 解析到 data/config/rms | ors `7af3703` |
| RMS 加载失败 fail-closed（原为 SIGABRT） | `7af3703` |
| 会话锁属主随安装修正 | deploy `7636900` |
| config 发布与快照解耦 | 手工放到 `/var/lib/quantlink/data/config/rms` |

## 长测结果（最近一次，2026-12-09 10:42，230s）

```text
TradeBot   12 笔 quote_submitted
ORS        57 submitted / 109 rejected / 23 cancel_requested
ors.rms.error 计数不再增长（RMS 配置生效）
成交       0
```

## 已定位的因果链

```text
新单 -> ors.order.submitted "order submitted to CTP"
     -> ors.order.rejected  "order rejected by exchange"（error_code / error_message 为空）
     -> 策略撤单 -> ors.order.rejected "order rejected by ORS"（CTP 回 New not found）
```

`New not found` 是残单被撤的后果，**不是状态机 bug**。

## 下一步（唯一优先项）

1. 读 `quantlink-ors/src/session/ORSServer.cpp:1197` 与 `:1255`（交易所拒单分支），确认能拿到 `CThostFtdcRspInfoField`（`ErrorID`/`ErrorMsg`/`ErrorSource`）；
2. 给 `ors.order.rejected` 补 `error_code` / `error_message` / `error_source`；
3. 重编 + 安装（`deploy.sh build` + `install`）；
4. 下一笔单，按真实拒绝原因修参数（限价带/合约/精度）；
5. 再跑长测等成交 → 验证 fill → hedge → snapshot。

## 未决问题

| # | 问题 |
|---|---|
| 1 | `publish-config` 的默认目标是 `current/config`（快照目录），与新的 `data/config/rms` 不一致，需要改默认或加 `--target` |
| 2 | gate 只校验快照内的 `config/`，新区位（`data/config/rms`）尚未纳入 |
| 3 | `minRepriceIntervalMillis=500` 是否合适未验证（12 笔/230s 偏少） |
| 4 | SimNone 夜盘/日盘切换后的 ORS 生命周期（cron 与手工启动混用）容易锁冲突，需要一次清理 |

## 复现命令

```bash
# ORS
/opt/quantlink/current/scripts/quantlink-ors-start.sh
# TradeBot（cwd 无关）
/opt/quantlink/current/fasttrade/bin/fasttrade-tradebot \
  --config /root/tbtest/simnow/tb.properties \
  --data-dir /root/tbtest/simnow/data --log-dir /root/tbtest/simnow/logs \
  --instance simnow --trading-day 2026-12-09
```

## 写作范围

`quantlink-ors`（RMS/日志）、`quantlink-deploy`（锁/安装）、`quantlink-data`（config 发布）、`quantlink-docs`（设计/状态）。
