# personal-system

`personal-system` 是个人系统的长期工作区根目录。

顶层目录本身是 workspace / governance 仓：它记录系统定位、迁移边界、子项目清单、规划文档，以及配套的架构图和验收材料。具体长期项目仍然使用各自独立的 Git 仓库。

## 工作区原则

- 长期维护项目都收敛到当前工作区（双机路径不同：`/Users/liqiang/code/personal-system` 与 `/Users/qiang.lilq/personal-system`）下。
- 顶层 Git 只跟踪 workspace 治理材料、配套文档和图表源文件，不跟踪子项目源码。
- 子项目独立 Git 跟踪，不使用 submodule。
- 顶层 Git 不跟踪子项目源码目录、cache、SQLite、logs、`.env`、`node_modules`、`dist` 等运行态。
- `personal-assets` 是 durable source of truth。
- `personal-os` V1 是投资快照、投研数据和个人助理工作台，不替代 Obsidian。

## 当前子项目

- [personal-assets](personal-assets/)：长期数据与知识资产仓，独立 Git repo。
- [personal-os](personal-os/)：投资与个人助理工作台，股票和基金使用主动触发的方法驱动研究内核，独立 Git repo。
- [personal-agent](personal-agent/)：独立 Python Agent Runtime 和应用服务，独立 Git repo。
- [personal-tools](personal-tools/)：当前包含 `weixin-clip` Chrome 剪藏扩展和 `workspace-git-delivery` Codex Skill，独立 Git repo。

更多状态见 [workspace.yaml](workspace.yaml)。
建设进度见 [目标项目进度](docs/project-progress.md)。

当前实现基线（2026-12-11 核实）：五个仓库工作区干净，与各自 `origin/master` 完全一致
（核实时的分支头：顶层 `43f8249`、assets `c64c5e3`、OS `6453d60`、Agent `90c62fd`、tools `db50105`；
本次仅追加文档同步提交，未改源码）。本机安装包 0.1.0(1) 于 2026-12-11 由 OS `a8940c7` 重新构建安装，
App 与内置 API 同 revision、`source_modified=false`，工作区登记已指向实时仓库。真实建议质量仍按原六样本
1/3/2 分别跟进；港股、ETF、基金季报复盘等新链路质量另行验收。

## 设计文档

- [文档索引](docs/README.md)
- [personal-system 最新设计](docs/personal-system-design.md)
- [personal-system 架构图](docs/architecture-diagrams.md)
- [运行态数据保全与恢复](docs/runtime-data-lifecycle.md)
- [目标项目进度](docs/project-progress.md)
- [personal-assets 契约](docs/personal-assets-contract.md)
- [AssetStore 协议](docs/assetstore-protocol.md)
- [Finance Fact Model V1](docs/finance-fact-model-v1.md)
- [已知问题清单](docs/known-issues.md)
- [当前研究方法与缺口处理](personal-os/docs/research-gap-resolution.md)
- [归档原文当期现金金额](docs/plans/2026-11-02-archived-current-cashflow-design.md)：第三批 v30 源码与零模型验收完成，未提交部署；真实样本输入结果与保留缺口分别记录。
- [公共财报证据与季度现金流](docs/plans/2026-11-02-common-financial-evidence-design.md)：第四批 v31 公共能力及统一零模型验收完成，未提交部署；该阶段的范围与结果保留。
- [真实来源与隔离链路验证](docs/plans/2026-11-02-financial-evidence-live-validation-design.md)：上一轮两样本真实公开来源、Go 接入、隔离核心10例、API/Swift及保护核对记录。
- [准备失败结构化诊断](docs/plans/2026-11-02-research-failure-diagnostics-design.md)：该阶段typed快照、可选API字段与共用组件的实现及工程验收记录。
- [v31本机交付与隔离界面验收](docs/plans/2026-11-02-v31-local-delivery-design.md)：四个OS提交、最终安装、九项实际UI、依赖限制与保护/回退记录；未推送，不代表真实模型研究通过。
- [正常冷启动与启动状态修复](docs/plans/2026-11-02-normal-cold-start-design.md)：OS 提交 036b4a0 修复安装后首页长时间转圈；正常模式八场景启动集成与 12 项夹具检查通过，Release 构建/签名/安装校验通过；未做完整 UI E2E，未完成首页目视验收。
- [历史：V3 稳定性验证与工作区状态收口](docs/plans/2026-10-22-v3-stability-and-workspace-status.md)
- [历史文档归档](docs/archive/README.md)

V1 实现边界以 [personal-os/docs/migration-boundary.md](personal-os/docs/migration-boundary.md) 为准。
