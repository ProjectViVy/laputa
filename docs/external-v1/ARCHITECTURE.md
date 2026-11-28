# ADR-EXT-01｜本地控制台与 Garden 记忆网关（拟定）

## A. 基线与选型

- `ProjectViVy/laputa@c4d649d`：核到 `garden_hermes/{assemble,apply,recovery,activation}.py`。以其确定性组装、恢复、激活判定为参考；旧自动演化 `apply` 不直接套用为多宿主发布器。仓库 `AGENTS.md` 仍是 preparation-only，本计划不改它。
- 适配器只以锁定版本、公开接口和隔离 fixture 作为验收依据。现有宿主配置、个人环境和会话不属于公开证据。
- 既有 Rust MemoryProvider 抽取仅作领域语义参考，不作为已发布 crate 或后端依赖。历史原稿见[协议草案](../archive/2026-10-31/sources/protocol-draft-48ec533.md)。旧 Go 服务不作为产品基线。
- 拟定 Python 服务，FastAPI、SQLAlchemy、SQLite 仅存绑定/发布回执、授权和操作状态，不存第二份人格或后端记忆。前端同源服务端模板 + 少量 JS，不先建双端工程；uv / pytest，浏览器 E2E 用 Playwright。一个代码包可组合 WebUI 和 Garden，但管理面与 Agent 数据面分开的监听/授权；可在开发中同机运行，不先拆微服务。

## B. 人格权威、发布与配置事务

**所有者约束：Laputa 是标准，不是人格存储。** 标准定义所有权、同步语义、能力声明、诊断与验收，不规定所有宿主共享文件名、存储或实现。外置 Laputa 的维护方案按适配器各自实现：识别本机版本和作用域、读写原生接口、提供差异/恢复/漂移和升级探测；未知能力显式 `unsupported`。v1 仍验证三个已列宿主，不承诺所有宿主已接入。

每个宿主继续保管并加载自己的原生人格。同一时间可有多个彼此独立的宿主版本；只有操作员选择本次来源、修订和可共享内容后才单向同步。WebUI 编辑的是指定宿主或本次草稿，而不是中央角色；预览/转换只短时使用正文，不把正文、diff 或恢复副本写进 Laputa 数据库、文件仓、队列、日志、浏览器持久存储或 Git。备份/历史仅可委托目标宿主或用户明确指定的宿主侧存储，包括用户自行管理的私有 Git；Laputa 只持不透明恢复引用、摘要与状态，无合格恢复点时禁止替换。撤销按宿主进行，不由控制台复写或覆盖另一端。

| 宿主 | 人格投影 | Memory 入口 |
|---|---|---|
| Hermes | 官方 profile 解析后的 `SOUL.md`；首次只读探测，用宿主侧机制保存恢复点；完整审阅并授权后才替换；发现未协调 writer 即停止本次写入 | `MemoryProvider`：显式工具 + 验证首轮和后续轮自动 recall；既有原生 USER/MEMORY 不动。已有外部 provider 时不得覆盖；独立试点先用无冲突 profile。真实松柏若有冲突，先在 S00 资格验证原 provider + 独立 `pre_llm_call` context hook + Garden MCP 能否安全共存（参见官方 Build a Hermes Plugin），验证次序、重复注入与可信作用域；验证不过就标阻塞，不把替换原生 provider 当作完成路径。 |
| Codex CLI | 明确选择的私有 `CODEX_HOME` 的 `AGENTS.md`；原有内容不动，仅更新唯一托管块；角色不写进共享项目仓库 | MCP 显式搜索/展开/获准保存；用户批准的 `UserPromptSubmit` hook 取轮前上下文，需通过目标版本配置、信任审批、真实加载。探测覆盖 `AGENTS.override.md` 和项目指令优先级。 |
| Claude Code CLI | 明确选择的私有用户配置根 `CLAUDE.md` 中的托管块；项目说明与 auto memory 不改 | MCP + 用户配置的 `UserPromptSubmit`；实测真实 CLI 与加载模式，测试不能设置会绕过 hooks 的模式。 |

