# Agent Note: Import data from other AI apps

Status: proposed

English | [中文](2026-11-27-external-app-import.zh.md)

## Problem

Users moving to Cherry Studio from Coze, Dify, WorkBuddy, QwenWork (千问办公), Doubao Work (豆包工作), Claude, Codex, Cursor, Trae, OpenClaw, Gemini, Grok, Perplexity, AI clients (Chatbox, LobeChat/LobeHub, Open WebUI, NextChat), and other coding agents (Windsurf, Cline, Qwen Code, Gemini CLI, OpenCode) cannot bring their conversations, assistant setup, memory, skills, rules, or workflows with them. Settings → Data → Import supports only ChatGPT and Claude (renderer `ImportService`, assistant + topics) and DeepSeek (main-process `AgentImportService`, Agent sessions).

The sources expose very different data:

| Source | Data available | How it is obtained | Format stability |
|---|---|---|---|
| Dify | App DSL: prompt, model parameters, opening statement, variables, workflow graph. No logs or knowledge bases. | Official app export: `.yml`, or `.ifpkg` (zip containing the DSL) from Dify 1.18 | Official, versioned (`version`, `kind: app`) |
| Coze (扣子) | Message logs per agent (paid plans, up to 5,000 messages per export); low-code workflow zip (`MANIFEST.yml` + `workflow/*.yaml`, paid plans); agent configuration (prompt, onboarding, model, plugins) from `GET /v1/bots/:bot_id`; knowledge-base file lists from `GET /v1/datasets` and `POST /open_api/knowledge/document/list` (metadata and `tos_uri` only, no documented download endpoint). Workflow zips exclude secrets, business Skills, databases, memory, channels, and history. Coze 3.0 chats and memory have no export entry. | Official CSV log export, workflow export, and OpenAPI with a personal access token | Official, unversioned |
| Doubao Work (豆包工作) | One conversation per JSON file, question/answer pairs. | Official CLI `doubao --export <session-id>`; IDs come from `doubao --list` | Official, schema undocumented |
| WorkBuddy | Memory files (`SOUL.md`, `IDENTITY.md`, `USER.md`, `MEMORY.md`) and `skills/*/SKILL.md` folders the user selects. No session export is documented for the WorkBuddy app; its internal session files are not read. | User-selected files | Session export pending an official feature |
| QwenWork (千问办公) | Desktop “export session” file (added 2026-08-31; format to confirm with a sample); official memory backup of `~/.qwenworkcn/awareness/main` (`SOUL.md`, `AGENTS.md`, `USER.md`, `MEMORY.md`, `memory/`); skills. Its internal JSONL and SQLite stores are not read. | Official export and backup | Official, schema to confirm |
| Claude | claude.ai export: `conversations.json` (already imported), `memories.json` (`conversations_memory`, `project_memories`), `projects.json` (`name`, `description`, `prompt_template`, `docs`). Claude Code: sessions `~/.claude/projects/<slug>/<session>.jsonl`, `~/.claude/CLAUDE.md`, auto memory `~/.claude/projects/<slug>/memory/`, subagents `~/.claude/agents/*.md`. | Official account export; local files | Export official; Claude Code location documented, record format undocumented |
| Codex | Sessions `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` (`.jsonl.zst` once idle), `~/.codex/AGENTS.md`, local memories `~/.codex/memories/` or `memories_v2/` (generated state, off by default). | Local files | Undocumented, readable from the open-source recorder |
| Cursor | Per-chat Markdown from the official “Export Transcript” / “Export Chat” menu (text and code blocks; no attachments; Cloud Agent chats excluded); project rules `.cursor/rules/*.mdc`. User rules sync to the account with no local export. Its internal `state.vscdb` / `store.db` are not read. | Official Markdown export; rule files | Official |
| Trae | Per-session Markdown export; global rules `~/.trae-cn/user_rules` (`~/.trae/user_rules` for the international build), project rules `.trae/rules/`. The agent database is SQLCipher-encrypted and is not read. | Official Markdown export; rule files | Official |
| AI clients (Chatbox, LobeChat/LobeHub, Open WebUI, NextChat) | Official backup/export JSON or ZIP: chats, assistants/masks, model names, tags (Open WebUI), and global settings. API keys in backups are never imported. | Official Settings → Export / Data Backup | Official |
| Gemini, Grok, Perplexity | Gemini: Google Takeout `Gemini` (Gems) + `My Activity → Gemini Apps` (`MyActivity.json`). Grok: official Data Controls ZIP (`prod-grok-backend.json`). Perplexity: per-thread official Markdown export. | Official account / thread export | Official (Grok schema undocumented) |
| OpenClaw | Documented workspace Markdown files (`SOUL.md`, `USER.md`, `IDENTITY.md`, `AGENTS.md`, `MEMORY.md`, `memory/*.md`) and shared skills (`~/.openclaw/skills`). Its runtime SQLite database is not read. | User-selected workspace files | Documented |
| Coding agent rules (Windsurf, Cline, Qwen Code, Gemini CLI, OpenCode) | Documented plain-text rules and commands (`.windsurfrules`, `.clinerules/`, `.cline/rules/`, `~/.qwen/rules/`, `GEMINI.md`, plus command directories). | User-selected rule/command files | Documented |

