# Agent Note: 从其他 AI 应用导入数据

Status: proposed

[English](2026-11-27-external-app-import.md) | 中文

## 问题

从扣子（Coze）、Dify、WorkBuddy、千问办公（QwenWork）、豆包工作、Claude、Codex、Cursor 和 Trae 迁移到 Cherry Studio 的用户，无法带走对话、助手配置、记忆、技能或工作流。设置 → 数据 → 导入目前只支持 ChatGPT 和 Claude（渲染进程 `ImportService`，生成助手和话题）以及 DeepSeek（主进程 `AgentImportService`，生成智能体会话）。

各来源能提供的数据差异很大：

| 来源 | 可获得的数据 | 获取方式 | 格式稳定性 |
|---|---|---|---|
| Dify | 应用 DSL：提示词、模型参数、开场白、变量、工作流图。不含日志和知识库。 | 官方应用导出：`.yml`，Dify 1.18 起为 `.ifpkg`（包含 DSL 的压缩包） | 官方，带版本（`version`、`kind: app`） |
| 扣子 | 按智能体导出消息日志（付费套餐，单次最多 5000 条）；低代码工作流压缩包（`MANIFEST.yml` + `workflow/*.yaml`，付费套餐）；通过 `GET /v1/bots/:bot_id` 获取智能体配置（提示词、开场白、模型、插件）；通过 `GET /v1/datasets` 和 `POST /open_api/knowledge/document/list` 获取知识库文件列表（只有元数据和 `tos_uri`，没有公开的下载接口）。工作流压缩包不含密钥、业务 Skill、数据库、记忆、渠道和历史会话。扣子 3.0 的对话和记忆没有导出入口。 | 官方 CSV 日志导出、工作流导出，以及使用个人访问令牌的 OpenAPI | 官方，无版本号 |
| 豆包工作 | 每个会话一个 JSON 文件，按一问一答组织。 | 官方 CLI `doubao --export <会话ID>`；会话 ID 通过 `doubao --list` 获取 | 官方，结构未公开 |
| WorkBuddy | 会话 `~/.workbuddy/projects/*/*.jsonl`（CodeBuddy Code 记录：`message`、`function_call`、`function_call_result`、`reasoning` 等），`SOUL.md`/`IDENTITY.md`/`USER.md`/`MEMORY.md`，`skills/*/SKILL.md`。 | 本地文件；无导出功能 | 未公开，由第三方观察得出 |
| 千问办公 | `~/.qwenworkcn` 中的会话：`projects/` 下旧版 Claude Code 结构的 JSONL，现行 SQLite `.harness/flash-cli/qwenwork/qwenwork.db`（`session`、`message`）；记忆 `~/.qwenworkcn/awareness/main`（`SOUL.md`、`AGENTS.md`、`USER.md`、`MEMORY.md`、`memory/`）；技能。 | 本地文件；官方备份只覆盖记忆目录 | 未公开，两种格式并存 |
| Claude | claude.ai 导出：`conversations.json`（已支持导入）、`memories.json`（`conversations_memory`、`project_memories`）、`projects.json`（`name`、`description`、`prompt_template`、`docs`）。Claude Code：会话 `~/.claude/projects/<slug>/<session>.jsonl`、`~/.claude/CLAUDE.md`、自动记忆 `~/.claude/projects/<slug>/memory/`、子智能体 `~/.claude/agents/*.md`。 | 官方账号导出；本地文件 | 导出为官方；Claude Code 位置有文档，记录格式未公开 |
| Codex | 会话 `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl`（空闲后压缩为 `.jsonl.zst`）、`~/.codex/AGENTS.md`、本地记忆 `~/.codex/memories/` 或 `memories_v2/`（生成的状态，默认关闭）。 | 本地文件 | 未公开，可从开源的记录器代码读出 |
| Cursor | IDE 对话在 `globalStorage/state.vscdb`（`cursorDiskKV`：`composerData:*` 含消息顺序，`bubbleId:*` 为消息）；CLI 对话在 `~/.cursor/chats/*/*/store.db`；项目规则 `.cursor/rules/*.mdc`。用户规则同步到账号，没有本地导出。同一数据库还存有 `cursorAuth/accessToken`。 | 本地文件 | 未公开，Cursor 3.0 时有变动 |
| Trae | 按会话导出 Markdown；全局规则 `~/.trae-cn/user_rules`（国际版为 `~/.trae/user_rules`），项目规则 `.trae/rules/`。智能体数据库 `ModularData/ai-agent/database.db` 使用 SQLCipher 加密，密钥每台机器不同；内置“导出用户数据”的结果同样是加密的。 | 官方 Markdown 导出；本地规则文件 | Markdown 为官方，目录结构未公开 |

