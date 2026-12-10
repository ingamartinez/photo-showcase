# Task Management with Kaneo

<!-- BOARD-EN-KANEO -->

> ## 📋 The task board lives in Kaneo (since 2026-12-10)
>
> Board: **https://kaneo.alejoframes.com** → workspace `Personal`
> (`453f89ed184e27e2760777f259134e8d`) → project `photo-showcase`
> (`l9zugjc535smuvbyp833258n`).
>
> Operated by **MCP** (server `kaneo`: `list_tasks`, `get_task`, `create_task`,
> `update_task_status`, `create_task_comment`, `search`). REST + `~/.kaneo-api-key`
> works for scripts, but MCP is the normal path for agents.
>
> `kanban/` is a **frozen historical archive: do not edit it.** Every migrated card
> keeps `**Tarjeta original:** kanban-md #NNN` in its description, so any old
> reference resolves with `search`.

This project uses a **Kaneo** board, self-hosted at `kaneo.alejoframes.com`. You (the
agent) own the board: claim tasks, work them, and move them as you go.

The board used to be `kanban-md` files under `kanban/`; that directory is kept for
history only. This file, `AGENTS.md`, and the sub-agent definitions under
`.claude/agents/` ARE committed; `.gitignore` excludes `.claude/*` but re-includes
`.claude/agents/`.

## The board is the source of truth

**The board — not `PLAN.md` — is what the work follows.** A task's description carries
the goal, the verified context, the acceptance criteria and the traps. Read the task
before anything else; it is written to be sufficient on its own.

`PLAN.md` remains the background: why the product is shaped this way, the domain
model, the business rules, the reasoning behind decisions. Consult it for rationale.
When the two disagree, **the board wins**, and the disagreement gets recorded in the
task (a comment or the description) so the drift is visible instead of silent.

## Board conventions

- Columns in Kaneo: `Epics` → `Backlog` → `In Progress` → `Shipping` → `Done`.
  `archived` is a **virtual** task status, not a column: it shows up for tasks moved
  to the archive, and it cannot be created as a column (the slug is reserved).
- Priorities are Kanban's four: `low`, `medium`, `high`, `urgent`. The old `critical`
  maps to `urgent`.
- `In Progress` and `Shipping` are claims: a task in one of them has an owner.
  Name the owner in a comment when you move it (`create_task_comment`) — Kaneo has no
  CLI `--claim` flag.
- `Shipping` is its own column because getting a slice to production is the longest
  and most failure-prone step — CI, a merge, a deploy, and a live verification, all
  depending on systems outside this machine. Without it, a slice that passed review
  but broke on deploy sits in `In Progress`, pointing at the wrong problem.
- `Done` means live in production and verified there. Not merged. Not "should work".
  The one sanctioned exception is behaviour behind a login — see "What the shipping
  agent cannot verify" below. Such a slice reaches `Done` with the gap written into
  the task, never with a silent claim of verification.
- One task per vertical slice. A slice is vertical: it should leave the app in a
  working, deployable state on its own.
- Titles short and action-oriented. The description carries the detail — and it should
  carry **all** of it: a task that needs a conversation to be understood is not ready.

## Epics

Epics are tasks in the **Epics** column, tagged `epic`, titled `EPIC — …`. They are
never claimed, implemented, or moved to `In Progress`: they are containers and context.

- Every slice names its epic in the description (`Epic: EPIC — …`). When the MCP
  exposes subtasks, the epic is the parent; otherwise the name in the description is
  the link.
- An epic description holds what is true across all its slices — what already exists,
  the rules that must hold everywhere, and what "done" means for the group.
- An epic moves to `Done` only when all its slices are `Done`.

```text
list_tasks                      # the whole board: data.columns[].tasks
search "EPIC"                   # or filter by the epic tag/title
```

## Dependencies

A slice declares real ordering in its description (`Depends on: #12, #14` — the Kaneo
`number`, visible as `#NNN` in the UI). Choose the next task by reading what is
actually unblocked, highest priority first, then move it:

```text
list_tasks                                  # board by column, with number + title
get_task <taskId>                           # read the "Depends on" line
update_task_status <taskId> in-progress
```

