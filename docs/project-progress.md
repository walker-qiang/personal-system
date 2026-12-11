# 目标项目进度

本文档记录 personal-system 工作区（双机路径不同：`/Users/liqiang/code/personal-system` 与 `/Users/qiang.lilq/personal-system`）下长期目标项目的建设进度。

> 最近核实：2026-12-11（本机 `/Users/qiang.lilq/personal-system`）。五个仓库工作区干净，与 `origin/master` 完全一致（`git ls-remote origin master` 逐个核对；核实时分枝头：顶层 `43f8249`、assets `c64c5e3`、OS `6453d60`、Agent `90c62fd`、tools `db50105`，之后仅追加文档提交）。源码基线：引擎 `research-method-driven-v40`、方法 `equity.company` v18、建议协议 `investment-advice-v6`、追加校验 `advice-validation-v9`。本机安装 App 0.1.0(1) 源码 `0fc40ee`，App 与内置 API 构建身份一致、`source_modified=false`，落后 OS 源码基线 3 个提交；代码基线不代表安装包已更新。
> 上一轮 v31 交付（OS `c904f93`、九项隔离 native UI smoke）记录见下方历史段落；11-30～12-01 的港股统一研究、指数 ETF、基金季报复盘等新链路已落地源码，其真实建议质量未单独验收，六样本 1/3/2 结论不自动外推。
> 第一批核实范围：当前源码、Git 元数据、Go 测试/vet、16 组隔离架构验收、65 项建议协议回归、Agent 37 项定向测试与 Xcode Release 构建；已分仓提交并安装 App，完成零模型轻量 UI/读接口验收；未推送远端，未调用真实模型。第二批结果另列于下方。
> [2026-10-22 验证记录](plans/2026-10-22-v3-stability-and-workspace-status.md)仅描述当时机器、版本及测试，不证明当前 master 或安装包状态。
> 本机状态不代表另一台电脑已同步，也不以本地 remote-tracking ref 证明远端已更新。
> 已核实但未处理的待办问题见 [已知问题清单](known-issues.md)。

这里的“目标项目”只包括长期维护对象。历史项目只作为迁移来源，不进入主进度表。

详细范围及证据见[第一批实施记录](plans/2026-11-01-research-readiness-and-runtime-consistency-design.md)。

第二批[研究语义一致性改进](plans/2026-11-01-research-semantic-consistency-design.md)源码及零模型工程验收已完成：
该批完成时引擎 v29，安装版本仍为 v28；冻结六样本基线，完善期间、范围、反证及未来条件约束。
Go test/vet、Core/API 构建、110 项建议验收（含六历史库共 118 项）、119 项基本面、16 组架构和
37 项 Agent 回归通过。未提交/推送/部署，不改公式/参数；真实输入尚缺当期合并现金金额，
不将合成回放或旧回复保护验收记为真实建议质量通过。

第三批[归档原文当期现金金额](plans/2026-11-02-archived-current-cashflow-design.md)源码与零模型工程验收已完成：
本地引擎 v30、建议 v6；美的/海螺取得同源合并累计金额，覆盖分别未成立/已成立；
格力/五粮液因币种证明缺口保持未知，招商银行及累计亏损的东航不适用。新合并利润键
与原估值输入独立，受检既有估值数值保持；Go test/vet、Core/API 构建、原文 77 项、
Advice 124 项（含历史保护 132 项）、基本面 119 项及六归档回放通过。不改公式/参数，
不新增 adapter/Schema、外部取数或真实模型调用；未提交部署，原六样本内容审查状态不变。

