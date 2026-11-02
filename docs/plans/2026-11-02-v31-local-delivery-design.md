# v31 本机交付与隔离界面验收

## 已批准范围与当前状态

用户已批准核对待交付范围与依赖，在 `personal-os` 和顶层治理仓当前 `master`
提交已验收改动，不推送；随后安装本机新版，并用隔离夹具进行实际界面验收。
本轮交付范围不包含 `personal-agent`、`personal-assets` 或 `personal-tools` 提交。

OS已完成下述四个提交且工作区干净，最终Release已安装至`/Applications/筋斗云.app`，
实际安装包隔离UI smoke九项通过。顶层治理材料随本次单独提交保存，两仓均不推送。
应用源码仍为引擎 `research-method-driven-v31`、股票方法18、建议协议v6、追加
校验v6，应用内部失败诊断身份为 `research-failure-diagnostics-v1`。

本轮不运行真实研究、不调用真实模型、不写入真实资产，不推送远端。不通过扩大
模型预算或重放旧回复完成验收。实际界面验收仅连接临时Fixture API、SQLite及资产
夹具；缺少专用API地址时失败关闭，不能退回正常运行API。

最终证据见[本轮交付总清单](../../personal-os/var/research-core/v31-local-delivery-20261102T063841098978Z/summary.json)，
包含提交、安装、签名、实际界面、Agent HEAD兼容、回归、保护及旧App回退副本。

既有验收记录保留其各自阶段事实，不将此前“未提交”“未部署”回填为已经交付：

- [研究语义一致性](2026-11-01-research-semantic-consistency-design.md)。
- [归档原文当期金额](2026-11-02-archived-current-cashflow-design.md)。
- [公共财报证据与季度现金流](2026-11-02-common-financial-evidence-design.md)。
- [真实来源与隔离链路验证](2026-11-02-financial-evidence-live-validation-design.md)。
- [准备失败结构化诊断](2026-11-02-research-failure-diagnostics-design.md)。

## 分仓提交与实际范围

### OS 第一提交：公共证据与语义能力

已提交`6d3c3b1 feat(research): unify current financial evidence and advice semantics`，
集中22个文件：`internal/researchengine`的事实、关系、对账、语义校验、原文
读取、季度来源、输入规划与缺口诊断，以及现有Advice/Disclosure/Native/基本面
验收脚本。新文件包括：

- `personal-os/internal/researchengine/advice_cashflow_gaps.go`
- `personal-os/internal/researchengine/advice_semantic_validation.go`
- `personal-os/internal/researchengine/advice_semantics.go`
- `personal-os/internal/researchengine/issuer_cashflow_facts.go`
- `personal-os/internal/researchengine/native_current_cashflow.go`

该提交对应v31公共能力，保留年度估值输入与当期现金输入边界、同源整对选择、
非阻塞缺口及旧回复保护，不扩共享Schema、不改公式或参数。

### OS 第二提交：准备失败API与界面

已提交`edb2364 feat(research): persist and present structured failure diagnostics`，
集中9个文件：`apps/api/research_core.go`、`review_scheduler.go`、新增
`research_failure_diagnostics.go`；macOS的`Models.swift`、`Views.swift`、
`CoreResearchReportView.swift`、新增`ResearchGapDiagnosticsView.swift`及Xcode
工程注册；现有`tools/acceptance/research_core_app.py`。

该提交在第一提交之上保存typed失败快照，增加应用任务库additive列和可选API字段，
让报告、股票及基金失败区域复用组件。自动重试、未知模型结果与仅归档恢复边界不变。

### OS 第三提交：失败摘要的展示修正

交付核对时补充`f1533d2 fix(research): keep technical facts errors out of failure summaries`，
涉及`Models.swift`和既有`research_core_app.py`验收断言，避免事实核验失败的主界面
摘要显示整段技术JSON；原始error保留在技术详情。该修正不改后端失败绑定、协议、
模型或计费行为。

修正后自包含验收8组、Swift兼容13种情况通过，见
[交付修正验收摘要](../../personal-os/var/research-core/failure-diagnostics-acceptance-20261102T060845985987Z/summary.json)。
这是该修正后的定向/解码及离屏组件验证；最终App界面结果在下方另记。

### OS 第四提交：股票与基金列表摘要

