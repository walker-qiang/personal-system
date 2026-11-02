# 正常冷启动与启动状态修复

## 已确认范围

用户报告正式安装的 App 首页长时间转圈，随后确认本轮修复方案。在
`personal-os` 和顶层治理仓当前 `master` 实施；沿用 Go 1.19.13，不改 `go.mod`、
共享投研 Schema、公式或参数，不新增单元测试。安装修复后的 App 并验证正常启动，
不调用真实模型、不执行真实研究、不写真实资产、不推送远端。

当前 OS 基线为 `c904f93`，治理仓为 `2915fb0`。Agent 既有两项提示增强改动保持
原状，不纳入本批提交。实现与验收结果待补记。

## 已核实的原因

用户打开的是 `/Applications/筋斗云.app`，进程没有 `UI_TEST_MODE`、夹具 API 地址或
其他隔离环境残留。2026-11-02 正常进程于 14:53:16 启动，API 于 14:53:46 才就绪；
启动日志显示下载 Go 依赖并编译 API。随后 API/Agent 健康接口正常，首页已加载。

原安装脚本只打包 Swift App，正常启动仍由 `tools/dev` 准备后台。已有 API 缓存
机制没有得到这次安装构建产物；模块缓存检查还使用旧依赖版本。首页在等待后台时
仅显示各卡片的加载状态，没有清楚说明后台启动阶段。此前隔离 UI 验收跳过了
BackendManager，不能覆盖这条正常冷启动路径。

## 实现方案

1. 安装构建使用 Go 1.19.x 预编译 API，随 App 保存到
   `Contents/Resources/API/personal-os-api`，同时生成版本、Go 信息、相关源码指纹
   和二进制摘要清单。构建失败不替换现有安装包。
2. BackendManager 将资源目录传给 `tools/dev`。普通安装启动在停止旧服务之前核对
   清单、源码与二进制，匹配时直接使用，不依赖 Go module cache，也不临时编译。
   无效包明确失败；显式 API 路径与显式开发编译回退保留，不静默运行旧版本。
3. 启动脚本只输出固定安全阶段码：`checking_environment`、`preparing_api`、
   `preparing_dependencies`、`starting_services`、`api_ready`、`agent_ready`。
   App 映射为检查环境、启动服务、读取数据等说明，不把原始日志或凭据放到主界面。
4. API 等待总限 30 秒，单次探测不超过 2 秒。首页天气、简报、成语各自有界、
   独立完成，成功、失败、超时或取消均结束加载；保留明确失败提示与手动重试。
   迟到的阶段事件不能覆盖已经完成的状态。停止和重启后台不阻塞主线程等待。

预构建不改变后续研究对本机 Go、Python、Node 等环境的既有要求，本批不将整个
产品改造成脱离工作区的独立发行包，不改变模型探针或计费恢复规则。

## 验收与保护

使用全新工作区、资产与任务库夹具，外部 Agent/天气等响应由受控本机 stub 提供。
必须走正常 App → BackendManager → tools/dev → API 链路，不以 UI_TEST_MODE
绕过后台启动；空模块缓存和离线环境应仍能启动匹配的 bundled API。

覆盖正常冷启动、构建产物不匹配/损坏的拒绝路径、开发覆盖策略、服务迟到/失败、
API 超时和首页各项独立结束加载。测量后台就绪时间，核对没有运行时编译或模块
下载、模型调用、真实研究或真实资产写入。最终在修复后安装包做 CUA 正常模式
启动观察；隔离 stub 的就绪耗时不等同于真实外部服务耗时。

本轮基线记录 1,427 个受保护历史文件及 34 个已有未跟踪资产文件，编译缓存不在
保护清单中。所有旧原文、冻结上下文、回复、授权、用量及既有 Agent 改动保留。
当前正常运行的用户服务不作为故障注入对象；超时与损坏场景只在新夹具执行。

## 实施与验收补记

实现文件为 `personal-os/tools/build-mac-app.sh`、`tools/bundled_api.py`、`tools/dev`
以及 App 的 `BackendManager.swift`、`APIClient.swift`、`AppModel.swift`、`Views.swift`；
正常模式集成验收入口为 `tools/acceptance/mac_startup.py`，没有新增单元测试。

构建验证发现当前 macOS 的 dyld 会拒绝 Go 1.19 内部链接且缺少 `LC_UUID` 的签名
程序。安装构建因此显式使用 `CGO_ENABLED=1` 和外部链接，保持 Go 1.19.13 不变；
清单校验也检查实际 Mach-O UUID、Go/CGO 元数据，避免只凭摘要通过却无法执行。
App 传入的内置 API 路径、显式开发路径与回退策略优先于旧 `.env`；健康探测使用
总截止时间与单次请求超时。签名后的 API 摘要在外层 App 签名后再次验证，且先
验证 staging App 的完整签名，再替换安装包。

