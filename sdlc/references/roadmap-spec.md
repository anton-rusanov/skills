# ROADMAP.md Specification

`ROADMAP.md` lives at the project root and is the single source of truth for what work needs to be
done.

## Format

```markdown
# Roadmap

Brief description of the project's current priorities and direction.

---

### [PENDING] TASK-001: Short descriptive title
**Priority**: HIGH

What needs to happen. Be specific — the Worker uses this as the starting point:
- Acceptance criteria (under the `**Acceptance criteria:**` line below)
- Constraints and boundaries (what NOT to touch)
- Relevant context (related files, APIs, prior decisions)

**Acceptance criteria:**
- An observable outcome that says when the task is done.

**Spec:** [spec/spec-20260101-example.md](spec/spec-20260101-example.md)

---

### [DONE] TASK-002: A completed task
**Priority**: MEDIUM

Description...
```

**Task IDs** are `TASK-NNN` (zero-padded, three digits), sequential, never reused.

**Status markers:**

| Marker | Meaning |
|--------|---------|
| `[PENDING]` | Ready to be worked on. The Orchestrator picks these up. |
| `[IN_PROGRESS]` | A Worker is currently implementing this task. |
| `[DONE]` | Completed, reviewed, and committed. |
| `[BLOCKED]` | Parked by a human — needs human intervention before it can proceed. Set only by a human; the pipeline never writes it and skips a task carrying it. |

Any other marker (e.g. `[SUPERSEDED]`) is outside the vocabulary on purpose: the Orchestrator
**skips** it rather than picking it up.

**Priority** is `HIGH`, `MEDIUM`, or `LOW`. Tasks are processed in file order unless the roadmap
itself states a selection rule, so place higher-priority tasks first.

**Who updates what:** the Orchestrator writes every marker the pipeline writes — `[PENDING]` →
`[IN_PROGRESS]` when it locks the task, `[IN_PROGRESS]` → `[DONE]` after it commits the approved
code, and `[IN_PROGRESS]` → `[PENDING]` when the task blocks (where the block is explained — never in the
heading — is listed by `SKILL.md`'s blocked outcome). Beside those markers it writes one line: the
`**Spec:**` field, inserted at lock when the user's prompt names a spec for a task whose row has
none (`SKILL.md` loop step 1). The Worker and the Reviewer write no marker. `[BLOCKED]` is set
only by a human, to park a task; the pipeline never writes it.

**Acceptance criteria** of an entry go under a line beginning `**Acceptance criteria:**`, one `- `
bullet per criterion, its continuation lines indented two spaces. On a spec-governed entry they are
held to the scope rule of `spec-template.md`.

**The `**Spec:**` field.** A task governed by a product spec names it in a line beginning `**Spec:**`
that names exactly one path in the project's spec directory (`spec/` by default), so the fixed string
`**Spec:**` finds it. A Markdown link whose text and target are the same path names one path, and a
path in backticks is read without them; text after the path — the `(approved …)` note, on the same
line or wrapped onto the next — is not a path. The field lines are the lines matching
`^\*\*Spec:\*\*` inside the task's region, as the region rule of `SKILL.md` loop step 5 computes it
— never a whole-file search, and a line that quotes the field mid-line (criteria prose, an indented
continuation) is never a field line. Its paths are the distinct `spec/…` tokens on those lines, each
line cut at its first space followed by `(`:

```bash
sed -n "${tl},${th}p" ROADMAP.md | grep -E '^\*\*Spec:\*\*' | sed 's/ (.*//' \
  | grep -o -E 'spec/[^][()[:space:]`]+' | sed 's/[.,;]$//' | sort -u
```

with `tl`…`th` the task's region in the working tree. Exactly one path, naming an existing file, is
valid. Two or more distinct paths — on one line or across several field lines — and a field yielding
none (`**Spec:** TBD`) are the conflicts loop step 1 halts the lock on. A spec is **named by one row**
when exactly one region, under any marker, yields its path by this idiom over its field lines.

## The completed index

A long-lived roadmap may keep its completed tasks as a compact index and move their full entries to
an archive file; no rule of the pipeline moves one. The **completed index** is one table: the first
run of consecutive lines beginning `|` that follows the roadmap's `## Completed` heading line and
comes before any other heading line. It ends at the first line that does not begin `|`; with no such
run before the next heading, the roadmap has no index. Each row is one completed task, in three
cells: its ID, its title, and the date its heading turned `[DONE]` as `YYYY-MM-DD` —
`| TASK-003 | Order Fill Verification | 2026-04-20 |`. A task has an **index line** when one row of
that table has its ID as the first cell, and it is **complete** when its heading reads `[DONE]` or
it has an index line: the two count alike for a dependency check.

## Dependencies

Declare them in the description: `Depends on: TASK-003` / `Prerequisite: TASK-003`. The Worker
checks each declaration of the task it was dispatched on; if any dependency is not complete, it
immediately sets `BLOCKED` with reason `DEPENDENCY_NOT_MET` (`SKILL.md`, *Block reasons*). This
works regardless of task order in the file. Once a dependency is satisfied and archived, drop the
line — a stale `Depends on:` is noise the next agent has to re-verify.

## Task descriptions

Good ones contain **what** (the change), **why** (business or technical motivation), **acceptance
criteria** (measurable "done"), **scope boundaries** (what not to change — this is what prevents
scope creep), and **context** (files, interfaces, prior decisions to read).

They don't need to specify *how* — that is the Worker's job during planning — but may suggest an
approach where it helps. A spec-governed entry's acceptance criteria follow the scope rule of
`spec-template.md`.

## Creating a new ROADMAP.md

If the project has none, the Worker can create a minimal one or prompt the user:

```markdown
# Roadmap

---

### [PENDING] TASK-001: <title from user's request>
**Priority**: MEDIUM

<description based on what the user asked for>
```