The choice of what to work on next is made looking at the unblocked set, not
delegated to an ID sort.

## Priority policy

Set by the project owner, and it overrides the order things appear in `PLAN.md`:

1. **The admin dashboard first** — epics 1, 2 and 3 (`urgent`). The photographer
   must be able to run a real session end to end before anything else is polished.
2. Then the client-facing gallery and delivery — epics 4 and 5 (`high`).
3. GraphQL and operations — epics 6 and 8 (`medium`).
4. **The public site last** — epic 7 (`low`). It is already live and earning its keep.

## Three-agent flow (follow on every slice)

Every slice passes through three sub-agents: `photo-implementer` writes the code,
`photo-reviewer` (fresh context) audits it, and only then `photo-shipper` takes it
to production. Each hands off to the next; none of them skips ahead.

1. **Board first**: new work becomes a task before it becomes code:

   ```text
   create_task title="…" priority=high status=to-do
   ```

   Then edit it to fill the description (goal, context, acceptance criteria, traps,
   `Epic: …`, `Depends on: …`) and attach the `epic`/tag labels.

2. **Claim the next unblocked task** before any work:

   ```text
   list_tasks                                  # read the Backlog column
   update_task_status <taskId> in-progress
   create_task_comment taskId=<taskId> content="Claimed by agent-1"
   ```

3. **Implement**: delegate to the `photo-implementer` sub-agent with the task ID.
   It reads the task and its epic first, `PLAN.md` for background, then writes code
   and tests and reports back. Do not start another task while one is in flight.

4. **Hand off to review**: move it to `In Progress` review state and comment the
   handoff (`create_task_comment` with what changed and what to look at, plus the
   branch/commit SHA — never a working tree).

5. **Review**: delegate to the `photo-reviewer` sub-agent with the task ID and the
   changed files. It returns `VERDICT: PASS` or `VERDICT: FAIL` with findings.
   - **FAIL** → send the findings back to `photo-implementer`, and repeat from step 3.
     Never close a failed review.
   - **PASS** → proceed.

6. **Ship it**: move the task to `Shipping`, then delegate to the `photo-shipper`
   sub-agent:

   ```text
   update_task_status <taskId> shipping
   ```

   It makes the work-unit commits, reproduces the CI build in a clean worktree,
   opens the PR, waits for checks, merges, watches the deploy, and verifies
   production — including that `findash`, which shares the droplet, is still
   healthy. It refuses to ship a slice that did not pass review.

   If shipping fails, the task STAYS in `Shipping`. That is the column's whole
   purpose: a slice stuck between merged and working is a distinct, visible state,
   not a review problem.

7. **Close it** only after the slice is live and verified:

   ```text
   update_task_status <taskId> done
   ```

   If the shipper reported acceptance criteria it could not verify, write them into
   the task BEFORE closing — name what was and was not confirmed live, and what the
   owner should open to close it. Drift gets recorded, not silently resolved; an
   unverifiable criterion is drift.

8. Repeat until the backlog is empty.

## Running lanes in parallel

Several slices can run at once, one agent per slice, each in its own worktree. It
works — six slices shipped this way on 2026-07-30 — but it has its own failure
modes, and all of them are quiet ones. Each rule below was paid for that day.

**Group by file overlap, not by priority.** Decide the lanes by reading which files
each task will touch, then tell every lane which regions its neighbours are in and
to stay out of them. Two lanes editing distant regions of one large file
(`actions.ts` at ~1300 lines held two) rebase cleanly; two lanes editing the same
function do not. Where two tickets share files, run them as ONE lane — #90 and #49
were bundled for this reason and their own bodies asked for it.

**Every lane branches and commits early.** This is the one that costs the most when
ignored. An agent that works only in its working tree has produced nothing durable:
the harness reclaims an isolation worktree it considers UNCHANGED, and unchanged
means _no commits on its branch_, not _no edits on disk_. A whole reviewed slice was
destroyed this way while four siblings survived, and the only difference was that
they had committed. Require branch and commit SHAs in every implementer report.

**Review against a committed ref, never a working tree.** The lost slice's review
report says it read "the full diff (working tree, uncommitted)" — that sentence was
the visible early warning, hours before the loss. Handoff notes carry the SHA.

