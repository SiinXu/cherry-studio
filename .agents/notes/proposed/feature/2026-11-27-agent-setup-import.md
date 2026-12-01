# Agent Note: Import Agent setup from other AI apps

Status: proposed

English | [中文](2026-11-27-agent-setup-import.zh.md)

## Problem

Users moving to Cherry Studio from other AI tools bring two kinds of data: conversations and the setup their agents run on (MCP servers, rules and commands, Skills, memory, and scheduled tasks). Conversations are largely covered:

- Local Agent history import (`src/main/services/conversationImport/`, [local history Spec](2026-11-02-local-agent-history-import.md)) reads Claude Code, Codex, and OpenCode; WorkBuddy and DSH are enabled only in development builds.
- DeepSeek web exports import through `src/main/ai/agentSession/import/` ([DeepSeek note](../../implemented/feature/2026-11-17-deepseek-agent-import.md)).
- ChatGPT and Claude web exports import a single `conversations.json` through the renderer `ImportService`.

Agent setup is not. Each category already has a Cherry owner, but no path from another app:

| Category | Existing capability | Gap |
|---|---|---|
| Skills | `SkillService.discoverSystem` / `importSystem` scan the directories in `systemSkillSources.ts` (`~/.agents`, `~/.claude`, `~/.codex`, `~/.cursor`, `~/.gemini`, `~/.copilot`, OpenCode, OpenClaw, Qoder, Qwen Code, MiniMax, and others). | Sources not yet listed, such as WorkBuddy (needs a sample). |
| MCP | Pasting `mcpServers` JSON in the add-server dialog; deep links parsed by `parseMcpServerDtos` (`src/main/services/protocol/handlers/mcpInstall.ts`). | Discovering known apps' config files, stripping secrets before storage (`env` and `headers` are stored as plain JSON), and resolving name conflicts in a batch. |
| Rules and commands | None. | `~/.claude/CLAUDE.md`, `~/.claude/commands/`, `~/.codex/AGENTS.md`, `~/.codex/prompts/`, Cursor user rules. |
| Agent memory | Editing one Agent's `SOUL.md`, `USER.md`, and `memory/FACT.md` in the UI, with file locks and versions. Cherry has no assistant (chat) memory. | Appending external memory files to a chosen Agent with a diff. |
| Scheduled tasks | Creating tasks in the UI; `job_schedule.enabled` defaults to `true`. | WorkBuddy tasks (needs a sample). |
| ChatGPT web export | Single `conversations.json`. | Third-party sources report that large exports split into `conversations-000.json` … and sometimes nested ZIPs; OpenAI does not document this. |

## Proposal

### Principles

1. Fill gaps; do not build a second import framework. Each category is written by its existing service. Import code only discovers, parses, strips secrets, and previews.
2. Local files and directories are read only in the main process. The renderer shows candidates, diffs, and results.
3. Commit each item atomically through its owning service. A failed item is skipped; the rest are written; the report lists succeeded, skipped, and failed items with reasons.
4. Safe defaults: secrets are removed in the main process before any write or preview snapshot; imported MCP servers are inactive and untrusted; imported tasks are disabled; imported Skills are not bound to any Agent.
5. One data category or one source per PR layer. Each layer brings redacted real-sample fixtures and path cases for macOS, Windows, and Linux.

The import interaction follows the local history Spec: one primary action that validates automatically and then commits the same snapshot. Only data merged into existing content (memory) shows a diff and asks for confirmation.

### Placement

There is no cross-category coordinator. `ConversationImportService` adapters, previews, and results are shaped for conversations and are not reused for prompts or MCP. Each category lives next to its owner:

| Category | Placement | Reuses |
|---|---|---|
| MCP discovery | Main-process module next to `mcpInstall.ts`, plus an IPC to discover known apps | `parseMcpServerDtos`, `McpServerService.createMany` / `findByConfig` |
| Rules and commands | Main-process read-only discovery module | `PromptService.create` with `visibility = 'global'` |
| Skills | New entries in `systemSkillSources.ts` | The whole `discoverSystem` / `importSystem` path |
| Agent memory | Discovery and diff next to the agent IPC handlers | `withAgentMemoryFileLock`, `writeMemoryFile` |
| Scheduled tasks | An `AgentJobsService` create variant that accepts `enabled: false` | `JobManager.registerJobScheduleTx` |

