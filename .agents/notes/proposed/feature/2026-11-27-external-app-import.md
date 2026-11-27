# Agent Note: Import data from Coze, Dify, WorkBuddy, QwenWork, and Doubao Work

Status: proposed

English | [中文](2026-11-27-external-app-import.zh.md)

## Problem

Users moving to Cherry Studio from Coze, Dify, WorkBuddy, QwenWork (千问办公), and Doubao Work (豆包工作) cannot bring their conversations, assistant setup, memory, skills, or workflows with them. Settings → Data → Import supports only ChatGPT and Claude (renderer `ImportService`, assistant + topics) and DeepSeek (main-process `AgentImportService`, Agent sessions).

The five sources expose very different data:

| Source | Data available | How it is obtained | Format stability |
|---|---|---|---|
| Dify | App DSL: prompt, model parameters, opening statement, variables, workflow graph. No logs or knowledge bases. | Official app export: `.yml`, or `.ifpkg` (zip containing the DSL) from Dify 1.18 | Official, versioned (`version`, `kind: app`) |
| Coze (扣子) | Message logs per agent (paid plans, up to 5,000 messages per export); low-code workflow zip (`MANIFEST.yml` + `workflow/*.yaml`, paid plans); agent configuration (prompt, onboarding, model, plugins) from `GET /v1/bots/:bot_id`; knowledge-base file lists from `GET /v1/datasets` and `POST /open_api/knowledge/document/list` (metadata and `tos_uri` only, no documented download endpoint). Workflow zips exclude secrets, business Skills, databases, memory, channels, and history. Coze 3.0 chats and memory have no export entry. | Official CSV log export, workflow export, and OpenAPI with a personal access token | Official, unversioned |
| Doubao Work (豆包工作) | One conversation per JSON file, question/answer pairs. | Official CLI `doubao --export <session-id>`; IDs come from `doubao --list` | Official, schema undocumented |
| WorkBuddy | Sessions `~/.workbuddy/projects/*/*.jsonl` (CodeBuddy Code records: `message`, `function_call`, `function_call_result`, `reasoning`, ...), `SOUL.md`/`IDENTITY.md`/`USER.md`/`MEMORY.md`, `skills/*/SKILL.md`. | Local files; no export feature | Undocumented, observed by third parties |
| QwenWork (千问办公) | Sessions in `~/.qwenworkcn`: legacy Claude Code-shaped JSONL under `projects/`, current SQLite `.harness/flash-cli/qwenwork/qwenwork.db` (`session`, `message`); memory `~/.qwenworkcn/awareness/main` (`SOUL.md`, `AGENTS.md`, `USER.md`, `MEMORY.md`, `memory/`); skills. | Local files; the official backup covers only the memory directory | Undocumented, two formats in use |

Undocumented formats can change with any client release.

Coze is also being wound down for many paying users: enterprise plans stop new sales on 2026-11-30, legacy Volcano Engine plans stop on 2026-12-31, and current enterprise plans cannot run past 2027-12-31 (official notice dated 2026-10-29). Alibaba Cloud Bailian already ships a `coze-to-bailian` migration tool, so Coze users need a migration path soon.

## Proposal

### Entry and scope

Settings → Data → Import gets one entry per source. Each entry asks for the official export file, or for local sources offers the detected default data directory with a picker to override it. The importer shows a preview (conversations, messages, assistants/agents, memory files, skills, workflows, warnings) and writes nothing until the user confirms. Every import creates new Cherry objects; it never appends to or overwrites existing assistants, agents, sessions, memory, or skills.

| Source data | Cherry target |
|---|---|
| Coze CSV logs, Doubao Work JSON | New assistant with one topic per source conversation (renderer `ImportService` + `ConversationImporter`) |
| Coze agent configuration (`GET /v1/bots/:bot_id`, published or draft) | New assistant: `prompt` ← `prompt_info.prompt`, opening statement and suggested questions from `onboarding_info` kept in the prompt as reference, name/description/icon from the bot; plugins, workflows, and knowledge bases listed as requirements in the preview |
| Dify `chat` / `agent-chat` / `completion` DSL | New assistant: `prompt` ← `pre_prompt`, `settings` ← supported `completion_params`, description and emoji from `app`; opening statement and suggested questions kept in the prompt as reference |
| WorkBuddy and QwenWork sessions | New Agent with one Agent session per source session (main-process `AgentImportService` + its `ConversationImporter`), keeping roles, reasoning, tool calls and results as completed history |
| WorkBuddy and QwenWork memory files | The new Agent's `SOUL.md` / `USER.md` / memory, shown in the preview with source paths; `AGENTS.md` / `IDENTITY.md` go to the Agent's instructions |
| WorkBuddy and QwenWork `SKILL.md` folders | Installed through `SkillService.installFromDirectory`, so existing skill safety checks and name-conflict handling apply |
| Dify `workflow` / `advanced-chat` DSL, Coze workflow zip | One generated skill per workflow (see below) |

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
- SQLite databases are opened read-only. The importer asks the user to quit the source app first and fails clearly if the database is locked or the WAL cannot be read.
- Each importer validates a format fingerprint and its version or schema before claiming a file. Unknown versions, unknown record types, broken parent links, and path traversal fail with a message naming the source file; nothing is silently dropped.
- Imported messages keep source IDs, timestamps, roles, and the selected branch; empty or failed source messages stay visible as history. Attachments that exist locally go through managed file storage; missing ones become visible placeholders.
- A failed import leaves no partial assistant, Agent, topic, session, memory file, or skill (existing rollback in `ImportService`; per-session atomic publish in `AgentImportService`; skill installs rolled back on failure).

