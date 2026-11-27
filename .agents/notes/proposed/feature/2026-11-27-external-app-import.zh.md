# Agent Note: 从其他 AI 应用导入数据

Status: proposed

[English](2026-11-27-external-app-import.md) | 中文

## 问题

从扣子（Coze）、Dify、WorkBuddy、千问办公（QwenWork）、豆包工作、Claude、Codex、Cursor、Trae、OpenClaw、Gemini、Grok、Perplexity、同类 AI 客户端（Chatbox、LobeChat/LobeHub、Open WebUI、NextChat）及其他编程智能体（Windsurf、Cline、Qwen Code、Gemini CLI、OpenCode）迁移到 Cherry Studio 的用户，无法带走对话、助手配置、记忆、技能、规则或工作流。设置 → 数据 → 导入目前只支持 ChatGPT 和 Claude（渲染进程 `ImportService`，生成助手和话题）以及 DeepSeek（主进程 `AgentImportService`，生成智能体会话）。

各来源能提供的数据差异很大：

| 来源 | 可获得的数据 | 获取方式 | 格式稳定性 |
|---|---|---|---|
| Dify | 应用 DSL：提示词、模型参数、开场白、变量、工作流图。不含日志和知识库。 | 官方应用导出：`.yml`，Dify 1.18 起为 `.ifpkg`（包含 DSL 的压缩包） | 官方，带版本（`version`、`kind: app`） |
| 扣子 | 按智能体导出消息日志（付费套餐，单次最多 5000 条）；低代码工作流压缩包（`MANIFEST.yml` + `workflow/*.yaml`，付费套餐）；通过 `GET /v1/bots/:bot_id` 获取智能体配置（提示词、开场白、模型、插件）；通过 `GET /v1/datasets` 和 `POST /open_api/knowledge/document/list` 获取知识库文件列表（只有元数据和 `tos_uri`，没有公开的下载接口）。工作流压缩包不含密钥、业务 Skill、数据库、记忆、渠道和历史会话。扣子 3.0 的对话和记忆没有导出入口。 | 官方 CSV 日志导出、工作流导出，以及使用个人访问令牌的 OpenAPI | 官方，无版本号 |
| 豆包工作 | 每个会话一个 JSON 文件，按一问一答组织。 | 官方 CLI `doubao --export <会话ID>`；会话 ID 通过 `doubao --list` 获取 | 官方，结构未公开 |
| WorkBuddy | 用户选择的记忆文件（`SOUL.md`、`IDENTITY.md`、`USER.md`、`MEMORY.md`）和 `skills/*/SKILL.md` 目录。WorkBuddy 应用没有公开的会话导出功能，不读取其内部会话文件。 | 用户选择的文件 | 会话导出待官方功能 |
| 千问办公 | 客户端“导出会话”文件（2026-08-31 加入；格式待样本确认）；官方记忆备份 `~/.qwenworkcn/awareness/main`（`SOUL.md`、`AGENTS.md`、`USER.md`、`MEMORY.md`、`memory/`）；技能。不读取其内部 JSONL 和 SQLite 存储。 | 官方导出和备份 | 官方，结构待确认 |
| Claude | claude.ai 导出：`conversations.json`（已支持导入）、`memories.json`（`conversations_memory`、`project_memories`）、`projects.json`（`name`、`description`、`prompt_template`、`docs`）。Claude Code：会话 `~/.claude/projects/<slug>/<session>.jsonl`、`~/.claude/CLAUDE.md`、自动记忆 `~/.claude/projects/<slug>/memory/`、子智能体 `~/.claude/agents/*.md`。 | 官方账号导出；本地文件 | 导出为官方；Claude Code 位置有文档，记录格式未公开 |
| Codex | 会话 `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl`（空闲后压缩为 `.jsonl.zst`）、`~/.codex/AGENTS.md`、本地记忆 `~/.codex/memories/` 或 `memories_v2/`（生成的状态，默认关闭）。 | 本地文件 | 未公开，可从开源的记录器代码读出 |
| Cursor | 官方“Export Transcript”/“Export Chat”菜单按对话导出的 Markdown（含文本和代码块，不含附件，不支持 Cloud Agent 对话）；项目规则 `.cursor/rules/*.mdc`。用户规则同步到账号，没有本地导出。不读取其内部 `state.vscdb` / `store.db`。 | 官方 Markdown 导出；规则文件 | 官方 |
| Trae | 按会话导出 Markdown；全局规则 `~/.trae-cn/user_rules`（国际版为 `~/.trae/user_rules`），项目规则 `.trae/rules/`。智能体数据库使用 SQLCipher 加密，不读取。 | 官方 Markdown 导出；规则文件 | 官方 |
| 同类 AI 客户端（Chatbox、LobeChat/LobeHub、Open WebUI、NextChat） | 官方备份/导出 JSON 或 ZIP：对话、助手/面具、模型名、标签（Open WebUI）及全局设置。绝不导入备份中的 API Key。 | 官方 设置 → 导出 / 数据备份 | 官方 |
| Gemini、Grok、Perplexity | Gemini：Google Takeout `Gemini`（Gems）+ `My Activity → Gemini Apps`（`MyActivity.json`）。Grok：官方 Data Controls ZIP（`prod-grok-backend.json`）。Perplexity：官方单会话 Markdown 导出。 | 官方账号/会话导出 | 官方（Grok 结构未公开） |
| OpenClaw | 官方文档写明的工作区纯文本（`SOUL.md`、`USER.md`、`IDENTITY.md`、`AGENTS.md`、`MEMORY.md`、`memory/*.md`）及共享技能（`~/.openclaw/skills`）。不读取其运行态 SQLite 数据库。 | 用户选择的工作区文件 | 官方文档写明 |
| 编程智能体规则（Windsurf、Cline、Qwen Code、Gemini CLI、OpenCode） | 官方文档写明的纯文本规则与命令（`.windsurfrules`、`.clinerules/`、`.cline/rules/`、`~/.qwen/rules/`、`GEMINI.md` 及各自命令目录）。 | 用户选择的规则/命令文件 | 官方文档写明 |