`~/.claude/skills`、`~/.codex/skills` 和 `~/.cursor/skills` 下的技能已能通过 Cherry 的系统技能发现（`systemSkillSources.ts`）导入；本 Spec 直接复用。

未公开的格式可能在任一客户端版本中变化。

扣子也在对大量付费用户收缩服务：企业版于 2026-11-30 起暂停新售，火山引擎旧版套餐于 2026-12-31 停止新售和续费，现售企业版最晚只能使用到 2027-12-31（官方公告，2026-10-29）。阿里云百炼已推出 `coze-to-bailian` 迁移工具，扣子用户近期就需要迁移路径。

## 提案

### 入口与范围

设置 → 数据 → 导入为每个来源提供一个入口。入口要求选择官方导出文件；本地来源则给出检测到的默认数据目录，并允许用选择器改选。导入器先展示预览（会话、消息、助手/智能体、记忆文件、技能、工作流、警告），用户确认前不写入任何数据。每次导入都新建 Cherry 对象，不向已有助手、智能体、会话、记忆或技能追加或覆盖内容。

| 来源数据 | Cherry 目标 |
|---|---|
| 扣子 CSV 日志、豆包工作 JSON | 新建助手，每个源会话对应一个话题（渲染进程 `ImportService` + `ConversationImporter`） |
| 扣子智能体配置（`GET /v1/bots/:bot_id`，已发布或草稿版本） | 新建助手：`prompt` ← `prompt_info.prompt`，`onboarding_info` 中的开场白和建议问题作为参考保留在提示词中，名称/描述/图标取自智能体；插件、工作流和知识库在预览中列为依赖 |
| Dify `chat` / `agent-chat` / `completion` DSL | 新建助手：`prompt` ← `pre_prompt`，`settings` ← 支持的 `completion_params`，描述和 emoji 取自 `app`；开场白和建议问题作为参考保留在提示词中 |
| WorkBuddy 和千问办公会话 | 新建智能体，每个源会话对应一个智能体会话（主进程 `AgentImportService` + 其 `ConversationImporter`），角色、推理、工具调用和结果保留为已完成的历史 |
| WorkBuddy 和千问办公记忆文件 | 写入新智能体的 `SOUL.md` / `USER.md` / 记忆，预览中显示源路径；`AGENTS.md` / `IDENTITY.md` 写入智能体指令 |
| WorkBuddy 和千问办公 `SKILL.md` 目录 | 通过 `SkillService.installFromDirectory` 安装，沿用现有技能安全检查和重名处理 |
| Dify `workflow` / `advanced-chat` DSL、扣子工作流压缩包 | 每个工作流生成一个技能（见下文） |
| claude.ai `projects.json` 和 `memories.json` | 扩展现有 Claude 导入器：每个项目成为一个助手（`prompt` ← `prompt_template`，项目文档列出供重新导入知识库）；全局记忆和项目记忆写入对应助手的记忆 |
| Claude Code 和 Codex 会话 | 与 WorkBuddy、千问办公相同，新建智能体，每个源会话对应一个智能体会话；`CLAUDE.md` / `AGENTS.md` 写入智能体指令，自动记忆和 Codex 记忆写入智能体记忆 |
| Claude Code 子智能体 | 每个对应一个助手：frontmatter 的 `name` / `description`，正文作为提示词；工具和模型字段列为依赖 |
| Cursor IDE 和 CLI 对话、Trae Markdown 导出 | 新建助手，每个源会话对应一个话题 |
| Cursor 和 Trae 规则 | 始终生效的规则写入新助手的提示词；按描述、文件匹配或手动提及生效的规则转为技能 |

### 工作流转技能

Cherry 没有工作流引擎，因此工作流转为技能：由模型使用已有工具按步骤执行。转换器只读取导出文件中的图，不调用任何远程服务。它生成一个 `SKILL.md` 目录，包含：