Skills under `~/.claude/skills`, `~/.codex/skills`, and `~/.cursor/skills` are already importable through Cherry's system skill discovery (`systemSkillSources.ts`); this Spec reuses it.

Undocumented formats can change with any client release.

Coze is also being wound down for many paying users: enterprise plans stop new sales on 2026-11-30, legacy Volcano Engine plans stop on 2026-12-31, and current enterprise plans cannot run past 2027-12-31 (official notice dated 2026-10-29). Alibaba Cloud Bailian already ships a `coze-to-bailian` migration tool, so Coze users need a migration path soon.

## Proposal

### Entry and scope

Settings → Data → Import gets one entry per source. Each entry asks for the official export file, or for local sources offers the detected default data directory with a picker to override it. The importer shows a preview (conversations, messages, assistants/agents, global prompts, memory additions, skills, MCP servers, knowledge bases, workflows, warnings) and writes nothing until the user confirms. Imports never overwrite existing assistants, agents, sessions, prompts, MCP servers, memory, or skills: new entities are created with source groups or suffixes on conflict, and global memory files are appended only after the user previews the diff.

Cherry's global data layer has six targets: `agent_global_skill` (global skills), `prompt` (`visibility = 'global'`), `mcp_server` (global MCP configs), `assistant` / `agent` (including the built-in default Cherry Assistant), `knowledge_base`, and two memory stores — per-agent files (`SOUL.md`, `USER.md`, `memory/FACT.md`, `memory/JOURNAL.jsonl`) plus the global MCP Memory graph (`config/memory.json`). Because Cherry has no single memory table shared by assistants and agents, global user memories append into the built-in Cherry Assistant's memory files and optionally sync into the global MCP Memory graph so assistants can also query them.