`~/.claude/skills`、`~/.codex/skills` 和 `~/.cursor/skills` 下的技能已能通过 Cherry 的系统技能发现（`systemSkillSources.ts`）导入；本 Spec 直接复用。

未公开的格式可能在任一客户端版本中变化。

扣子也在对大量付费用户收缩服务：企业版于 2026-11-30 起暂停新售，火山引擎旧版套餐于 2026-12-31 停止新售和续费，现售企业版最晚只能使用到 2027-12-31（官方公告，2026-10-29）。阿里云百炼已推出 `coze-to-bailian` 迁移工具，扣子用户近期就需要迁移路径。

## 提案

### 入口与范围

设置 → 数据 → 导入为每个来源提供一个入口。入口要求选择官方导出文件；本地来源则给出检测到的默认数据目录，并允许用选择器改选。导入器先展示预览（会话、消息、助手/智能体、全局提示词、记忆追加内容、技能、MCP 服务、知识库、工作流、警告），用户确认前不写入任何数据。导入绝不覆盖已有的助手、智能体、会话、提示词、MCP 服务、记忆或技能：新建对象按来源归组或在重名时加后缀，全局记忆只在用户预览差异后以追加方式写入。

Cherry 的全局数据层包含 6 类目标：`agent_global_skill`（全局技能）、`prompt`（`visibility = 'global'` 全局提示词）、`mcp_server`（全局 MCP 配置）、`assistant` / `agent`（含内置默认智能体 Cherry Assistant）、`knowledge_base`（全局知识库），以及两套记忆存储——按智能体隔离的记忆文件（`SOUL.md`、`USER.md`、`memory/FACT.md`、`memory/JOURNAL.jsonl`）和全局 MCP Memory 知识图谱（`config/memory.json`）。由于 Cherry 目前没有跨助手和智能体统一的记忆表，全局用户记忆会追加到内置 Cherry Assistant 的记忆文件，并支持可选同步到全局 MCP Memory 知识图谱，使普通助手也能检索。