- frontmatter 的 `name` 和 `description`，取自工作流名称和描述；
- 输入（Inputs）部分，取自开始节点变量；
- 按图的拓扑顺序编号的步骤（Steps）；LLM 节点保留提示词，条件节点转为明确分支，循环和迭代转为有上限的重复指令，代码节点的代码作为参考放入 `scripts/`；
- 输出（Outputs）部分，取自结束/回复节点；
- 依赖（Requirements）部分，列出无法在 Cherry 中运行的节点（知识库检索、数据库、插件、带凭据的 HTTP 调用、导出中未包含的子工作流），附上去除密钥后的原始配置。MCP 引用保留服务地址和传输协议，便于用户添加为 Cherry MCP 服务；单工具插件地址会标注为不是 MCP 端点。工作流引用的业务 Skill 不在压缩包中，会单独列出，供用户通过现有 `SKILL.md` 导入另行导入。

密钥和凭据（Dify secret 变量、扣子 HTTP 鉴权）不会写入技能。扣子个人访问令牌在每次导入时输入，只在该次导入的请求中保存在内存里，不记录日志也不持久化。原始 DSL 文件保存在技能目录的 `references/` 下以便追溯。生成的技能安装后默认禁用，待用户检查后启用，预览中标注为转换生成。

### 解析规则

- 主进程解析器处理压缩包、SQLite、JSONL 和目录；渲染进程解析器处理单个文本文件（CSV、JSON、YAML）。大文件流式或分页处理，不整体经过 IPC，沿用 DeepSeek 导入器的限制。
- SQLite 数据库以只读方式打开。导入器要求用户先退出源应用；数据库被锁定或 WAL 无法读取时明确报错。
- 每个导入器在认领文件前校验格式特征及其版本或结构。未知版本、未知记录类型、损坏的父子关系和路径穿越都会报错并指出源文件，不静默丢弃数据。
- 导入的消息保留源 ID、时间戳、角色和选中分支；空消息或失败的源消息作为历史保留可见。本地存在的附件通过托管文件存储导入，缺失的附件显示为可见的占位。
- 不读取凭据和受保护的存储：Cursor 导入器只查询对话相关的键，跳过 `cursorAuth/*`；不打开 Trae 的加密数据库。
- 导入失败时不留下部分创建的助手、智能体、话题、会话、记忆文件或技能（沿用 `ImportService` 的回滚；`AgentImportService` 按会话原子发布；技能安装失败时回滚）。

### 交付顺序

1. 官方格式，因扣子套餐下线优先做扣子：扣子 CSV 日志、工作流压缩包和智能体配置；Dify DSL（助手和工作流转技能）；豆包工作 CLI JSON。
2. 本地智能体应用：WorkBuddy 和千问办公的会话、记忆和技能。
3. 编程工具和 Claude：claude.ai 的记忆和项目、Claude Code、Codex、Cursor 和 Trae。

每一步都是链接本 Spec 的堆叠实现 PR。测试样本为合成或脱敏数据；用户的私有导出数据不得进入仓库或 PR 附件。

## 考虑过的替代方案

- 使用用户的登录态或 Cookie 抓取数据（扣子、豆包、千问办公网页）：因凭据处理、服务条款和稳定性风险而放弃。
- 重新实现工作流运行时来执行 Dify/扣子的图：远超导入范围；节点依赖无法迁移的厂商插件、知识库和数据库。
- 将工作流作为纯文本附件导入：保留了数据，但模型得不到可用的流程；技能可被发现和调用。
- 所有来源都导入为助手和话题：会丢失智能体应用（WorkBuddy、千问办公）的工具调用和续聊上下文，而智能体导入路径已能保留这些信息。
- 通过扣子 OpenAPI 读取会话：只返回令牌所有者在 API/SDK 渠道创建的会话，消息只保留 180 天，CSV 导出覆盖更多；可以后续再加。OpenAPI 仍用于获取智能体配置，因为 CSV 和压缩包中都没有这部分。
- 从运行中的进程提取密钥来解密 Trae 智能体数据库：绕过了应用的保护且需要提升权限；Markdown 导出是官方支持的方式。
- 导入知识库：扣子官方 API 能列出知识库文件，但没有公开的下载接口；Dify DSL 也不包含知识库。在确认公开的下载方式之前，预览中列出被引用的知识库，由用户把源文件重新添加到 Cherry 知识库；自动导入知识库留给后续 Spec。

