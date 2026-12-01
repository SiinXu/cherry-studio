# Agent Note: 从其他 AI 应用导入智能体配置

Status: proposed

[English](2026-11-27-agent-setup-import.md) | 中文

## 问题

用户从其他 AI 工具转到 Cherry Studio 时，要带走两类数据：会话，以及智能体赖以工作的配置（MCP 服务器、规则和命令、Skills、记忆、定时任务）。会话已基本覆盖：

- 本地智能体历史导入（`src/main/services/conversationImport/`，[本地历史 Spec](2026-11-02-local-agent-history-import.md)）支持 Claude Code、Codex 和 OpenCode；WorkBuddy 和 DSH 只在开发构建中启用。
- DeepSeek 网页导出通过 `src/main/ai/agentSession/import/` 导入（[DeepSeek note](../../implemented/feature/2026-11-17-deepseek-agent-import.md)）。
- ChatGPT 和 Claude 网页导出通过渲染进程 `ImportService` 导入单个 `conversations.json`。

智能体配置还没有导入路径。每一类在 Cherry 里都已有归属模块，只是没有从其他应用进来的通道：

| 类别 | 现有能力 | 缺口 |
|---|---|---|
| Skills | `SkillService.discoverSystem` / `importSystem` 扫描 `systemSkillSources.ts` 中的目录（`~/.agents`、`~/.claude`、`~/.codex`、`~/.cursor`、`~/.gemini`、`~/.copilot`、OpenCode、OpenClaw、Qoder、Qwen Code、MiniMax 等）。 | 尚未列入的来源，如 WorkBuddy（需样本）。 |
| MCP | 在添加服务器对话框中粘贴 `mcpServers` JSON；deep link 由 `parseMcpServerDtos`（`src/main/services/protocol/handlers/mcpInstall.ts`）解析。 | 发现已知应用的配置文件；入库前剥离密钥（`env` 和 `headers` 以明文 JSON 存储）；批量导入时处理重名。 |
| 规则和命令 | 无。 | `~/.claude/CLAUDE.md`、`~/.claude/commands/`、`~/.codex/AGENTS.md`、`~/.codex/prompts/`、Cursor 用户规则。 |
| 智能体记忆 | 在界面中编辑单个智能体的 `SOUL.md`、`USER.md`、`memory/FACT.md`，带文件锁和版本号。Cherry 没有助手（聊天）记忆。 | 把外部记忆文件追加到选定的智能体，并展示 diff。 |
| 定时任务 | 在界面中创建；`job_schedule.enabled` 默认为 `true`。 | WorkBuddy 定时任务（需样本）。 |
| ChatGPT 网页导出 | 单个 `conversations.json`。 | 第三方资料称大型导出会拆成 `conversations-000.json` 等多个文件，有时还嵌套 ZIP；OpenAI 没有文档说明。 |

## 提案

### 原则

1. 补缺口，不做第二套导入框架。每一类数据由现有写入服务写入；导入代码只负责发现、解析、剥离密钥和预览。
2. 本地文件和目录只在主进程读取。渲染进程只展示候选项、diff 和结果。
3. 每个条目由所属服务原子提交。失败的条目跳过，其余照常写入；报告列出成功、跳过和失败的条目及原因。
4. 安全默认值：密钥在主进程写库或生成预览快照之前删除；导入的 MCP 服务器不启用、不受信任；导入的任务处于关闭状态；导入的 Skills 不绑定任何智能体。
5. 一个数据类别或一个来源一层 PR。每层附脱敏的真实样本夹具，以及 macOS、Windows、Linux 的路径用例。

交互沿用本地历史 Spec：一个主操作，点击后自动校验，再提交同一份快照。只有要合并进已有内容的数据（记忆）才展示 diff 并请用户确认。

### 模块落位

不设跨类别的协调器。`ConversationImportService` 的适配器、预览和结果都按会话设计，不复用于提示词或 MCP。每一类放在其归属模块旁边：

| 类别 | 放在哪里 | 复用 |
|---|---|---|
| MCP 发现 | 与 `mcpInstall.ts` 相邻的主进程模块，新增一个发现已知应用的 IPC | `parseMcpServerDtos`、`McpServerService.createMany` / `findByConfig` |
| 规则和命令 | 主进程只读发现模块 | `PromptService.create`，`visibility = 'global'` |
| Skills | 在 `systemSkillSources.ts` 中追加条目 | 整条 `discoverSystem` / `importSystem` 链路 |
| 智能体记忆 | 发现与 diff 放在 agent IPC 处理器旁边 | `withAgentMemoryFileLock`、`writeMemoryFile` |
| 定时任务 | `AgentJobsService` 增加一个可传 `enabled: false` 的创建变体 | `JobManager.registerJobScheduleTx` |

