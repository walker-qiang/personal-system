# 准备失败的结构化诊断快照

## 已批准范围与实施状态

用户已批准上一轮文末方案，在 `personal-os` 和顶层治理仓当前 `master` 实施。
本批建设公共能力：直接保存准备失败当次已经取得的 typed Gap/Attempt，并通过
可选 API 字段让股票、基金失败任务复用报告诊断组件。不按标的添加业务特判。

本批本地源码与工程验收已完成，KI-24 记为 fixed，仅代表本地源码修复，尚未提交
部署，已安装版本仍为 v28。最终保护及三张组件截图目视核对已完成。引擎继续
`research-method-driven-v31`、`equity.company` 18、建议协议 v6、追加校验 v6。
这次不改变推理行为、金融公式或参数，不扩共享 Schema，不需要升级内核版本。
本批不公开取数、不调用真实模型、不写入真实资产，不新增单元测试，不提交或部署，
不安装或重启真实应用。验证只使用隔离数据库、资产夹具和现有验收入口。

前置记录：

- [真实来源与隔离链路验证](2026-11-02-financial-evidence-live-validation-design.md)：来源、隔离核心、API/Swift 和组件验证已完成；文末方案属于该阶段的待确认状态。
- [公共财报证据与季度现金流](2026-11-02-common-financial-evidence-design.md)：程序 GapDiagnosis、来源适用性和非阻塞约束。
- [运行态数据保全与恢复](../runtime-data-lifecycle.md)：原始请求、模型回复、授权、计费用量和历史保护。

## 当前问题与结果边界

实施前，`research_core.go` 把 `prepared.Gaps`、来源失败或 `facts.Gaps` 串入
`LastError`。报告已经能展示 GapDiagnosis，但准备失败任务主要显示错误文本与
技术详情。用户难以直接区分缺金额、口径冲突、来源限制或方法不适用。

结构化诊断只解释当次失败，不是投资建议，也不能把未保存结论显示成已归档报告。
保留资料缺口不表示经营恶化、现金不足或盈利真实性受损。本批不解析历史错误，
不打开历史 core checkpoint 回算，不恢复准备过程或重发模型。

## API 内部数据与持久化

新增可选字段 `failure_diagnostics`，值包含：

- `version`：`research-failure-diagnostics-v1`。
- `phase`：`core_collecting` 或 `core_facts`，分别对应准备未完成和已冻结事实阻塞。
- `gaps`：沿用既有 `core.Gap` / GapDiagnosis。
- `source_failures`：requirement_id、stage、reason_code、message，以及可选 url。

这是应用内部任务响应，不修改共享投研 Schema。诊断直接从当前执行的 typed 对象
构造，保存必要原因，不复制完整上下文、授权或模型内容；`LastError` 原文继续保留
供技术详情使用。context/result/outcome 保持各自原有绑定语义。
诊断采用 API 内部最小结构检查，不调用未在共享 contract registry 注册的
`core.Validate("Gap")`，也不为应用展示扩充共享 Schema。

任务数据库按现有 additive migration 增加
`failure_diagnostics_json TEXT NOT NULL DEFAULT ''`。新失败的状态、错误和诊断
必须在同一个 UPDATE 中落盘，不先保存诊断再另存失败状态。新失败没有 typed
诊断时写空值，不能沿用旧失败的快照。

## 生命周期与降级

1. 进入 active/running 时，内存和数据库同时清除旧诊断；独立领取 SQL 的 SELECT
   列必须与 `scanReviewRun` 更新一致，不能只改 `reviewColumns`。
2. `core_collecting` / `core_facts` 的两类失败绑定当次诊断，并与状态/错误原子保存。
3. 成功完成时清除诊断；普通错误、服务重启恢复或取消路径不能带出过期快照。
4. 可选 JSON 为空、null、损坏、未知版本或不受支持阶段时降级为无诊断，保持原
   失败详情，不让整个 GET/list 因可选字段失败。SQL/必需字段错误仍正常报告。
5. 旧任务不 backfill、不重新解析 LastError；历史失败仍按原文本展示，新字段缺失
   的旧客户端/响应继续兼容。