| 来源数据 | Cherry 全局目标 |
|---|---|
| 扣子 CSV 日志、豆包工作 JSON | 在来源分组（`group`）下新建助手，每个源会话对应一个话题（渲染进程 `ImportService` + `ConversationImporter`） |
| 扣子智能体配置（`GET /v1/bots/:bot_id`，已发布或草稿版本） | 在来源分组下新建助手：`prompt` ← `prompt_info.prompt`，`onboarding_info` 中的开场白和建议问题作为参考保留在提示词中，名称/描述/图标取自智能体；模型按名称匹配已有 `user_model`（不导入 API Key）；插件、工作流和知识库在预览中列为依赖 |
| Dify `chat` / `agent-chat` / `completion` DSL | 在来源分组下新建助手：`prompt` ← `pre_prompt`，`settings` ← 支持的 `completion_params`，描述和 emoji 取自 `app`；开场白和建议问题作为参考保留在提示词中 |
| 千问办公导出的会话 | 每个导出的会话对应一个智能体会话（主进程 `AgentImportService` + 其 `ConversationImporter`）；导出中包含时，角色、工具调用和结果保留为已完成的历史 |
| 全局用户记忆（`claude.ai` `conversations_memory`、WorkBuddy / 千问办公 `USER.md` / `SOUL.md` / `MEMORY.md`、Claude Code 自动记忆、Codex `~/.codex/memories`） | 按类型追加（不覆盖）到内置 Cherry Assistant 的 `USER.md` / `SOUL.md` / `memory/FACT.md`，并支持可选同步到全局 MCP Memory 知识图谱（`config/memory.json`）；项目级记忆保留在对应的助手或智能体 |
| 全局规则与可复用提示词（`~/.claude/CLAUDE.md`、`~/.codex/AGENTS.md`、Trae `~/.trae-cn/user_rules`、Cursor 始终生效规则） | 写入全局 `prompt`（`visibility = 'global'`）并标注来源，可选追加到内置 Cherry Assistant 指令 |
| 自定义斜杠命令（`~/.claude/commands/*.md`、`~/.codex/prompts/*.md`、`.cursor/commands/*.md`、`~/.gemini/commands/*.toml`、`~/.qwen/commands/*.md`、`~/.opencode/commands/*.md`） | 导入为全局 `prompt`（`visibility = 'global'`）或 `agent_global_skill` 中默认禁用的全局技能 |
| WorkBuddy、千问办公、Claude Code、Codex 和 Cursor 的 `SKILL.md` 目录 | 通过 `SkillService.installFromDirectory` / `systemSkillSources.ts` 安装到全局 `agent_global_skill`，默认禁用，重名加后缀 |
| Dify `workflow` / `advanced-chat` DSL、扣子工作流压缩包 | 每个工作流在 `agent_global_skill` 中生成一个默认禁用的全局技能（见下文） |
| 外部 MCP 配置（扣子 MCP 引用；Claude Code / Codex / Cursor / Trae 配置文件中的 MCP 项） | 导入到全局 `mcp_server`（`isActive = false`、`shouldConfig = true`），只保留传输协议、URL/命令和参数骨架；剔除所有 `env` 和 `headers` 密钥，排除单工具插件 URL |
| 自定义模型端点配置（Codex `~/.codex/config.toml`、Claude Code `~/.claude/settings.json` 中的自定义 `base_url` 和模型名） | 导入为全局 `user_provider` / `user_model` 骨架（只保留端点地址和模型名，不导入 API Key） |
| `claude.ai` `projects.json`、`artifacts/` 与 `claude_code_cloud/routines.json` | 扩展现有 Claude 导入器：每个项目成为一个助手（`prompt` ← `prompt_template`），内联 `docs` 导入为绑定的全局 `knowledge_base`，`artifacts/` 导入为 `artifact` / `note`，`routines.json` 导入为默认关闭的 `job_schedule`（`enabled = false`） |
| ChatGPT 导出补全（分片 `conversations-000.json`…、`dalle/` 图片、`user.json` 自定义指令） | 扩展现有 ChatGPT 导入器以支持分片归档，生成的图片经托管文件存储导入为 `artifact`，自定义指令导入为全局 `prompt` 或 Cherry Assistant 的 `USER.md` |
| Claude Code 和 Codex 会话 | 导入为来源智能体（或内置 Cherry Assistant）下的智能体会话，工具调用和结果保留为已完成的历史 |
| Claude Code 子智能体（`~/.claude/agents/*.md`） | 在来源分组下每个对应一个助手：frontmatter 的 `name` / `description`，正文作为提示词；工具和模型字段列为依赖 |
| Cursor 和 Trae 的 Markdown 导出 | 在来源分组下新建助手，每个源会话对应一个话题 |
| Cursor、Trae、Windsurf、Cline、Qwen Code、Gemini CLI 和 OpenCode 规则 | 始终生效的规则写入全局 `prompt`（`visibility = 'global'`）；按需触发的规则（描述、路径匹配或手动提及）作为默认禁用的全局技能安装到 `agent_global_skill` |
| 同类 AI 客户端备份（Chatbox、LobeChat/LobeHub、Open WebUI、NextChat） | 助手/面具 → `assistant`（按来源归组），对话 → `topic` + `message`，Open WebUI 标签 → `tagging`；剔除所有 API Key 和令牌 |
| Gemini Takeout、Grok 导出、Perplexity Markdown | Gemini Gems → `assistant`，Gemini `MyActivity.json` / Grok `prod-grok-backend.json` / Perplexity Markdown → 来源助手下的 `topic` + `message` |
| OpenClaw 工作区（`SOUL.md`、`USER.md`、`IDENTITY.md`、`AGENTS.md`、`MEMORY.md`、`memory/*.md`、`skills/`） | 追加到内置 Cherry Assistant 的 `SOUL.md` / `USER.md` / `memory/FACT.md`（支持可选同步全局 MCP Memory），`AGENTS.md` / `IDENTITY.md` 写入全局 `prompt` / 指令，技能经 `SkillService` / `systemSkillSources.ts` 安装 |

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
- 数据来源只限官方导出，以及厂商文档说明了位置的、用户自己的纯文本文件（Claude Code 的会话记录、记忆和子智能体；Codex 的会话和记忆；规则、记忆和技能文件）。文件由用户选择，以只读方式打开。导入器从不读取厂商的内部数据库，不解密受保护的存储，不抓取网页，不使用登录态、Cookie 或令牌（用户输入的扣子个人访问令牌除外）。
- 每个导入器在认领文件前校验格式特征及其版本或结构。未知版本、未知记录类型、损坏的父子关系和路径穿越都会报错并指出源文件，不静默丢弃数据。
- 导入的消息保留源 ID、时间戳、角色和选中分支；空消息或失败的源消息作为历史保留可见。本地存在的附件通过托管文件存储导入，缺失的附件显示为可见的占位。
- 导入失败时不留下部分创建的助手、智能体、话题、会话、记忆文件或技能（沿用 `ImportService` 的回滚；`AgentImportService` 按会话原子发布；技能安装失败时回滚）。