借鉴本地历史协调器的做法，但不共享代码：扫描任务归属窗口并会过期；预览令牌只能用一次；提交时重新读取来源并比对指纹；写入提交后再发通知。

可选的最后一层：在「设置 → 数据 → 导入本地应用数据」的每个来源下增加「配置」分区。渲染进程调用各类别的 IPC，不新增主进程协调器。

### MCP 发现与密钥剥离（第 1 期）

- 来源（每个都在三个平台核对）：Claude Desktop `claude_desktop_config.json`、Claude Code `~/.claude.json`（用户级 `mcpServers`）、Cursor `~/.cursor/mcp.json`、Codex `~/.codex/config.toml`（`[mcp_servers.*]`）。项目级 `.mcp.json` 不在范围内。默认路径不存在时，用户可以手动选择文件。
- JSON 交给 `parseMcpServerDtos`；TOML 先转成同样的 DTO。不认识的字段产生诊断信息，不静默丢弃。
- `env` 和 `headers` 保留键名，值全部清空。疑似凭据的 `args`（如 `--api-key=`、`Bearer `）清空并标出。只要清空过任何值，就设 `shouldConfig = true`。原始值不会进入预览快照或日志。
- 导入的服务器为 `isActive = false`、`isTrusted = false`。`installSource` 复用 `manual`（待决问题 2）。
- 名称、type、command 以及剥离密钥后的 args 与已有服务器一致时跳过。`createMany` 遇到重名会拒绝整批，所以调用前先把剩余冲突改名为 `名称 (来源)`。
- 预览列出每个服务器的来源文件、被清空的键和冲突状态。

### 规则和命令导入为全局提示词（第 1 期）

- 来源：`~/.claude/CLAUDE.md`、`~/.claude/commands/**/*.md`、`~/.codex/AGENTS.md`、`~/.codex/prompts/*.md`，以及样本确认位置后的 Cursor 用户规则。项目级规则不导入，因为运行时会从工作目录读取（需逐个运行时确认）。
- 每个文件生成一条 `visibility = 'global'` 的 `prompt`，标题为「来源 / 命令名」或「来源 / 文件名」。内容原样保留；`$ARGUMENTS` 等占位符只在预览中标出，不做转换。超过 `PROMPT_CONTENT_MAX`（100,000 字符）的跳过并报告。
- 提示词没有唯一约束：同标题同内容跳过；同标题不同内容加来源后缀。
- 规则不写入任何智能体的系统指令（待决问题 3）。

### 补充 Skill 来源（第 1 期）

把有样本的新目录（如 WorkBuddy）追加到 `systemSkillSources.ts`。安装、哈希、`folderName` 冲突拒绝和镜像保持不变。导入的 Skills 不绑定任何智能体；`agent_global_skill.isEnabled` 保持现有默认值。

### 智能体记忆（第 2 期）

- 目标：用户选定的一个智能体，文件为 `SOUL.md`、`USER.md`、`memory/FACT.md`。
- 来源：WorkBuddy 的 `USER.md`、`SOUL.md`、`MEMORY.md`；OpenClaw、Qoder 的明文记忆文件（需样本）。
- 以「来自 X 导入（日期）」小节追加到文件末尾，不改写已有内容。每个文件展示 diff，确认后才写入，并使用预览时读取的版本号。版本不一致或输入过大时拒绝写入。
- 不导入：`memory/JOURNAL.jsonl`（只追加的事件流，没有写入路由）；`memory.json`（`@cherry/memory` MCP 的知识图谱，不是 Markdown 记忆）。

### 定时任务（第 2 期，拿到 WorkBuddy 样本后）

- 目标：选定智能体的 `agent.task`。触发规则转成 `cron`、`interval` 或 `once`；其他的跳过并报告。工作目录沿用会话导入的目录映射。
- `registerJobScheduleTx` 在同一事务中写入 `enabled = false`；不先创建为启用再暂停。
- 任务名在所有智能体间唯一（`UNIQUE(type, name)`）；冲突时加后缀，并避开保留名 `__heartbeat__`。
- 仅在云端运行的任务（如 Claude Routines）不导入。

### ChatGPT 拆分导出（独立修复）

不依赖本 Spec 的其他部分。先用一份真实的大型 ChatGPT 导出确认是否拆分文件、是否嵌套 ZIP、有无清单文件。确认属实后，`ChatgptImporter` 接受多个 JSON 文件或整个 ZIP，并按会话 ID 去重，作为直接基于 `main` 的 `fix(chatgpt-import)`。

