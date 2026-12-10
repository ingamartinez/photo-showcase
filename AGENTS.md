# Agent Instructions

<!-- BOARD-EN-KANEO -->

> ## 📋 The task board lives in Kaneo (since 2026-12-10)
>
> Board: **https://kaneo.alejoframes.com** → workspace `Personal` → project
> `photo-showcase`. Operated by **MCP** (server `kaneo`). `kanban/` is a frozen
> historical archive — do not edit it.

## Task tracking

This project uses **Kaneo** (self-hosted, MCP) for task management. Always follow the workflow defined in [`KANBAN.md`](./KANBAN.md): create a task per slice, claim it before coding (move it to `in-progress` and comment the owner), and move it to `done` only after `photo-reviewer` returns `VERDICT: PASS` and `photo-shipper` verified it live. Keep the board and the code in sync at all times.

## Agent lanes

Two lanes run over the same board, and neither one is a substitute for the board itself:

- **Orca lane (default):** pi keeps the coordinating thread, [`ORCA.md`](./ORCA.md) describes the
  five disposable pi seats it launches in Orca terminals, and the
  [`photo-orchestrator`](./.pi/skills/photo-orchestrator/SKILL.md) skill is the coordinator contract
  (`/skill:photo-orchestrator <task-id>`). The seats run via
  `scripts/photo/seats/start-seat.sh`.
- **Claude Code lane:** `.claude/agents/photo-implementer | photo-reviewer | photo-shipper`, run by
  hand as `KANBAN.md` describes.

Neither lane writes code without a claimed task, and neither one merges to `main`.

## Source of truth

**The kanban board is the source of truth.** Each task body carries its own goal, verified context, acceptance criteria and known traps — read the task first, and treat it as sufficient. Work is grouped into epics (parent tasks tagged `epic`); epics are never implemented directly, only their child slices are.

[`PLAN.md`](./PLAN.md) is the background: the product's reasoning, domain model, business rules and phasing. Read it for _why_. When the board and the plan disagree, the board wins — and the drift gets written into the task body so it stays visible. That has already happened once: the identity model collapsed `clients` into `users`, deviating from `PLAN.md` §6 for a reason recorded in the code and the commit.

Priority order is set by the project owner and overrides the plan's own sequencing: **the admin dashboard first, the public site last.**

### The design mocks are the visual source of truth

`design/system/dashboard.html` and `design/system/client.html` are the approved mocks for
epics #125 (dashboard design system) and #140 (client gallery). Every slice in those
epics carries an acceptance criterion that reduces to "matches the mock" — so read the
mock before writing CSS, and cite it by line when you claim fidelity.

They are **tracked** as of task #170, and that is deliberate. `/design/` used to be
ignored wholesale, and since `git worktree add` populates only tracked files, no agent
worktree ever received them. The failure was silent and inconsistent rather than loud:
#128's implementer read the mock through an absolute path into the main checkout and
verified token-by-token, while #127's concluded the file "is not in the repo and never
has been" and substituted a different standard. Same criterion, opposite outcomes, both
reported in good faith. A criterion that only some agents can evaluate is worse than no
criterion, because the reports look identical from outside.

Two things about them that are not obvious:

- **Only the three `.html` files are tracked.** `design/assets/` stays ignored: 4.6 MB
  of JPEGs and Instagram-sourced reference material, which is not ours to redistribute
  and which would live in git history forever. `dashboard.html` and `client.html` are
  fully self-contained — no images, no external URLs — so nothing is lost. `home.html`
  does reference `design/system/assets/`, so its `<img>` tags will not resolve on a
  fresh clone; read it for markup and CSS, not for photographs.
- **`globals.css` excludes them from Tailwind with `@source not "../../design"`, and
  that line is load-bearing.** Tailwind v4 discovers sources by crawling the repo and
  skipping whatever `.gitignore` excludes, so the moment the mocks became tracked they
  also became scannable: the production stylesheet grew from 40537 to 41313 bytes,
  776 bytes of utilities generated from strings inside the mocks and shipped to every
  visitor. With the directive it is byte-identical to before. Delete that line and you
  silently reintroduce the bloat.

## Verification is not optional

Nothing is "done" because it compiles. Before closing a slice:

```bash
bun run typecheck && bun run lint && bun run format:check && bun run test
```

All four, not three. `.github/workflows/ci.yml` runs `lint`, `format:check`,
`typecheck`, `test` and `build`, and `format:check` runs _before_ `typecheck` and
`test` — a formatting slip fails the build before the rest of the suite is ever
reached, so a green `typecheck && lint && test` locally tells you nothing about
that gate. Task #101 shipped red on exactly this omission.