| Source data | Cherry global target |
|---|---|
| Coze CSV logs, Doubao Work JSON | New assistant (in a source `group`) with one topic per source conversation (renderer `ImportService` + `ConversationImporter`) |
| Coze agent configuration (`GET /v1/bots/:bot_id`, published or draft) | New assistant in a source `group`: `prompt` ← `prompt_info.prompt`, opening statement and suggested questions from `onboarding_info` kept in the prompt as reference, name/description/icon from the bot; model matched by name against existing `user_model` (no API keys imported); plugins, workflows, and knowledge bases listed as requirements |
| Dify `chat` / `agent-chat` / `completion` DSL | New assistant in a source `group`: `prompt` ← `pre_prompt`, `settings` ← supported `completion_params`, description and emoji from `app`; opening statement and suggested questions kept in the prompt as reference |
| QwenWork exported sessions | New Agent session per exported session (main-process `AgentImportService` + its `ConversationImporter`), keeping roles, tool calls, and results as completed history when the export contains them |
| Global user memory (`claude.ai` `conversations_memory`, WorkBuddy/QwenWork `USER.md` / `SOUL.md` / `MEMORY.md`, Claude Code auto memory, Codex `~/.codex/memories`) | Appended (never overwritten) to the built-in Cherry Assistant's `USER.md` / `SOUL.md` / `memory/FACT.md` by category, with an opt-in sync to the global MCP Memory graph (`config/memory.json`); project-scoped memories stay on their matching assistant or Agent |
| Global rules and reusable prompts (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, Trae `~/.trae-cn/user_rules`, always-apply Cursor rules) | Global `prompt` entries (`visibility = 'global'`) tagged with source, optionally appended to the built-in Cherry Assistant's instructions |
| Custom slash commands (`~/.claude/commands/*.md`, `~/.codex/prompts/*.md`, `.cursor/commands/*.md`, `~/.gemini/commands/*.toml`, `~/.qwen/commands/*.md`, `~/.opencode/commands/*.md`) | Global `prompt` entries (`visibility = 'global'`) or disabled global skills in `agent_global_skill` |
| WorkBuddy, QwenWork, Claude Code, Codex, and Cursor `SKILL.md` folders | Global `agent_global_skill` via `SkillService.installFromDirectory` / `systemSkillSources.ts`, installed disabled with name-conflict suffixes |
| Dify `workflow` / `advanced-chat` DSL, Coze workflow zip | One disabled global skill per workflow in `agent_global_skill` (see below) |
| External MCP configs (Coze MCP references; Claude Code / Codex / Cursor / Trae MCP config files) | Global `mcp_server` entries (`isActive = false`, `shouldConfig = true`) with transport, URL/command, and args only; all `env` and `headers` secrets are stripped, and single-tool plugin URLs are excluded |
| Custom model endpoint configs (Codex `~/.codex/config.toml`, Claude Code `~/.claude/settings.json` custom `base_url` / model names) | Global `user_provider` / `user_model` skeletons (endpoint URL and model names only; API keys are never imported) |
| `claude.ai` `projects.json`, `artifacts/`, and `claude_code_cloud/routines.json` | Extends the existing Claude importer: each project becomes an assistant (`prompt` ← `prompt_template`), inline `docs` import into a bound global `knowledge_base`, `artifacts/` import into `artifact` / `note`, and `routines.json` imports into `job_schedule` (`enabled = false`) |
| ChatGPT export extras (split `conversations-000.json`… archives, `dalle/` images, `user.json` custom instructions) | Extends the existing ChatGPT importer to accept split archives, import generated images into managed file storage / `artifact`, and import custom instructions into global `prompt` or Cherry Assistant's `USER.md` |
| Claude Code and Codex sessions | Agent sessions under a source Agent (or the built-in Cherry Assistant), keeping tool calls and results as completed history |
| Claude Code subagents (`~/.claude/agents/*.md`) | One assistant each in a source `group`: frontmatter `name` / `description`, body as prompt; tool and model fields listed as requirements |
| Cursor and Trae Markdown exports | New assistant in a source `group` with one topic per source conversation |
| Cursor, Trae, Windsurf, Cline, Qwen Code, Gemini CLI, and OpenCode rules | Always-apply rules become global `prompt` entries (`visibility = 'global'`); conditional rules (description, glob/paths, or manual mention) install as disabled global skills in `agent_global_skill` |
| AI client backups (Chatbox, LobeChat/LobeHub, Open WebUI, NextChat) | Assistants/masks → `assistant` (in a source `group`), chats → `topic` + `message`, Open WebUI tags → `tagging`; API keys and tokens are stripped |
| Gemini Takeout, Grok export, Perplexity Markdown | Gemini Gems → `assistant`, Gemini `MyActivity.json` / Grok `prod-grok-backend.json` / Perplexity Markdown → `topic` + `message` under a source `assistant` |
| OpenClaw workspace (`SOUL.md`, `USER.md`, `IDENTITY.md`, `AGENTS.md`, `MEMORY.md`, `memory/*.md`, `skills/`) | Appended to the built-in Cherry Assistant's `SOUL.md` / `USER.md` / `memory/FACT.md` (with opt-in sync to global MCP Memory), `AGENTS.md` / `IDENTITY.md` to global `prompt` / instructions, and skills via `SkillService` / `systemSkillSources.ts` |

### Workflow to skill

Cherry has no workflow engine, so a workflow becomes a skill: the model follows its steps with the tools it already has. The converter reads the graph only from the exported file and never calls a remote service. It writes a `SKILL.md` folder containing:

- frontmatter `name` and `description` from the workflow name and description;
- an Inputs section from start-node variables;
- numbered Steps in topological order of the graph; LLM nodes keep their prompts, condition nodes become explicit branches, loops and iterations become bounded repetition instructions, and code nodes keep their code in `scripts/` as reference;
- an Outputs section from end/answer nodes;
- a Requirements section listing nodes that cannot run in Cherry (knowledge retrieval, databases, plugins, HTTP calls with credentials, sub-workflows not included in the export), each with its original configuration minus secrets. MCP references keep the server URL and transport so the user can add them as Cherry MCP servers; single-tool plugin URLs are marked as not being MCP endpoints. Business Skills referenced by the workflow are not in the zip and are listed for separate import through the existing `SKILL.md` import.

Secrets and credentials (Dify secret variables, Coze HTTP auth) are never written into the skill. The Coze personal access token is entered per import, kept in memory for that import's requests only, and never logged or persisted. The original DSL file is kept in the skill folder under `references/` for traceability. Generated skills are installed disabled until the user reviews them, and the preview labels them as converted.

### Parsing rules