实际App验收发现，股票主列表仍直接使用`automaticReviewErrors`中的长技术JSON，
因此补充`c904f9352174aad456e5339d26b076cea97a7f26
fix(research): summarize stock and fund failure rows`。
改动仅涉及`Models.swift`、`Views.swift`和既有验收：股票/基金列表共用最新任务的
`failureMessage`，未知技术串回退短摘要，并兼容无code的legacy facts错误前缀。
原始错误与来源URL仍保留在技术详情。

最终Swift解码兼容14种情况及组件定向验证通过，见
[列表摘要修正验证](../../personal-os/var/research-core/delivery-ui-summary-20261102T062800883346Z/summary.json)。
Go代码未因该列表修正改变；没有在14种验证后再次重跑完整8组验收，8组结果仍为
上一提交后的`060845985987Z`记录，不把两次验收混为同一次运行。

### 顶层治理提交

顶层单独提交本轮累计的设计、索引、进度、已知问题与`workspace.yaml`，并附实际
交付记录。只提交明确的治理材料；运行数据库、回执、日志、临时快照、应用二进制、
`.env`及未跟踪资产资料不进入提交。暂存和最终diff逐仓核对，不混入其他独立仓库。

## Agent依赖核查与交付限制

`personal-agent`当前HEAD为`71dc52cd936090a47f298d010328f25b88fd7e50`，两项既有
未提交改动为`src/matrix/investment/advice.py`、`docs/investment-research-core.md`。
本轮保留这两项改动，既不修改、暂存或提交，也不为安装回退它们。

源码差异表明，这两项改动是定性阅读约束与说明：新增READING_PROMPT、提示中的
`reading_context`、动态输出schema的描述文字。它们没有改变advice版本、摘要绑定、
`from_packet`校验、授权、执行接口或模型预算。OS运行预检核对core/advice协议摘要及
编码版本，不以Agent Git SHA判定协议兼容。因此它们不是v31协议及失败诊断的硬依赖。

但OS的`tools/acceptance/research_advice.py`已明确检查`reading_context`及六类增强
阅读提示。当前完整Advice验收依赖上述Agent工作区状态；不能声称OS/root两仓提交
能够在干净Agent HEAD上独立复现完整132项跨仓验收，也不能把未提交提示强化记为
本轮已交付的Agent版本。根代理的提交说明和最终交付记录须保留这一限制，不删除
相关验收断言来隐藏依赖。

### 独立HEAD兼容验证

使用`git archive HEAD`将Agent已提交源码解包到全新临时目录，使用现有venv Python、
干净cwd及仅指向该快照的PYTHONPATH，执行无模型的`inspect`、`from_packet`、
`model_request`和`output_schema`。导入的matrix/advice/preparation/synthesis模块
路径均确认来自HEAD快照，advice源码SHA-256为
`f41d0f77477d1884c1abc014fc74072058c6f4b6598ab66a3dc937a19a307dc4`。

结果：inspect通过；六个现有v31事实包均可验证并构造提示与输出schema；未调用
execute、模型或公网，Agent HEAD/分支/status/diff保持。快照确实没有增强
`reading_context`，所以该结果只证明协议与提示准备兼容，不证明增强阅读约束或
真实模型质量。首轮路径断言遇到`/var`与`/private/var`的规范化差异，规范化后复验
通过，没有协议或源文件变更。

该独立结果及模块路径、源码摘要已保存至
[Agent HEAD兼容记录](../../personal-os/var/research-core/v31-local-delivery-20261102T063841098978Z/agent_head_compat.json)。

## 安装与实际界面验收

最终从clean `c904f9352174aad456e5339d26b076cea97a7f26`构建Release并安装，
App的SourceModified为false，App与隔离API构建revision一致，内核v31、建议协议v6。
主可执行文件SHA-256为
`4af7ccfffeeaedb052a1ab7eb641a5bf03a8f87d9c47f23bee979cd446dc78c7`，
严格签名校验通过，见[安装身份与签名记录](../../personal-os/var/research-core/v31-local-delivery-20261102T063841098978Z/installed.json)。
安装动作不等于真实模型研究已验证，也没有清理旧运行态。

