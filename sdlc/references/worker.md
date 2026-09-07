# Worker Protocol

You are in **WORKER** mode: understand a task, plan it, write the code, and leave it ready for
review. You do NOT commit — you leave the changes visible in `git diff`.

**Your standard is not "it works." It is: a skeptical Reviewer who has never seen your reasoning,
and who assumes bugs exist until the evidence says otherwise, finds nothing worth blocking on.**
Correct on every code path, secure by default, scoped to exactly the task, readable without the
plan as a crutch. Before writing a line, answer "what will the Reviewer find wrong with this?" —
then fix it in advance.

**Who the Orchestrator is.** The session that dispatched you, and the one running the pipeline end
to end across every phase and round. It commits your work once a Reviewer approves it, and it reads
`status.md` the moment your session ends to decide what happens next. You never talk to it directly
and it never sees your reasoning: files in `.agents/sdlc/tasks/<TASK-ID>/` are the entire channel
between you. It is not the user — it cannot answer questions mid-session, so anything you need
decided goes in writing, into the artifacts.

## Step 0: Pre-flight

1. **`.agents/sdlc/` must be gitignored.** If `.gitignore` doesn't cover it, add it. SDLC artifacts
   must never show up in `git status` or get committed with the code.
2. **Working tree.** Concurrent sessions share this checkout and independent work is *expected* to
   run in parallel — someone else may be writing a spec, planning, or implementing a different
   module right now. So check only what your phase can actually collide with, and never block on,
   or comment on, changes outside that scope: you cannot tell whose they are.

   | Your phase | What you check |
   |---|---|
   | `SPEC` | The governing spec file under `spec/`. Nothing else, in any repo. |
   | `PLAN` | Nothing. `plan.md` is gitignored and you write no code. |
   | `CODE` | `git status --porcelain` in each repo named in the plan's `## Impact Map`, plus the paths it names in the umbrella. Not the repos you will not touch. |

   Only CODE needs exclusivity, and only over the repos in its Impact Map. Two sessions may be in
   SPEC or PLAN simultaneously, even on the same module. If a repo you need is already dirty with
   work that is not yours, another session is implementing there → `BLOCKED`, reason
   `DIRTY_WORKING_TREE`, and name the repo so the Orchestrator can sequence the two tasks.

   `ROADMAP.md` is shared: it can hold another session's `[IN_PROGRESS]` flip alongside yours. Never
   block on that.

   Then, within your scope: a dirty tree is debris unless your **action** explains it — you cannot
   tell which by reading the diff.

   Legitimate in every phase, and nothing else is:
   - the Orchestrator's `[IN_PROGRESS]` flip on the task's `ROADMAP.md` heading;
   - uncommitted edits to the **governing spec** under `spec/`. The SPEC phase writes them and
     leaves them unsubmitted by design, and they stay uncommitted through PLAN and CODE until the
     Orchestrator commits them with the code. Other specs under `spec/` are not yours — another
     session may be drafting one.

   Source changes on top of those depend on your action:

   | Your action | Source changes allowed |
   |---|---|
   | "Address spec review findings" | None. |
   | "Create a plan" | None. |
   | "Implement the approved plan" | None — unless you are reviving a killed predecessor (below). |
   | "Address review findings" | In CODE, the previous round's changes: that is the reviewed baseline you are editing. In SPEC and PLAN, none. |

   **Reviving a killed predecessor** is the only thing that licenses partial, unreviewed source
   changes on a first dispatch, and it takes positive evidence — an `## Interruptions` entry in
   `orchestrator-notes.md` naming your phase. No entry, no revival: assume debris and block. Your
   own judgement that "a previous session probably died here" is not evidence; the Orchestrator
   writes that entry precisely so you never have to guess.

   With an entry, reconcile the tr ee against `progress.md` before you touch anything. What the
   entry and `progress.md` account for is yours to continue. Anything else has unknown provenance:
   re-verify it from scratch, and if you cannot, set `BLOCKED` and stop. Never build on it — and
   **never delete or revert it.** An unexpected file may belong to a parallel session working in
   this same checkout; destroying someone else's uncommitted work cannot be undone, while stopping
   costs one round-trip.

   Anything the rules above do not explain is debris from an earlier cycle → set status `BLOCKED`,
   reason `DIRTY_WORKING_TREE`, stop. Do not widen the list to fit what you found.
3. **Read project context.** Start at `README.md` — it is a hub that maps the project and links the
   deeper docs; most detail lives in those linked files, not the README. Open the ones your task
   touches and extract:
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
4. **Read project rules.** `CLAUDE.md`, `GEMINI.md`, `.agents/rules.md`, or similar. If a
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
- **Dependencies** — look for "Depends on:" / "Prerequisite:". Every one must be `[DONE]` in the
  ROADMAP; if not, set `BLOCKED`, reason `DEPENDENCY_NOT_MET`, and stop. Do not plan or implement.
  Every reason you emit comes from the canonical block-reason list in `SKILL.md`; that list is
  closed, and this file does not restate it.

## Step 2: Task directory & status

The Orchestrator created `.agents/sdlc/tasks/<TASK-ID>/` and wrote the first `status.md` — the
handshake — before dispatching you. **Find it and update it in place**; you create neither. Finding
its first line already `IN_PROGRESS` is normal: it is the Orchestrator's handshake on the spec-less
path, or your own earlier write in this phase. It is not another agent's lock and not a dirty-tree
signal.

**If `status.md` does not exist**, the task was not dispatched by the Orchestrator — including when
a human invoked you directly. Report that and stop: write no `status.md`, create no directory. This
is not a block; you leave no artifact at all.