- Main-process parsers handle zip/SQLite/JSONL and directories; renderer parsers handle single text files (CSV, JSON, YAML). Large inputs stream or page instead of crossing IPC whole, following the DeepSeek importer's limits.
- Sources are limited to official exports and to the user's own plain-text files at locations the vendor documents (Claude Code transcripts, memory, and subagents; Codex sessions and memories; rule, memory, and skill files). Files are chosen by the user and opened read-only. Importers never read a vendor's internal databases, decrypt protected stores, scrape web pages, or use login sessions, cookies, or tokens other than the Coze personal access token the user enters.
- Each importer validates a format fingerprint and its version or schema before claiming a file. Unknown versions, unknown record types, broken parent links, and path traversal fail with a message naming the source file; nothing is silently dropped.
- Imported messages keep source IDs, timestamps, roles, and the selected branch; empty or failed source messages stay visible as history. Attachments that exist locally go through managed file storage; missing ones become visible placeholders.
- A failed import leaves no partial assistant, Agent, topic, session, memory file, or skill (existing rollback in `ImportService`; per-session atomic publish in `AgentImportService`; skill installs rolled back on failure).

### Delivery order

1. Official formats, Coze first because of its plan shutdown: Coze CSV logs, workflow zip, and agent configuration; Dify DSL (assistant and workflow-to-skill); Doubao Work CLI JSON.
2. AI clients and mainstream web AI: Chatbox, LobeChat/LobeHub, Open WebUI, NextChat; Gemini Takeout, Grok, Perplexity; ChatGPT and `claude.ai` export extensions.
3. Agent tools and coding rules: OpenClaw workspace; Claude Code, Codex, Cursor, Trae, Windsurf, Cline, Qwen Code, Gemini CLI, OpenCode (sessions, memory, rules, slash commands, MCP and endpoint skeletons).
4. QwenWork session export and memory backup; WorkBuddy and QwenWork memory and skills.

Each step is a stacked implementation PR that links this Spec. Fixtures are synthetic or redacted; private user exports never enter the repository or PR attachments.

## Alternatives considered

- Fetching data with the user's login session or cookies (Coze, Doubao, QwenWork web): rejected for credential handling, terms-of-service, and stability risk.
- Re-implementing a workflow runtime to execute Dify/Coze graphs: far beyond import scope; nodes depend on vendor plugins, knowledge bases, and databases that cannot be migrated.
- Importing workflows as plain text attachments: keeps the data but gives the model no usable procedure; a skill is discoverable and invocable.
- Importing all sources as assistants and topics: loses tool calls and continuation context for agent tools (Claude Code, Codex, QwenWork), which the Agent import path already preserves.
- Reading undocumented internal stores (WorkBuddy session JSONL, QwenWork SQLite, Cursor `state.vscdb`): rejected in favor of official exports; these stores are not a supported interface, change between releases, and Cursor's also holds account tokens.
- Reading Coze conversations through its OpenAPI: only returns API/SDK-channel conversations created by the token owner and keeps messages for 180 days, so the CSV export covers more; it can be added later. The OpenAPI is still used for agent configuration, which the CSV and zip do not contain.
- Decrypting Trae's agent database by extracting the key from the running process: circumvents the app's protection and may break the law or its terms; never done.
- Importing knowledge bases: Coze's official API lists knowledge-base files but documents no download endpoint, and Dify DSL excludes knowledge bases. Until a documented download path is confirmed, the preview lists the referenced knowledge bases and the user re-adds the source files to a Cherry knowledge base; automated knowledge-base import is a follow-up Spec.

## Acceptance criteria