接口：`HostAdapter.detect(binding) -> Capabilities`；`plan(source_binding, source_revision, target_binding, preset) -> FilePatch[]`；`prepare_recovery(target_binding, expected_hash) -> HostRecoveryRef`；`restore(target_binding, ref, expected_current_hash) -> Receipt`；`inspect_activation(binding, revision) -> ActivationReceipt`。`FilePatch` 含固定注册的目标键、期望旧 hash/不存在、预计新 hash、操作类型；不让请求提交任意路径或命令。写配置按键或唯一托管块操作，保留未知项、权限及其他服务；歧义、重复块、路径逃逸、符号链接、不支持版本或上级策略冲突直接拒绝。Codex/Claude 在匹配版本下用宿主原生批准流程，不能用 UI 静默跳过。宿主支持情况由适配器报告，不以相似文件名猜测。

`POST /ops/preview`、`POST /ops/apply`、`POST /ops/restore`、`GET /ops/{id}`（拟定）。预览绑定源宿主及内容摘要、目标绑定、文件旧/新 hash、操作模式和短期一次性批准，任意快照漂移即重预览。先检查整批与目标侧恢复点，再各目标在短锁内重核 hash，写同目录临时文件并原子替换、回读。记录 intent 和每文件收据；重启按实际旧/新/未知比对。不承诺跨文件或跨宿主 ACID；部分完成明确列出；未写目标在重试时从宿主重新取源、复核原计划，源已漂移或临时草稿丢失则重新预览，不从 Laputa 恢复草稿；恢复只在当前等于本次发布结果时执行。重复无变化不再写/提交。状态分为 `written`、`readback_ok`、`activation_pending`、`effective_verified`、`partial`、`conflict`，恢复不重启或重置现有会话。

管理面只在本机，Host/Origin 校验、CSRF、真实操作员会话与敏感操作二次确认；不把任何管理放入 MCP 或 agent 凭据，不把 loopback 当鉴权。**同一 OS 用户下能任意执行命令的 Agent 能访问它本来就能读写的文件；应用鉴权不能替代 OS 隔离。** 有不受信任执行者时管理凭据、宿主侧私有恢复点和治理写操作用独立 OS 账号/限制权限的进程承载；托管投影的外部变更检测是补救，不声称同权限防篡改。没有这个隔离/明确受信任边界，不进行真实启用。

## C. Garden 的工作：数据面，不是聊天代理

宿主或 MCP → 绑定客户端身份 → 解析允许空间、读写/自动投影/出站权限 → 编排记忆或笔记查询 → 限额候选与来源 → 宿主决定是否使用 → 对明确获准的保存回读。房间/目录名只用于路由，不是授权。Garden 不代理模型请求；不改人格、Recap、原生会话或权限。配置可统一，实际模型出站边界各自批准；绑定撤销立即阻断新的查/展开/写和应用缓存，不承诺能收回已经进入模型历史的内容。

