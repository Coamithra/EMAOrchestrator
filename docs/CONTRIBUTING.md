# Contributing: Tackling a Trello Card

This project's copy of the generic runbook for picking up and shipping a Trello card, with its tracker doc and worktree layout filled in.
**It applies only when the project actually has a Trello board and a GitHub repo** —
check the project's local `CLAUDE.md` for the specifics: board id, default branch
(`main` vs `master`), Trello backend (remote `trello` vs `--backend local`), list
names, worktree layout + per-worktree bootstrap, and the verification gate. If the
local `CLAUDE.md` shows no board / no repo, this runbook doesn't apply.

Throughout, substitute the project's specifics from its `CLAUDE.md`:

- `<branch>` → the project's default branch (`main` or `master`).
- `<feature-branch>` → the card's own branch (`feat-<short-name>` etc., see Phase 1).
- `trello ...` → add `--backend local` if the board is on the local backend.
- `--board <id>` → the project's board id.
- list names (`To Do` / `Doing` / `Done`) → the project's actual columns.

---

## Quick ship (no card / small change)

Not every change is a Trello card. For a quick fix or doc tweak that doesn't warrant
the full runbook below, the default ship flow is **PR + auto self-merge**:

```
git checkout -b <feature-branch>                  # off the default branch
git add <files> && git commit -m "..."            # only the files you touched
git push -u origin <feature-branch>
gh pr create --fill                               # PR record + URL, no clicking
gh pr merge --merge                               # self-merge; use --merge, not --squash
git checkout <branch> && git pull origin <branch> # fast-forward local default branch
```

**No approval needed.** The default branch is unprotected on these solo repos, so GitHub
disabling the "Approve" button on your *own* PR is irrelevant — a required review only
applies under a branch-protection rule, and these repos have none. Don't stop to ask the
user to approve or open the PR by hand. (If the user says "just merge / direct", skip the
PR entirely and fast-forward the default branch.) Use `--merge` (a real merge commit),
not `--squash`, so the branch's commits stay reachable and `git branch -d` still works.
The full card runbook (Phase 6) uses this same merge step inside the worktree flow.

---

## Before You Start: Create a Tracker Doc

Before anything else, create `docs/tracker_<feature-branch>.md` with every step from this runbook as a checkbox list. The app's own agents get one generated from the parsed runbook (`src/main/tracker-doc-service.ts`). Example:

```markdown
# Tracker: fix-some-bug

## Phase 1: Pick Up the Card
- [ ] Claim the top card with `trello grab`, before anything else
- [ ] Pull latest <branch>
- [ ] Read the card (description, comments, linked plan)
- [ ] Create worktree and branch

## Phase 2: Research
- [ ] Read the referenced code

## Phase 3: Design
- [ ] Settle the approach, get user approval
- [ ] Post the short "here's my approach" comment on the card (before coding)
...
```

Check off each step as you complete it: it is your source of truth for progress if you get interrupted or context is lost, since nothing in context survives a dead session and a file does. Delete it on the branch before the card ships (Phase 6, "Delete the plan + tracker files").

---

## Worktree Quick Reference

All card work happens in an isolated **git worktree** so multiple agents can work on
different cards simultaneously without clobbering each other or the root checkout.
**The root checkout stays on the default branch — never switch it to a feature branch.**
In this project the root checkout is `main/`, and each worktree is a sibling directory of it named after its branch: `git worktree add ../<feature-branch> -b <feature-branch> main`. Branch names use a hyphen after the prefix (`feat-<name>`, not `feat/<name>`), so the folder stays flat; the app names its agents' branches the same way (`feat-<slug>`, from `src/shared/branch-name.ts`).

**Key rules:**

