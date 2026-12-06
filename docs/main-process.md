# Main process

## CLI Driver (`src/main/cli-driver.ts`)

Wraps the Agent SDK's `query()` into an EventEmitter-based service. One `CliDriver` instance per agent session. Key design:

- **Permission pause/resume:** `canUseTool` callback creates a deferred Promise that blocks the SDK generator until `respondToPermission()` is called. This bridges the async callback to the Electron IPC/UI flow. The orchestration loop passes `settingSources: ['user', 'project', 'local']` so the SDK loads permission rules from `~/.claude/settings.json`, `.claude/settings.json`, and `.claude/settings.local.json` — tools already allowed by those settings are auto-approved without hitting the UI dialog. Including `'project'` also loads CLAUDE.md project instructions into agent sessions.
- **Smart auto-approval:** The `canUseTool` callback respects `CliSessionOptions.approvalMode`: `'always'` auto-approves all requests, `'smart'` calls the smart approval evaluator (LLM-based) and auto-approves on `'yes'`, emits a `security:alert` event on `'no'` (halts the agent and shows a red security alert dialog with the LLM's explanation), falls through to manual permission dialog on `'maybe'`/error, `'never'` (default) always shows the UI dialog. Auto-approved decisions emit `approval:status` events (`auto-approved` / `smart-approved`) so the terminal can show them.
- **Security alerts:** On smart approval `'no'` decisions, the driver creates a deferred promise (same pattern as permissions), emits `security:alert` with the `SecurityAlertRequest` (includes the LLM's explanation), and blocks until `respondToSecurityAlert()` is called. The response is either `'override'` (allows the tool call) or `'dismiss'` (denies and stops the agent).
- **AskUserQuestion:** Real and structured questions are intercepted in `canUseTool`: the driver emits `user:question` and blocks on a deferred promise that `respondToUserQuestion()` resolves with the answers. `STEP_DONE: ` questions are auto-approved in `canUseTool`, picked up from the `tool_use` block in the assistant message, and answered through `query.streamInput()`.
- **Session resumption:** Pass a previous `sessionId` to `CliSessionOptions` to resume a conversation.
- **Streaming output:** `includePartialMessages: true` is required in the SDK query options to receive `stream_event` messages (typed as `SDKPartialAssistantMessage`). Without it, only full `assistant` messages are yielded and the terminal stays blank.
- **Claude CLI resolution:** The SDK's built-in `cli.js` path resolution can fail in Electron contexts. The driver explicitly resolves the system `claude` binary via `where`/`which` at module load and passes it as `pathToClaudeCodeExecutable`. The `claudeCliPath` config field is only validated by Settings; the driver does not use it.
- **Newline handling:** A `\n` is emitted before each `content_block_start` (text type) so successive text segments separated by tool calls don't run together in the terminal.
- **Tool events:** `tool_progress` SDK messages emit `tool:activity` (tool name + elapsed seconds). `tool_use_summary` SDK messages emit `tool:summary` (summary text). Tool use blocks in `assistant` messages emit `tool:start` (tool name + input summary via `summarizeToolInput()`). These events are forwarded through the IPC `CliEvent` union to the renderer.
- **Shared types:** `src/shared/cli-driver.ts` defines all event/state types for use across main process and renderer.

## Trello Service (`src/main/trello-service.ts`)

Stateless exported functions for Trello REST API operations. Uses native `fetch()` with 10-second timeouts. Read functions degrade gracefully (return empty arrays on failure, never throw). Mutation functions (`moveCard`, `addComment`) retry up to 2 times (3 attempts in all) with exponential backoff (1s, 2s delays) on network errors and 5xx server errors; 4xx client errors are not retried.

- **`getListsForBoard(boardId, creds)`** — Fetches all open lists for a board.
- **`getListIdByName(boardId, listName, creds)`** — Resolves a list name to its ID (case-insensitive). Retained for potential external use but no longer called by the orchestrator (list IDs are stored directly in config).
- **`getCardsFromList(listId, creds)`** — Fetches all open cards from a list.
- **`moveCard(cardId, targetListId, creds)`** — Moves a card to a different list (PUT).
- **`addComment(cardId, text, creds)`** — Posts a comment on a card (POST).
- **`moveCardToSourceList(cardId, sourceListId, backlogListIds, creds)`** — Moves a card back to its source list. Falls back to the first backlog list if `sourceListId` is empty/undefined (backward compat for pre-existing agents). Fire-and-forget safe.
- **Shared types:** `src/shared/trello.ts` defines `TrelloCredentials`, `TrelloList`, `TrelloCard`. `TrelloCard.sourceListId` (optional) is set by the backlog card fetcher to track which list a card was sourced from.
- **Orchestration integration:** The orchestration loop uses `config.trelloListIds` directly (no runtime name→ID resolution). Calls `moveCard` (to In Progress on start, to Done on completion) and `addComment` (summary on completion) as fire-and-forget operations that never block agent work.
- **Card cleanup:** When an agent is dismissed or detected as stale on startup, `moveCardToSourceList` returns the Trello card to its original list. The source list is tracked via `CardInfo.sourceListId`, threaded from the backlog card fetch through agent creation to persistence.
- **IPC channels:** `trello:getLists`, `trello:getListsForBoard`, `trello:getBacklogCards` — for the renderer to fetch board data. `getListsForBoard` accepts explicit credentials (used by Settings to fetch lists before saving).

## Worktree Manager (`src/main/worktree-manager.ts`)

Wraps `git worktree` commands into an async service. Stateless exported functions (same pattern as config-service). One worktree per agent session, created as siblings to the main repo directory.

- **`createWorktree(repoPath, branch, basePath?, defaultBranch?)`** — Creates worktree + new branch from the specified or auto-detected default branch (`git symbolic-ref`, falls back to `main`). Reuses branch if it already exists. Optional `basePath` overrides the default sibling-to-repo location. Optional `defaultBranch` overrides auto-detection.
- **`listRemoteBranches(repoPath)`** — Lists remote branch names from origin via `git ls-remote --heads origin`. Used by the Settings UI to populate the default branch dropdown.
- **`listWorktrees(repoPath)`** — Parses `git worktree list --porcelain` into typed `WorktreeInfo[]`.
- **`removeWorktree(repoPath, worktree)`** — Removes worktree by `WorktreeInfo`, prunes, deletes branch.
- **`getOrphanedWorktrees(repoPath)`** — Returns all non-main worktrees (orphans on startup).
- **`cleanupOrphanedWorktrees(repoPath)`** — Removes all orphans and their branches.
- **Shared types:** `src/shared/worktree.ts` defines `WorktreeInfo` for use across main and renderer.

## Smart Runbook Parser (`src/main/smart-runbook-parser.ts`)

AI-powered alternative to the regex runbook parser. Uses the Agent SDK's `query()` to send the raw markdown to Claude with a system prompt instructing it to return structured JSON matching the `Runbook` schema.

- **`parseRunbookSmart(markdown)`** — Sends markdown to Claude, extracts JSON from the response, validates and normalizes it into a `Runbook`. Uses `maxTurns: 1` with all tools denied (pure text generation).
- **JSON extraction:** Handles both raw JSON and markdown-fenced JSON responses.
- **Validation:** Normalizes `phase` and `index` fields on each step to match parent phase. Throws on missing required fields or empty phases/steps.
- **Fallback:** The integration in `ipc-handlers.ts` catches errors and falls back to the regex parser if the smart parser fails.

## Smart Approval Service (`src/main/smart-approval-service.ts`)

LLM-powered permission evaluator. Uses the Agent SDK's `query()` (same pattern as the smart runbook parser) with `maxTurns: 1`, no tools, and a safety-focused system prompt.

- **`evaluatePermission(ctx)`** — Takes tool name, input, worktree path, and current step title. Returns an `EvaluationResult` with `decision` (`'yes'`/`'no'`/`'maybe'`) and optional `explanation` (present on `'no'` decisions — the LLM's reasoning for why the operation is dangerous). Known read-only tools (`SAFE_TOOLS`: Read, Glob, Grep, LS, LSP, TaskGet, TaskList, TodoRead) return `'yes'` without an LLM call. 15-second timeout. Returns `{ decision: 'maybe' }` on any error (safe fallback to manual review).
- **System prompt:** Rules covering read-only ops (safe), in-worktree edits (safe), build/test commands (safe), destructive ops (unsafe), out-of-bounds writes (unsafe), shell redirects (unsafe), special-source overwrites (unsafe), shell obfuscation techniques (unsafe). Includes anti-prompt-injection instruction to ignore embedded comments/instructions. On `'no'` decisions, the LLM also provides an `explanation` field.
- **Integration:** Called by `CliDriver.createCanUseToolCallback()` when `approvalMode === 'smart'`. Only invoked for tools that the SDK's `settingSources` didn't already auto-approve. On `'no'` decisions, the driver emits a `security:alert` event (halting the agent) instead of falling through to the manual permission dialog. On `'maybe'`, the normal permission dialog is shown.

## Permission Settings Service (`src/main/permission-settings-service.ts`)

Persists tool permission patterns to `.claude/settings.local.json` in the target repo. Stateless exported functions (same pattern as config-service). Enables the "Always Allow" button in the PermissionDialog — writes a pattern so the SDK auto-approves matching tool calls in future sessions.

- **`generateToolPattern(toolName, toolInput)`** — Converts a permission request into a Claude CLI-compatible pattern string. Non-Bash tools return the tool name (e.g., `"Write"`). Bash tools extract a command prefix (max 2 words) and return `"Bash(prefix:*)"` (e.g., `"Bash(git add:*)"`, `"Bash(npm run:*)"`, `"Bash(ls:*)"`)
- **`addAllowedToolPattern(repoPath, pattern)`** — Reads `<repoPath>/.claude/settings.local.json`, adds the pattern to `permissions.allow` (creates file/dir if needed), writes back. No-op if the pattern already exists or repoPath is empty. Fire-and-forget safe.
- **Integration:** Called from `OrchestrationLoop.respondToPermission()` when `response.rememberChoice === true`. The write is fire-and-forget — it never blocks the permission response flow.

## Runbook Cache (`src/main/runbook-cache.ts`)

Content-hash cache for parsed runbooks. Stateless exported functions (same pattern as config-service). Stored at `app.getPath('userData')/runbook-cache/`.

- **`getCachedRunbook(markdown, parserType)`** — Returns cached `Runbook` if the content hash matches, `null` on miss.
- **`cacheRunbook(markdown, parserType, runbook)`** — Stores a parsed runbook. Fire-and-forget safe.
- **Cache key:** SHA-256 of `parserType:markdown`. Same content with different parser types produces different cache entries.
- **Integration:** Called by `resolveRunbook()` in `ipc-handlers.ts` before and after parsing. A regex-fallback result from a failed smart parse is not cached, so the smart parser is retried next time.

## Block Persistence Service (`src/main/block-persistence-service.ts`)

Persists CLI event payloads to JSONL files so agent terminal output survives app restarts. Stateless exported functions (same pattern as logging-service). Stored at `app.getPath('userData')/blocks/<agentId>.jsonl`.

- **`appendBlockEvent(agentId, payload)`** — Appends a `CliEventPayload` as a JSON line. Only persists renderable event types (`stream:text`, `step:banner`, `tool:start`, `tool:summary`, `tool:result`, `approval:status`, `session:result`, `error`, `assistant:message`, `orchestrator:inject`). Skips `tool:activity` (high-frequency, low-value for replay) and non-renderable events (`state:changed`, `permission:request`, etc.). When a file passes 5 MB, the oldest half of its events is dropped. Fire-and-forget safe.
- **`readBlockEvents(agentId)`** — Reads and parses all persisted events. Returns empty array on missing/unreadable file.
- **`removeBlockEvents(agentId)`** — Deletes the events file. Called on agent dismiss/destroy and stale agent cleanup.
- **Integration:** The orchestration loop calls `appendBlockEvent()` alongside every `webContents.send('cli:event', ...)` — in `wireDriverToRenderer()`, `emitStepBanner()`, `emitOrchestratorInject()`, and `sendDirectPrompt()`. On app startup, the renderer calls `readBlockEvents()` via IPC for each restored agent, then replays events through `message-stream-service.replayEvents()` to rebuild blocks.
- **IPC channel:** `blocks:getEvents` — renderer fetches persisted events via `window.api.getBlockEvents(agentId)`.

## Step Prompt Generator (`src/main/prompt-generator.ts`)

Pure function that transforms a parsed `RunbookStep` + card context into a Claude prompt string. Called by the orchestration loop to generate the prompt for each step.

- **`generateStepPrompt(context)`** — Takes a `StepPromptContext` and returns a prompt string ready for `CliSessionOptions.prompt`.
- **Position header:** Each prompt starts with "Phase X of Y: PhaseName — Step Z of W" so Claude knows where it is in the workflow.
- **First-step card context:** The Trello card name, description, branch, and worktree path are included only in the very first prompt. Subsequent prompts omit this since the long-lived session already has it (per spike #009).
- **Completion signal:** Non-final steps instruct the model to call `AskUserQuestion("STEP_DONE: <summary>")` to keep the session alive (spike #010). The final step (`isLastStep: true`) asks for a plain text summary so the generator completes naturally.
- **Shared types:** `src/shared/prompt-generator.ts` defines `StepPromptContext` for use across main and renderer.

## Agent State Machine (`src/main/agent-state-machine.ts`)

Tracks a single agent's lifecycle as it works through a parsed runbook. Higher-level than the CliDriver state machine — this orchestrates progress through runbook phases and steps.

- **Dynamic states:** Constructed from the parsed `Runbook` phases. Each phase name becomes a valid state. Fixed states (`idle`, `picking_card`, `error`, `waiting_for_human`, `done`) are always present.
- **Transition enforcement:** Only valid transitions are allowed (e.g., phases must be traversed in order). Invalid transitions throw.
- **Step tracking:** `advanceStep()` marks the current step complete and advances within a phase or auto-transitions to the next phase.
- **Pause/resume:** `setWaitingForHuman()` saves the current phase/step, `resumeFromWaiting()` restores it. `resumeFromError()` transitions from error back to the errored phase without resetting step tracking (used for restart-from-last-step).
- **Events:** Emits `state:changed`, `step:advanced`, `step:completed`, `phase:completed`, `error`.
- **Shared types:** `src/shared/agent-state.ts` defines `AgentState`, `AgentStateSnapshot`, `AgentStepProgress`, and event types.

## Agent Manager (`src/main/agent-manager.ts`)

Central registry for all active agents. Ties together the Trello card, git worktree, state machine, and CLI session into a single agent concept.

- **`createAgent(card, runbook, repoPath)`** — Creates a worktree (branch derived from card name), instantiates a state machine, registers the agent. Returns the agent ID. Auto-persists.
- **`restoreAgent(persisted)`** — Restores an agent from persisted data. Reconstructs state machine via `AgentStateMachine.restore()`, reuses the original agent ID, skips worktree creation. Used on app startup.
- **`destroyAgent(agentId, repoPath)`** — Removes the worktree, disconnects event forwarding, deletes from registry. Removes persisted state.
- **`getAgent(agentId)`** / **`listAgents()`** — Returns `AgentSnapshot` objects with card info, worktree info, state machine snapshot, session ID, step history, and interruption status.
- **`getStateMachine(agentId)`** — Exposes the state machine for the orchestration loop to drive.
- **`getRunbook(agentId)`** — Exposes the runbook for the orchestration loop to look up steps.
- **`setSessionId(agentId, sessionId)`** — Links/unlinks a CLI session to an agent.
- **`setStepSummary(agentId, phaseIndex, stepIndex, summary)`** — Sets a summary on a completed step record. Called by the orchestration loop.
- **`setPendingHumanInteraction(agentId, interaction)`** — Sets or clears the pending human interaction and emits `agent:interaction-changed`. Called by the orchestration loop.
- **`setApprovalModeOverride(agentId, mode)`** / **`getApprovalModeOverride(agentId)`** — Per-agent approval mode override (`null` means use the global mode).
- **Event forwarding:** State machine events are re-emitted as agent-level events (`agent:created`, `agent:state-changed`, `agent:step-advanced`, `agent:step-completed`, `agent:phase-completed`, `agent:error`, `agent:done`, `agent:destroyed`), plus `agent:step-summary` and `agent:interaction-changed` from the setters above. Step completions also record history entries.
- **Shared types:** `src/shared/agent-manager.ts` defines `CardInfo`, `AgentSnapshot`, and `AgentManagerEvents`.

## Agent Persistence Service (`src/main/agent-persistence-service.ts`)

Persists agent state to `app.getPath('userData')/agents.json` so agents survive app restarts. Follows the config-service pattern (stateless exported functions, JSON, null on error).

- **`loadPersistedAgents()`** — Reads and parses the agents file. Returns `null` on missing file, corrupt JSON, or version mismatch.
- **`savePersistedAgents(store)`** — Writes the full store as pretty-printed JSON.
- **`saveAgent(agent)`** — Upserts a single agent (read-modify-write, serialized through an internal write queue).
- **`removePersistedAgent(agentId)`** — Removes an agent entry from the store.
- **`reconcileAgents(store)`** — On startup, checks each persisted agent's worktree. Missing worktree → stale. Was mid-run → interrupted (sets `interruptedAt`). Otherwise → restored.
- **State machine restore:** `AgentStateMachine.restore(runbook, data)` reconstructs a machine from persisted `StateMachineRestoreData` without emitting events. The runbook is persisted alongside each agent.
- **Save triggers:** `AgentManager` auto-saves on every `state:changed` and `step:completed` event (fire-and-forget).
- **Shared types:** `src/shared/agent-persistence.ts` defines `PersistedAgent`, `PersistedAgentStore`, `StepCompletionRecord`, `PendingHumanInteraction`, `ReconciliationResult`.

## Tracker Doc Service (`src/main/tracker-doc-service.ts`)

Generates and maintains the `docs/tracker_<branch>.md` file in each agent's worktree, satisfying the CONTRIBUTING.md "Before You Start" requirement. Stateless exported functions (same pattern as config-service).

- **`createTrackerDoc(worktreePath, branch, runbook)`** — Generates a markdown file with all runbook phases and steps as unchecked checkboxes. Creates the `docs/` directory if needed.
- **`checkOffStep(worktreePath, branch, phaseIndex, stepIndex)`** — Reads the tracker file, checks off the specified step (`- [ ]` → `- [x]`). No-op if the file doesn't exist.
- **`removeTrackerDoc(worktreePath, branch)`** — Deletes the tracker file. No-op if already gone.
- **`trackerDocPath(worktreePath, branch)`** — Returns the file path. Replaces `/` in branch names with `_` for flat filenames.
- **`generateTrackerContent(branch, runbook)`** — Pure function that returns the markdown string (testable without I/O).
- **Integration:** The orchestration loop calls `createTrackerDoc` on agent start, `checkOffStep` after each step completes, and `removeTrackerDoc` when the agent finishes. All calls are fire-and-forget (never block orchestration).

## Logging Service (`src/main/logging-service.ts`)

Per-agent structured logging to JSONL files. Stateless exported functions (same pattern as config-service). Logs stored at `app.getPath('userData')/logs/<agentId>.jsonl`.

- **`appendLogEntry(entry)`** — Appends a JSON line to an agent's log file. Creates the logs directory on first write. Fire-and-forget safe (catches and console.errors on failure).
- **`readAgentLog(agentId)`** — Reads and parses all log entries for an agent. Returns empty array on missing/unreadable file.
- **`getLogPath(agentId)`** — Returns the file path for an agent's log.
- **Log entry types:** `agent_started`, `prompt_sent`, `response_received`, `step_completed`, `step_error`, `permission_requested`, `question_asked`, `agent_completed`, `agent_error`, `agent_stopped`. All entries include timestamp, agentId, cardName.
- **Integration:** The orchestration loop calls `appendLogEntry()` at each lifecycle point (step start/end, errors, permissions, questions). Logging never blocks orchestration.
- **Shared types:** `src/shared/logging.ts` defines `LogEntry` (discriminated union) and all entry-specific interfaces.
- **IPC channel:** `logging:getLog` — renderer can fetch an agent's full log via `window.api.getAgentLog(agentId)`.

## Session Registry (`src/main/session-registry.ts`)

Manages active CliDriver instances and bridges their events to the renderer. One registry for the app.

Used by the `cli:start` IPC handler for standalone sessions; orchestrated agents bypass it (the orchestration loop wires its own drivers).

- **`createSession(options)`** — Creates a CliDriver, wires event forwarding, starts the session. Returns a UUID session ID immediately; the session runs async.
- **`getSession(sessionId)`** — Retrieves a CliDriver by ID (for responding to permissions/questions).
- **`abortAllSessions()`** — Aborts all active sessions (called on app quit).
- **Event forwarding:** CliDriver events except `security:alert` and `approval:status` are pushed to the renderer via `webContents.send('cli:event', payload)`. Payload shape: `{ sessionId, event: CliEvent }` (discriminated union).
- Sessions auto-remove from the registry on completion or error.

## Orchestration Loop (`src/main/orchestration-loop.ts`)

Central controller that drives agents through runbook steps. One async loop per agent runs concurrently. Ties together AgentManager, AgentStateMachine, CliDriver, and PromptGenerator.

- **Concurrency management:** Enforces a configurable max concurrent agents limit (from `AppConfig.maxConcurrentAgents`, default 3). When the limit is reached, new agents are queued and auto-start when a slot opens (agent completes, errors, or is stopped). Queueing is tracked in the loop, not in the agent state machine.
- **`startAgent(agentId)`** — Starts the loop for an agent, or queues it if the concurrency limit is reached. Handles any starting state (idle, error, waiting_for_human, mid-phase).
- **`stopAgent(agentId)`** — Removes from queue (if queued) or aborts the active CLI session (if running). Triggers dequeue.
- **`respondToPermission(agentId, response)`** — Unblocks the CliDriver's pending permission and resumes the state machine from waiting_for_human.
- **`respondToQuestion(agentId, response)`** — Unblocks the CliDriver's pending question and resumes the state machine.
- **`respondToSecurityAlert(agentId, response)`** — `'override'` lets the tool call through and resumes the agent; `'dismiss'` stops the agent via `stopAgent()`.
- **`setApprovalMode(mode)`** — Sets the global approval mode. **`setAgentApprovalMode(agentId, mode)`** / **`getAgentApprovalMode(agentId)`** — Set or read an agent's effective mode (its override, else the global one).
- **`isRunning(agentId)`** — Returns true if the agent is running OR queued.
- **`isQueued(agentId)`** — Returns true only if the agent is waiting in the queue.
- **`getConcurrencyStatus()`** — Returns `{ running, queued, max }` snapshot for the UI.
- **`setMaxConcurrentAgents(max)`** — Live-updates the limit. Does not kill running agents; dequeues if the new limit is higher.
- **`abortAll()`** — Clears the queue and aborts all running agents. Called on app quit.
- **Step execution:** `runContinuousSession()` creates one CliDriver for the whole run. On `STEP_DONE: <summary>`, `handleStepDone()` calls `completeStep()` (advances the state machine, which auto-transitions phases, and records the summary) and sends the next step's prompt, built by `generateStepPrompt()`. The CLI session's `cwd` is set to `config.targetRepoPath` (the project root) so the SDK finds `.claude/settings.*` for permission rules — the worktree path is communicated to the agent via the step prompt.
- **Continuous session (spike #010):** All steps run in a single `query()` call — no `--resume` between steps. Non-final steps signal completion via `AskUserQuestion("STEP_DONE: <summary>")`. The orchestrator detects the `STEP_DONE:` prefix, advances the state machine, and auto-responds with the next step's prompt via `streamInput()`. The final step ends naturally (no `AskUserQuestion`). Real human questions (no prefix) still show the UI dialog. On restart after stop/error, one `resume` reconnects to the prior session.
- **Permission/question flow:** CliDriver blocks internally (deferred promise). The loop sets `waiting_for_human` on the state machine and stores the pending interaction. When the user responds via IPC, the driver unblocks and the session continues. The `runContinuousSession()` Promise stays pending during pauses — no polling needed.
- **Error recovery:** When an agent errors and is restarted, `resumeFromError()` preserves the phase/step position so the agent resumes from the failed step, not the beginning of the phase.
- **Stuck-agent watchdog:** A periodic check (every 60s) detects agents with no CLI activity for the configured timeout (`stuckAgentTimeoutMinutes`, default 10). Emits `agent:stuck` event. Paused during `waiting_for_human` state. Activity resets on any `stream:text`, `assistant:message`, or `session:init` event.
- **Events:** Emits `agent:running`, `agent:queued`, `agent:dequeued`, `agent:completed`, `agent:errored`, `agent:stopped`, `agent:stuck`.
- **Renderer forwarding:** All CliDriver events are forwarded to the renderer via `cli:event` channel using session ID `orchestration-<agentId>`.
- **Shared types:** `src/shared/orchestration-loop.ts` defines `OrchestrationLoopEvents` and `ConcurrencyStatus`.
- **Direct prompt:** `sendDirectPrompt(agentId, prompt)` lets the user bypass runbook execution and send an arbitrary prompt to an agent. If the agent is currently running a step, it is stopped first. The prompt is sent as a standalone CLI session using the agent's existing SDK session ID (preserving conversation context). After completion, the agent stays in its current phase state — Resume continues the runbook. The new session ID is captured so future steps resume the same conversation. Output is wired to the renderer via the same `orchestration-<agentId>` channel. STEP_DONE signals are handled via the shared `handleStepDone()` method so the agent can continue the runbook seamlessly during a direct prompt.
- **Shared STEP_DONE handling:** `handleStepDone(entry, request, driver, agentLoopStartedAt)` is used by both `runContinuousSession` and `sendDirectPrompt` to detect `AskUserQuestion("STEP_DONE: ...")`, advance the state machine, and auto-respond with the next step prompt. Returns `true` if the question was handled, `false` if it's a real human question.
- **IPC channels:** `orchestration:start`, `orchestration:stop`, `orchestration:respondPermission`, `orchestration:respondQuestion`, `orchestration:respondSecurityAlert`, `orchestration:isRunning`, `orchestration:getConcurrencyStatus`, `orchestration:setAgentApproval`, `orchestration:getAgentApproval`, `orchestration:sendDirectPrompt`.
