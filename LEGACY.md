# Legacy 路径映射

历史系统、旧代码和调查资料在：

```text
/Volumes/DevDisk/git/quantlink-legacy
```

只读参考；不构建、不部署、不参与当前系统。

| 资料 | 路径 |
|---|---|
| tb_origin 原始代码 | `quantlink-legacy/company/tb_origin/tbsrc` |
| 公司原始资料/ORS | `quantlink-legacy/company/fromCompany` |
| 146 原始代码 | `quantlink-legacy/146/codes` |
| 146 调查报告 | `quantlink-legacy/146/docs` |
| 现有系统 fin | `quantlink-legacy/quantlink-fin` |
| 旧 C++ trading | `quantlink-legacy/quantlink-trading` |
| trading 架构档案 | `quantlink-legacy/quantlink-trading/docs/trading-architecture` |

规则：

1. legacy 不是 Git 仓库；每个子目录保持独立仓库/资料目录。
2. 只读；当前系统不 import、不复制、不依赖 legacy 源码。
3. 需要旧行为时按新设计重写并写 ADR。
4. `quantlink-trading/.codegraph` 保留，仅用于历史代码查询。