- Each worktree gets its own branch; a branch can only be checked out in one worktree at a time.
- **Gitignored files do NOT exist in a fresh worktree** — recreate whatever the project
  needs before running anything (`.env`, a `.venv` + install, `node_modules` via
  `npm install`, etc.; see the local `CLAUDE.md`'s per-worktree bootstrap).
- **Windows worktree-remove "Permission denied"** means something holds an open handle inside the worktree: the Bash tool's own cwd (`cd` to the repo root first), a dev server or `.venv` python still running from it (kill it), or Defender or the indexer scanning a fresh `.venv` (retry). `git worktree remove --force` and `git branch -d` still work when the folder can't be deleted, so git state ends up clean; clear the leftover folder with `powershell.exe -Command "Remove-Item -LiteralPath '<path>' -Recurse -Force"`, which often needs a second pass.

---

## Phase 1: Pick Up the Card

**Claim the card FIRST, before any other work.**

### Atomic `grab`

When told to "pick up the top card/ticket" (rather than a specific named card), claim it
in one step:

```
trello --board <id> grab --from "To Do" --to "Doing"
```

(Add `--backend local` for a local-backend board; swap the list names for the project's
columns — on some boards `--from`/`--to` are *required* because the CLI's `To Do`/`Doing`
defaults don't exist there.) `grab` pops the top card of the source list, moves it to the
in-progress list, and prints the card it got you (exits 1 when the source list is empty).
It's safe to fire from several agents at once: each gets a distinct card, so no two collide
on the same ticket. On the **local backend** the grab is **truly atomic** (it takes a store
lock). On the **remote Trello backend** `grab` settles ties with a brief (~10-30s)
claim-comment handshake internally — you never run it by hand. For a *specific named* card,
skip `grab` and move it by hand (step 3 below).

**A `I am doing this now — claim <id>` comment on a card is `grab`'s own bookkeeping, not a
person's hold.** The winner's copy is never retracted (deleting it would let a competitor
mid-handshake declare a second win), so it sits on the card forever. On the Trello backend
`grab` prints the id it posted as `Claim: <id>` — that is how you tell your own claim from a
rival's. The real claim is simply the card sitting in the in-progress list; a claim comment
older than a minute settles nothing at all.

**Expect the card `grab` returns to differ from the one you just saw on top — that's
normal, not a bug.** Between you eyeballing the board and `grab` running, another agent may
have already claimed that top card, so `grab` atomically handed you the next one down. That
race is the whole reason `grab` exists. Don't stop to investigate where the card you saw
"went", and don't assume the board is inconsistent — just work the card `grab` actually
returned.

### Then:

1. **Claim the card** with `grab` — first, nothing before it.
2. **Pull latest** — `git pull origin <branch>` so you start from the newest code.
3. **Read the card** — description, comments, and any linked spec/plan (the plan is the
   long-form source of truth; the card is a pointer). For a *specific* named card you didn't
   `grab`, move it to the in-progress list now:
   `trello --board <id> card move <card_id> <in-progress-list>`.
4. **Create the worktree and branch** — off the default branch, with a descriptive prefix:
   - Bugs: `fix-<short-name>`
   - Features: `feat-<short-name>`
   - Refactoring: `refactor-<short-name>`
   - Docs / plans only: `docs-<short-name>`

   ```
   git worktree add ../<feature-branch> -b <feature-branch> <branch>
   cd ../<feature-branch>
   # ... per-worktree bootstrap from the local CLAUDE.md (venv/install/.env) ...
   git push -u origin <feature-branch>
   ```
5. **All subsequent work happens inside the worktree.**

---

## Phase 2: Research

Dig into the problem before proposing solutions. Cards and plans cite specific files and line numbers, so read the code they point at: descriptions drift, and where a doc and the code disagree the code is right. The local `CLAUDE.md` names the docs worth reading for each area. Use `/research` for anything needing external context (SDK quirks, library contracts, API behaviour).

---

## Phase 3: Design

- **Draft the approach** — update or write a plan (`plans/<file>.md` or the project's
  equivalent). Include: **Context** (what the card is about and why it matters), **Design**
  (file-by-file changes, new public API / contracts), **Tests/Verification** (how you'll
  prove it), and **Out of scope** (what you're explicitly *not* doing).
- **Align with the user** — present the plan, get approval before writing code.
- **Comment the approach on the card** — once the approach is settled (and before you write any code), post a SHORT TLDR
  comment so the board reflects the plan: `trello --board <id> comment add <card_id> "<tldr>"`.
  Just the general idea of what you'll do and why, NOT a full plan (point to the
  `plans/<file>.md` for the detail). Use real newlines in the comment, not escape sequences.

---

## Phase 4: Implement

- **Follow the project conventions documented in the local `CLAUDE.md`** (language version,
  style/lint rules, type annotations, data-model conventions, secrets handling, etc.).
- **Document what the change settled, where it belongs.** How a system works goes in the code (a comment that says why) or in the doc for that area under `docs/`; update it in the same commit so it matches the code. `CLAUDE.md` is read on every request by every agent, so it gets a new line only when an agent working on an unrelated task in this repo would get something wrong without it: a command, a rule every change must follow, a place where the code misleads. Nothing about one feature goes there, no file-by-file descriptions, and no history (card ids, dates, what it used to be). If you add a line, look for one it replaces.

---

## Phase 5: Verify

**Run the project's verification gate** (see local `CLAUDE.md` — depending on the project
it's lint + typecheck + tests, a headless smoke suite, a build, and/or a visual +
console-error-free browser check).

- **Lint / typecheck / build** must be clean.
- **Run the tests** the project gates on; never let protected suites regress.
- **Manual smoke** for anything unit tests don't cover (UI, rendering, network, hardware).
  Document the steps in the plan's "Verification" section.
- **Flag what needs manual testing** — leave the user a note of anything you couldn't fully
  verify.
- **Close the browser tabs you opened** — the moment the browser/visual check passes,
  close them (e.g. via claude-in-chrome) and let the empty MCP tab group auto-remove. Do NOT
  leave them sitting through peer review, the PR, and the card paperwork — they pile up and
  drown out the user's own Chrome. Close them again after the Phase 6 re-verify. Dev servers
  and other background processes can stay up until Phase 7 if you will need them again.

> **Cost-gated / external actions:** never auto-run anything that spends money or hits a real
> external service (paid-API integration tests, live model calls, GPU renders, real sends to
> contacts, etc.) unless the user explicitly asked for that specific run in the current turn —
> past authorization does not carry over. See the local `CLAUDE.md` for the project's specific
> cost gates.

---

## Phase 6: Review & Ship

1. **Commit** — descriptive message in the project's style (imperative, single-line subject;
   body explains *why* not *what*). Reference the card if useful. Push to the feature branch.
