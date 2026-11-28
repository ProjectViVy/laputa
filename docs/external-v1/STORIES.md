# 派工与依赖

所有 Story 当前 `implementation_authorized=false`。路径均为拟建，创建实现分支及开工尚未授权。S00/S01 获批可并行；S02/S03 可并行，S06/S07 可并行；S08 可与 S06/S07 并行，host registry/共享配置最终由 S09 串行整合。

| ID | 交付 | 直接前置 |
|---|---|---|
| S00 | 基线资格与批准 | 开工批准 |
| S01 | 项目骨架与共享契约 | 开工批准 |
| S02 | 人格库、发布与恢复 | S01 |
| S03 | Garden 核心与共享后端 | S00, S01 |
| S04 | Obsidian 只读知识接入 | S03 |
| S05 | Hermes 首条纵向闭环 | S02, S03 |
| S06 | Codex CLI 人格与记忆接入 | S05 |
| S07 | Claude Code CLI 人格与记忆接入 | S05 |
| S08 | WebUI、向导与可见状态 | S02, S04, S05 |
| S09 | 三端打包验收与松柏引入 | S06, S07, S08 |

## S00｜基线资格与批准

**前置**：开工及落点批准。 **独占路径**：`evidence/host-matrix.md、evidence/backend.md、evidence/threat-model.md`。

**实施**：只在获批的仓库和合成 home 里核版本/加载与实际回调。建立 Hermes、Codex、Claude 各自的 profile/工作区加载指令、钩子、MCP、手动保存和状态回读矩阵；区分原生回调、实际请求中观察到注入、模型是否用到。固定可重放版本及验证模式；缺少目标 CLI 时由负责人批准隔离测试环境。逐宿主确认人格权威位置、备份/恢复点能力与原生记忆可维护接口。按 [后端复用基线](MEMPALACE-BACKEND.md) 确认 Mentle（MemPalace）托管实现的固定版本、授权查询、来源、幂等、备份恢复与重启；不得以宿主现用库冒充独立托管实例。冻结隔离方案、试点授权和允许的模型出口；新公网/现库修改不在此 Story。

**验收/回交**：交付每端版本、配置作用域、事件字段、隔离目录、加载/失败/超时复现步骤；若不能在指定版本证明某功能，把它标为阻塞，不用示例代码伪造通过。


## S01｜项目骨架与共享契约

**前置**：开工及落点批准。 **独占路径**：`pyproject.toml、src/laputa_ext/contracts.py、src/laputa_ext/storage.py、tests/contracts/`。

**实施**：批准落点后，建立可安装包、本机测试启动入口、锁定依赖与 SQLAlchemy 迁移。按架构声明强类型 Binding/Scope/Capability/SourceRef/Receipt、HostAdapter/MemoryBackend 接口；平台适配器不自己定义权限或业务状态。定义管理/数据进程边界和安装产物。API 可先以 fake adapter 验证契约，不启动真实宿主。

**验收/回交**：最小构建/装包/数据库迁移；pytest -q tests/contracts 验证唯一状态编码、scope 绑定拒绝、部分/失败可区分与旧 schema 受控升级。


## S02｜人格库、发布与恢复

**前置**：S01。 **独占路径**：`src/laputa_ext/persona/、tests/persona/`。

**实施**：实现宿主源读取、内存预览、宿主写入、宿主侧备份/Git 委托、预览 token 绑定与每目标 intent。Laputa 持久状态只有摘要、回执、不透明句柄；进程退出后无可复用的正文草稿。原子写/回读/恢复遵循架构 B。使用已有 Hermes 文件组装和回执逻辑作参考，不引入自动演化写入者。接口只接受注册目标键。

**验收/回交**：pytest -q tests/persona；断电点模拟覆盖写前/写后未记回执、二目标部分失败、平行外部编辑、拒绝路径逃逸，证明文件权限、顺序和原字节保留。用唯一合成标记扫描 Laputa 的数据库、磁盘、Git、日志和浏览器持久存储，验证无正文、差异或备份残留；源或目标漂移必须重预览。


## S03｜Garden 核心与共享后端

**前置**：S00, S01。 **独占路径**：`src/laputa_ext/garden/、tests/garden/`。

**实施**：实现信任绑定、查询前授权、共享空间、自动投影批准、合成 adapter 与 Mentle（MemPalace）托管 adapter。纳入托管实例启停、索引维护、备份恢复和健康；原生记忆走宿主原生路径，不复制正文。用单后端入口处理 recall/expand/remember/health；同步实现 MCP stdio 薄桥、同机数据客户端与协议一致性测试，桥不直接开后端、不注册管理操作；明确记忆写入与批准自动投影是不同能力；批准可在 WebUI 用管理面完成。用稳定 event_id 写入，超时先以同一键回读，禁止在结果未知时另发写。先在合成空间跑，禁止挂载现用库作为测试。