And for anything touching a route, a build-time import, or the environment, reproduce the CI build in a clean worktree — the local `.env.local` hides this entire class of failure:

```bash
git worktree add /tmp/ci-check <branch> && cd /tmp/ci-check && bun install && bun run build
```

### Fresh worktrees: hooks do not protect you by default — but a commit is enforced

`core.hooksPath` is `.husky/_`, and that whole directory is normally generated by
the `prepare: husky` script, which only runs on `bun install`. A worktree created
by the agent harness (`.claude/worktrees/agent-*`) starts with no `node_modules`
and, before its first install, would have no `.husky/_` either. Left alone, git
resolves a `core.hooksPath` pointing at a missing directory by **silently doing
nothing** — no error, no warning, the commit just succeeds without `lint-staged`
ever running `eslint --fix` or `prettier --write`. See #123 and the "Running lanes
in parallel" section of `KANBAN.md`.

That gap is now closed at the commit itself, not just documented: `.husky/_/pre-commit`
is a **tracked** file, added with a one-time `git add -f` despite living inside the
otherwise fully-ignored `.husky/_/*` (its own generated `.gitignore` there says `*`,
and that `.gitignore` is itself untracked). This is **not** the same mechanism as
`.claude/agents/` being re-included from `.claude/*` — that one is a real, persisted
`!` negation rule sitting in the committed top-level `.gitignore`, so anyone reading
that file can see the exception. Nothing in `.gitignore` records this one; `git add
-f` made the path tracked once, and it stays tracked because git tracks paths, not
because any ignore rule says to keep it. Grep `.gitignore` for `.husky` and you will
find nothing — that absence is not a hole in this document, it is the actual
mechanism, and pretending otherwise hides the fragility described below.

Being tracked, this file is present in a worktree's working tree from the moment
`git worktree add` populates it — before any install ever runs. It checks for
`node_modules` and **blocks the commit** with an explicit message if it is missing,
telling you to run `bun install`. This is not the contradiction it sounds like —
"the hook can't check for its own absence" is only true of the _generated_ hook,
which genuinely does not exist yet; a _tracked_ file at the hook's own path is a
different object with a different lifecycle, checked out with the rest of the
working tree regardless of install state.

**This protection is not durable on its own, and CI is what makes it durable.**
`bun install` overwrites `.husky/_/pre-commit` on disk unconditionally, every time
(`node_modules/husky/index.js` does this to every file under `.husky/_`, no
exceptions). After that install, the file shows as `M` in `git status` — and an
entirely ordinary `git add -A && git commit`, no flags, commits husky's 2-line
generated delegator right over the fallback. Nothing local warns you; the working
tree is clean afterward. A worktree built from that regressed commit is not back to
the original silent-success bug — it is worse: the committed shim now delegates to
`.husky/_/h`, which does not exist pre-install either, so the commit still fails,
but with `.husky/_/h: No such file or directory` and no mention of `bun install`.
`.github/workflows/ci.yml` runs `.husky/check-fallback-committed.sh` on every PR
specifically to catch this: it asserts the committed blob at `.husky/_/pre-commit`
still contains the fallback's `node_modules` check, and fails the build red if a
plain commit has overwritten it. Also: `git rm --cached .husky/_/pre-commit` drops
the protection outright — that stages a visible `D` rather than failing silently,
but it is still worth knowing what that command does to this specific path.

`.husky/verify-hooks.sh` remains available for an earlier, more diagnostic check
before you attempt a commit, but enforcement no longer depends on anyone
remembering to run it.

**Decision (recorded 2026-07-30, updated 2026-07-31, #123):** we do not repoint
`core.hooksPath` itself. It is shared repository config — verified identical from
two different worktrees, with `extensions.worktreeConfig` unset, and 27 worktrees
live at the time this was checked — so changing where it points would change hook
behaviour for every worktree at once, mid-flight, with no branch and no merge
gating the change. That blast radius is not something a single slice should take
on, and nothing about the fix above required it: tracking one file at a fixed path
inside the existing `hooksPath` target achieves enforcement without touching
config at all. We also do not switch this project wholesale to the out-of-repo
`lane-*` convention (`.photo-worktrees/lane-*`): those worktrees stay installed
only because they are long-lived and happened to run `bun install` once early on,
not because of anything structural, and migrating the harness that creates
`.claude/worktrees/agent-*` is outside this repo's control anyway. `format:check`
in the standing checklist remains as defense-in-depth for whatever this tracked
hook cannot reach (e.g. `HUSKY=0`, or a commit made with `--no-verify`) — and, now,
for the case where the fallback itself has been silently overwritten and
`check-fallback-committed.sh` is what actually catches that, not `format:check`.