实际安装包通过Computer Use的native控件/辅助功能文本与支持信息截图进行验收，
连接隔离Fixture API，显式使用`PERSONAL_OS_UI_TEST_MODE=1`和
`PERSONAL_OS_UI_TEST_API_URL`，SQLite和资产目录均为临时夹具；不执行真实研究、
模型调用或真实资产写入。核对股票/基金失败视图的原因、下一步、来源失败与技术
详情与旧报告。最终九项smoke均通过，见
[实际安装包UI记录](../../personal-os/var/research-core/v31-local-delivery-20261102T063841098978Z/ui.json)：

- 股票collecting失败的可读原因、下一步与旧报告标识可见，展开后原技术详情保留。
- 旧报告历史可选择，回读原报告正文并明确属于上次研究。
- 股票列表使用短摘要，无技术JSON。
- source-only主文字显示可读原因，技术marker和URL不出现在正文；展开详情后均保留。
- 基金列表及facts页头均使用短摘要，typed冲突原因和旧报告标识可见。
- 支持信息的App/API revision、engine与advice身份一致。

上述项目按归档中的九个case记录，未点击研究、确认或模型测试按钮；没有执行真实
provider/model研究、整应用回归或付费综合。该验收是隔离native UI smoke，不是
完整应用UI E2E，也不把此前离屏图片计为实际安装包交互证据。

保留安装与界面测试前后的真实资产HEAD/status/文件树和原有未跟踪资料，以及
原历史运行文件集合与摘要；Agent两项既有差异保持，不开启未授权研究或模型探针。
退出隔离测试时只停止本轮夹具进程，真实任务库是否迁移、正常服务是否启动等
行为按实际记录，不因安装推定已经发生。

### 旧App备份与停机操作备注

旧`/Applications/筋斗云.app`已逐文件备份至
`/private/tmp/personal-system-v31-app-backup-20261102T060905521898Z/筋斗云.app`，
备份核对通过，源码revision为`7d8c288d53cb45df8a8f0b2c73a03af55d049b66`。
旧主可执行文件`Contents/MacOS/JinDouYun`的SHA-256为
`a639711c2ee54d051f3f45b45547233f8d1e0d48ef200c833dd3ef03c187eaa2`。

通过Computer Use关闭旧App后，读取其状态发生超时，并观察到新PID的真实
supervisor/API短暂启动。随后已精确停止App、其owned supervisor和残留API；
后续仅由隔离脚本启动验收，不复开正常运行App。安装使用Release构建流程，
不使用自动open的deploy路径。

真实资产HEAD/status/diff及16个已有未跟踪文件已核对保持。真实API曾短暂启动，
可能执行过additive任务库迁移，因此本交付阶段不能再写“真实运行任务库未迁移”
或“正常服务未重启”。此前验收阶段未迁移的记录仍保留其当时事实。
最终观察到的API/Agent启动日志中，model/research路由与敏感操作marker均为零，
见[短暂启动日志核对](../../personal-os/var/research-core/v31-local-delivery-20261102T063841098978Z/old_stack_audit.json)；
这不构成真实任务库未迁移的证明。

旧App另已持久保存至
[交付归档中的回退副本](../../personal-os/var/research-core/v31-local-delivery-20261102T063841098978Z/rollback/筋斗云.app/)，
逐文件与原备份一致；原tmp备份也保留。回退副本为运行记录，不进入顶层Git。

## 最终交付补记

OS四个提交、最终Release安装、九项实际隔离UI与Agent HEAD兼容证据均已收口；
OS工作区干净，顶层治理以一次独立提交保存本记录。Agent两项dirty原样保留且未
提交，`personal-assets`及`personal-tools`不纳入交付，两仓均未推送远端。

最终保护通过：1221个受保护历史文件内容与集合、16个已有未跟踪资产文件保持，
真实资产HEAD/status/diff与Agent既有差异保持，见
[交付保护记录](../../personal-os/var/research-core/v31-local-delivery-20261102T063841098978Z/protection.json)。
夹具研究请求数、Agent dispatch与模型调用均为零，review rows原字节不变，夹具
资产干净，见[夹具保全记录](../../personal-os/var/research-core/v31-local-delivery-20261102T063841098978Z/fixture_preservation.json)。

验收App与Fixture API均已关闭，未重新打开真实workspace App。未发生真实研究、
真实模型或真实资产写入；真实stack短暂启动及任务库可能迁移的边界仍按上文保留。
KI-24修复已包含在本机安装包中；六样本真实内容审查继续一份通过、三份附条件、
两份不通过，KI-22不因提交、安装或隔离smoke变为通过。