Like the local history coordinator, but without sharing its code: scans belong to a window and expire, a preview token is single-use, commit rereads the source and compares its fingerprint, and notifications are sent after the write commits.

An optional final layer adds a "Configuration" section under each source in Settings → Data → Import local app data. The renderer calls the category IPCs; no main-process coordinator is added.

### MCP discovery and secret stripping (phase 1)

- Sources, each checked on three platforms: Claude Desktop `claude_desktop_config.json`, Claude Code `~/.claude.json` (user-level `mcpServers`), Cursor `~/.cursor/mcp.json`, Codex `~/.codex/config.toml` (`[mcp_servers.*]`). Project-level `.mcp.json` is out of scope. The user can pick a file when the default path is missing.
- JSON goes through `parseMcpServerDtos`; TOML is converted to the same DTO first. Unknown fields produce diagnostics instead of being dropped silently.
- `env` and `headers` keep their keys with every value cleared. Credential-like `args` (for example `--api-key=` or `Bearer `) are cleared and flagged. Any cleared value sets `shouldConfig = true`. Raw values never reach the preview snapshot or logs.
- Imported servers are `isActive = false` and `isTrusted = false`. `installSource` reuses `manual` (open question 2).
- A server matching an existing one by name, type, command, and secret-stripped args is skipped. `createMany` rejects the whole batch on a duplicate name, so remaining conflicts are renamed to `name (source)` before the call.
- The preview lists each server's source file, cleared keys, and conflict state.

### Rules and commands as global prompts (phase 1)

- Sources: `~/.claude/CLAUDE.md`, `~/.claude/commands/**/*.md`, `~/.codex/AGENTS.md`, `~/.codex/prompts/*.md`, and Cursor user rules once a sample confirms their location. Project-level rules are not imported because the runtime reads them from the working directory (to be confirmed per runtime).
- Each file becomes one `prompt` with `visibility = 'global'`, titled `source / command name` or `source / file name`. Content is kept verbatim; placeholders such as `$ARGUMENTS` are flagged in the preview, not converted. Content over `PROMPT_CONTENT_MAX` (100,000 characters) is skipped and reported.
- Prompts have no unique constraint: the same title with the same content is skipped; the same title with different content gets a source suffix.
- Rules are not written into any Agent's system instructions (open question 3).

### Additional Skill sources (phase 1)

New directories with samples, such as WorkBuddy, are appended to `systemSkillSources.ts`. Installation, hashing, `folderName` conflict rejection, and mirroring stay as they are. Imported Skills are not bound to any Agent; `agent_global_skill.isEnabled` keeps its current default.

### Agent memory (phase 2)

- Target: one Agent chosen by the user, files `SOUL.md`, `USER.md`, and `memory/FACT.md`.
- Sources: WorkBuddy `USER.md`, `SOUL.md`, `MEMORY.md`; OpenClaw and Qoder plain-text memory files (samples needed).
- Content is appended at the end as an "Imported from X (date)" section; existing content is never rewritten. Each file shows a diff and is written only after confirmation, using the version read at preview time. A version mismatch or an oversized input is rejected.
- Not imported: `memory/JOURNAL.jsonl` (append-only event stream with no write route) and `memory.json` (the `@cherry/memory` MCP knowledge graph, not Markdown memory).

### Scheduled tasks (phase 2, after a WorkBuddy sample)

- Target: `agent.task` on a chosen Agent. Triggers convert to `cron`, `interval`, or `once`; others are skipped and reported. Working directories follow the conversation import's directory mapping.
- `registerJobScheduleTx` writes `enabled = false` in the same transaction; tasks are never created enabled and paused afterwards.
- Task names are unique across all Agents (`UNIQUE(type, name)`); conflicts get a suffix, and the reserved `__heartbeat__` name is avoided.
- Cloud-only routines (for example Claude Routines) are not imported.

### ChatGPT split export (independent fix)