第四批[公共财报证据与季度现金流](plans/2026-11-02-common-financial-evidence-design.md)源码及统一零模型工程验收完成：
通用报表 reader、`current_cashflows` 季度来源及既有 GapDiagnosis 的统一非阻塞诊断
已接入；按布局、期间、单位、来源和行业组合验收，六样本只作回归，不加公司代码分支。
引擎 v31、`equity.company` 18、建议 v6、追加校验 v6；Go 1.19.13 test/vet/Core/API
构建、原文 192 项（当前定向141、组合96为交叉子集）、Native 67 项、Advice 132 项/
含历史140项、基本面119项、架构16组及六归档回放通过。五个已知原文金额和受检
桥接/估值数值保持，缺币种/现金及行业不适用状态保留；675个历史文件及集合保持。
真实资产HEAD/文件树/已跟踪diff保持，另发现未跟踪 `20-资料/文章/2026-11/` 并保留，
不宣称整个工作区状态一致。公式、参数、Schema与Go依赖未改，零模型、零公开取数、
零真实资产写入；未提交部署，实际联网与真实建议质量另行验证，内容审查1/3/2不变。

本轮[真实来源与隔离链路验证](plans/2026-11-02-financial-evidence-live-validation-design.md)复用 v31，未改产品源码：
两次curl验证16行真实响应，两样本最新期累计金额与归档原文一致；实际GoCLI两个样本
各两次来源请求均接收并归档，相同请求复跑不新增取数。成功真实HTTP共六次，
首轮沙箱DNS被拒未取得HTTP响应，不算接口故障。仅两个来源的prepare仍blocked，
不代表完整研究就绪。隔离核心10例通过（8合成、2真实raw嵌合成历史），无模型ledger。
实际隔离API、生产Swift decoder与报告组件离屏渲染通过；补源前后18个受检计算输出
及买入约束state/reason/fact-key保持，未扩大为全部估值验证。730历史文件集合/内容、
16已有未跟踪资产文件内容、真实资产与OS/Agent既有状态保持本轮起点，未执行App E2E。未调用真实
模型、未写真实资产、未改产品源码、未提交部署。下一步优先确认并建设准备失败typed诊断公共能力，
随后交付并独立验证真实建议质量；KI-22内容状态不变。

本批[准备失败结构化诊断](plans/2026-11-02-research-failure-diagnostics-design.md)本地实现与工程验收完成：
应用任务库typed失败快照、可选API字段和报告/股票/基金共用组件已接入，旧任务不回填、
不解析LastError、不打开core库回算。8组自包含验收（含Swift12兼容）、16组架构、
Go1.19.13全量test/vet/API构建及Xcode Debug build通过；未执行App E2E。
保持引擎v31、方法18、协议/校验v6及独立失败诊断v1，公式、共享Schema和计费恢复不变。
1127历史内容/集合、16已有未跟踪资产、5原有未跟踪engine源及其余原差异保护通过，
三张组件图已独立目视核对；未执行实际成功归档或真实dispatch失败，不能外推全量业务运行。
本批零公网/模型/Token/真实资产写入，无新增单元测试，未提交部署或迁移真实任务库，
安装仍v28。KI-24记本地fixed，真实建议内容1/3/2不变。

最新[v31本机交付](plans/2026-11-02-v31-local-delivery-design.md)完成：OS四提交
`6d3c3b1`、`edb2364`、`f1533d2`、`c904f93`，工作区干净；最终Release安装并严格
签名核对通过，App/API同clean `c904f93`，本机已含KI-24修复。实际CUA在安装包
隔离进程核对股票/基金列表、collecting/source-only/facts诊断、技术详情、旧报告
回读与版本身份，共九项通过；这是native UI smoke，不是全应用E2E或真实模型研究。
第三提交后8组回归通过，最终第四提交后Swift14种解码兼容及组件定向通过，没有
将后者记为再次全量8组。1221历史文件内容/集合及16已有未跟踪资产保持，夹具
研究请求/Agent dispatch为零、review rows原字节不变。停旧App时真实stack短暂
重启后已停止，观察启动日志无model/research marker，不宣称真实任务库未迁移。
验收App/API已关闭，未重开真实workspace；本轮零真实研究/模型/真实资产写入，
两仓未推送。Agent HEAD六包协议准备兼容，但完整增强提示验收仍依赖保留的dirty
Agent；未交付该提示变更，六样本内容1/3/2保持。

### 2026-11-24～12-01 研究链路扩展（源码落地，质量未单独验收）

