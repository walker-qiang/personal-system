# 财报证据真实来源与隔离链路验证

## 确认范围与当前状态

用户已确认本轮第 1 项真实公开来源验证、第 2 项隔离链路验证，目标仓库为
`personal-os` 和顶层治理仓当前 `master`。本轮复用第四批源码，版本保持引擎
`research-method-driven-v31`、`equity.company` 18、建议 v6、追加校验 v6。

本轮没有产品源码修复，不改变版本、共享 Schema、金融公式或参数。授权允许少量
公开取数，未调用真实模型、未写入真实资产，未提交或部署，已安装版本仍为 v28。
真实来源、隔离核心、实际 API/Swift decoder、生产 View 离屏渲染及最终保护核对
已完成；实际 App UI E2E 未执行。
文末准备失败诊断为下一步方案，尚未实施，等待确认。

本轮 source、Go、核心10例、API、Swift 与保护报告及摘要均保存至
[本轮汇总归档](../../personal-os/var/research-core/financial-evidence-live-validation-20261102T040815057707Z/summary.json)，
各项结果附独立文件摘要，原始四批记录保持各自阶段事实。

前置设计与历史事实：

- [第四批公共财报证据与季度现金流](2026-11-02-common-financial-evidence-design.md)：v31 源码及零模型工程验收记录。
- [第三批归档原文当期金额](2026-11-02-archived-current-cashflow-design.md)：同原文金额与六归档样本基线。
- [运行态数据保全与恢复](../runtime-data-lifecycle.md)：历史库、回复、授权与用量保全边界。

## 真实公开来源验证

### 直接 HTTP 回执与原文语义核对

两个样本的季度现金流端点各完成一次 curl HTTP 请求，共两次成功请求、16 行真实
返回。核对主体、市场、CNY、标准季度/年度末日、report type、披露/更新时间、
空值与数值类型，保留响应原始字节和摘要，不经浮点转换后重建回执。

两个样本最新期间均为 2026 年 1—9 月。复用已经归档的发行人原文，独立核对
合并现金流量表的年初累计列和单位：

- 美的：原文人民币千元 `40,187,380`，归一化为 `40,187,380,000 CNY`。
- 海螺：原文人民币元 `7,660,676,177`，归一化为 `7,660,676,177 CNY`。

两者均与真实返回的 `NETCASH_OPERATE` 一致，不能改读为 7—9 月单季、公司单体
或归母可分配现金。其余历史行按原生累计报表契约检查字段，未另行下载每一期原文，
因此不能宣称 16 行均经过逐份发行人原文对账。

证据见[真实 HTTP 与原文语义核对摘要](../../personal-os/var/research-core/public-current-cashflow-validation-20261102T035820536328Z/validation-summary.json)。

### 实际 Go CLI 接入、归档与复跑

两个样本各通过实际 Go CLI、HTTPFetcher 和现有 adapter 执行两次请求：财务指标
来源一次、季度现金流来源一次，共四次成功请求。来源均被接收，原始响应与来源
依据写入新的隔离运行库；随后使用相同请求复跑，复用已有回执，不增加请求次数。

这里只提供两个来源，缺少完整研究需要的其他证据，prepare 的 `blocked` 是预期
范围边界，不是季度接口故障，也不表示完整研究已经就绪。本轮输入身份由操作者
明确给定，不包含自动元数据发现的端到端验收。

证据见[实际 Go CLI 两样本摘要](../../personal-os/var/research-core/public-current-cashflow-core-20261102T040130173944Z/summary.json)。

本轮成功真实 HTTP 请求共六次：curl 两次、Go CLI 四次。首轮另有沙箱 DNS 被拒，
没有取得 HTTP 响应，不计为接口错误或成功请求，不混入来源稳定性统计。两只非银行
SH/SZ 股票的当前结果，不能推广为全部股票及未来端点永久兼容。

## 隔离核心与 API/Swift 验证

隔离核心链路 10 例已通过：8 例合成场景、2 例将真实原始回执嵌入合成历史的场景。
后两例保留真实公开响应字节，但其历史组合为夹具，不代表用户真实研究或完整实盘
上下文。全部无真实模型调用，没有新增模型 ledger。

缺现金场景在六次取数后保持 `unknown` / `retrieve`；补充来源后为七次取数，
覆盖关系变为 `established`。回执落盘后中断再恢复，次数仍为七，fetch ledger
一致；预算为六时不超额，保留未知及缺口，不以模型或占位金额补齐。

来源冲突场景停在六次取数，动作保持 `resolve_basis`，不以新来源覆盖冲突。
银行及非正归母利润保持 `not_applicable`，不触发现金补源；单次临时 transport
恢复场景为八次取数，遵守既有有限恢复与共享预算。

两例真实 raw 混合场景的 `amount_pair=provider_amount_pair` 保持；与原文金额
交叉核对不把提供方观察升级为独立核验，也不把合成历史改记为真实研究。
补源前后另核对了 18 个既有计算输出，以及买入约束的 state、reason 和 fact-key
绑定，受检值全部保持；该范围不外推为所有估值均已验证。

实际隔离 API 回环运行已获准，未启动 Agent 或模型。两份离线报告夹具通过真实
`GET /api/investment/research/core/state` 返回，由生产 `Models.swift` 编译解码，
`retrieve` / `resolve_basis` 两种诊断动作、messages 及 evidence_refs 均保持。
夹具资产 HEAD 与工作区未变。这是实际 HTTP 与生产解码模型验证，不等于 App UI
E2E 或真实模型研究通过。