`ReviewRun.MarshalJSON` 现有“没有 research_path 则不公开 Outcome”规则继续有效。
它不能连带隐藏合法准备失败诊断，也不能让非失败状态显示旧失败诊断。

内部错误包装必须保留 `Unwrap`，继续支持既有 `researchPersistenceError` 与保存
错误分类。诊断不得扩大自动重试范围：未知模型结果、可能已计费调用和原始响应
仍由既有 ledger 管理；只有已核实的归档保存可按原规则恢复。GET/list 只读任务
数据库，不打开 core 库，不发起网络请求，不产生模型、取数或资产写入。

## 文件与并行职责

- 新增 `personal-os/apps/api/research_failure_diagnostics.go`：API 内部类型、构造、
  内部错误包装及读取降级。
- `personal-os/apps/api/research_core.go`：两处 typed 失败出口与成功清理。
- `personal-os/apps/api/review_scheduler.go`：新增列迁移、查询/scan、领取、失败原子
  保存和生命周期清理；保持原恢复与费用边界。
- `personal-os/apps/mac/Sources/JinDouYunMac/Models.swift`：可选诊断解码与报告/任务
  共用类型，兼容现有 Codable 声明。
- 新增 `personal-os/apps/mac/Sources/JinDouYunMac/ResearchGapDiagnosticsView.swift`：
  共用原因、来源与动作说明组件。
- `personal-os/apps/mac/Sources/JinDouYunMac/CoreResearchReportView.swift`、
  `Views.swift`：报告、股票失败区、基金失败详情复用组件，保留技术详情与既有
  报告日期说明。动作文字不自动执行取数，“重新研究”继续经过原确认流程。
- `personal-os/tools/acceptance/research_core_app.py`：扩展现有隔离验收，不新增
  单元测试，不通过真实模型制造失败。
- 顶层设计、README、文档索引、进度、KI-24 和 `workspace.yaml`：记录实际实施及
  验收范围；上一轮和前四批结果保留原阶段事实。

后端、Swift、既有验收和治理记录分别并行负责，共享文件由其负责人顺序修改。

## 验收计划

以下为已批准的验收范围；最终统一源码的实际结果见文末补记：

1. 无新增列的旧任务库可迁移，原 context/result/outcome 和 LastError 不变；
   旧失败不产生诊断，不打开旧 core checkpoint。
2. 两类 typed 失败均经实际失败入口持久化，由 GET/list 回读；结构化 gap、动作、
   来源原因保留，原始错误与诊断同步。
3. 无 typed 的新失败、再次 active、成功、重启恢复和取消路径不显示旧快照。
4. 空/null/损坏/未知版本或阶段可选字段降级，合法旧响应继续解码；必需读取错误
   不被可选字段降级吞掉。
5. 原未知模型/计费结果不变，准备失败不新增自动重试；归档保存恢复保持原路径。
6. 股票、基金失败展示与报告组件共用；生产 Swift 模型解码、必要组件渲染及 Xcode
   构建通过。完整 App UI E2E 仅在明确授权时运行，本批不默认执行。
7. Go 1.19.13 现有测试、静态检查、API 构建及受影响协议回归按最终改动运行；
   不能用上一轮计数代替本轮验收。
8. 原有历史文件内容/集合、真实资产及 Agent 差异与本批基线逐项核对，公开请求、
   模型调用和真实资产写入为零；实际保护范围与结果见文末记录。

## 验收与交付补记

2026-11-02 已完成本地实现与工程验收。源码保持引擎 v31、股票方法18、建议协议v6、
追加校验v6，新增应用内部诊断身份 `research-failure-diagnostics-v1`。
后端独立审阅未发现阻断问题。KI-24 已在本地修复，未提交部署，安装仍为v28；
KI-22 的内容审查仍一份通过、三份附条件、两份不通过，本批不改变真实建议质量结论。

最终证据见[本批总清单](../../personal-os/var/research-core/research-failure-diagnostics-20261102T043048226109Z/summary.json)，
包含定向/架构/Swift验收、截图、atomic回滚、Xcode日志、保护核对和9个源码摘要。