v31 基线之后，OS 与 Agent 连续提交扩展了投研链路，当前源码基线 OS `6453d60`（`7bdebdb` + 2 个 docs 提交）、Agent `90c62fd`（`9262438` + 1 个 docs 提交），两仓工作区干净、与 `origin/master` 一致：

- A 股与港股统一研究：港股柜台身份、港元列报财务原文与发行人披露分项接入同一研究链路；
- 沪深/深市指数 ETF：跟踪身份与编制方核验，ETF 产品判断与建仓时机分开评估，共用交易复评；
- 股票行动证据组合：程序候选选择、分栏行动建议、事实/理由/复评引用分开核验，相反理由拦截与单题定向重答；
- 基金季报复评：复评结果保存并与研究关联，Today 提醒复评已归档季报的基金判断；
- 个人判断保存并回溯归档依据；新增 `/api/today/briefings`、`/api/today/judgment-reminders` 及来源端点。

本批为源码与工程链路扩展：未在本轮调用真实模型做完整建议质量验收，未重新核对本机安装包，未做全应用 E2E；KI-22 六样本内容审查状态不自动覆盖港股、ETF 与基金季报复盘新链路。

## 状态口径

- `planned`：已确定方向，但目标目录或仓库尚未就位。
- `migrating`：正在从旧项目迁移能力或内容。
- `usable`：已有可用闭环，但仍有关键打磨项。
- `stable`：边界稳定，日常维护进入常规节奏。
- `archived`：不再主动建设，只保留记录。

## 长期目标项目

| 项目 | 目标定位 | 当前状态 | 已完成 | 未完成 | 下一步 |
| --- | --- | --- | --- | --- | --- |
| `personal-system` | 顶层 workspace / governance 仓，维护系统规则、规划、迁移台账和项目清单。 | `usable` | 已记录 2026-12-11 实测基线（五仓与 `origin/master` 一致、源码基线 OS `6453d60`、Agent `90c62fd`）与 11-24～12-01 研究链路扩展；v31 交付与九项隔离 UI 记录保留在历史段落。 | 真实建议质量仍单独验收；本机安装包源码落后 OS 源码基线 3 个提交。 | 维护交付记录，按明确范围独立验证真实建议质量。 |
| `personal-assets` | durable source of truth，保存 finance facts 和 broader personal assets。 | `stable` | 迁移及财富目录收口已完成；当前报告、客观原文与来源回执独立保存，保留价值不依赖旧研究协议。当前 HEAD `c64c5e3`，与 `origin/master` 一致；2026-11 四篇剪藏文章配图与外观偏好已分两笔提交并推送。 | 未重新核验私密内容、资产完整性或另一台机器同步状态。 | 保持唯一事实源，继续日常知识整理。 |
| `personal-os` | 投资快照、投研和个人助理工作台；统一产品/API 与 durable write 入口。 | `usable` | 源码基线 `6453d60`（其上仅本文档同步提交），引擎 v40、方法 18、建议 v6、校验 v9；A 股/港股统一研究、指数 ETF、基金季报复盘与个人判断回溯已落地源码；与 `origin/master` 一致。本机安装包源码 `0fc40ee`，App/API 构建身份一致。 | 新链路真实建议内容未单独验收，六样本 1/3/2 不外推；安装包落后源码基线 3 个提交，未做全应用 E2E（App 安装于 2026-12-01 10:34）。 | 独立验证真实建议质量，维持原模型/计费与运行态保护边界。 |
| `personal-agent` | 独立 Python Agent Runtime、chat/tool 服务和受控模型综合，Runtime Core 严格下层化。 | `usable` | 源码基线 `90c62fd`（其上仅本文档同步提交），工作区干净、与 `origin/master` 一致；港股柜台口径、发行人披露绑定、ETF 分栏判断与结构化行动选择已接入；既有授权和费用边界保持。 | RAG 等可选能力未完整回归；新链路真实建议质量待验收。 | 保全原始回复与用量，后续明确 Agent 交付范围及真实建议质量验收。 |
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