This does not depend on the rest of the Spec. A real large ChatGPT export must first confirm the file split, nested ZIPs, and any manifest. If confirmed, `ChatgptImporter` accepts multiple JSON files or the whole ZIP and deduplicates by conversation ID, as `fix(chatgpt-import)` based directly on `main`.

### Later sources (phase 3, in order of sample availability)

Dify `chat` / `agent-chat` DSL (prompt and model name only), Coze conversation-log CSV, Gemini Takeout, and Chatbox or LobeChat exports. Each source is one layer. Coze's official exports are limited: message logs export as CSV from publish management (at most 5,000 messages per export); workflow ZIP export requires a paid personal plan; knowledge bases cannot be exported, so users re-collect the original files. Persona data (Bots, Projects, Gems, Dify apps) waits for open question 1.

### Stack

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

### Open questions for maintainers

1. Where do persona configurations (Bots, Projects, Gems, Dify apps) land: a chosen existing Agent (local history precedent) or a new Agent (DeepSeek precedent)? Suggested: defer until phase 3 samples exist.
2. MCP `installSource`: reuse `manual`, or add `imported` with a CHECK-constraint migration for traceability? Suggested: reuse `manual` and show the source file only in the preview.
3. Rules target: the global prompt library (no Agent change) or a chosen Agent's system instructions (immediate effect)? Suggested: the prompt library.
4. Entry point: a "migrate from X" aggregate page, or "import from app" inside each category's existing entry? Suggested: per-category first, the aggregate page last.
5. Should ChatGPT and Claude web exports move to the Agent import channel, as the DeepSeek note anticipates? Decided separately from this Spec.
6. Should a separate login-session channel be opened for cloud products (Coze, Doubao, QwenWork) whose data has no official export? The idea: the user authorizes a session once — either by signing in inside a Cherry-hosted window, or by reusing the browser session already present on the machine — and the main process reads only that user's own workspace assets (workflow canvas, Bot configuration, knowledge-base files) over the product's web APIs. It would reach data the official exports cannot (free-plan workflows, knowledge bases, Coze 3.0 conversations and memory). It also breaks this Spec's official-files-only boundary, depends on undocumented endpoints that change without notice, and may conflict with the products' terms of service. Suggested: keep it out of phase 1 to 3, and if accepted, build it as its own opt-in layer with its own Spec, never enabled by default.

### Sample collection

Redacted samples are collected before each parser; the repository keeps only structural synthetic fixtures.

- Claude Desktop `claude_desktop_config.json` (macOS and Windows, with `env`)
- Claude Code `~/.claude.json` `mcpServers`, `~/.claude/CLAUDE.md`, `~/.claude/commands/`
- Codex `~/.codex/config.toml` (with `mcp_servers`), `~/.codex/AGENTS.md`, `~/.codex/prompts/`
- Cursor `~/.cursor/mcp.json` and user rules
- WorkBuddy skills directory, memory Markdown, and scheduled task configuration
- One large ChatGPT export ZIP

## Alternatives considered

