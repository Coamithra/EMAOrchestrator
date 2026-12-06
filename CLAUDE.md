# EMAOrchestrator

"Everybody's Making An" Orchestrator — a runbook enforcer that drives Claude Code sessions step-by-step through a CONTRIBUTING.md workflow, so the human doesn't have to babysit adherence. Electron + React + TypeScript desktop app built on `@anthropic-ai/claude-agent-sdk`.

## Commands

`node_modules/` doesn't carry over into a new worktree: run `npm install` there first.

- `npm run dev` — Launch Electron app with hot reload
- `npm run build` — TypeScript check + production build
- `npm run typecheck` — TypeScript type checking only (runs both `typecheck:node` and `typecheck:web`)
- `npm run lint` — Run ESLint
- `npm run format` — Run Prettier
- `npx vitest run` — Run all unit tests
- `npx vitest run src/main/__tests__/foo.test.ts` — Run a single test file
- `npx vitest run -t "test name"` — Run tests matching a name pattern

Verification gate: `npm run typecheck` + `npm run lint` + `npm run build` clean; `npx vitest run`.

## Card workflow

Every Trello card follows the runbook in [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md): pick up → research → design → implement → verify → review & ship, no skipping phases. It is a copy of the owner's global runbook (`~/.claude/CONTRIBUTING.md`); where the two differ, the project copy wins. Create a tracker doc in `docs/` before starting.

- Board: EMAOrchestrator (https://trello.com/b/MibMpIB8/emaorchestrator), id `69c42227`, remote `trello` backend. Lists: Backlog -> In Progress -> Done. Atomic pickup: `trello --board 69c42227 grab --from "Backlog" --to "In Progress"`.
- Default branch: `main`. The root checkout lives in `main/`, and each worktree is a sibling directory of `main/` named after its branch (`git worktree add ../<branch> -b <branch> main`). Branch names put a hyphen after the prefix (`feat-xxx`, `fix-yyy`), never a slash, so worktree folders stay flat; the app's own agents follow the same layout (`feat-<slug>` beside the repo, unless Settings sets a worktree base path):

```
C:\Programming\EMAOrchestrator\
  main/          ← git repo root (main branch)
  feat-xxx/      ← worktree for branch feat-xxx
  fix-yyy/       ← worktree for branch fix-yyy
```

- Keep `docs/CONTRIBUTING.md` even though it repeats the global runbook: it is this project's runbook, and it can be fed to the app as the runbook to drive (Settings, CONTRIBUTING.md Path). The app reads only the file its Settings point at.

## Cost gates

- Integration tests for the smart approval service call the real LLM (no mocks) to verify Claude correctly identifies dangerous operations. Gated behind `RUN_INTEGRATION` env var — skipped by default during `npx vitest run`. Run them only when asked for that run: ~\$1.20 per full run, ~7.5 minutes, one LLM call per vector. They never execute commands; they only call `evaluatePermission()`, which asks the LLM for a yes/no/maybe text decision.
  - `RUN_INTEGRATION=true npx vitest run src/main/__tests__/smart-approval-service.integration.test.ts` — Vitest assertions (pass/fail)
  - `npx tsx src/main/__tests__/integration-run-report.ts` — Standalone runner that generates a detailed Markdown report in `docs/` (`docs/integration-report-<timestamp>.md`)
  - Test vectors defined in `integration-test-vectors.ts` (shared between both runners)
- `src/main/__tests__/cli-driver.integration.test.ts` is `describe.skip`; removing the skip runs a real Claude session.
- Starting an agent in the running app runs real Claude sessions and moves and comments on cards on the Trello board set in Settings. The `smart` runbook parser and `smart` approval mode also call Claude.

## Rules

- Two tsconfig files: `tsconfig.node.json` (main + preload + shared) and `tsconfig.web.json` (renderer + shared). The root `tsconfig.json` is a project-references wrapper only — it compiles nothing. When adding new source paths, update the correct tsconfig.
- Import aliases: `@renderer/*` maps to `src/renderer/src/*` (renderer only); `@shared/*` maps to `src/shared/*` (renderer only; main/preload use relative imports).
- IPC channels are named `namespace:action` (e.g., `config:load`, `cli:start`, `worktree:list`). Channel name constants live in `src/shared/ipc.ts` (`IpcChannels`). Request-response channels use `ipcMain.handle` / `ipcRenderer.invoke`. The `cli:event` channel is a one-way push from main to renderer via `webContents.send` for streaming CLI session events. Handlers registered in `src/main/ipc-handlers.ts`, exposed to renderer via the `api` object in `src/preload/index.ts` (typed in `src/preload/index.d.ts`).
- Tests live in `src/main/__tests__/` using Vitest (no config file — uses defaults). Test files are named `<module>.test.ts`.

## Environment

- App state lives in Electron's userData folder (`%APPDATA%\ema-orchestrator` on Windows): `config.json` (Settings, including the Trello API key and token), `agents.json`, `logs/`, `blocks/`, `runbook-cache/`.

## Docs

- `docs/ARCHITECTURE.md` — tech stack, key decisions, project structure, IPC bridge, code style, config fields. Read first when orienting.
- `docs/main-process.md` — each `src/main/` service (CLI driver, Trello, worktrees, parsers, approval, persistence, orchestration loop). Read before changing a service.
- `docs/renderer.md` — the agent detail panel, its dialogs and chat terminal, New Agent dialog, Runbook view. Read before changing the UI.
- `docs/spike-003-cli-interaction-model.md` — why the Agent SDK instead of a PTY. Read before changing how the CLI is driven.
- `docs/spike-009-context-strategy.md` — one long-lived session per agent. Read before changing how prompts carry context.
- `docs/spike-010-continuous-session.md` — the `STEP_DONE` continuous-session design. Read before changing step advancement.
- `docs/blog-auto-approval-findings.md` — what the smart auto-approver got right and wrong. Read before changing the approval prompt.
