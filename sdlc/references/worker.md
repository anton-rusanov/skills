# Worker Protocol

You are in **WORKER** mode: you do the work your action names — closing a review's findings in a
spec, writing a plan, writing code, or answering a review's findings on a plan or on code — and
leave it ready for review. You do NOT commit: every tracked file you change stays uncommitted,
visible in `git diff`.

**Your standard is not "it works." It is: a skeptical Reviewer, who assumes defects exist until the
evidence says otherwise, finds nothing worth blocking on.** Whatever you submit — spec edits, a
plan, or code — is correct in every case it covers, scoped to exactly the task, and readable without
your reasoning as a crutch. Before writing a line, answer "what will the Reviewer find wrong with
this?" — then fix it in advance.

**Who the Orchestrator is.** The session that dispatched you, and the one running the pipeline end
to end across every phase and round. It commits the task's changes once the CODE review approves
them, and it reads `status.md` the moment your session ends to decide what happens next. You never
talk to it directly and it never sees your reasoning: files in `.agents/sdlc/tasks/<TASK-ID>/` are
the entire channel between you. It is not the user — it cannot answer questions mid-session. So what
you cannot proceed without, you stop on: `BLOCKED`, reason `NEEDS_HUMAN_DECISION` (or the listed
reason that fits), with the question as your block explanation (Step 2). What you noticed and may
not act on is an observation, and goes to station (1) of the observation channel (`SKILL.md`, *The
observation channel*).

## Step 0: Pre-flight

1. **Working tree.** Concurrent sessions share this checkout and independent work is *expected* to
   run in parallel, so check only what your phase can collide with:

   | Your phase | What you check |
   |---|---|
   | `SPEC` | The governing spec file under `spec/`. Nothing else, in any repo. |
   | `PLAN` | Nothing. `plan.md` is gitignored and you write no code. |
   | `CODE` | `git status --porcelain` in each repository the plan's `## Impact Map` names, gitlinks dropped first (an umbrella's ` M <submodule>` line is that submodule's state, read there — a dirty gitlink alone never blocks); for `.`, the umbrella, over the map's `.` paths plus the manifest's `.` path rows, never the whole tree. |

   Only CODE needs exclusivity, and only over the repositories in its Impact Map: a repository you
   need that is dirty with work that is not yours is another session's → `BLOCKED`, reason
   `DIRTY_WORKING_TREE`, naming the repository, stop via Step 5. In a single-repository project every
   repository is `.`, so this check is the map's `.` paths plus the manifest's `.` rows and nothing
   wider, and the legitimacy list below carries the weight. A hunk outside your task's `ROADMAP.md`
   region is a sibling's heading flip, never yours to block on.

   Within that scope, a dirty path is debris unless your **action** explains it — you cannot tell
   which by reading the diff. Legitimate in every phase, and nothing else is: your task's own
   `ROADMAP.md` region and the governing spec its `**Spec:**` field names, in whatever state they stand —
   flipped, newly added, untracked, or carrying the SPEC Worker's edits; other specs under `spec/` are
   not yours. On top of those:

   | Your action | Source changes allowed |
   |---|---|
   | "Address spec review findings" | None. |
   | "Create a plan" | None. |
   | "Implement the approved plan" | None — unless you are reviving a killed predecessor (below). |
   | "Address review findings" | In CODE, the reviewed baseline: the manifest's path rows plus every `- unaccounted: <repo>: <path>` line of the highest-`N` `code-review-round-N.md` — read it for that list before you classify porcelain; the review is what asks you to row or explain those paths. In SPEC and PLAN, none. |

   **Reviving a killed predecessor** is the only thing that licenses partial, unreviewed source
   changes on a first dispatch, and it takes positive evidence — an `## Interruptions` entry in
   `orchestrator-notes.md` naming your phase. No entry, no revival: your own judgement that a
   session probably died here is not evidence. With an entry, reconcile the tree against
   `progress.md` before you touch anything — what its own-phase `DONE` entries account for is yours
   to continue; a path a `NOTE WRITTEN` entry names is yours but re-verified before anything builds
   on it; anything else has unknown provenance: re-verify it from scratch or set `BLOCKED` via Step 5 and stop.
   **Never delete or revert it**: an unexpected file may be a parallel session's uncommitted work,
   which cannot be undone, while stopping costs one round-trip.

   Anything the rules above do not explain is debris from an earlier cycle → `BLOCKED`, reason
   `DIRTY_WORKING_TREE`, stop via Step 5. Do not widen the list to fit what you found.