- A generic cross-category import framework or coordinator: rejected. Conversation adapters, previews, and results do not fit prompts, MCP, or Skills, and every category already has a write service.
- New `WorkBuddyImporter`, `ClaudeCodeImporter`, and `CodexImporter` under `agentSession/import/`: rejected. These sources already live in `conversationImport/`; `agentSession/import/` is the DeepSeek ZIP channel.
- One synchronous transaction with full rollback across all categories: rejected. It conflicts with the local history Spec's per-conversation commits, and Skill installation copies files, which cannot join a database transaction.
- A multi-step wizard with separate pre-check and confirmation pages: rejected in favor of the existing single primary action; only memory needs a diff confirmation.
- Compiling Coze, Dify, n8n, RAGFlow, or FastGPT workflows into `SKILL.md`: not in scope. The conversion is lossy (LLM nodes, branches, loops, private plugins, and knowledge bases become prose without equivalence), users must still restore dependencies, and the compiler is a project of its own.
- Reading Coze Bot configuration through OpenAPI with a temporary personal token: rejected. It needs network access and the user's credential, against the official-files-only boundary.
- Scheduling around Coze plan changes: rejected. The official notices stop new enterprise sales on 2026-11-30 and retire legacy Volcano Engine plans on 2026-12-31; the personal plan stays on sale and enterprise assets are kept. Exported files stay importable whenever they are made.
- Importing model endpoints into `user_provider` / `user_model`: not in scope; it overlaps with [#19010](https://github.com/CherryHQ/cherry-studio/issues/19010) (provider configuration and CC Switch migration).
- A global assistant memory, or a second memory track syncing into `memory.json`: rejected. Cherry stores memory per Agent, and the knowledge graph has different semantics from Markdown memory.
- Writing rules into an Agent's system instructions: not the default (open question 3); it changes Agent configuration without the user asking.
- A new `installSource = 'imported'`: deferred (open question 2); it requires a CHECK-constraint migration.
- Covering all 42 surveyed products at once, or ordering phases by user counts: rejected. Most paths come from public documentation without samples (`doubao --export`, QwenWork, Trae, Kimi, and others stay unverified), and DAU, MAU, WAU, and GitHub stars are not comparable. Scope lists only sources with real samples and a clear write path.
- Reading another application's undocumented internal databases (WorkBuddy session stores, QwenWork SQLite, Cursor `state.vscdb`) or decrypting Trae's SQLCipher database: rejected for credential, legal, and stability risk. Calling cloud products' undocumented web APIs with an authorized login session, as Coze-to-FastGPT migration tools do, is not part of this Spec either, but it is recorded as open question 6 rather than rejected, because it is the only route to assets those products do not export.

## Acceptance criteria

- AC1 — MCP discovery finds Claude Desktop, Claude Code, Cursor, and Codex configurations at their default paths on macOS, Windows, and Linux, accepts a manually chosen file when none is found, and reports diagnostics for unknown fields (verification: unit)
- AC2 — Imported MCP servers have `isActive = false` and `isTrusted = false`, any cleared value sets `shouldConfig = true`, and no raw `env` or header value or credential-like argument appears in the database, preview snapshot, or logs (verification: unit)
- AC3 — An MCP server matching an existing configuration is skipped, a name conflict is renamed with a source suffix, and a conflicting item does not fail the rest of a mixed batch (verification: unit)
- AC4 — Rule and command files import one by one as `visibility = 'global'` prompts; same title and content is skipped, same title with different content gets a suffix, and content over the limit is skipped and reported (verification: unit)
- AC5 — New Skill sources install through the existing `discoverSystem` / `importSystem` path without binding any Agent, and `folderName` conflicts follow the existing rejection rule (verification: unit)
- AC6 — Memory import only appends a source-marked section after the user confirms a diff, rejects a version mismatch without overwriting, and never writes `JOURNAL.jsonl` or `memory.json` (verification: unit)
- AC7 — Scheduled task import writes `enabled = false` in one transaction, suffixes name conflicts, and skips and reports unsupported triggers (verification: unit)
- AC8 — Discovery and preview write neither source files nor the Cherry database, and a changed source fingerprint at commit requires a new preview (verification: unit)
- AC9 — Each item commits atomically, one failure does not affect other items, and the report lists succeeded, skipped, and failed items with reasons (verification: unit)
- AC10 — New UI strings exist in every locale, main-process paths use `application.getPath`, and logs contain no file content or secrets (verification: docs gate)
- AC11 — Every layer ships redacted real-sample fixtures with path cases for three platforms and separates simulated tests from native verification (verification: Electron)

## Risks

- External config formats change between releases. Fixtures are versioned, and unknown structures produce diagnostics and are skipped instead of guessed.
- Secret stripping can miss values hidden in args or URL queries. Rule- and allowlist-based detection clears matches and flags them in the preview; nothing is written before the user confirms.
- Default paths differ across platforms. Every source offers a manual file choice, and path cases cover three platforms.
- Repeated imports could pile up name suffixes. Identical content is skipped; only different content gets a suffix.
- Memory merges are only as good as the appended text. Import appends a section without semantic merging; the user tidies it in the editor.
- Sources without samples (WorkBuddy tasks and Skills, Cursor user rules, ChatGPT split exports) can turn out different from public descriptions; their layers wait for samples.