**Fresh worktrees have no hooks.** `.husky/_` is generated by `prepare: husky` on
install, so until something runs `bun install` in that exact worktree it does not
exist — and git silently no-ops a `core.hooksPath` pointing at nothing. `lint-staged`
never fires, so `prettier --write` and `eslint --fix` never run. Every lane must run
the checks itself rather than trusting the hooks. See #123.

**Serialise shipping.** Reviews run in parallel; merges do not. One droplet, and
each merge triggers a symlink flip and a service restart. Ship one slice at a time,
and wait for production to confirm healthy before merging the next — not for timing
reasons, but so a failed deploy stays one diagnosable problem instead of two
entangled ones.

**Expect branches to fall behind.** By the last slice, `main` had moved four times.
Each shipper rebases onto current `main` and re-runs the suite. If a rebase
conflicts, that means the file-overlap analysis was wrong: stop and escalate rather
than improvising a resolution.

## What the shipping agent cannot verify

The admin dashboard and every client-facing surface sit behind a magic-link login.
That design is correct and is not changing. The consequence is that **the agent that
ships a slice cannot see most of what it shipped.** It can prove the guard fires —
`/dashboard` 307s when signed out — which is not the same as proving the feature
works.

The decision, made deliberately after weighing the alternatives in #82: **no
standing credential is minted for an automated agent against production.** A
read-only smoke account and a seeded staging environment were both considered and
both rejected as too much standing blast radius for a one-photographer site. The
cost is accepted instead, and paid like this:

- `photo-shipper` is told in its own instructions that it may not obtain a session
  by any means, and that "I could not verify this, it requires an authenticated
  session" is a correct and complete outcome. That prohibition is not advisory —
  it exists because an agent shipping #38 invented its own path into production
  auth when it found none sanctioned, and the improvisation looked entirely
  reasonable.
- Every such gap is written into the task at close, naming the criteria.
- **The owner verifies by hand.** For an admin-facing or client-facing slice that
  is the last step, and the slice is not truly finished until it happens.

If this ever becomes too expensive — enough slices, enough manual checks — reopen
the decision rather than letting an agent route around it.

## MCP reference

Server `kaneo` — OAuth (sign in once per client; API keys work for REST, not MCP).
`list_tasks` returns the **whole board** as `data.columns[].tasks` plus
`pagination.total`, 100 tasks per page — it is not a flat list. Comments are created
with `create_task_comment`; Kaneo stores them in the `activity` table
(`type = 'comment'`), not in `comment`.

| Action             | MCP tool                                                      |
| ------------------ | ------------------------------------------------------------- |
| Create task        | `create_task` (title, description, priority, status)          |
| List tasks / board | `list_tasks` (project `photo-showcase`, board shape)          |
| List epics         | `list_tasks` + filter `epic` tag / `EPIC —` title             |
| Show a task        | `get_task <taskId>`                                           |
| Find an old task   | `search "kanban-md #NNN"` or `search "<title>"`               |
| Claim it           | `update_task_status <taskId> in-progress` + comment the owner |
| Hand off to review | `create_task_comment` with the branch + commit SHA            |
| Hand to shipping   | `update_task_status <taskId> shipping`                        |
| Close it           | `update_task_status <taskId> done`                            |
| Undo a wrong move  | `update_task_status <taskId> backlog`                         |
| Who am I           | `whoami`                                                      |

REST fallback for scripts: `https://kaneo.alejoframes.com/api` with
`Authorization: Bearer $(cat ~/.kaneo-api-key)` and a **custom User-Agent**
(Cloudflare answers 403/1010 to Python's default `urllib` agent).

## Task description format

```markdown
**Tarjeta original:** kanban-md #123 · class: `standard`

Goal, verified context, acceptance criteria, affected files, traps.
Epic: EPIC — …
Depends on: #120, #121
```

## Rules

- Never skip the board: if you write code for a slice, that slice MUST have a claimed task.
- Never delete tasks. Move completed ones to `Done`; archive with the `archived` status.
- If an MCP call fails, report it once and continue with the code — do not block on the board.
- Keep the board and the code in sync at all times.