- 服务与 provider 派生信任绑定：`profile_id, host_id, workspace_id, surface, grants, egress`；只允许在该权限内引用 `session_id/turn_id`，不接受请求自填身份作为凭据。外部宿主启动时使用单独数据凭据，不同步管理员权限。若真实聊天无法得出可信 sender/space，首期不接该 surface；不自动共享个人记忆到群。
- 公共领域操作 `recall(query, max_hits, mode) -> hits + status`、`expand(ref) -> bounded_source`、`remember(event_id, text, provenance) -> receipt`、`health() -> capabilities`。来源 `namespace + source_id + stable locator + revision`，笔记 locator 为 vault-relative 文件、标题及可校验版本；索引只派生。允许空间过滤必须在取文前，展开再检查权限、版本和索引新鲜度。未获源访问时不退回给原文/绝对路径；可显示批准的出处标签。
- 自动召回默认先不打开；用户启用后，仅返回获准供自动投影的短结构化记录，标注为数据，限制数量/字符及超时，拒绝任意原文、角色规则、shell/工具输出或秘密字段。原笔记/暴露原文默认只走显式展开。尤其 Codex 的 hook 返回实际上进入开发者上下文，不得把自由格式命中当指令塞入；自动候选用 owner-reviewed 的短事实/决策摘要，安全红线不过就降级并阻断完整验收。标记为数据不是模型安全保证。附引用，不在 logs 写正文。
- 接受一次明确保存需要稳定事件 ID、内容摘要和经同一绑定授权的来源；同作用域同 ID 同摘要返回同收据，内容不一致为 `conflict`；提交超时先查状态，不当成失败重新写。仅具幂等写/状态的后端可启用写入，不用旁路双写。默认 `no_hits`、`denied`、`unavailable`、`unsupported` 分开，召回失败宿主继续，不读别的空间作降级。捕获只在可信完成事件后且单独授权；不能证明终点时只交显式写入，不解析任意宿主私有 transcript 当稳定 API。
- **双平面记忆，不做统一迁移。** 原生记忆、会话、用户事实和本地知识仍由宿主管；Laputa 按各适配器维护配置、探测与健康，宿主允许且用户授权时才接入有界只读接口，不直读数据库或镜像，不把未授权原生内容自动写进共享库。Garden 统一共享召回、授权、来源、查找与降级，不要求把原生记忆从宿主迁出；按来源声明能力，遇到不同语义不得静默伪装成支持。
- **唯一托管例外：Mentle（MemPalace）共享记忆。** 外置 Laputa 由 Garden 管理这一受控实例的生命周期、隔离、单一逻辑写入入口、备份、恢复、索引维护与健康；数据权威属于该托管后端，不落控制台业务数据库。先锁定实际可托管的实现/版本和接口，不能因项目称谓推断 Mentle 与其他 MemPalace 实现或数据格式等价；现有实例接管或迁移另行批准。跨宿主默认只共享明确保存/授权的条目；与宿主自己的 MemPalace 实例也不能默认共享库或双写。若同机后端无法安全实现作用域，使用隔离空间/实例；仍不足则报 `unsupported` 并阻断相关验收。Obsidian 原笔记仍在用户 vault，只做明确许可的派生索引。
- 建议初始工程预算（不是实测）：自动召回调用硬截止 500 ms、至多 3 条/总 1,200 字符；显式查询 2 s、最多 10 条/分页；以注入实际测量复议。重复失败熔断，不阻塞主请求，不引入无界后台重试。

## D. 官方证据与待验

- Hermes 文件职责及 provider：<https://hermes-agent.nousresearch.com/docs/user-guide/which-file-does-what>、<https://hermes-agent.nousresearch.com/docs/developer-guide/memory-provider-plugin>、<https://hermes-agent.nousresearch.com/docs/guides/build-a-hermes-plugin>。实测本机首轮有没有预取、当前 provider 排他性和新 session 加载。
- Codex：<https://developers.openai.com/codex/guides/agents-md>、<https://developers.openai.com/codex/hooks>、<https://learn.chatgpt.com/docs/extend/mcp>。`UserPromptSubmit.additionalContext` 支持有官方依据；hook 审批/优先级/加载凭据需隔离验证。
- Claude Code：<https://code.claude.com/docs/en/memory>、<https://code.claude.com/docs/en/hooks>、<https://code.claude.com/docs/en/mcp>。官方有入口，待锁定版本并在隔离环境证明真实加载。
- MemPalace：<https://github.com/MemPalace/mempalace>。第一阶段 pin 实际托管实现/版本、适配 API、仓库许可、单写者、备份恢复与 V1 语义，不能把 README 当部署证明。

## E. Rust 复用边界

参见 [MemPalace backend baseline](MEMPALACE-BACKEND.md)。外置 v1 不以全 Rust 移植为前置；S00 需验证正式选型与治理门槛。
