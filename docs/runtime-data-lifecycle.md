# 运行态数据保全与恢复

> 当前规范：2026-11-01。适用于 `personal-os` 和 `personal-agent` 的本机数据维护。
> `personal-assets` 仍是长期事实源；“不提交 Git”不表示“可以删除”。

## 数据分类

| 类别 | 例子 | 维护边界 |
| --- | --- | --- |
| 长期资产 | Vault 中的财富事实、客观原文及来源回执、有效研究报告、固定收益结果、用户知识与判断 | 使用 Git 和受控写入协议维护；不由缓存清理处理 |
| 可重建投影 | `var/cache/finance.sqlite`、有明确重建来源的行情缓存、RAG/全文索引 | 先确认来源、配置及重建方式可用；只清理已明确列出的投影 |
| 必须保全的执行与历史状态 | 研究任务/检查点、模型原始回复、授权、用量与未知收费台账、会话、审批、effect journal、工具原始结果、本地收益历史 | 不能简单由 Vault 重建；迁移、升级或清理前必须盘点并保全，未完成受控归档前不按缓存删除 |
| 临时诊断与产物 | 内存中的 Ephemeral Debug Trace、构建产物、已确认无恢复价值的临时文件 | 按明确的诊断或构建生命周期处理；不能据目录名推定全部内容可删除 |

SQLite 是存储格式，不是生命周期分类。`var/history/return-analysis.sqlite` 保存尚未固定到
Vault 的本地历史；`var/automation/reviews.sqlite` 与 `var/research-core/` 保存任务、
来源和模型结果状态。Agent 的会话、恢复和审计数据库也不属于普通缓存。
持久化 Trace SQLite 与内存 Debug Trace 分开处理：前者如承载审计/恢复依据，需要保全。
PID 和锁文件必须遵循所属进程及锁协议，不能在服务运行时直接删除。

`var/research-core/**` 中保存了多轮验收的完整工作区快照，每份都含源码副本。按文件数或行数
统计代码规模时会把这些快照算进来（2026-12-11 实测：直接统计为 4181 个 Go 文件、约 110 万行，
排除 `var/` 与 `.build/` 后约 7.1 万行）。这些快照属于必须保全的验收证据，不能按“重复源码”
判断删除；统计时应显式排除 `var/` 和 `.build/`。

## 现有保全工具及覆盖范围

`personal-os/tools/research_core.py` 提供显式执行的盘点和备份工具，当前没有定时全量备份。
默认覆盖：

- `personal-assets/13-财富/` 与 `21-知识/92-信息源/投研来源注册表.yaml`；
- OS 的 `var/automation/`、`var/research-core/`、`var/cache/research.sqlite`、
  `var/cache/finance.sqlite`、`var/cache/review-evidence/`、
  `var/cache/official-documents/` 和 `var/history/`；
- Agent 的 `var/agent/`。

覆盖范围由工具的 `source_roots()` 与本次 manifest 共同确定，不是整个 Vault、整个
Agent 工作区或所有运行目录。自定义数据库、位于默认目录外的会话/审计/Trace 文件，
以及本机配置的其他独有结果，必须盘点实际路径并用 `--extra` 显式加入。
RAG 索引、虚拟环境和普通日志不在默认覆盖中；普通日志与持久化审计文件不能混称。
缺失的可选来源会记录在 `missing_optional_sources`，不等同于已备份。

## 显式操作流程

以下是操作模板，需要先按本机配置填写路径。输出放在新的、受保护的本机备份目录，
不能与源目录或已有备份重叠；备份、清单和原始回复不提交到源码仓或 Vault，不上传远端。
凭据文件的保管按本机既有凭据策略处理，不把凭据正文放入报告。

```bash
WORKSPACE_ROOT=/path/to/personal-system
PRESERVATION_ROOT=/path/to/private-backups/research-20261101

python3 "$WORKSPACE_ROOT/personal-os/tools/research_core.py" inventory \
  --assets-root "$WORKSPACE_ROOT/personal-assets" \
  --os-root "$WORKSPACE_ROOT/personal-os" \
  --agent-root "$WORKSPACE_ROOT/personal-agent"

python3 "$WORKSPACE_ROOT/personal-os/tools/research_core.py" backup \
  --assets-root "$WORKSPACE_ROOT/personal-assets" \
  --os-root "$WORKSPACE_ROOT/personal-os" \
  --agent-root "$WORKSPACE_ROOT/personal-agent" \
  --output "$PRESERVATION_ROOT"

python3 "$WORKSPACE_ROOT/personal-os/tools/research_core.py" verify \
  --backup "$PRESERVATION_ROOT"

python3 "$WORKSPACE_ROOT/personal-os/tools/research_core.py" restore-staging \
  --backup "$PRESERVATION_ROOT" \
  --output /path/to/new-isolated-restore
```

如有默认目录外的重要来源，在 `inventory` 和 `backup` 两次命令中加入相同的
`--extra /absolute/path/to/source`，可重复指定。`--report` 是放在子命令之前的可选
参数，其目标同样必须是新的、源目录之外的私有文件。不能只给盘点加 extra 而遗漏备份。

1. `inventory` 只读列出实际覆盖、文件摘要和数据库表统计。确认缺失项、定制路径与未归档内容。
2. `backup` 对普通文件保留字节，对 SQLite 使用在线备份 API，纳入已提交的 WAL 内容，
   不把主数据库和活动 WAL 当普通文件分别复制。目录/文件权限为 `0700`/`0600`。
3. `verify` 检查完成标记、manifest 摘要、文件摘要、数据库完整性与表行数。
4. `restore-staging` 只恢复到新的隔离目录并复验，不提供覆盖真实仓库或原地恢复入口。
   隔离恢复通过后，正式迁移仍须另行确认范围与执行步骤。

## 一致性、升级与清理

工具分别取得每个数据库的一致快照，但没有冻结全部服务的跨库写入，因此产物保持
`migration_ready=false`。备份和隔离恢复通过不能证明跨库引用已满足正式迁移条件。
正式迁移还需明确写入静止窗口、核对跨库引用并重新快照。

升级必须保留原始模型回复、请求绑定、授权和用量。已结清回复可按现行规则本地重验；
结果或用量未知时不自动重发收费请求。保存失败优先从已验证检查点恢复归档，
不能通过重新研究修复 Git 冲突。原始记录、受限结果及失败回执不改写为成功。

清理前必须列明实际路径、内容类别、重建来源及保全依据。未知类别先保留；
不得对整个 `var/` 执行清空、按扩展名删除 SQLite，或把备份验证当作任意删除授权。
当前文档同步不执行真实备份、迁移或清理，也不替代研究方法及真实建议质量验收。