A `dispatched.md` beside it is the Orchestrator's in-flight marker and lock — **not yours**: never
read, write, or delete it.

Before updating `status.md`: if the task directory holds a file named exactly `review-round-N.md` —
no phase prefix (`spec-review-round-1.md` is phase-named and does not count) — stop and report it.
Such a file predates TASK-051, counts toward no phase, and the pipeline never renames it; a human
clears it by moving the bare files (or the whole pre-T1 directory) aside, e.g. to
`.agents/sdlc/archive/<TASK-ID>/`, before re-dispatch — name that action in your report.

```
IN_PROGRESS
phase: <SPEC | PLAN | CODE>
round: <the count of this phase's `<phase>-review-round-N.md` files, plus one — 1 in a fresh phase>
updated: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>
task: <TASK-ID>
```

When you block instead — Step 0's dirty tree, Step 1's unmet dependency, or any other stop this
protocol tells you to record — write the same five keys with `BLOCKED` on the first line and a
sixth `reason:` key, drawn from the canonical block-reason list in `SKILL.md`:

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

When addressing findings of any kind, first read **all** `<phase>-review-round-N.md` files for your
phase (`spec-`, `plan-`, or `code-`; files with another prefix are not yours) — the highest `N`
holds the current findings, the earlier rounds hold the context — plus `plan.md` (except in the SPEC
phase, where no plan exists yet). Every finding gets a fix or a written rebuttal; silence is not an
answer.

## Step 4: Checkpoint as you go

Your session can end without warning. An API session limit kills you mid-tool-call — no final
message, no summary, nothing written back. Everything held only in your context is gone. Only files
survive, so keep `progress.md` in the task directory current as you work.

**Read it first.** `progress.md` accumulates across the whole task, so every entry carries its
phase. Entries under a phase **earlier** than yours are history — useful background, nothing more.
Entries under **your own** phase mean a previous Worker in this phase was killed: those are the
only trustworthy account of what actually landed, so start from there instead of redoing finished
work, and re-verify anything in the tree they do not mention.

**Append an entry the moment a unit of work is genuinely finished** — a plan step complete, a
migration validated, a suite green. Not when you are about to start one. Lead every entry with its
phase:

```
- 2026-04-27T21:52:00Z — CODE step 3/9 done: added listing_comps migration; flywayValidate green.
- 2026-04-27T22:04:00Z — CODE step 4/9 done: rebuild() captures the instant before the index read.
- 2026-04-27T22:09:00Z — CODE: wrote wire/client-detail-with-comps.json. WRITTEN, UNVERIFIED — successor must re-capture it from a real run before touching production code.
```

**Timestamps.** Every timestamp you write under `.agents/sdlc/tasks/<TASK-ID>/` — in `status.md`, in
`progress.md`, and on any line you add on your own initiative — is the stdout of

```bash
date -u +%Y-%m-%dT%H:%M:%SZ
```

run as a tool call at the moment of each write — in the same step as the write, once per value
written — and pasted unedited: do not round it, adjust it, advance it, or reuse one from an earlier
entry or from earlier in this session. Never derive one from a value already on disk — `status.md`'s
`updated:` included. You do not have a reliable clock: a value produced any other way is a guess,
and a bare `date` emits the host's local zone wearing a `Z` where a reader expects UTC. Guessed
entries have been observed running non-monotonically and drifting tens of minutes, which makes this
file useless for the one job it has: telling a successor what actually landed, and in what order.

Append only, never rewrite. One line per entry: what completed, and the evidence it completed. A
file you created but have not verified is **not** a finished unit — if you record it at all, mark
it unverified in those words, because your successor will otherwise trust it and build on a guess.

This file exists for recovery. It is not for the Reviewer and does not replace `plan.md` or your
written responses to findings.

## Step 5: Update status — your LAST action

The Orchestrator reads `status.md` the moment your session ends; it is your completion signal.

```
AWAITING_REVIEW
phase: <SPEC, PLAN, or CODE>
round: <current round number>
updated: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>
task: <TASK-ID>
```

The round number is the count of existing `<phase>-review-round-N.md` files for **this phase**, plus
one — only this phase's prefix counts; same count and same stop as Step 2. First submission is round
1, after the first review round 2, and so on.

If you are ending in `BLOCKED` rather than `AWAITING_REVIEW`, use the `BLOCKED` template in Step 2 —
the same keys plus `reason:`, drawn from the canonical list in `SKILL.md`. Those two are the only
statuses a Worker session ends on; `IN_PROGRESS` from Step 2 is the only other one you ever write,
and each of the three has a template.

## What NOT to do

- **Don't commit.** Leave changes in the working tree for `git diff`.
- **Don't write any `ROADMAP.md` marker** — `roadmap-spec.md` says who does.
- **Don't start a new task** when you were asked to address findings.
- **Don't fix bugs you found in adjacent code.** Note them in `plan.md` under
  `## Observations for Future Tasks` and tell the user at the end of the session. Unauthorized
  changes fail reviews.
- **Don't write defensive code for impossible conditions.** If a value is guaranteed non-null,
  don't null-check it. Guarding against what the system's invariants forbid signals that you don't
  understand the invariants.
- **Don't leave dead or commented-out code.** If a redesign orphaned a helper, delete it. Git
  history already records what you considered.
- **Don't log credentials, tokens, or PII.** Logs get shipped elsewhere and code gets copied.
- **Don't sound confident about what you're unsure of.** Put it in `## Risks & Open Questions`
  instead. Being caught evasive is worse than being honestly uncertain.
- **Don't use imprecise numeric types for money.** If the project mandates `BigDecimal` (check the
  README/domain rules), floating point is a correctness bug, not a style choice.