### 最终行为与定向验收

两处生产失败出口直接构造 typed 快照，状态、原错误与诊断在同一次 UPDATE 保存。
领取/active、成功及无typed的新失败清旧快照，重启恢复和legacy取消路径不带出旧原因。
空值、损坏或不支持的可选诊断降级为原失败详情；GET/list只读任务库，不读取core库。
错误包装保留Unwrap，原模型未知结果、计费保护与仅归档恢复规则不变。

自包含typed失败诊断验收8组通过，见
[定向验收摘要](../../personal-os/var/research-core/failure-diagnostics-acceptance-20261102T042906237946Z/summary.json)。
该入口无需外部helper，使用明确的Go 1.19.13、`-overlay`、`GOPROXY=off`、
`-mod=readonly`，复用既有验收脚本，不新增 `_test.go` 或单元测试。

- 旧任务库新增列迁移不回填诊断，不改变原context/result/outcome及错误。
- 使用实际production builders与fail验证typed失败持久化，以及无typed失败清旧。
- 注入拒绝UPDATE，确认原status/error/diagnostic同时保留，验证失败保存的原子性。
- 实际claimNext扫描新增列并清理快照，不执行领取后的任务。
- 重启后实际GET/list回读typed失败，旧/null/空/未知/损坏快照安全降级。
- GET/list不改变core checkpoint、受保护ledger、资产或模型/Agent状态。
- 生产Swift decoder覆盖12种兼容情况，包括active/succeeded忽略旧诊断，损坏的
  可选字段不会使整条任务解码失败。
- 生产共享组件对collecting、facts、source-only三类夹具生成离屏PNG，根代理已
  独立目视核对正常。主视图显示可读原因和下一步，source-only URL及技术marker
  折叠于技术详情；不计为实际App UI E2E。

图像见[资料准备失败](../../personal-os/var/research-core/failure-diagnostics-acceptance-20261102T042906237946Z/typed-collecting.png)、
[事实口径失败](../../personal-os/var/research-core/failure-diagnostics-acceptance-20261102T042906237946Z/typed-facts.png)、
[仅来源失败](../../personal-os/var/research-core/failure-diagnostics-acceptance-20261102T042906237946Z/typed-source-only.png)。

这些是同一自包含入口的8组验收，Swift12种情况属于其中一组，不累计为20组。
失败持久化采用定向注入生产builder/fail，不通过真实网络或模型制造失败。
这8组没有执行实际成功归档路径；成功清理依据为代码审阅、现有Go测试和非failed
字段隐藏检查。不能把它们记为所有成功研究、真实dispatch失败或完整业务运行均已
通过。完整App UI E2E和真实失败dispatch本批均未执行。

### 工程检查与构建

- Go 1.19.13 `go test ./...`、`go vet ./...`、API构建通过。
- 既有architecture-only验收16组通过，产物目录为
  [本批架构验收](../../personal-os/var/research-core/architecture-acceptance-20261102T042620882349Z/)。
- Xcode Debug构建通过：scheme `JinDouYunMacUITests` 仅执行build，未test、未launch，
  没有签名或安装应用。首轮受沙箱macro权限限制，获准重跑后构建成功；日志为
  `/tmp/personal-os-failure-diagnostics-build.log`。

### 保护与交付限制

本批公开请求、真实模型调用、Token及真实资产写入均为零。共享Schema、公式、
参数与core推理语义不变；未新增单元测试、未执行完整App UI E2E、未提交或部署。
新增reviewDB列只在隔离旧库验证迁移，真实运行任务库未迁移、真实App未重启。
因此不能把本地修复记为当前安装版本已经可见。

最终保护核对通过：1127个历史文件的内容和文件集合、16个已有未跟踪资产文件的
内容、5个原有未跟踪engine源文件均保持；所有非本轮OS已跟踪差异、Agent差异/
status、真实资产差异/status及各仓HEAD/`master`与本批基线一致。
共享Schema、`go.mod`、`go.sum`、金融计算和参数保持。新增运行记录与本轮源码/
治理文档属于明确实施范围，没有把它们混入原历史文件或原有差异的保护结论。