**验收/回交**：pytest -q tests/garden；备份后端前先确认覆盖范围；两个真实测试客户端证明共享、撤权和失败降级；备份后恢复到隔离实例，核内容、来源及权限；模拟故障不影响原生记忆。若无合格托管实现，核心 fake 可以测试，但真实写入链阻塞。


## S04｜Obsidian 只读知识接入

**前置**：S03。 **独占路径**：`src/laputa_ext/sources/obsidian/、tests/sources/`。

**实施**：只索引批准的根和子目录，跳过配置目录/附件/链接越界；解析标题到稳定 locator，支持受限增量刷新、变动拒绝旧版本原文和撤权/删除后失效。笔记全文不能自动进入模型；限额摘要须单独审核。界面仅显示受权来源，绝对路径留本机管理端。

**验收/回交**：pytest -q tests/sources；验证重复标题定位、重命名/删除、路径转义、二空间与索引 stale、刷新前拒绝旧原文、无写回。


## S05｜Hermes 首条纵向闭环

**前置**：S02, S03。 **独占路径**：`src/laputa_ext/adapters/hermes/、tests/hosts/hermes/`。

**实施**：固定隔离 profile 的 SOUL 与 provider 能力；按最小方式调用 Garden，保留原生记忆边界。让合成角色经历预览发布、已读回、真实新会话加载，然后覆盖显式回查、前台自动召回、明确保存和断线；外部 writer 冲突不落盘；已有 provider 时优先验证共存，共存不可证则阻断而不替换 native provider。无可信路由不得借本机身份授权 QQ。

**验收/回交**：pytest -q tests/hosts/hermes；记录首轮/后续轮、有会话缓存/新会话、真实数据面 trace；真实松柏不能仅凭本故事开始：可在 S08 的 Hermes 页面和恢复链通过后、完整三端发布前，另签批准做受控本地试点；未批准始终只用隔离 profile。


## S06｜Codex CLI 人格与记忆接入

**前置**：S05。 **独占路径**：`src/laputa_ext/adapters/codex/、tests/hosts/codex/`。

**实施**：复用 S05 的共享契约与测试 fixture，而非复用宿主实现。隔离 CODEX_HOME，保留项目指令，发现 override 优先级冲突且不改其他区块。接 MCP 与可信 UserPromptSubmit 回调；自动通道只接受结构化获准摘要，默认不送原文。在有权限模型的真实加载路径验证，不用关闭信任校验过门槛。

**验收/回交**：pytest -q tests/hosts/codex；配置审批缺失、嵌套项目、旧会话、禁用 hook 和相近干扰条目可见；回交 trace 与新会话证据。


## S07｜Claude Code CLI 人格与记忆接入

**前置**：S05。 **独占路径**：`src/laputa_ext/adapters/claude/、tests/hosts/claude/`。

**实施**：使用隔离配置根，保留用户文件的非托管部分及项目 auto memory。接 MCP 与 UserPromptSubmit；开发测试保持宿主正常加载配置，不能用跳过 hooks 的模式伪装成功。默认任何未验证 surface 只显示不支持，避免扩大读取到 transcript。

**验收/回交**：pytest -q tests/hosts/claude；同 S06 的三模式门禁，另测项目记忆不变、配置政策禁止时无静默覆盖。实际 CLI 或授权未获时保持 Blocked。


## S08｜WebUI、向导与可见状态

**前置**：S02, S04, S05。 **独占路径**：`src/laputa_ext/web/、tests/web/`。

**实施**：实现首页、宿主源选取与临时编辑/差异/同步、宿主侧恢复入口、原生记忆与托管共享记忆分栏、Garden 空间授权/批准自动摘要、Obsidian 根选择、诊断。不得加中央角色正文编辑持久层。依赖端口/接口抽象接入所有 adapter，不在前端推断支持；注册表由集成者在 S09 接线。管理员看真实失败证据，不让失败目标被整批成功覆盖。操作员鉴权、CSRF、重放与输出转义在服务端。

**验收/回交**：pytest -q tests/web + Playwright 浏览器验收：真实页面完成两宿主 fixture 发布、部分失败重试、撤权、冲突与回滚；测试在没有宿主的环境也不得显示已通过。


## S09｜三端打包验收与松柏引入

**前置**：S06, S07, S08。 **独占路径**：`tests/release/、docs/operator.md、evidence/release.md`。

**实施**：集成者合并 registry 接线，干净环境装包，按验收矩阵跑三个版本的真实宿主。提供回滚、迁移/备份范围、版本支持表和有限发布包。独立执行验收，不凭其他 Agent 结论或单端通过。核对首个真实对象仍为松柏；若已按 S05/S08 门禁开展本地试点，则收录其独立证据，否则提交试点方案，包含已有 persona writer/provider 识别、实际拟写目标、停机/新会话、可逆步骤、模型出站；真实应用要 owner 明确批准。

**验收/回交**：pytest -q + Playwright + 真宿主矩阵；发布门禁 M1/P2 全绿且公开材料无私密正文。松柏生产启用证据单列，未批准标未启用。