另按现有失败形态构造一条 synthetic run，实际 GET 确认当前没有 typed 诊断字段；
这条记录不是一次真实 dispatch 失败的证据。静态代码核对表明实际 fail 链路同样
把资料缺口写入 `LastError`，失败视图没有共用报告诊断组件，见
[KI-24](../known-issues.md)。

生产 `CoreResearchReportView` 的两份离屏图已生成并独立目视检查：“本轮分析的
限制”中分别显示缺现金/来源冲突的原因、1 份相关原始资料及对应动作文字。
图片均为 1000×1200，未见截断。该项验证已有报告组件的渲染，不等于准备失败
视图已修复，也不替代实际 App E2E；本轮 App E2E 未执行。

图像见[缺现金诊断](../../personal-os/var/research-core/isolated-cashflow-journey-20261102T040246649207Z/missing-gap-render.png)、
[来源冲突诊断](../../personal-os/var/research-core/isolated-cashflow-journey-20261102T040246649207Z/conflict-gap-render.png)。

证据见[隔离 API 摘要](../../personal-os/var/research-core/isolated-cashflow-journey-20261102T040246649207Z/api-summary.json)、
[生产 Swift 模型解码结果](../../personal-os/var/research-core/isolated-cashflow-journey-20261102T040246649207Z/swift-model-decode.json)。

## 历史、资产与交付边界

最终保护比对已通过：730 个受保护历史文件的内容及文件集合一致，16 个已有未跟踪
资产文件的内容一致；真实资产 HEAD、status 与 tracked diff 均与本轮起点一致。
OS/Agent 源码 tracked diff、status 及各仓 HEAD/`master` 分支保持本轮基线。
这次基线已包含此前发现的未跟踪资料，不把它们删除或视为本轮新增写入。

原始历史库没有作为 CLI 工作库打开；验证使用新隔离运行库和夹具，不覆盖原报告、
冻结上下文、回复、授权及用量。本轮仅更新顶层治理文档，没有产品源码变更。

本轮没有模型或真实资产写入，未提交、部署或安装。此前四批验收保留各自阶段与
范围；本轮真实来源接入结果只补充来源证据，不改变六样本独立内容审查的一份通过、
三份附条件、两份不通过，KI-22 继续 open。

## 下一步方案：准备失败的 typed 诊断快照（尚未实施，待确认）

当前准备失败会把 Gap/来源失败串进 `LastError`；报告可展示 GapDiagnosis，失败
任务主要显示错误文本和技术详情。建议在新失败发生时，直接保存已有 typed
Gap/Attempt 的快照，让股票和基金任务复用报告诊断组件。该方案优先于按需读取
历史 checkpoint，避免历史版本、来源绑定和 SQLite sidecar 的额外复杂度。

### 文件与职责

1. 建议新增 `personal-os/apps/api/research_failure_diagnostics.go`：定义 API 内部
   可选诊断版本、失败阶段、既有 `core.Gap` 及来源失败列表；直接从执行中的对象
   构造，不解析 `LastError`，不复制整份上下文、授权或模型内容。
2. 修改 `personal-os/apps/api/research_core.go`：在资料准备未就绪、事实 readiness
   被阻塞两处，绑定当次 typed 诊断；内部错误保留原分类和解包语义。
3. 修改 `personal-os/apps/api/review_scheduler.go`：按既有 additive migration
   增加 `failure_diagnostics_json TEXT NOT NULL DEFAULT ''`，在同一次失败 UPDATE
   中保存状态、原错误与诊断，读取时返回可选 `failure_diagnostics`。
   不占用 context/result/outcome 的既有语义，不改共享 Schema。
4. 修改 `personal-os/apps/mac/Sources/JinDouYunMac/Models.swift`：增加可选字段，
   提取可复用 Gap/Diagnosis 展示类型，保持 `InvestmentReviewRun` 的 Codable
   兼容，旧响应缺字段或为 null 时继续解码。
5. 建议新增 `personal-os/apps/mac/Sources/JinDouYunMac/ResearchGapDiagnosticsView.swift`：
   抽取报告已有原因及动作说明，供报告和失败任务复用。
6. 修改 `personal-os/apps/mac/Sources/JinDouYunMac/CoreResearchReportView.swift`、
   `Views.swift`：失败区展示结构化原因与下一步说明，原始错误保留在技术详情；
   已有报告继续明确属于上次研究。
7. 扩展既有 `personal-os/tools/acceptance/research_core_app.py`，验证隔离数据库
   的新增列迁移、失败快照、重启回读、API 兼容和 Swift decoder；按改动执行
   Go 检查及 Xcode 构建，不新增单元测试。

### 权限与历史兼容

新字段只记录新发生的失败，旧任务保持空值，不 backfill、不解析历史错误，也不
重新运行旧准备或模型。GET/list 沿用现有读取权限，只读任务数据库，不打开 core
checkpoint；新的诊断不能让未保存结论伪装成已归档研究结果。

可选诊断缺失、不支持或损坏时回退原失败详情，不阻断整个任务列表。没有 typed
诊断的新失败不能沿用上次失败的快照。动作说明是信息展示，不自动抓取资料；
“重新研究”仍走既有用户确认与授权，不重放模型、不改变自动重试或计费规则。

上述新增列、产品代码和界面组件均尚未实施。本轮只完成验证与方案设计；后续应先
确认该公共能力的实施范围，再交付代码并分别验证真实建议质量。
