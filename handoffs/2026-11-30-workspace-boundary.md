# 2026-11-30 工作区边界与 legacy 归档

## 任务

把 `quantlink-new` 收敛为当前系统工作区；旧系统和旧资料移入 `quantlink-legacy`；把 `quantlink-data` 纳入统一 deploy。

## 分支 / 提交

```text
quantlink-docs         main @ see git log
quantlink-fasttrade    dev  @ 21e6051
quantlink-java-logging dev  @ 0d9d220
quantlink-ors          dev  @ d8288f2
quantlink-data         dev  @ 239b054
quantlink-deploy       dev  @ d4a5ed6
quantlink-trading      main @ 9f0e6bd
146/docs               main @ a5bf431
```

本地 commit，未 push。

## 写作用域

```text
quantlink-new/AGENTS.md
quantlink-new/README.md
quantlink-new/.idea/
quantlink-docs/
quantlink-deploy/
quantlink-data/
quantlink-ors/
quantlink-fasttrade/
quantlink-java-logging/
quantlink-legacy/
```

## 已完成

- `quantlink-fin`、`quantlink-trading`、`146/docs` 移入 `quantlink-legacy`。
- `company/tb_origin`、`company/fromCompany`、`146/codes` 建绝对软链。
- `quantlink-trading-architecture` 并入 `quantlink-trading/docs/trading-architecture`。
- `quantlink-docs` 只保留 `设计/v1..v4`；调查文档归入项目/legacy。
- `quantlink-data` 纳入 deploy，统一路径到 `/opt/quantlink/data`。
- deploy 版本锁 ref 全部对齐当前 HEAD。
- 工作区 AGENTS/README/IDE 清理 fin 引用。

## 测试证据

```text
local 9 repo clean
local versions/1.0.0.env 7 refs == HEAD
local bash -n deploy.sh / gen_contract_cpp.sh OK
190 /root/quantlink-new 7 repo clean, HEAD == local
190 build OK: contract-1.0.0_simvenue-0.2.5_fasttrade-0.2.0_ors-v4_aeron-1.54.0_20261130T141145Z
190 install rc=0
190 current -> 20261130T141145Z
190 quantlink-aeron active
190 quantlink-simvenue@ors-simnow active
190 product-master OK: product-master-20261201-night-220521
190 gate night OK
190 data timers active
146/3 codegraph: 12,274 files / 233,297 nodes / 500MB
```

## 未决问题

- V4 范围：`quantlink-fasttrade` = Access + TradeBot；当前只有 `access-sdk`；TradeBot 尚未设计/实现；不恢复 `4c25b17` 删除的 Java MVP；FastTrade E2E 等设计后再做。
- 146 全量 root 索引在 8GB 机器 OOM；已索引 `146/3`，以及 `146/2` 的 `TradeBot`、`bld`、`dalong`；`146/2` 的 `usr/opt/includeBak` 未索引。
- `quantlink-fin` 仍有原先未跟踪的 `.archify` 生成目录，已原样保留。

## 下一步

1. FastTrade TradeBot 设计/实现后再做 E2E。
2. 如需要，再按子目录索引 `146/2/usr`、`opt`、`includeBak`；主代码已覆盖。
3. CTP VenueSession / 24h soak / SimShengli 等窗口。
4. 更新版本矩阵和 STATUS。

## 阻塞

- CTP VenueSession 4100/4110：等交易时段。
- 24h soak / SimShengli 复测：等新窗口。
