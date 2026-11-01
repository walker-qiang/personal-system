# 目标项目进度

本文档记录 personal-system 工作区（双机路径不同：`/Users/liqiang/code/personal-system` 与 `/Users/qiang.lilq/personal-system`）下长期目标项目的建设进度。

> 最近核实：2026-11-01（本机 `/Users/qiang.lilq/personal-system`）。
> 实施基线：OS master `291f326`、Agent master `97e7165`；当前交付代码：OS `7d8c288`、Agent `71dc52c`（内核 v28、建议协议 v6）。
> 核实范围：当前源码、Git 元数据、Go 测试/vet、16 组隔离架构验收、65 项建议协议回归、Agent 37 项定向测试与 Xcode Release 构建；已分仓提交并安装 App，完成零模型轻量 UI/读接口验收；未推送远端，未调用真实模型。
> [2026-10-22 验证记录](plans/2026-10-22-v3-stability-and-workspace-status.md)仅描述当时机器、版本及测试，不证明当前 master 或安装包状态。
> 本机状态不代表另一台电脑已同步，也不以本地 remote-tracking ref 证明远端已更新。
> 已核实但未处理的待办问题见 [已知问题清单](known-issues.md)。

这里的“目标项目”只包括长期维护对象。历史项目只作为迁移来源，不进入主进度表。

详细范围及证据见[第一批实施记录](plans/2026-11-01-research-readiness-and-runtime-consistency-design.md)。

## 状态口径

- `planned`：已确定方向，但目标目录或仓库尚未就位。
- `migrating`：正在从旧项目迁移能力或内容。
- `usable`：已有可用闭环，但仍有关键打磨项。
- `stable`：边界稳定，日常维护进入常规节奏。
- `archived`：不再主动建设，只保留记录。

## 长期目标项目

| 项目 | 目标定位 | 当前状态 | 已完成 | 未完成 | 下一步 |
| --- | --- | --- | --- | --- | --- |
| `personal-system` | 顶层 workspace / governance 仓，维护系统规则、规划、迁移台账和项目清单。 | `usable` | 子项目独立 Git、文档归档及问题台账已建立；本轮同步方法驱动研究路径、运行态保护规则和历史证据边界。 | 本轮第一批源码已提交并通过安装验收；治理材料随本次记录保存，真实建议质量仍单独跟进。 | 维护第一批实施记录和运行态保全说明，按授权安排后续交付。 |
| `personal-assets` | durable source of truth，保存 finance facts 和 broader personal assets。 | `stable` | 迁移及财富目录收口已完成；当前报告、客观原文与来源回执独立保存，保留价值不依赖旧研究协议。只读 Git 基线为 `70ff25d`。 | 本轮未重新核验私密内容、资产完整性或另一台机器同步状态，不沿用旧 HEAD 和 profile 缺口作为当前结论。 | 保持唯一事实源，本轮不迁移、清理或写入真实资产。 |
| `personal-os` | 投资快照、投研和个人助理工作台；统一产品/API 与 durable write 入口。 | `usable` | master 基线 `291f326`；已有 finance cache、受控写入、收益核算与历史、Agent Gateway；股票/基金共用方法驱动内核 v28、独立方法、资料/计算/预算/恢复及报告归档。旧执行退出，当前报告与客观资料索引分开。 | 方法/市场覆盖仍有限；六样本真实调用的内容审查未全部通过；本轮能力前置、统一配置与实际子进程兼容检查已通过工程及安装验收。组合核算仍为后续需求。 | 第一批已安装并核对版本；继续收敛期间、范围、反证和改变条件的语义问题，真实建议质量单独验收。 |
| `personal-agent` | 独立 Python Agent Runtime、chat/tool 服务和受控模型综合，Runtime Core 严格下层化。 | `usable` | master 基线 `97e7165`；Runtime journal、审批/恢复及受控 Vault API 已建立；聊天走 HTTP/SSE，新投研由 OS 调用 `matrix.investment.synthesis`，消费程序事实和建议 v6 契约，绑定授权请求；新增离线 inspect 与研究依赖预检，既有定向回归 37 项通过。 | 本轮工程改进及安装验收不代表六样本内容审查已通过；RAG 等可选能力未作完整回归。 | 保全原始回复、用量与恢复依据，复用既有回执完成明确授权范围内的检查。 |
| `personal-tools` | 长期复用工具仓；当前维护 `weixin-clip` 和 `workspace-git-delivery`。 | `active` | 当前 HEAD `db50105`，工作区干净；扩展 v0.5.0 和 Git delivery Skill 已有。历史进度记录另一台电脑已完成真实页面验收。 | 扩展 README 的真实验收日期和清单仍未补齐，与历史进度记录不一致；本轮未操作 Chrome，未重新核实本机目录授权或全局 Skill 安装。 | 经确认后补齐本机真实页面验收并统一记录；保持 Codex 全局 Skill 以符号链接指向源码。 |

## 迁移来源项目

这些项目不属于长期目标项目。它们只作为历史来源、参考实现或归档对象。

| 来源项目 | 当前作用 | 迁移去向 | 状态 |
| --- | --- | --- | --- |
| `obsidian-wiki` | 历史 Obsidian 工作流、知识内容和工具实践来源。 | 迁移已收口；后续仅作为历史只读参考。 | `reference-only` |
| `personal-finance` | finance backend、SQLite/cache、API、金额精度、灾备经验来源。 | 能力已迁入 `personal-os` 和 `personal-assets`。 | ✅ **已归档** |
| `personal-web` | finance UI 样式和交互参考；旧 admin / 管理页面行为参考。 | 必要 UI 经验已迁入 `personal-os/apps/mac`。 | ✅ **已归档** |
| `personal-agent`（历史旧路径） | 模型环境变量、chat streaming、tool trace、prompt/tool 经验来源。 | 独立 `personal-agent` 长期维护；旧 `personal-os/apps/agent` 已删除，仅保留 Git 历史和 archive 记录。 | 已完成边界纠正 |

## 维护规则

- 主进度表只列长期目标项目。
- 历史来源项目只能出现在“迁移来源项目”小节。
- 不用百分比表达进度，避免虚假精确。
- 每次完成一个关键里程碑时，同步更新本文档和 `workspace.yaml`。
- 每次核实系统状态时，把新发现且未处理的问题记入[已知问题清单](known-issues.md)，不要只写在本表里。