2. **Peer review** — run `/review` (spawns a fresh agent against the branch diff vs the
   default branch, with no prior context). It catches logic errors, missed edge cases,
   convention violations, naming issues we've gone blind to. **Act on every finding
   before proceeding**: fix it now when it is a real defect, or a nit or cosmetic point that is quick and worth having (you hold the context; nobody reads a list of unfixed nits, and a later session would have to reload everything to fix one); otherwise reject it with a one-line reason. Only work that meets the follow-up bar in step 11 (a significant chunk worthy of its own session) becomes a card.
3. **Pull the default branch into your branch** — `git pull origin <branch>` to pick up
   anything that landed while you worked. Resolve conflicts per the rules below.

### Merge Conflict Rules

1. **Default to the incoming (default-branch) version.** If a conflict is in code you didn't
   intentionally change, accept the default branch's side — someone else fixed a bug or added
   a feature; don't silently revert their work.

2. **If the merge is messy, restart from the default branch.** A clean re-apply of your
   change beats a botched merge.

3. **Re-read the final result.** After resolving, read every conflicted file in full — don't
   just trust the conflict markers.

4. **Re-verify after the merge** — re-run the Phase 5 gate so the merge didn't break anything.

5. **Delete the plan + tracker files, on the branch** — if the card had a `plans/<file>.md`
   behind it, delete it now and commit the removal on the feature branch: the plans directory
   is for *open* work only, and it is tracked, so anything still there merges to main. Same
   for the per-card tracker doc and any handover notes. Leave durable docs (architecture /
   roadmap files) in place.

6. **Return to the root checkout** — `cd` back to the project root (where the default branch
   is checked out). Remaining steps run from here.

7. **Open a PR and self-merge** — `gh pr create --fill` then `gh pr merge --merge` (real
   merge commit, not `--squash`), then `git pull origin <branch>` to fast-forward the root
   checkout. **No approval needed** (unprotected solo repo) — the PR is a record/URL, don't
   wait on a human. (Direct `git merge <branch> && git push` is the fallback if `gh` is
   unavailable.)

8. **Clean up the worktree and branch** — kill any process still running from the worktree
   FIRST (it holds the directory lock):

   ```
   git worktree remove ../<feature-branch>
   git worktree prune
   git branch -d <feature-branch>
   git push origin --delete <feature-branch>
   ```

9. **Move the card to Done** — `trello --board <id> card move <card_id> <done-list>`.

10. **Comment on the card** — `trello --board <id> comment add <card_id> "<summary>"`: what
    changed, which files, what it fixes/adds, the commit hash(es), and what needs manual
    testing. **Use real newlines, not `\n` escapes.** Leaves a paper trail for future debugging.

11. **Follow-up cards — high bar, finish it here by default.** If implementation, review, or
    testing surfaced extra work, the default is to just do it *in this session*: you already
    hold the context, and a fresh session burns a lot of tokens re-acquainting itself before
    it can even start. Review findings, adjacent small fixes, doc updates, and edge cases you
    already understand are part of doing the card fully — not card material. File a follow-up
    card ONLY for work that is a significant chunk in its own right: worthy of its own session,
    needing its own investigation rather than the learnings this session already has. When one
    genuinely clears that bar, add it
    (`trello --board <id> card add "<list>" "<title>" "<desc>"`) referencing the original —
    don't let *that* work disappear into commit messages. But never use a card to park a loose
    end you could close out now; that's shipping half a job.

12. **Write an overview for the user** — the closing handoff: what changed (the user-facing
    behaviour delta, not a file dump), which files were touched, anything still needing manual
    testing or follow-up, and the commit hash(es) / merged branch. This is how the user picks
    the session up cold and knows the card is actually shipped.

---

## Phase 7: Clean up

Stop any dev servers / app instances / background processes you started (the ones you kept
alive past Phase 5). Browser tabs should already be closed back in Phase 5 — if any are
still open, close them now and let the empty MCP tab group auto-remove. :)

---

Project-specific phases, the card-categories table, dev-server ports, auto-deploy behaviour,
and per-project gotchas live in the project's own `CLAUDE.md`.
