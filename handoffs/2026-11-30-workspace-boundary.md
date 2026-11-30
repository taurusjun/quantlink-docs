# 2026-11-30 工作区边界与 legacy 归档

## 任务

把 `quantlink-new` 收敛为当前系统工作区；旧系统和旧资料移入 `quantlink-legacy`；把 `quantlink-data` 纳入统一 deploy。

## 分支 / 提交

```text
quantlink-docs         main @ 6b633b7
quantlink-fasttrade    dev  @ 21e6051
quantlink-java-logging dev  @ 0d9d220
quantlink-ors          dev  @ d8288f2
quantlink-data         dev  @ d8efd38
quantlink-deploy       dev  @ d6f77d1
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
190 build OK: contract-1.0.0_simvenue-0.2.5_fasttrade-0.2.0_ors-v4_aeron-1.54.0_20261130T131937Z
190 install rc=0
190 current -> 20261130T131937Z
190 quantlink-aeron active
190 quantlink-simvenue@ors-simnow active
190 quantlink-data CLI rc=0
190 data timers enabled, inactive
```

## 未决问题

- data gate：`product-master.ini` 仍是模板，缺 `product-master.env`，`controls/instruments.txt` 为空。
- FastTrade E2E：release 只有 `fasttrade/lib/access-sdk.jar`，没有 `fasttrade/bin/fasttrade-tradebot`；190 旧 `/opt/quantlink/fasttrade/bin` 也只有 start/run/stop 脚本；`fasttrade-tradebot` 模块已在 `4c25b17` 删除；`verify-release.sh` 仍是旧脚本。
- data timers 已 enable 但未 start；配置就绪后再 start。
- 146 codegraph 索引后台运行中。
- `quantlink-fin` 仍有原先未跟踪的 `.archify` 生成目录，已原样保留。

## 下一步

1. 提供真实 data 配置和 controls。
2. start data timers，跑 data gate。
3. 补 TradeBot 打包/verify 脚本，跑 SimVenue/FastTrade E2E。
4. 等 146 codegraph 完成。
5. 更新 `STATUS.md` 和本 handoff。

## 阻塞

- CTP VenueSession 4100/4110：等交易时段。
- 24h soak / SimShengli 复测：等新窗口。