- AC1 — Settings → Data → Import shows entries for every source in this Spec, each with a preview that writes nothing before confirmation (verification: renderer)
- AC2 — A Doubao Work CLI export JSON imports as one new assistant with one topic per file, preserving order, roles, and timestamps (verification: unit)
- AC3 — A Coze message-log CSV imports as one new assistant with topics grouped by conversation ID in time order (verification: unit)
- AC4 — A Dify `chat`, `agent-chat`, or `completion` DSL (`.yml` or `.ifpkg`) creates a new assistant whose prompt, model parameters, description, and emoji match the DSL; unsupported DSL versions fail with a named error (verification: unit)
- AC5 — A Dify `workflow`/`advanced-chat` DSL and a Coze workflow zip each install one disabled skill per workflow whose `SKILL.md` contains inputs, ordered steps, branches, outputs, and requirements, with no secret values (verification: unit)
- AC6 — No importer reads an undocumented internal database, encrypted store, web page, cookie, or login session; every source file is chosen by the user and opened read-only (verification: unit)
- AC7 — A QwenWork desktop session export imports as an Agent session, and an unknown export version fails without writing anything (verification: unit)
- AC8 — WorkBuddy and QwenWork memory files and skills chosen by the user append to the built-in Cherry Assistant's memory files and install into `agent_global_skill` via `SkillService`, without overwriting existing memory or skills of the same name (verification: unit)
- AC9 — Any parse or persistence failure leaves no partial assistant, Agent, topic, session, prompt, MCP server, knowledge base, memory edit, or skill (verification: unit)
- AC10 — All new UI strings exist in every locale and pass `i18n:check` (verification: docs gate)
- AC11 — A Coze bot ID plus personal access token creates one new assistant from `GET /v1/bots/:bot_id`, lists its plugins, workflows, and knowledge bases as requirements, and never logs or persists the token (verification: unit)
- AC12 — A claude.ai export imports `projects.json` as assistants (with inline `docs` into a bound global `knowledge_base`) and `memories.json` as global/project memory, alongside the existing conversation import (verification: unit)
- AC13 — Claude Code JSONL and Codex rollout `.jsonl` / `.jsonl.zst` sessions import as Agent sessions with tool calls as completed history, and `CLAUDE.md` / `AGENTS.md` and memory files import into global `prompt` and the built-in Cherry Assistant's memory files (verification: unit)
- AC14 — Cursor “Export Transcript” and Trae Markdown exports import as one assistant with one topic per file, preserving user/assistant turns and code blocks (verification: unit)
- AC15 — Always-apply Cursor and Trae rules import as global `prompt` entries (`visibility = 'global'`) and conditional rules install as disabled global skills in `agent_global_skill` (verification: unit)
- AC16 — External MCP server configs (Coze MCP references; Claude Code, Codex, Cursor, and Trae MCP config files) import into global `mcp_server` with `isActive = false` and `shouldConfig = true`, stripping all `env`/`headers` secrets and excluding single-tool plugin URLs (verification: unit)
- AC17 — Global user memory imports append to the built-in Cherry Assistant's `USER.md` / `SOUL.md` / `memory/FACT.md` without overwriting existing content, and when enabled by the user also sync entries into the global MCP Memory graph (`config/memory.json`) (verification: unit)
- AC18 — Custom slash commands (`~/.claude/commands/*.md`, `~/.codex/prompts/*.md`, `.cursor/commands/*.md`, `~/.gemini/commands/*.toml`, `~/.qwen/commands/*.md`, `~/.opencode/commands/*.md`) import as global `prompt` entries or disabled global skills (verification: unit)
- AC19 — `claude.ai` `artifacts/` import into `artifact` / `note` and `routines.json` imports into `job_schedule` (`enabled = false`); ChatGPT imports accept split `conversations-*.json` archives, import `dalle/` images into managed file storage, and import `user.json` custom instructions (verification: unit)
- AC20 — Custom model endpoint configs from Codex and Claude Code create `user_provider` / `user_model` skeletons with endpoint URL and model names only, never importing API keys or tokens (verification: unit)
- AC21 — Official exports from Chatbox, LobeChat/LobeHub, Open WebUI, and NextChat import assistants/masks, topics, messages, and Open WebUI tags while stripping any API keys or tokens (verification: unit)
- AC22 — Gemini Takeout imports Gems as assistants and `MyActivity.json` as topics; Grok `prod-grok-backend.json` and Perplexity Markdown exports import as topics under a source assistant (verification: unit)
- AC23 — OpenClaw workspace Markdown files append to the built-in Cherry Assistant's memory files (and optionally global MCP Memory) and install skills via `SkillService`, without opening OpenClaw's runtime SQLite database (verification: unit)
- AC24 — Documented rules from Windsurf, Cline, Qwen Code, Gemini CLI, and OpenCode import as global `prompt` entries (always-apply) or disabled global skills (conditional) (verification: unit)

## Risks

- WorkBuddy sessions stay out of scope until it ships a documented export. The QwenWork session export, Cursor and Trae Markdown, and Claude Code / Codex JSONL record shapes are not formally specified; strict fingerprints turn format drift into clear errors.
- The Doubao Work export schema and the Coze CSV columns are not documented; the first implementation layer needs redacted real samples to confirm them.
- Workflow-to-skill is lossy: nodes depending on vendor plugins, knowledge bases, or databases become instructions the model may be unable to follow. Installing skills disabled and listing requirements keeps this visible.
- The Coze OpenAPI only returns bots in spaces where the token was created and may change with the plan shutdown; failures name the bot ID and HTTP status.
- Markdown exports drop tool calls, attachments, and branches; imported topics carry only the visible text.
- Local session stores can contain pasted secrets; imports copy content as-is into Cherry's local database, the same trust boundary as the source app.