### 后续来源（第 3 期，按样本到位顺序）

Dify `chat` / `agent-chat` DSL（只导提示词和模型名）、扣子会话日志 CSV、Gemini Takeout、Chatbox 或 LobeChat 导出。每个来源一层。扣子的官方导出有限：消息日志可在发布管理中导出为 CSV（每次最多 5,000 条）；工作流 ZIP 导出需要付费的个人套餐；知识库不支持导出，用户需要重新收集原始文件。人格类数据（Bots、Projects、Gems、Dify 应用）等待问题 1 定论。

### PR 栈

```text
main
  <- docs(agent-setup-import): this Spec
  <- feat(mcp-import): discover and strip MCP configs from Claude Desktop, Claude Code, Cursor, and Codex
  <- feat(prompt-import): import rules and commands as global prompts
  <- feat(skill-import): add WorkBuddy and other Skill sources
  <- feat(agent-memory-import): append memory with a diff (phase 2)
  <- feat(agent-task-import): import WorkBuddy scheduled tasks (phase 2)
independent: fix(chatgpt-import): accept split exports
```

### 待维护者决定的问题

1. 人格类配置（Bots、Projects、Gems、Dify 应用）落在哪里：选定的现有智能体（本地历史先例），还是新建智能体（DeepSeek 先例）？建议：等第 3 期有样本再定。
2. MCP 的 `installSource`：复用 `manual`，还是新增 `imported` 并迁移 CHECK 约束以便追溯？建议：复用 `manual`，来源文件只在预览中显示。
3. 规则的目标：全局提示词库（不改智能体），还是选定智能体的系统指令（立即生效）？建议：提示词库。
4. 入口：做一个「从 X 迁移」的聚合页，还是在各类别现有入口里加「从应用导入」？建议：先按类别加，聚合页放到最后。
5. ChatGPT 和 Claude 网页导出是否迁到智能体导入通道（DeepSeek note 预留了这个方向）？与本 Spec 分开决定。
6. 对没有官方导出入口的云端产品（扣子、豆包、千问办公），是否单开一条登录态通道？思路是：用户授权一次会话——在 Cherry 内置的窗口里登录，或复用本机浏览器里已有的会话——主进程只按该用户自己的空间，通过产品的网页接口读取工作流画布、Bot 配置和知识库文件。它能拿到官方导出拿不到的数据（免费套餐的工作流、知识库、扣子 3.0 的对话和记忆），但也会突破本 Spec 只读官方文件的边界，依赖随时会变的未公开接口，还可能与这些产品的服务条款冲突。建议：第 1 到 3 期都不做；如果决定要做，作为单独一层、单独一份 Spec，默认不启用。

### 样本收集

写每个解析器之前先收集脱敏样本；仓库只保留结构性的合成夹具。

- Claude Desktop `claude_desktop_config.json`（macOS 和 Windows 各一份，含 `env`）
- Claude Code `~/.claude.json` 的 `mcpServers`、`~/.claude/CLAUDE.md`、`~/.claude/commands/`
- Codex `~/.codex/config.toml`（含 `mcp_servers`）、`~/.codex/AGENTS.md`、`~/.codex/prompts/`
- Cursor `~/.cursor/mcp.json` 和用户规则
- WorkBuddy 的 skills 目录、记忆 Markdown 和定时任务配置
- 一份大型 ChatGPT 导出 ZIP

## 考虑过的替代方案