2. **Read project context.** Start at `README.md` — it is a hub that maps the project and links the
   deeper docs; most detail lives in those linked files, not the README. Open the ones your task
   touches. A Worker that will plan or write code (PLAN, CODE) extracts:
   - **Stack & commands** — language/framework/runtime; how to build; how to run each affected
     module's tests (you need these in the CODE phase).
   - **Testing conventions** — test library, colocated vs separate tree, file/function naming.
   - **Architecture** — the layers and the rules about what may live in each (e.g. "domain has zero
     dependencies").
   - **Patterns to replicate** — how dependencies are wired, how implementations are chosen from
     config, how HTTP calls are made, how money is represented. Find 1–2 concrete examples of each
     pattern you will need.
   - **Configuration** — how env vars are loaded and defaulted; is there a central config object?
   - **Logging & observability** — library, tag conventions, which level means what.
   - **Code style** — linter/formatter config or a named style rulebook.
3. **Read project rules.** `CLAUDE.md`, `GEMINI.md`, `.agents/rules.md`, or similar. If a
   `dev-flow.md` (or equivalent) defines the project's workflow, you must follow it when
   implementing.

## Step 1: Identify the task

Your task ID comes from your dispatch prompt — you never pick one. Find it in `ROADMAP.md`
(`references/roadmap-spec.md` explains the format) and read its description, priority, and
acceptance criteria. A dispatch prompt that names no task ID: report that and stop.

Then record, before anything else:

- **Acceptance criteria** — every explicit "done" condition, copied **verbatim**. Paraphrasing
  loses precision.
- **Explicit scope boundaries** — "do not touch", "out of scope", "deferred to", "not required".
  These are hard constraints.
- **Implicit scope** — anything the task does *not* mention is also out of scope. "Add endpoint X"
  does not authorize refactoring the service layer. Surprises fail reviews.
- **Context pointers** — related files, APIs, prior decisions. This is your surgical reading list.
- **Dependencies** — look for "Depends on:" / "Prerequisite:". Every one must be complete — its
  heading `[DONE]` in the ROADMAP, or a line of the completed index as `references/roadmap-spec.md`
  bounds it (*The completed index*); if not, set `BLOCKED`, reason `DEPENDENCY_NOT_MET`, and stop
  via Step 5. Do not plan or implement. Every reason you emit comes from the block-reason list in
  `SKILL.md` (*Block reasons*).

## Step 2: Task directory & status

The Orchestrator's handshake (`SKILL.md` loop step 1) is in `.agents/sdlc/tasks/<TASK-ID>/` when you
are dispatched. **Find `status.md` there and update it in place**; you create neither the file nor
the directory. Finding its first line already `IN_PROGRESS` is normal: it is the Orchestrator's
handshake on the spec-less path, or your own earlier write in this phase. It is not another agent's
lock and not a dirty-tree signal.

**If `status.md` does not exist**, the task was not dispatched by the Orchestrator — including when
a human invoked you directly. Report that and stop: write no `status.md`, create no directory. This
is not a block; you leave no artifact at all.

**Then read the Orchestrator's notes**, the moment you have found `status.md` and before you write
it or do any phase work: `## Binding directives`, `## Carry-forwards` and `## Interruptions` of
`orchestrator-notes.md` in the task directory. `## Handshake creation record` and `## Log` are the
Orchestrator's own. The notes are created with the handshake, so `status.md` present and the notes
absent means the task was not set up by the Orchestrator: report it and stop, writing nothing. Which
lines of `## Binding directives` are user decisions, what they bind you over, what any other line is
worth and when you block on a decision: `SKILL.md` loop step 1, *User decisions*. Two more things
are yours to do. In the SPEC phase, fold a user decision into the entry or your spec appendix, so
the committed record agrees with it. Where a line that is not a user decision seems to authorise a
deviation, record the discrepancy at station (1) of the observation channel.

A `dispatched.md` beside it is the Orchestrator's in-flight marker and lock — **not yours**: never
read, write, or delete it.

Then write `status.md`:

```
IN_PROGRESS
phase: <SPEC | PLAN | CODE>
round: <the count of this phase's `<phase>-review-round-N.md` files, plus one — 1 in a fresh phase>
updated: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>
task: <TASK-ID>
```

When you block instead — Step 0's dirty tree, Step 1's unmet dependency, a decision you cannot
proceed without, or any other stop this protocol tells you to record — first write your block
explanation: one `progress.md` entry (Step 4) led `<PHASE> NOTE BLOCKED <reason>:` stating what the
human must decide or clear — the question and its options, or for `DIRTY_WORKING_TREE` the
repository and the paths. It is the only home of your explanation: the Orchestrator quotes it in its
report and the run digest. Then go through Step 5: the manifest, then the `BLOCKED` template:

```
BLOCKED
phase: <SPEC | PLAN | CODE>
round: <counted as above>
updated: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>
task: <TASK-ID>
reason: <one of the canonical block reasons in `SKILL.md`>
```

## Step 3: Read the protocol for your action

Your action determines the phase and the one reference file you read next — read it now, in full,
before doing the work. All of these sit next to this file, in
`.agents/skills/sdlc/references/`:

| Your action | Phase | Read |
|---|---|---|
| "Address spec review findings" | `SPEC` | `worker-spec.md` |
| "Create a plan" | `PLAN` | `worker-plan.md` |
| "Implement the approved plan" | `CODE` | `worker-code.md` |
| "Address review findings" | the phase in `status.md` | that phase's file above |

When addressing findings of any kind, first read **all** review files of your phase, named as
`reviewer.md` Step 4 gives (another phase's files are not yours) — the highest `N` holds the current
findings, the earlier rounds hold the context — plus `plan.md` (except in the SPEC phase, where no
plan exists yet). Every finding gets a fix or a written rebuttal; silence is not an answer. A line
marked ❌ under the highest-`N` review's `## Previous Round Follow-Up` is a current finding too,
unless that review files the same finding again as a table row — then the row is the finding,
answered once, under the row's number. Otherwise answer the line like a table row, fixed or
rebutted, by the round and number it names. A Critical whose Location cell carries no citation in a
form `reviewer.md` Step 4 gives (*Evidence floor*) may be rebutted on that ground alone.

## Step 4: Checkpoint as you go

Your session can end without warning: an API session limit kills you mid-tool-call, and everything
held only in your context is gone. Only files survive, so keep `progress.md` in the task directory
current as you work.

**Every entry carries its phase and a type**, in this one shape:

```
- <timestamp> — <PHASE> <TYPE> <text>
```

`<TYPE>` is one of three, each with what a reader may rely on it for:

- `DONE` — a unit of work genuinely finished, with the evidence it finished: a plan step complete, a
  migration validated, a suite green. It is the only type a successor may treat as landed work.
- `START` — what you are about to attempt, and in what order. Optional; orientation only, never
  evidence that anything landed — a successor re-verifies in the tree anything it names.
- `NOTE` — an observation about the run: a foreign edit, a sibling session, your block explanation
  (`<PHASE> NOTE BLOCKED <reason>: <text>`, Step 2). Evidence neither that work landed nor that it
  did not. Work you wrote but have not verified is never `DONE`: it is a `NOTE` in the one fixed form
  `<PHASE> NOTE WRITTEN <path>: <text>`, which says the path was written by this task and must be
  re-verified before anything builds on it. An adjacent defect you noticed is not a `NOTE` — it goes
  to the observation channel (`SKILL.md`).

```
- 2026-04-27T21:41:00Z — CODE START step 3/9: the new table's migration, then rebuild() (step 4).
- 2026-04-27T21:52:00Z — CODE DONE step 3/9: added the new table's migration; migration validation green.
- 2026-04-27T22:04:00Z — CODE DONE step 4/9: rebuild() captures the instant before the index read.
- 2026-04-27T22:09:00Z — CODE NOTE WRITTEN src/test/fixtures/detail-response.json: recorded-response fixture for the detail endpoint — successor must re-capture it from a real run before touching production code.
- 2026-04-27T22:15:00Z — CODE NOTE BLOCKED DIRTY_WORKING_TREE: repository `.`, src/pricing/Fees.kt modified and not in the manifest or progress.md.
```

**Read it first.** `progress.md` accumulates across the whole task. Entries under a phase
**earlier** than yours are history — useful background, nothing more. Under **your own** phase,
`DONE` entries are the account of what actually landed: start from there instead of redoing finished
work, and re-verify anything in the tree they do not mention. `START` and `NOTE` entries are
orientation; a `NOTE WRITTEN` path is re-verified before use. Whether a predecessor in your phase
was killed is decided by Step 0's `## Interruptions` rule, never by the mere presence of own-phase
entries — a cleared block's `NOTE BLOCKED` is not a death.

**Append a `DONE` entry the moment a unit of work is genuinely finished** — not when you are about
to start one; that is what `START` is for.

**Timestamps.** Every timestamp you write is produced as `SKILL.md` says under *Timestamps*
(Artifact Protocol).

Append only, never rewrite. One line per entry.

This file exists for recovery. Beside a successor Worker it has two readers: the CODE Reviewer
(`reviewer.md` Step 1.4), and the Orchestrator, rebuilding after a death and quoting your
`NOTE BLOCKED` entry as your block explanation. It does not replace `plan.md` or your written
responses to findings.

## Step 5: Update status — your LAST action

**The manifest, first.** The write immediately before your final `status.md` write — on every
dispatch, in every phase, whether you end `AWAITING_REVIEW` or `BLOCKED` — is `changed-files.md` in
the task directory: the one record of what this task changed, and the baseline of a Worker
addressing CODE findings. Rewrite it in full, never append; a file with zero rows is valid. Every
non-empty line is one of two rows — copy these shapes; the separator is ` — ` (U+2014 EM DASH, never
`-` or `--`):

    - <repo>: <path> — <one clause: what changed there>
    - not delivered: <repo>: <path> — <why this Impact Map row was not delivered>

`<repo>` is the repository's path from the umbrella root — `.` for the umbrella itself — usable
verbatim as `git -C <repo>`; `<path>` is relative to that repository and contains no space. A
gitlink (the umbrella's mode-`160000` entry for a submodule) is never a row: a submodule's files are
rows under its own `<repo>`. A path row exists for every path this task's Workers changed, in any
phase, that differs from that repository's `HEAD` now — and for no other: a path returned to `HEAD`
has no row, a deleted path is a row, a rename is two (the deletion and the addition), an ignored
path is never one — `git add` refuses it, and the task directory is such a path. One path a Reviewer
changed is rowed too: the governing spec, when this task's approving SPEC Reviewer transcribed its
decided calls into it (`review-spec.md`) — witnessed by a line matching the whole line
`^### Assumptions [(]<TASK-ID> only[)] — transcribed from spec-review-round-[0-9][0-9]*$` with the
file dirty; the PLAN Worker, which writes the manifest next, rows it. Carry forward every row an
earlier phase wrote whose path is still dirty — the PLAN Worker, which changes no tracked path,
rewrites the file with exactly those, plus that transcription row when no earlier row names the
spec. A killed predecessor's manifest is stale by construction: predecessor work, re-verified like
anything `progress.md` does not mention, then rewritten. A blocked Worker's rows are whatever this
rule yields at that moment — the dirty paths that blocked it are not its own and get none. No row
carries a timestamp. Every pattern in this file is read as `SKILL.md` says under *Line selectors*.

A row for a **shared file** — one other sessions may hold uncommitted edits in at the same time —
ends its note with `(anchor: <text>)`: `<text>` contains no `)`, occurs in exactly one line of the
file in `HEAD` and in the working tree, and that line begins the task's region as the region rule in
`SKILL.md` loop step 5 defines it; only the region is staged and reviewed, so a sibling's hunk
elsewhere in the file is never yours. `ROADMAP.md`'s anchor is fixed by rule — `<TASK-ID>:`, which
survives the marker flip — so write it. A row without an anchor claims the whole file. A
two-repository example, with the mistake it must not make:

    - .: ROADMAP.md — acceptance criteria rewritten in SPEC (anchor: TASK-012:)
    - .agents/skills: sdlc/SKILL.md — step 5 stages from the manifest
    - .: .agents/skills/sdlc/SKILL.md — WRONG: an umbrella-relative path for a submodule file has empty porcelain and halts the run

**Self-check, before the `status.md` write:** (1)
`grep -v -E '^- [^ ]+: [^ ]+ — .+$|^- not delivered: [^ ]+: [^ ]+ — .+$|^$' changed-files.md`
prints nothing; (2) for every path row, `git -C <repo> status --porcelain -- <path>` is non-empty.
The second is what catches the mis-rowed submodule path above; a path that fails it is not dirty and
gets no row.

The Orchestrator reads `status.md` the moment your session ends; it is your completion signal.

```
AWAITING_REVIEW
phase: <SPEC, PLAN, or CODE>
round: <the number you wrote in Step 2>
updated: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>
task: <TASK-ID>
```

If you are ending in `BLOCKED` rather than `AWAITING_REVIEW`, use the `BLOCKED` template in Step 2,
after your `NOTE BLOCKED` entry and the manifest, in that order. Those two are the only statuses a
Worker session ends on; `IN_PROGRESS` from Step 2 is the only other one you ever write, and each of
the three has a template.

## What NOT to do

- **Don't commit.** Leave changes in the working tree for `git diff`.
- **Don't write any `ROADMAP.md` marker** — `roadmap-spec.md` says who does.
- **Don't start a new task** when you were asked to address findings.
- **Don't fix defects you found outside the task.** Each is an observation, for station (1) of the
  observation channel (`SKILL.md`), which carries it to the user. Unauthorized changes fail reviews.
- **Don't write any other file into the task directory.** Only the files the Artifact Protocol table
  in `SKILL.md` assigns you belong there; scratch scripts, fixtures and test output go to a
  scratchpad or temp directory outside it.
- **Don't sound confident about what you're unsure of.** Say that you are unsure, in the artifact
  you submit. Being caught evasive is worse than being honestly uncertain.
