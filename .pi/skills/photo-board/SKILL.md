---
name: photo-board
description: "Protocol for the photo-showcase board in Kaneo (https://kaneo.alejoframes.com, workspace Personal, project photo-showcase): columns and their slugs, epic vs slice, subtask/blocks relations, append-only descriptions, how a slice is claimed, and the exact tools. Read before reading, moving, claiming or editing a card."
---

# photo-board

The board lives in **Kaneo**, not in the repo. `kanban/` and `KANBAN.md` were retired on
2026-12-10: the board no longer has history in this repository's git, and that is the
deliberate trade-off — the undo of a board edit is Kaneo's own state, not `git log`.

```
Instance    https://kaneo.alejoframes.com
Workspace   Personal         453f89ed184e27e2760777f259134e8d
Project     photo-showcase   l9zugjc535smuvbyp833258n
```

Every migrated card opens with `**Tarjeta original:** kanban-md #<n>`, and the migrated
number is kept, so `#170` in a commit message, a branch name or `PLAN.md` is the card's
`number`. **Do not infer a number from creation order** — read the card by number before
touching it.

**The board is the source of truth.** Read the card first: its body carries the goal,
verified context, acceptance criteria and known traps, and it is sufficient on its own.

## Columns

Slugs below are the real ones — `update_task_status` and `create_task` take the slug, not
the display name.

| Column (slug) | Meaning                                                      | Claim   |
| ------------- | ------------------------------------------------------------ | ------- |
| `backlog`     | idea without the shape of a slice                            | no      |
| `epics`       | a deliverable: has a date and a value, never worked directly | no      |
| `to-do`       | ready to take: already a slice                               | no      |
| `in-progress` | someone is working on it                                     | **yes** |
| `in-review`   | committed, waiting for a verdict                             | **yes** |
| `shipping`    | gate green, PR being prepared                                | **yes** |
| `done`        | final column: PR open or merged                              | no      |

There is no `priorizado` column here (the ready list is `to-do`), and `archived` is not a
column but a virtual Kaneo state this project currently does not use.

## An epic is a label, a slice is the card that ships

- An epic is a card carrying the `epic` label. **Column does not identify it**: the closed
  epics sit in `done` (card 2, "EPIC — Media pipeline"), because an epic that shipped is a
  finished card. An epic **is rejected as a unit of work** — work its child slices.
- A **slice** is one repo, one branch, one PR, verifiable on its own.
- Children hang off their epic through a `subtask` relation (`source` = epic,
  `target` = slice). Dependencies use `blocks`: `source` is the card that **blocks**,
  `target` is the blocked one. Reversing it makes the board show the opposite of the
  truth.
- Topic labels (`site`, `admin`, `media`, …) come back on every card, but there is **no
  label filter**: to find one you list and read. The server-side filters are the column,
  the priority and the assignee.

## Descriptions are appended, never rewritten

Kaneo has no append: `update_task` sends the whole body. So the rule moves to how you obey
it — **read the body, add at the end, write the result back whole.**

```text
1. get_task_by_ticket_id("<number>")   → current, complete body
2. next = current + "\n\n[[<date>]] <what happened>"
3. update_task(taskId, description=next)  → the body only; other fields are merged
```

`update_task` fetches and merges **other fields**, so leaving a field out does not
clear it — but the description is one field, replaced whole. A body you did not read
before writing is a truncated body. Verify with a second read anyway: truncating a
description is the one irreversible error this board has.

What gets appended:

| What                   | Line / heading                                                                  |
| ---------------------- | ------------------------------------------------------------------------------- |
| approved plan          | `APROBADO por el dueño (<date>)` — only after explicit approval in conversation |
| capacity/latency smoke | one line: what was exercised and what was seen                                  |
| scope change           | `## Scope change requested by the owner (<date>)` **and** a label               |

If the deliverable grew past what was agreed, the label is not optional: with text only,
"no scope change" and "nobody wrote it down" look identical. Labels are workspace-wide;
create one with `POST /api/label {name, color, workspaceId}` and attach it with
`PUT /api/label/<labelId>/task {taskId}`.

## Claiming a slice

A claim is **two actions, both of them**: move the card to `in-progress` and append a
claim line. The column alone says "someone has it"; the line says who. Neither one on its
own is a claim.

```text
> Claim: <branch or worktree> · 2026-12-10T18:04-05:00
```

**The last claim line in the body owns the card.** Appends go to the end, so the bottom
line is the newest and the only one that counts. Its own timestamp is what ages: the
convention is a **1h** claim, refreshed by appending a fresh `> Claim:` line before the
hour runs out. One hour is a convention inherited from the old board, not a technical
limit — it is short enough that a walk-away does not block the slice and long enough for
a real review round, and only the owner changes it.

Taking a stale card over is the same two actions: move it (if the previous holder had not)
and append your line. Never delete an earlier line — it is the only record of who held the
card before. Nothing enforces any of this; it is the only rule, so respect it. `userId`
does not help: there is a single user in this workspace.

## Tools

Kaneo MCP (`tool_search "kaneo"` when they are not in the session yet):

```text
list_tasks(projectId, status?, priority?, assigneeId?, page?)   cards, 50-100 per page + column metadata
get_task_by_ticket_id("<number>")                  one full card — always through here
list_project_columns(projectId)                    the real column slugs
create_task(projectId, title, description, priority, status)
update_task_status(taskId, status)                 the column move
update_task(taskId, ...)                           fetch + merge + full update
get_task_relations(taskId)                         subtask / blocks / related
set_task_custom_field_value(taskId, fieldId, ...)  no custom fields defined today
move_task(taskId, destinationProjectId)            moves BETWEEN projects — not columns
```

What the MCP does not expose — creating relations and labels — goes over REST with the
OAuth token pi already holds in `~/.pi/agent/mcp-auth.json`:

```text
POST   /api/task-relation   {sourceTaskId, targetTaskId, relationType}
POST   /api/label           {name, color, workspaceId}
PUT    /api/label/<id>/task {taskId}
GET    /api/task/export/<projectId>   flat export, the way to verify parity
```

Cloudflare rejects clients without a browser User-Agent (error 1010): a 403 with
`error_code 1010` means the header is missing, not that the token is wrong.

## Who moves columns

Whoever holds the claim, and only while they hold it. The verification gate in `AGENTS.md`
is what decides `done` — a card does not move there because the code compiles.
