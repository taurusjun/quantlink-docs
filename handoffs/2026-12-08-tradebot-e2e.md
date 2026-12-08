# 2026-12-08 TradeBot E2E（SimVenue，190）

## 任务

按 `设计/v4/plans/2026-12-08-190-e2e-deployment.md` 在 190 跑通 TradeBot 真实链路；日志对齐 `quantlink-ors`/`quantlink-java-logging`。

## 结论

**E1 / E2 / E3 / E4 / E6 已通过，连续运行可重复。** E5（背压）未做端到端，见未决问题。

## 证据

主机 `root@101.43.54.190`，隔离环境（`streamBase=19000`、独立 aeron/data/logs/venue 目录）。

```text
cd /root/tbtest/deploy
TB_BIN=<build>/fasttrade-tradebot SV_BIN=<build>/sim-venue \
E2E_ROOT=/root/tbtest/e2e12 E2E_RUN_SECONDS=90 ./scripts/e2e-tradebot-simvenue.sh
  -> PASS: E1 quote/fill/hedge/snapshot, E6 same-day refusal, E2 next-day round-trip (-1,1),
           E3 duplicate fill, E4 orphan
同一脚本 e2e19 重跑 -> PASS（同样结果）

# 用部署产物重跑（2026-12-08 21:35，安装后的 /opt/quantlink/current）
TB_BIN=/opt/quantlink/current/fasttrade/bin/fasttrade-tradebot \
SV_BIN=/opt/quantlink/current/simvenue/bin/sim-venue \
E2E_ROOT=/root/tbtest/e2e-current E2E_RUN_SECONDS=90 ./scripts/e2e-tradebot-simvenue.sh
  -> PASS（同一组断言）
  e1-phase.log: quote_submitted 14, order.fill 2, duplicate_fill 2, hedge_submitted 1,
                hedge.decision 1, snapshot.applied 1, quote_cancel 12
```

单元测试：`tradebot` 130 tests（190，全绿）。

## 提交

```text
quantlink-fasttrade 6268618  tolerate late cancel rejects, mark snapshot consumed, abort when all strategies fail
quantlink-simvenue   4a8d0ca  generate uuidv7 eventId for every response
quantlink-deploy     f8aac09  assert same-day refusal and next-day snapshot round-trip
quantlink-deploy     f78a26d  ship tradebot distribution and add simvenue e2e script
quantlink-simvenue   3e370f4  market data stream follows streamBase
quantlink-fasttrade  a455363  register order ownership, idempotent cancel, jvm args, bootstrap, structured logs
```

## E2E 期间修掉的缺陷

| # | 缺陷 | 影响 |
|---|---|---|
| 1 | distribution 缺 `--add-opens` | 发行版启动即崩 |
| 2 | 缺 bootstrap 路径 | 首次部署无 `daily_init` 无法启动 |
| 3 | **发单未注册 `OrderRouter`** | 所有回报成 orphan，策略收不到成交 |
| 4 | 重复撤单抛异常 | CANCEL_PENDING 再撤即失败 |
| 5 | 成交后的撤单拒绝抛异常 | 策略误判失败 |
| 6 | `consumedFor` 从不回写 | 同日重启无法被识别 |
| 7 | 全部策略失败时进程空转 | 应退出 |
| 8 | SimVenue 行情流不跟随 `streamBase` | 隔离实例收不到行情 |
| 9 | SimVenue 回报缺 `eventId` | 成交被幂等规则丢弃（24 笔全丢） |
| 10 | 日志线程丢 `service/instance`、事实 `message=fact` | 不可按字段还原 |
| 11 | 场馆回报缺 `eventId`（重复帧无法识别） | 幂等路径不可测 |

## 未决问题

1. **E5（背压）**：端到端未构造。改 stream 会连注册一起断（注册也走该流）；SIGSTOP 场馆在低消息量下填不满 term buffer。SDK 侧有 `OutboundQueueTest` 覆盖，端到端留待引入可注入的传输层。
4. **SimNow 7x24 未使用**：`ors-simnow` 实例目前 inactive；E1 的 CTP 真实性验证待做。
5. **`deploy.sh install` 全链路未跑**：本次用构建产物直接跑脚本；release 打包/健康检查（`health.json`）仍未实现。
6. **P6**：`tbadmin_agent` 三处解析器实测仍未做。

## 下一步

1. 把 E3/E4/E5 加进 `scripts/e2e-tradebot-simvenue.sh`（E3 需要场馆侧重发开关或注入）。
2. 用 ORS + SimNow 7x24 跑一次 E1（停实例、`ORS_PROFILE=7x24`、1 手、跑完即撤）。
3. 补 `TradeBotMain` 写 `health.json`，让 `deploy.sh install` 的健康检查可用。