- 跨类别的通用导入框架或协调器：不采用。会话适配器、预览和结果不适合提示词、MCP 或 Skills，而每一类都已有写入服务。
- 在 `agentSession/import/` 下新建 `WorkBuddyImporter`、`ClaudeCodeImporter`、`CodexImporter`：不采用。这些来源已在 `conversationImport/` 中实现；`agentSession/import/` 是 DeepSeek ZIP 通道。
- 所有类别在一次同步事务中提交、失败全量回滚：不采用。它与本地历史 Spec 的逐会话提交冲突，而且 Skill 安装要复制文件，无法放进数据库事务。
- 带独立预检和确认页的多步向导：不采用，沿用现有的单一主操作；只有记忆需要 diff 确认。
- 把扣子、Dify、n8n、RAGFlow、FastGPT 工作流编译成 `SKILL.md`：不在本 Spec 范围内。转换有损（LLM 节点、分支、循环、私有插件和知识库都会退化成不等价的文字说明），用户仍要手动恢复依赖，编译器本身也是独立的大项目。
- 用临时个人令牌通过 OpenAPI 读取扣子 Bot 配置：不采用。它需要联网并持有用户凭据，违背只读官方文件的边界。
- 按扣子套餐调整排期：不采用。官方公告是 2026-11-30 起企业版停止新售、2026-12-31 火山引擎旧版套餐清退；个人版照常销售，企业版资产保留。导出的文件无论何时导出都能导入。
- 把模型端点导入 `user_provider` / `user_model`：不在范围内，与 [#19010](https://github.com/CherryHQ/cherry-studio/issues/19010)（服务商配置和 CC Switch 迁移）重叠。
- 全局助手记忆，或同步到 `memory.json` 的第二条记忆轨道：不采用。Cherry 按智能体存放记忆，知识图谱的语义也与 Markdown 记忆不同。
- 把规则写进智能体的系统指令：不作为默认（待决问题 3），因为这会在用户未要求时修改智能体配置。
- 新增 `installSource = 'imported'`：推迟（待决问题 2），需要迁移 CHECK 约束。
- 一次覆盖调研过的全部 42 个产品，或按用户数排期：不采用。大多数路径来自公开文档、没有样本（`doubao --export`、千问办公、Trae、Kimi 等仍未验证），DAU、MAU、WAU 和 GitHub star 也不可比。范围只列有真实样本、写入路径明确的来源。
- 读取其他应用未公开的内部数据库（WorkBuddy 会话存储、千问办公 SQLite、Cursor `state.vscdb`），或解密 Trae 的 SQLCipher 数据库：不采用，存在凭据、法律和稳定性风险。用授权过的登录态调用云端产品未公开的网页接口（扣子迁 FastGPT 的工具就是这样做的）同样不在本 Spec 范围内，但记为待决问题 6 而不是否决，因为这些产品不导出的资产只有这一条路能拿到。

## 验收标准

- AC1 — MCP 发现能在 macOS、Windows、Linux 的默认路径找到 Claude Desktop、Claude Code、Cursor、Codex 的配置，找不到时接受手动选择的文件，并对不认识的字段给出诊断信息（验证：unit）
- AC2 — 导入的 MCP 服务器为 `isActive = false`、`isTrusted = false`，清空过任何值时 `shouldConfig = true`，数据库、预览快照和日志中都不出现原始 `env` 或 header 值，也不出现疑似凭据的参数（验证：unit）
- AC3 — 与已有配置一致的 MCP 服务器被跳过，重名的改为带来源后缀的名称，冲突项不会让混合批次中的其他条目失败（验证：unit）
- AC4 — 规则和命令文件逐个导入为 `visibility = 'global'` 的提示词；同标题同内容跳过，同标题不同内容加后缀，超过上限的跳过并报告（验证：unit）
- AC5 — 新增的 Skill 来源经现有 `discoverSystem` / `importSystem` 链路安装，不绑定任何智能体，`folderName` 冲突沿用现有的拒绝规则（验证：unit）
- AC6 — 记忆导入只在用户确认 diff 后追加带来源标记的小节，版本不一致时拒绝且不覆盖，从不写入 `JOURNAL.jsonl` 或 `memory.json`（验证：unit）
- AC7 — 定时任务导入在一个事务中写入 `enabled = false`，名称冲突加后缀，不支持的触发规则跳过并报告（验证：unit）
- AC8 — 发现和预览既不写来源文件也不写 Cherry 数据库，提交时来源指纹变化则要求重新预览（验证：unit）
- AC9 — 每个条目原子提交，单条失败不影响其他条目，报告列出成功、跳过和失败的条目及原因（验证：unit）
- AC10 — 新增界面文字在所有语言中都有翻译，主进程路径使用 `application.getPath`，日志不含文件内容或密钥（验证：docs gate）
- AC11 — 每层都附脱敏的真实样本夹具和三个平台的路径用例，并区分模拟测试和原生实机验证（验证：Electron）

## 风险

- 外部配置格式会随版本变化。夹具按版本组织；不认识的结构给出诊断并跳过，不做猜测。
- 密钥剥离可能漏掉藏在 args 或 URL query 中的值。按规则和白名单检测，命中即清空并在预览中标出；用户确认前不写入。
- 各平台默认路径不同。每个来源都可以手动选择文件，路径用例覆盖三个平台。
- 重复导入可能让名称后缀越堆越多。内容一致的直接跳过，只有内容不同才加后缀。
- 记忆合并的质量取决于追加的文本。导入只追加小节，不做语义合并，由用户在编辑器中整理。
- 没有样本的来源（WorkBuddy 任务和 Skills、Cursor 用户规则、ChatGPT 拆分导出）可能与公开描述不符；这些层等样本到位再做。
