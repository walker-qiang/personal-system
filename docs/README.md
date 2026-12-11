# 文档索引

本目录保存 `personal-system` 的当前架构、契约、进度和正在实施的设计文档。

## 首要入口

1. [personal-system 最新设计](personal-system-design.md)：当前唯一的全局 canonical 架构基线。
2. [personal-system 架构图](architecture-diagrams.md)：全景、运行拓扑、`personal-agent`、`personal-os` 和写回时序。
3. [personal-os V1 迁移边界](../personal-os/docs/migration-boundary.md)：约束当前产品实现范围。
4. [目标项目进度](project-progress.md)：各长期仓库和迁移来源的当前状态。
5. [已知问题清单](known-issues.md)：已核实的待办问题台账（含证据与建议动作）。
6. [运行态数据保全与恢复](runtime-data-lifecycle.md)：区分可重建投影与不可重建的任务、回复和历史，约束备份及清理。

长期目标不自动扩大 V1：当前 `personal-os` 是投资快照、投研数据和个人助理工作台；broader knowledge 主要通过 Obsidian 维护。

## 核心契约

1. [personal-assets Contract](personal-assets-contract.md)
2. [AssetStore Protocol](assetstore-protocol.md)
3. [Finance Fact Model V1](finance-fact-model-v1.md)

## 子系统设计

当前源码基线（2026-12-11 核实）：OS `6453d60`、Agent `90c62fd`，两仓与 `origin/master` 一致；引擎 v40、方法 18、建议 v6、校验 v9。本机安装包源码 `a8940c7`（2026-12-11 重装；代码等同源码基线，仅多 1 个 docs 提交）。

v31 阶段投研主线（2026-11-02 记录；OS/App/API clean `c904f93`，股票方法18、建议协议v6、追加校验v6；九项隔离native UI smoke通过；相关提交现已全部推送）：

- [研究能力前置与运行一致性](plans/2026-11-01-research-readiness-and-runtime-consistency-design.md)：本轮工程改进及验收范围。
- [研究语义一致性与六样本问题基线](plans/2026-11-01-research-semantic-consistency-design.md)：第二批源码与零模型工程验收阶段记录；六样本内容质量仍待真实验证。
- [归档原文当期现金金额](plans/2026-11-02-archived-current-cashflow-design.md)：第三批复用归档 PDF 完成工程验收，美的/海螺取得同源金额，其他缺口保留；无新模型或外部取数。
- [公共财报证据与季度现金流](plans/2026-11-02-common-financial-evidence-design.md)：第四批验收阶段记录；原文192、Native67、Advice132/含历史140、基本面119、架构16及六归档回放通过，保留当时未交付语境。
- [真实来源与隔离链路验证](plans/2026-11-02-financial-evidence-live-validation-design.md)：上一轮v31两样本公开来源、实际 Go 接入、隔离核心10例、API/Swift与保护核对记录；文末方案属于该阶段，未运行App E2E。
- [准备失败结构化诊断](plans/2026-11-02-research-failure-diagnostics-design.md)：实现及首次8组定向/16组架构、Swift12兼容、Go/Xcode工程验收阶段记录。
- [v31本机交付与隔离界面验收](plans/2026-11-02-v31-local-delivery-design.md)：四个OS提交与最终安装、九项实际UI、Swift14兼容及Agent依赖/保护边界。8组回归对应第三提交后的运行，不宣称第四提交后再跑全量8组。
- [正常冷启动与启动状态修复](plans/2026-11-02-normal-cold-start-design.md)：OS 提交 036b4a0 修复安装后首页长时间转圈；正常模式八场景启动集成与 12 项夹具检查通过，Release 构建/签名/安装校验通过；未做完整 UI E2E，未完成首页目视验收。
- [研究方法与缺口处理](../personal-os/docs/research-gap-resolution.md)
- [可复用基本面估值与验证状态](../personal-os/docs/research-fundamental-rules.md)
- [估值覆盖与真实建议验收](../personal-os/docs/plans/2026-10-31-valuation-coverage-and-advice-design.md)
- [分析架构收尾](../personal-os/docs/plans/2026-10-31-research-architecture-closure-design.md)：记录统一入口的切换边界；其中版本和验收数值属于该阶段。

工程检查、方法/市场覆盖、真实建议有用性分开记录；六样本真实内容审查尚未全部通过。
本轮第一批已通过工程检查、分仓提交与安装验收，具体版本及范围见实施记录；未复验真实模型质量。
以下 V3 资料仅用于历史追溯，不再定义现行路由：

- [V3 稳定性验证与工作区状态收口](plans/2026-10-22-v3-stability-and-workspace-status.md)
- [股票与基金统一 V3](../personal-os/docs/plans/2026-10-18-investment-research-v3-design.md)
- [V3 研究有效性优化](../personal-os/docs/plans/2026-10-18-research-quality-design.md)
- [V3 引用校验定向修复](../personal-agent/docs/plans/2026-10-18-research-reference-repair.md)

以下为已实施基础设计及历史追溯入口：

1. [标的优先的投研信息架构设计](archive/plans/2026-08-23-target-centric-investment-information-architecture-design.md)
2. [研究卡标的目录迁移 Dry-run](archive/plans/2026-08-23-research-card-target-migration-dry-run.md)
3. [personal-agent 系统架构](../personal-agent/docs/architecture.md)
4. [Agent Runtime 与质量门禁](../personal-agent/docs/quality-gate-plan.md)
5. [投研数据层自动化闭环设计](archive/plans/2026-08-21-personal-assets-automated-investment-research-loop-design.md)
6. [架构边界收口设计与实施](archive/plans/2026-08-21-personal-system-architecture-boundary-hardening-design.md)

以上 1、2、5、6 项均已实施并归档，仅用于追溯；当前规范仍以第 1、4 小节为准。

## 归档文档

[历史文档归档](archive/README.md)：早期定位、迁移记录、已完成实施计划和旧设计只用于追溯，不属于当前规范。
