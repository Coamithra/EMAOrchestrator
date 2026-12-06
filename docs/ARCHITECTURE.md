# Architecture

Central controller pattern: orchestrator parses the runbook into discrete steps, spawns one Claude CLI session per Trello card (each in its own git worktree), feeds step-specific prompts, detects completion, and advances automatically.

Per-module detail lives in two companion docs: [`main-process.md`](main-process.md) for every service under `src/main/`, and [`renderer.md`](renderer.md) for the React UI.

## Tech Stack

- Electron + React + TypeScript (desktop app)
- `@anthropic-ai/claude-agent-sdk` (spawns Claude CLI, provides typed events and permission callbacks)
- Block-based React chat terminal (renders SDK events as styled React components — markdown, code highlighting, collapsible tool panels)

### CLI Interaction Model (Spike #003)

**Decision:** Use the Claude Agent SDK (`@anthropic-ai/claude-agent-sdk`) for all CLI interaction. The SDK's `query()` returns an AsyncGenerator yielding typed `SDKMessage` objects. Permissions are handled via `canUseTool` callback; `AskUserQuestion` arrives as a tool-use event in the message stream. The renderer turns these events into blocks in a React chat terminal (see [`renderer.md`](renderer.md)) — no node-pty or real PTY needed.

**Why not PTY?** Detecting permissions and step completion from ANSI-encoded Ink/React TUI output is fragile and breaks on Claude Code updates. The orchestrator needs structured events, not terminal scraping.

**Full decision doc:** `docs/spike-003-cli-interaction-model.md`

### Context Strategy for Multi-Step Prompts (Spike #009)

**Decision:** Use a single long-lived SDK session per agent. Each runbook step is sent as a new prompt within the same conversation — prior-step context is already in Claude's memory. No manual context injection, summarization, or sliding window needed. The SDK's built-in auto-compaction handles the edge case where context approaches the 1M token limit.

**Why not inject context?** With a 1M-token context window and SDK auto-compaction as a safety net, manually managing context is unnecessary complexity. A 29-step runbook fits comfortably (~670K tokens including prompts, outputs, and generation room).

**Model:** The app sets no model. Agent sessions (`cli-driver.ts` passes `model` only if a caller sets `CliSessionOptions.model`, and none does), the smart approval service and the smart runbook parser all run on whatever model Claude Code picks when none is given (the user's Claude Code settings decide it). The strategy assumes that model has a 1M-token window; with a smaller one, auto-compaction becomes the main mechanism rather than a safety net.

**Full decision doc:** `docs/spike-009-context-strategy.md`

## Project Structure

- `src/shared/` — Types and constants shared between main process and renderer
- `src/main/` — Electron main process
- `src/preload/` — Preload scripts (context bridge for IPC)
- `src/renderer/` — React frontend (Vite-bundled)
- `electron.vite.config.ts` — Vite config for main/preload/renderer
- `electron-builder.yml` — Packaging configuration
- `docs/` — Architecture and area docs, decision docs, spike write-ups, the runbook (`CONTRIBUTING.md`), and the tracker of any card in progress
- `spikes/` — Proof-of-concept scripts from research spikes

## IPC Bridge (`src/shared/ipc.ts`)

Central definition of all IPC channel constants and the renderer API type.

- **`IpcChannels`** — String constants for all channels (config, dialog, CLI, worktree, agent persistence, orchestration). Prevents typos and provides a single source of truth.
- **`CliEvent`** — Discriminated union of all CLI events pushed from main to renderer.
- **`CliEventPayload`** — Wrapper with `sessionId` + `CliEvent` for the `cli:event` channel.
- **`AgentAPI`** — TypeScript interface for the CLI/worktree portion of the preload API.
- **`AgentCreateAPI`** — TypeScript interface for agent creation from the renderer (`createAgent(card)`).
- **`OrchestrationAPI`** — TypeScript interface for the orchestration loop portion of the preload API.

## Code Style

Prettier: single quotes, no semicolons, 100-char line width, no trailing commas. EditorConfig: 2-space indent, LF line endings.

## Configuration

App config stored at `app.getPath('userData')/config.json`. Config service in `src/main/config-service.ts`. Schema defined in `src/shared/config.ts`. Notable fields:

- **`defaultBranch`** (string, optional) — Explicit base branch for worktree creation. When empty (default), auto-detected via `git symbolic-ref --short HEAD` (falls back to `main`). Configurable in Settings via a dropdown that fetches remote branches from origin.
- **`worktreeBasePath`** (string, optional) — Custom base directory for agent worktrees. When empty (default), worktrees are created as siblings to the repo directory.
- **`trelloBoardId`** — The Settings UI accepts either a raw board ID or a full Trello URL (`https://trello.com/b/<id>/...`). The `extractBoardId()` utility in `src/shared/config.ts` extracts the ID from URLs on input.
- **`trelloListIds`** — `{ backlog: string[], inProgress: string, done: string }` storing Trello list **IDs** directly. `backlog` is an array (multiple lists can serve as card sources). Assigned via the Settings UI: lists are auto-fetched on open, roles assigned via radio buttons.
- **`runbookParser`** (`'regex' | 'smart'`, default `'regex'`) — Which parser to use for CONTRIBUTING.md. `regex` is the original line-scanner (fast, offline, free). `smart` sends the markdown to Claude via the Agent SDK for AI-powered parsing — handles varied markdown structures and filters out non-workflow sections (reference tables, appendices). Configurable in Settings under the Repository section.
- **`approvalMode`** (`'always' | 'never' | 'smart'`, default `'never'`) — How tool permission requests are handled. `always` auto-approves every request (no UI dialog). `never` always shows the permission dialog. `smart` sends the request to an LLM evaluator — auto-approves on `'yes'`, halts the agent with a security alert on `'no'`, falls through to the dialog on `'maybe'`. Stored as an instance field on `OrchestrationLoop`, updated on config save via `setApprovalMode()` — takes effect on the next step, not the step currently in flight. Configurable in Settings under the Permissions section.