### Delivery order

1. Official formats, Coze first because of its plan shutdown: Coze CSV logs, workflow zip, and agent configuration; Dify DSL (assistant and workflow-to-skill); Doubao Work CLI JSON.
2. Local agent apps: WorkBuddy and QwenWork sessions, memory, and skills.

Each step is a stacked implementation PR that links this Spec. Fixtures are synthetic or redacted; private user exports never enter the repository or PR attachments.

## Alternatives considered

- Fetching data with the user's login session or cookies (Coze, Doubao, QwenWork web): rejected for credential handling, terms-of-service, and stability risk.
- Re-implementing a workflow runtime to execute Dify/Coze graphs: far beyond import scope; nodes depend on vendor plugins, knowledge bases, and databases that cannot be migrated.
- Importing workflows as plain text attachments: keeps the data but gives the model no usable procedure; a skill is discoverable and invocable.
- Importing all sources as assistants and topics: loses tool calls and continuation context for agent apps (WorkBuddy, QwenWork), which the Agent import path already preserves.
- Reading Coze conversations through its OpenAPI: only returns API/SDK-channel conversations created by the token owner and keeps messages for 180 days, so the CSV export covers more; it can be added later. The OpenAPI is still used for agent configuration, which the CSV and zip do not contain.
- Importing knowledge bases: Coze's official API lists knowledge-base files but documents no download endpoint, and Dify DSL excludes knowledge bases. Until a documented download path is confirmed, the preview lists the referenced knowledge bases and the user re-adds the source files to a Cherry knowledge base; automated knowledge-base import is a follow-up Spec.

## Acceptance criteria

- AC1 — Settings → Data → Import shows Coze, Dify, WorkBuddy, QwenWork, and Doubao Work entries, each with a preview that writes nothing before confirmation (verification: renderer)
- AC2 — A Doubao Work CLI export JSON imports as one new assistant with one topic per file, preserving order, roles, and timestamps (verification: unit)
- AC3 — A Coze message-log CSV imports as one new assistant with topics grouped by conversation ID in time order (verification: unit)
- AC4 — A Dify `chat`, `agent-chat`, or `completion` DSL (`.yml` or `.ifpkg`) creates a new assistant whose prompt, model parameters, description, and emoji match the DSL; unsupported DSL versions fail with a named error (verification: unit)
- AC5 — A Dify `workflow`/`advanced-chat` DSL and a Coze workflow zip each install one disabled skill per workflow whose `SKILL.md` contains inputs, ordered steps, branches, outputs, and requirements, with no secret values (verification: unit)
- AC6 — WorkBuddy JSONL sessions import as Agent sessions with reasoning, tool calls, and results as completed history, and the next model turn receives that history (verification: unit)
- AC7 — QwenWork sessions from both the legacy JSONL and the current SQLite database import as Agent sessions; a locked or unreadable database fails without writing anything (verification: unit)
- AC8 — WorkBuddy and QwenWork memory files and skills import into the new Agent and through `SkillService`, without overwriting existing memory or skills of the same name (verification: unit)
- AC9 — Any parse or persistence failure leaves no partial assistant, Agent, topic, session, memory file, or skill (verification: unit)
- AC10 — All new UI strings exist in every locale and pass `i18n:check` (verification: docs gate)
- AC11 — A Coze bot ID plus personal access token creates one new assistant from `GET /v1/bots/:bot_id`, lists its plugins, workflows, and knowledge bases as requirements, and never logs or persists the token (verification: unit)

## Risks

- WorkBuddy and QwenWork formats are undocumented and observed by third parties; QwenWork already switched from JSONL to SQLite in November 2026. Strict fingerprints turn format drift into clear errors, but importers need maintenance after source releases.
- The Doubao Work export schema and the Coze CSV columns are not documented; the first implementation layer needs redacted real samples to confirm them.
- Workflow-to-skill is lossy: nodes depending on vendor plugins, knowledge bases, or databases become instructions the model may be unable to follow. Installing skills disabled and listing requirements keeps this visible.
- The Coze OpenAPI only returns bots in spaces where the token was created and may change with the plan shutdown; failures name the bot ID and HTTP status.
- Local session stores can contain pasted secrets; imports copy content as-is into Cherry's local database, the same trust boundary as the source app.