受维护源码目录 `./apps/... ./cmd/... ./internal/... ./packages/... ./tools/...` 的
Go test 与 vet 已通过。直接对 `./...` 执行会包括三份既有历史验收目录的
`failure-harness.go`，因这些片段依赖另一次验收的上下文而失败；保留历史原件，
没有将历史材料删除或改成当前源码。macOS Release 构建已通过，安装前还会按最终
提交重新构建。此前各批提交与安装记录保留原阶段事实；本批不升级真实投资建议
的内容审查状态。

交付证据与旧安装包回退副本保存在
`personal-os/var/research-core/normal-cold-start-delivery-20261102T071540220743Z/`。
旧 App 主程序 SHA256 为
`4af7ccfffeeaedb052a1ab7eb641a5bf03a8f87d9c47f23bee979cd446dc78c7`。
`personal-os` 已提交 `036b4a0`（`fix(mac): bundle verified API and bound normal startup`），
提交后工作区 clean，未 push。

正常模式生产 Swift 启动类 → tools/dev → 真实 Go API 的八个集成场景通过：空缓存
冷启动、源码指纹/二进制摘要/提交不匹配、健康的无关旧端口、配置缺失、Agent
超时和首页单项超时。前六个结果位于
`normal-startup-acceptance-20261102T072056999467Z/`；修复退出清理后重验的后两个结果
位于 `normal-startup-acceptance-20261102T072713953178Z/`，均在 `var/research-core/` 下。
首次 API 健康约 3.65 秒，运行时 Go 编译/模块下载、模型调用和真实资产写入均为零。
外部 Agent stub 不能代替真实 managed Agent 的依赖安装和模型能力验收。

Agent 超时故障注入曾发现 API graceful shutdown 等待在途请求约 20 秒，造成迟到的
失败通知；本批已改为即时固定失败标记，TERM 后最多等待 2 秒，再仅回收仍由本
supervisor 持有的 API/Agent 子进程。准备阶段收到 TERM 会退出，不再继续启动服务。
修复后该异常场景约 8.84 秒结束全部加载并显示失败，所属 API 与端口均释放。
独立脚本夹具的 12 项检查也通过，含健康接口挂起、开发覆盖策略和强制清理；
其报告为 `bundled-api-startup-20261102T071213740087Z/summary.json`。

另以生产 Swift 和可挂起本机接口验证：首页简报/成语约 0.43 秒独立完成，天气
约 20.09 秒停止加载，整轮约 30.50 秒结束；在途取消约 3.20 秒结束，没有追加
请求。证据在交付目录 `startup-stall/summary.json`，报告注明最后一个失败阶段
guard 的验证边界。完整 Xcode App target Release 构建通过；未执行完整 UI E2E。

最终安装包已从 clean `036b4a0` 重建并安装到 `/Applications/筋斗云.app`，Swift Release
构建耗时 36.25 秒。App 和 API 清单均记录该提交且 `source_modified=false`；App
主程序 SHA256 为
`c91c1a3d1be5f99f6f3f457835e900c9e4da4e56de40b298b97cb65d004fe6a3`。
API SHA256 为 `f774f58631f9dfd78cbac8726aae664820c06a2dd3c5825bfa7afb6c1c8b3c8f`。
构建、内外签名与安装后校验均通过，记录在交付目录的 `install.log`、
`installed-app.json`。

最终安装包以正常模式、全新独立夹具直接启动，未设置 UI_TEST_MODE，也没有
显式覆盖 bundled API 路径。后台日志确认实际执行
`/Applications/筋斗云.app/Contents/Resources/API/personal-os-api`，约 3.59 秒健康，
空 Go 缓存保持为空，全部六个阶段标记出现。此结果位于
`installed-normal-startup.json`。但 CUA 未能激活命令行启动且尚无前台窗口的实例，
因此本批**未完成最终安装包首页目视验收**，不能把后台健康等同于可见首页通过。
生产 AppModel 的首页加载行为由前述正常模式集成夹具验证；它仍不等同于可见
App UI E2E。已向用户明确此边界，并告知从应用程序重新打开新版。

原用户 App 已在安装前通过 CUA 关闭，旧 API/Agent 和端口随后退出。最终测试
实例的 App、supervisor、API 与外部 stub 均已停止，没有留下夹具实例冒充正常
用户工作区。最终保全检查 `protection-final.json` 确认原有 1,427 个历史文件和
34 个未跟踪资产文件摘要不变，真实资产与既有 Agent 的 HEAD、diff、状态均不变。
两个源码与治理仓仅本地提交，未 push。