### 交付顺序

1. 官方格式，因扣子套餐下线优先做扣子：扣子 CSV 日志、工作流压缩包和智能体配置；Dify DSL（助手和工作流转技能）；豆包工作 CLI JSON。
2. 同类 AI 客户端与主流网页 AI：Chatbox、LobeChat/LobeHub、Open WebUI、NextChat；Gemini Takeout、Grok、Perplexity；ChatGPT 和 `claude.ai` 导出扩展。
3. 智能体工具与编程规则：OpenClaw 工作区；Claude Code、Codex、Cursor、Trae、Windsurf、Cline、Qwen Code、Gemini CLI、OpenCode（会话、记忆、规则、斜杠命令、MCP 与端点骨架）。
4. 千问办公的会话导出和记忆备份；WorkBuddy 和千问办公的记忆和技能。

每一步都是链接本 Spec 的堆叠实现 PR。测试样本为合成或脱敏数据；用户的私有导出数据不得进入仓库或 PR 附件。

## 考虑过的替代方案

- 使用用户的登录态或 Cookie 抓取数据（扣子、豆包、千问办公网页）：因凭据处理、服务条款和稳定性风险而放弃。
- 重新实现工作流运行时来执行 Dify/扣子的图：远超导入范围；节点依赖无法迁移的厂商插件、知识库和数据库。
- 将工作流作为纯文本附件导入：保留了数据，但模型得不到可用的流程；技能可被发现和调用。
- 所有来源都导入为助手和话题：会丢失智能体工具（Claude Code、Codex、千问办公）的工具调用和续聊上下文，而智能体导入路径已能保留这些信息。
- 读取未公开的内部存储（WorkBuddy 会话 JSONL、千问办公 SQLite、Cursor `state.vscdb`）：放弃，改用官方导出；这些存储不是受支持的接口，每次发版都可能变化，Cursor 的数据库还存有账号令牌。
- 通过扣子 OpenAPI 读取会话：只返回令牌所有者在 API/SDK 渠道创建的会话，消息只保留 180 天，CSV 导出覆盖更多；可以后续再加。OpenAPI 仍用于获取智能体配置，因为 CSV 和压缩包中都没有这部分。
- 从运行中的进程提取密钥来解密 Trae 智能体数据库：规避了应用的保护措施，可能违法或违反服务条款；不做。
- 导入知识库：扣子官方 API 能列出知识库文件，但没有公开的下载接口；Dify DSL 也不包含知识库。在确认公开的下载方式之前，预览中列出被引用的知识库，由用户把源文件重新添加到 Cherry 知识库；自动导入知识库留给后续 Spec。