## 验收标准

- AC1 — 设置 → 数据 → 导入显示扣子、Dify、WorkBuddy、千问办公和豆包工作入口，每个入口都有预览，确认前不写入任何数据 (verification: renderer)
- AC2 — 豆包工作 CLI 导出的 JSON 导入为一个新助手，每个文件对应一个话题，保留顺序、角色和时间戳 (verification: unit)
- AC3 — 扣子消息日志 CSV 导入为一个新助手，按会话 ID 分组为话题并按时间排序 (verification: unit)
- AC4 — Dify `chat`、`agent-chat` 或 `completion` DSL（`.yml` 或 `.ifpkg`）创建一个新助手，其提示词、模型参数、描述和 emoji 与 DSL 一致；不支持的 DSL 版本报出明确错误 (verification: unit)
- AC5 — Dify `workflow`/`advanced-chat` DSL 和扣子工作流压缩包，每个工作流安装一个默认禁用的技能，其 `SKILL.md` 包含输入、有序步骤、分支、输出和依赖，且不含任何密钥值 (verification: unit)
- AC6 — WorkBuddy JSONL 会话导入为智能体会话，推理、工具调用和结果作为已完成历史保留，下一次模型轮次能获得这些历史 (verification: unit)
- AC7 — 千问办公旧版 JSONL 和现行 SQLite 数据库中的会话都能导入为智能体会话；数据库被锁定或不可读时不写入任何数据 (verification: unit)
- AC8 — WorkBuddy 和千问办公的记忆文件和技能导入到新智能体并经由 `SkillService` 安装，不覆盖已有的同名记忆或技能 (verification: unit)
- AC9 — 任何解析或持久化失败都不留下部分创建的助手、智能体、话题、会话、记忆文件或技能 (verification: unit)
- AC10 — 所有新增界面文案在每种语言中都存在并通过 `i18n:check` (verification: docs gate)
- AC11 — 输入扣子智能体 ID 和个人访问令牌后，根据 `GET /v1/bots/:bot_id` 创建一个新助手，将其插件、工作流和知识库列为依赖，且令牌不记录日志、不持久化 (verification: unit)
- AC12 — claude.ai 导出中的 `projects.json` 导入为助手，`memories.json` 导入为记忆，与现有的对话导入一同完成 (verification: unit)
- AC13 — Claude Code JSONL 和 Codex rollout `.jsonl` / `.jsonl.zst` 会话导入为智能体会话，工具调用作为已完成历史保留；`CLAUDE.md` / `AGENTS.md` 和记忆文件导入到新智能体 (verification: unit)
- AC14 — Cursor IDE 和 CLI 对话按 `composerData` 给出的顺序导入为话题，且不读取或复制任何 `cursorAuth/*` 键 (verification: unit)
- AC15 — Trae Markdown 导出导入为话题；Cursor 和 Trae 始终生效的规则写入助手提示词，其他规则转为技能 (verification: unit)

## 风险

- WorkBuddy 和千问办公的格式未公开，由第三方观察得出；千问办公已于 2026 年 11 月从 JSONL 切换到 SQLite。严格的格式特征校验会把格式变化转为明确错误，但源应用发版后导入器需要维护。
- 豆包工作导出结构和扣子 CSV 列未公开；第一个实现层需要脱敏的真实样本来确认。
- 工作流转技能会有损失：依赖厂商插件、知识库或数据库的节点会变成模型可能无法执行的指令。技能默认禁用并列出依赖，使这一点保持可见。
- 扣子 OpenAPI 只返回令牌所在空间的智能体，并可能随套餐下线而变化；失败时报出智能体 ID 和 HTTP 状态码。
- Cursor、Codex 和 Claude Code 经常修改本地格式（Cursor 3.0 移动了对话索引）；遇到未知结构时导入器报错，源应用发版后需要更新。
- 本地会话存储可能包含用户粘贴的密钥；导入会将内容原样复制到 Cherry 本地数据库，信任边界与源应用相同。