## 验收标准

- AC1 — 设置 → 数据 → 导入显示本 Spec 中每个来源的入口，每个入口都有预览，确认前不写入任何数据 (verification: renderer)
- AC2 — 豆包工作 CLI 导出的 JSON 导入为一个新助手，每个文件对应一个话题，保留顺序、角色和时间戳 (verification: unit)
- AC3 — 扣子消息日志 CSV 导入为一个新助手，按会话 ID 分组为话题并按时间排序 (verification: unit)
- AC4 — Dify `chat`、`agent-chat` 或 `completion` DSL（`.yml` 或 `.ifpkg`）创建一个新助手，其提示词、模型参数、描述和 emoji 与 DSL 一致；不支持的 DSL 版本报出明确错误 (verification: unit)
- AC5 — Dify `workflow`/`advanced-chat` DSL 和扣子工作流压缩包，每个工作流安装一个默认禁用的技能，其 `SKILL.md` 包含输入、有序步骤、分支、输出和依赖，且不含任何密钥值 (verification: unit)
- AC6 — 没有任何导入器读取未公开的内部数据库、加密存储、网页、Cookie 或登录态；所有源文件都由用户选择并以只读方式打开 (verification: unit)
- AC7 — 千问办公客户端导出的会话导入为智能体会话；导出版本未知时不写入任何数据 (verification: unit)
- AC8 — 用户选择的 WorkBuddy 和千问办公记忆文件和技能分别追加到内置 Cherry Assistant 的记忆文件，并经由 `SkillService` 安装到 `agent_global_skill`，不覆盖已有的同名记忆或技能 (verification: unit)
- AC9 — 任何解析或持久化失败都不留下部分创建的助手、智能体、话题、会话、提示词、MCP 服务、知识库、记忆修改或技能 (verification: unit)
- AC10 — 所有新增界面文案在每种语言中都存在并通过 `i18n:check` (verification: docs gate)
- AC11 — 输入扣子智能体 ID 和个人访问令牌后，根据 `GET /v1/bots/:bot_id` 创建一个新助手，将其插件、工作流和知识库列为依赖，且令牌不记录日志、不持久化 (verification: unit)
- AC12 — claude.ai 导出中的 `projects.json` 导入为助手（内联 `docs` 导入为绑定的全局 `knowledge_base`），`memories.json` 导入为全局/项目记忆，与现有的对话导入一同完成 (verification: unit)
- AC13 — Claude Code JSONL 和 Codex rollout `.jsonl` / `.jsonl.zst` 会话导入为智能体会话，工具调用作为已完成历史保留；`CLAUDE.md` / `AGENTS.md` 和记忆文件分别导入为全局 `prompt` 与内置 Cherry Assistant 的记忆文件 (verification: unit)
- AC14 — Cursor“Export Transcript”导出和 Trae Markdown 导出导入为一个助手，每个文件对应一个话题，保留用户和助手的轮次及代码块 (verification: unit)
- AC15 — Cursor 和 Trae 始终生效的规则导入为全局 `prompt`（`visibility = 'global'`），按需触发的规则作为默认禁用的全局技能安装到 `agent_global_skill` (verification: unit)
- AC16 — 外部 MCP 配置（扣子 MCP 引用；Claude Code、Codex、Cursor 和 Trae 的 MCP 配置文件）导入到全局 `mcp_server`（`isActive = false`、`shouldConfig = true`），剔除所有 `env`/`headers` 密钥并排除单工具插件 URL (verification: unit)
- AC17 — 全局用户记忆导入以追加方式写入内置 Cherry Assistant 的 `USER.md` / `SOUL.md` / `memory/FACT.md` 而不覆盖已有内容，并在用户勾选时同步写入全局 MCP Memory 知识图谱（`config/memory.json`） (verification: unit)
- AC18 — 自定义斜杠命令（`~/.claude/commands/*.md`、`~/.codex/prompts/*.md`、`.cursor/commands/*.md`、`~/.gemini/commands/*.toml`、`~/.qwen/commands/*.md`、`~/.opencode/commands/*.md`）导入为全局 `prompt` 或默认禁用的全局技能 (verification: unit)
- AC19 — `claude.ai` 的 `artifacts/` 导入为 `artifact` / `note`，`routines.json` 导入为默认关闭的 `job_schedule`（`enabled = false`）；ChatGPT 导入支持分片 `conversations-*.json` 归档，将 `dalle/` 图片导入托管文件存储，并导入 `user.json` 中的自定义指令 (verification: unit)
- AC20 — Codex 和 Claude Code 的自定义模型端点配置导入为 `user_provider` / `user_model` 骨架，只保留端点地址和模型名，绝不导入 API Key 或令牌 (verification: unit)
- AC21 — Chatbox、LobeChat/LobeHub、Open WebUI 和 NextChat 的官方导出导入助手/面具、话题、消息和 Open WebUI 标签，同时剔除任何 API Key 或令牌 (verification: unit)
- AC22 — Gemini Takeout 将 Gems 导入为助手、`MyActivity.json` 导入为话题；Grok `prod-grok-backend.json` 和 Perplexity Markdown 导出导入为来源助手下的话题 (verification: unit)
- AC23 — OpenClaw 工作区 Markdown 文件追加到内置 Cherry Assistant 的记忆文件（及可选同步到全局 MCP Memory），技能经 `SkillService` 安装，不打开 OpenClaw 的运行态 SQLite 数据库 (verification: unit)
- AC24 — Windsurf、Cline、Qwen Code、Gemini CLI 和 OpenCode 的文档化规则分别导入为全局 `prompt`（始终生效）或默认禁用的全局技能（按需触发） (verification: unit)

## 风险

- WorkBuddy 推出公开的导出功能之前，其会话不在范围内。千问办公会话导出、Cursor 和 Trae 的 Markdown、Claude Code / Codex 的 JSONL 记录结构都没有正式规范；严格的格式特征校验会把格式变化转为明确错误。
- 豆包工作导出结构和扣子 CSV 列未公开；第一个实现层需要脱敏的真实样本来确认。
- 工作流转技能会有损失：依赖厂商插件、知识库或数据库的节点会变成模型可能无法执行的指令。技能默认禁用并列出依赖，使这一点保持可见。
- 扣子 OpenAPI 只返回令牌所在空间的智能体，并可能随套餐下线而变化；失败时报出智能体 ID 和 HTTP 状态码。
- Markdown 导出不含工具调用、附件和分支；导入的话题只有可见文本。
- 本地会话存储可能包含用户粘贴的密钥；导入会将内容原样复制到 Cherry 本地数据库，信任边界与源应用相同。
