---
name: sdlc
description: Orchestrate autonomous development with separate Worker and Reviewer agent sessions coordinated through filesystem artifacts. Use whenever the user asks to implement, plan, or review a roadmap task, address review findings, run the SDLC pipeline, or do plan-then-review development. Trigger phrases that start an Orchestrator run, which locks the task and dispatches every subagent itself: "work on the next roadmap task", "review the current roadmap task", "run the pipeline", "implement from the roadmap", "autonomous development". Trigger phrases carried by a dispatched Worker or Reviewer, which always name the task the Orchestrator dispatched them on: "create a plan for task X", "address review findings". No phrase authorizes an agent to pick its own task. Also use when the user mentions ROADMAP.md, code review rounds, or plan-review cycles.
---

# SDLC Lifecycle

Separates **spec hardening**, **planning**, **implementation**, and **review** into distinct agent
sessions coordinated through files in `.agents/sdlc/tasks/<TASK-ID>/`. Up to three review gates:
when a **product spec** governs the task, the Reviewer first pokes holes in that spec (before any
planning) and the Worker closes them; then the Reviewer critiques the **plan** (before any code);
then the **code**. Each session starts fresh — the Reviewer never sees the Worker's reasoning, only
the artifacts and diffs, so the work must stand on its own.

Two roles, auto-detected from the prompt:

| Mode | Trigger | Protocol file to read |
|------|---------|-----------------------|
| **WORKER** | "implement task X", "create a plan for task X", "address (spec) review findings for task X" | `references/worker.md` |
| **REVIEWER** | "review the plan for task X", "review the code for task X" | `references/reviewer.md` |

Every phrase in those two rows names a task, because the task ID always comes from the dispatch
prompt: an agent dispatched into either role without one reports that and stops, and no agent picks
a task for itself.

**Routing precedence.** A prompt that states its own role decides the mode. Every subagent dispatch
names its role in its opening line, so a dispatched subagent never self-routes whatever phrases its
action carries. The trigger phrases above never decide the mode on their own — they say which
phrases belong to which role *once the role is known*. A prompt that states no role is a human at
the pipeline entry point and routes to the Orchestrator, whether it names a task ID (a bare "review
the plan for TASK-052" starts an Orchestrator run, which then dispatches the Reviewer properly) or
names none ("work on the next roadmap task"). Read your protocol file before doing anything else.

When the user asks to run the full pipeline ("run the pipeline", "implement TASK-003", "work on all
roadmap tasks", "work on the next roadmap task", "review the current roadmap task"), or hands this
session a task ID without naming a role, **this session is the Orchestrator** — follow the rest of
this file and delegate the Worker/Reviewer sessions as subagents.

## Artifact Protocol

Everything lives in `.agents/sdlc/tasks/<TASK-ID>/` (gitignored):

| File | Written by | Purpose |
|---|---|---|
| `status.md` | Orchestrator (creates the handshake), then Worker and Reviewer | The handshake. First line is the status keyword. |
| `plan.md` | Worker | The implementation plan; also holds the Worker's rebuttals. |
| `progress.md` | Worker | Append-only checkpoint log. Lets a Worker killed mid-flight be replaced without redoing — or blindly trusting — its partial work. |
| `changed-files.md` | Worker | The manifest: one row per path this task's Workers changed that still differs from `HEAD`, rewritten in full immediately before every final `status.md` write (`references/worker.md` Step 5). Read by the CODE Reviewer (the review scope), by the Orchestrator (the staging list, loop step 5) and by a Worker addressing CODE findings (its reviewed baseline). |
| `<phase>-review-round-N.md` | Reviewer | Findings, one file per round: `spec-review-round-N.md`, `plan-review-round-N.md`, `code-review-round-N.md`. The next Reviewer session reads its own phase's files — this is how it "remembers". A file named exactly `review-round-N.md` (no phase prefix) predates TASK-051 and counts toward no phase; `worker.md` Step 2 and `reviewer.md` Step 2 stop on one, and a human clears it by moving the bare files aside (`.agents/sdlc/archive/<TASK-ID>/`). |
| `dispatched.md` | **Orchestrator only** | The in-flight marker and delegation lock. Armed before every `Agent` call; given `agent_id:` — the handle that call returned, the only one held on the agent — the moment the call returns; given `messaged_at:` when the liveness ladder's rung 1 fires; deleted the moment that agent's completion notification arrives. Subagents never read or write it. |
| `orchestrator-notes.md` | **Orchestrator only** | Created at loop step 1 from the template there, with five fixed headings. Binding directives, carry-forwards, the handshake creation record, the `## Interruptions` section (the death-log and second-writer entries that authorize a successor against a partial tree) and the `## Log` — only what no other artifact holds. Workers read the `## Interruptions` section; no subagent writes the file. |
| `handoff.md` | Reviewer | The Reviewer's terminal artifact. On CODE approval: commit message, what changed, verification evidence. On `BLOCKED`: the unresolved decisions for the human. |

`status.md` format — the Orchestrator reads it after every subagent returns:

```
AWAITING_REVIEW
phase: PLAN
round: 1
updated: 2026-04-27T21:43:00Z
task: TASK-003
```

The five keys are the handshake. **You** write it before the task's first dispatch (loop step 1
below); each subagent updates it in place thereafter. **`status.md` carries no in-flight marker** —
that marker lives in `dispatched.md`, a file no subagent ever reads or writes.

**Timestamps.** Every timestamp you write under `.agents/sdlc/tasks/<TASK-ID>/` — in `status.md`, in
`dispatched.md`, `orchestrator-notes.md`, and on any line you add on your own initiative — is the
stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run as a tool call at the moment of each write — in the
same step as the write, once per value written — and pasted unedited: do not round it, adjust it,
advance it, or reuse one from an earlier entry or from earlier in this session.
Never derive one from a value already on disk — `status.md`'s `updated:` included. You do not have a
reliable clock: a value produced any other way is a guess, and a bare `date` emits the host's local
zone wearing a `Z` where a reader expects UTC.

**`round` is the *phase* round.** Round N of a phase is the round whose review is
`<phase>-review-round-N.md`: a Worker submitting `AWAITING_REVIEW` writes this phase's review-file
count plus one, the Reviewer writes the same number and then produces that file, the Orchestrator
writes `round: 1` in the handshake — the same count-plus-one value, since the phase it is about to
dispatch has no review files yet — and each phase starts at 1: CODE round 1 follows PLAN's last
round, whatever its number. If you inherit a `round:` that disagrees with the value derivable from
that phase's review filenames (count + 1 at `AWAITING_REVIEW` and at `IN_REVIEW`, count at
`NEEDS_FIXES`/`DONE`), correct it before dispatching — rewrite every key of the file, with
`updated:` the stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now — and record the correction as a
`## Log` line in `orchestrator-notes.md`. One inherited disagreement is evidence, not a value to
correct: `IN_REVIEW` with `round:` equal to the count and `<phase>-review-round-<round>.md` strictly
newer than `status.md` is a Reviewer that wrote its review and died before its verdict —
`references/reviewer.md` Step 2 replaces that review from exactly this state, and correcting the
round would destroy the witness. The miscount states — `AWAITING_REVIEW` at `round:` equal to the
count, and `IN_REVIEW` at `round:` equal to the count with the review file not the strictly newer
one — stay the corruption this sentence corrects.

`phase` tells the Reviewer **what** to review: `SPEC` (the governing spec under `spec/`, no plan or
code yet), `PLAN` (`plan.md`, no code yet), `CODE` (`git diff` against the approved plan).

| Status | Meaning | Who sets it |
|--------|---------|-------------|
| `IN_PROGRESS` | Task locked and about to be dispatched to a Worker, or a Worker planning/implementing | Worker, Orchestrator (handshake) |
| `AWAITING_REVIEW` | An artifact is ready for review: the Worker's output, or — at a Phase 0 handshake — the governing spec | Worker, Orchestrator (handshake) |
| `IN_REVIEW` | Reviewer is reviewing | Reviewer |
| `NEEDS_FIXES` | Reviewer found issues to address | Reviewer |
| `DONE` | Reviewer approved this phase | Reviewer |
| `BLOCKED` | Rounds exhausted, a precondition an agent refuses to start against, or an unresolvable issue | Worker, Reviewer, Orchestrator |

**Block reasons.** A `BLOCKED` first line always carries a `reason:` key, and this is the canonical
list every role draws it from — `references/worker.md` and `references/reviewer.md` refer here
rather than restating it. The list is **closed**: an agent that needs a reason it cannot find here
blocks with the nearest listed one and says so in its report.

| Reason | Used when |
|---|---|
| `DIRTY_WORKING_TREE` | The tree carries changes the agent's action does not explain, so finished work cannot be told from debris |
| `DEPENDENCY_NOT_MET` | A `Depends on:` / `Prerequisite:` task is not `[DONE]` |
| `MAX_ROUNDS_EXCEEDED` | The round equal to `MaxRounds` still has critical findings |
| `MISSING_REQUIREMENTS` | The task cannot proceed as specified — an architectural dead end or a gap no agent may close by deciding |
| `NEEDS_HUMAN_DECISION` | A product or intent call only the user can make |
| `SPEC_TOO_AMBIGUOUS` | `phase: SPEC` needs more than ~5 genuine product decisions — too vague to automate |
| `WORKER_DID_NOT_SIGNAL` | A dispatched Worker returned without leaving `AWAITING_REVIEW`, and wrote no reason of its own |
| `REVIEWER_DID_NOT_SIGNAL` | A dispatched Reviewer returned without a verdict status, and wrote no reason of its own |

## ROADMAP.md Format

```markdown
### [PENDING] TASK-001: Short title here
**Priority**: HIGH

Description of what needs to be done.
```

Markers the pipeline writes: `[PENDING]` → `[IN_PROGRESS]` → `[DONE]`. Anything else (e.g.
`[BLOCKED]`, `[SUPERSEDED]`) is outside the pipeline's vocabulary and is **skipped, never
implemented**. Who writes which marker, and the full format: `references/roadmap-spec.md`.

## Orchestration

### Setup: options from the user's prompt

| Option | Required | How to specify | Default |
|--------|----------|----------------|---------|
| `TaskFilter` | **Yes — ask if missing** | "run the pipeline for TASK-007, TASK-012" / "implement TASK-003" / "all pending tasks" | — |
| `MaxRounds` | No | "with up to 2 review rounds" | 4 |
| `ContinueOnBlocked` | No | "skip blocked tasks" | false (stop on first blocked task) |
| `CreatePR` | **Ask once at the start** | "open a PR for this" / "no PR, I'll push" | false (stop at the local commit; the user pushes) |

Resolve `CreatePR` **once, up front** and apply it to every task in the run — never re-ask
mid-pipeline.

`MaxRounds` reaches the Reviewer through one channel only: the `MaxRounds` line of the Reviewer
prompt template (below), filled in at every Reviewer dispatch, Phase 0 included.

### Setup: arm the watchdog

Once the options are resolved and before the first task, arm a self-nudge so a stalled run restarts
itself instead of waiting for a human. `CronCreate` and `CronDelete` may be deferred tools — load
them with `ToolSearch("select:CronCreate,CronDelete")` first if they are not already available.

```
CronCreate({
  cron: "*/17 * * * *",
  recurring: true,
  prompt: "SDLC watchdog for <TaskFilter>. Read dispatched.md and status.md in the directory of
           the task this session has locked, then the clock — nothing else before deciding.
           dispatched.md present: act on the rung the liveness ladder in the sdlc skill selects
           for its elapsed time; when it selects none, write nothing and say nothing.
           dispatched.md absent and the first line of status.md BLOCKED — the run is waiting on
           the user — or the run already ended, so this watchdog should already be deleted:
           write nothing and say nothing.
           dispatched.md absent otherwise: the run stalled — follow 'Resuming an interrupted run'
           in the sdlc skill and continue."
})
```

The prompt decides on disk, in three reads: `dispatched.md` present → the rung its elapsed time
selects, and no rung is the no-op; absent with `status.md` at `BLOCKED` → the no-op; absent
otherwise → the rebuild path of `### Resuming an interrupted run`. A **no-op** is: no file write, no
message to the user, and no tool call beyond reading `dispatched.md`, `status.md` and the clock.
"The task this session has locked" is the directory whose `ROADMAP.md` heading this session flipped
at loop step 1; a session that can no longer name it takes the rebuild path.

Why this works: cron jobs fire **only while the session is idle** — and `Agent` calls are
asynchronous, so the session is idle for the whole of a dispatch and every fire lands while a
subagent is outstanding (28 of 28 fires in the corpus; 5 of 5 in TASK-053). A fire is therefore
evidence of nothing by itself: the prompt decides from `dispatched.md`'s elapsed time and the disk,
never from the fact of a fire, and the liveness ladder below is what turns a fire into an action.
When a session limit or a crash ends the turn, the session goes idle, the next fire reads the disk
and acts by the recovery table. If the limit has not reset yet, that fire fails harmlessly and the
recurring job stays armed — the first fire after the reset picks the run back up. Fires are
dropped, not queued: a fire that cannot land (blackouts of 88 and 66 minutes have been measured)
is simply missing, which is why elapsed time is always computed from the clock and never counted
in ticks. An off-minute (`*/17`, not `*/15`) keeps it off the clustered :00 and :30 marks.

Two limits to state to the user when you arm it: the job lives only in this session's memory, so
quitting Claude Code loses it, and recurring jobs auto-expire after 7 days.

**`CronDelete` it when the run ends** — completed, blocked, or handed back. A watchdog left armed
after the pipeline finishes will keep waking an idle session for a week.

### Loop

For each task in `TaskFilter` (ROADMAP.md order when "all"):

**1 — Find and lock the task.** Read `ROADMAP.md` and find `### [PENDING] <TASK-ID>: ...`. If it is
not `[PENDING]`, skip it with a note. Create `.agents/sdlc/tasks/<TASK-ID>/` if missing — and if
`.gitignore` does not cover `.agents/sdlc/`, add the line and stage `.gitignore` in the lock commit
below — and create `orchestrator-notes.md` in it from this template, filling `## Binding
directives` from the resolved options — a file already there (a resumed run) is kept, never
overwritten. This is the one instruction in the pipeline that creates the file; no other role's
protocol does:

```
# Orchestrator notes — <TASK-ID>
This file holds only what no other artifact holds — directives, decisions, provenance. Never paraphrase a review, plan or progress file here.
## Binding directives
## Carry-forwards
## Handshake creation record
## Interruptions
## Log
```

These five are the file's only headings; add none — phases, post-condition checks, round
corrections, resumes and ladder lines are `## Log` lines, and the handshake creation record (below)
is written under `## Handshake creation record`. No placeholder line goes under any heading: an
empty `## Interruptions` section *is* "no interruption", which is what `references/worker.md`'s
"No entry, no revival" already assumes. `## Log` is the file's last section: every other note is
one line appended at the end of the file, the one place `cat >>` is correct; the `## Interruptions`
section has its own append discipline (`### Resuming an interrupted run`). Then mark the task's
`ROADMAP.md` heading `[IN_PROGRESS]` — the first of the marker transitions
`references/roadmap-spec.md` assigns to you.

**Commit that flip immediately, on its own, before dispatching anything** — and if you are working
in a separate worktree, merge it to the canonical branch too. The `[IN_PROGRESS]` marker is how
*other sessions* know not to pick the task up, and an uncommitted edit signals nothing to anyone:
they read the canonical branch, not your working tree. TASK-030 was run to completion in a
worktree with the flip left uncommitted and went straight `[PENDING]` → `[DONE]`; for two and a
half hours every other session saw it as free to take.

*What the lock commit stages.* First `git diff --cached --quiet` in the umbrella: a non-zero exit is
someone's staging, which `git commit` would carry — halt the lock as below, naming the output of
`git diff --cached --name-only`, and never reset the index. Then `ROADMAP.md` under the anchor
`<TASK-ID>:`, by a **two-case rule** decided by `grep -c -F '<TASK-ID>:'` in `HEAD` and in the working
tree. *Existing row* — 1 in each: the flip is staged by the region rule of loop step 5, exactly as an
approval commit stages an anchored row. *New row* — 0 in `HEAD` and 1 in the tree (an entry just added
and not yet committed): there is no `HEAD` region, so stage every hunk of `git diff -U0 -- ROADMAP.md`
that has **no removed lines** and whose added lines all lie inside the tree region **extended by one
line on each side** — the blank separator the new entry brings, which the diff aligns before the
heading when the entry is appended at end of file and after the closing `---` when it is inserted
between entries; step 5's idiom carries the `keep` and `outside` tests for this case. Any other count
fails the test. In both cases a hunk wholly outside the (extended) region is a sibling's and stays in
the tree; a hunk that is neither stageable nor wholly outside — a new entry inserted directly against
a sibling's flipped heading merges with the flip into one hunk carrying a removed line — halts the
lock: the task is not locked, no handshake is written, and you tell the user the path and the hunk's
`@@` range. The lock commit also stages, whole, the governing spec the entry's `Spec:` line names when
that file is untracked, so from the first dispatch neither of the task's inputs is dirty.

Committing it up front also removes the only routine reason your worktree would carry a dirty
`ROADMAP.md`, which is what otherwise blocks a fast-forward when siblings move the branch under
you. Never stash the lock to get a merge through — that deletes the signal for exactly as long as
the window is open.

**Then write the handshake — after that flip is committed, and before the task's first dispatch.**
You create `status.md`; no other role's protocol does. The task's first dispatch is Phase 0 when a
product spec governs the task and Phase 1 when none does; write the handshake for whichever of the
two comes first, with `phase` set to the phase you are about to dispatch and `round: 1`:

```
AWAITING_REVIEW
phase: SPEC
round: 1
updated: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>
task: <TASK-ID>
```

The first line is `AWAITING_REVIEW` when that first dispatch is a Reviewer (Phase 0, where the
artifact awaiting review is the governing spec) and `IN_PROGRESS` when it is a Worker (Phase 1, with
`phase: PLAN`). Then record the creation in `orchestrator-notes.md` — **the time you write this
record (stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now — a fresh read, not the handshake's
`updated:`), the phase you dispatched, and the first line you wrote** — so a later session can tell
a handshake you wrote from one a subagent left behind.

**2 — Phase 0: Spec review** *(only when a product spec governs the task — the prompt references a
`spec/spec-*.md` or the ROADMAP task links one; otherwise skip straight to Phase 1)*.

Harden the spec before anyone plans against it:

a. Delegate to a **Reviewer**, filling the template's `<phase>` with `SPEC` and its `<action>` with
   "Poke holes in the product spec for roadmap task <TASK-ID>". It hunts ambiguity, contradictions,
   missing requirements, and unverifiable acceptance criteria, then writes `spec-review-round-N.md`
   and a verdict.

b. Read `status.md` and branch as in the **round loop** below, except the Worker action is
   "Address spec review findings for roadmap task <TASK-ID>" (it edits the spec under `spec/`,
   leaving it unsubmitted) and step **c** runs first.

c. **Decision gate — the one place the human is consulted.** Read the latest
   `spec-review-round-N.md` for an `## Open Decisions` section: product/intent calls only the user
   can make (the Reviewer triages these away from gaps the Worker can close itself, capped at ~5 —
   more than that means **blocked**, reason `SPEC_TOO_AMBIGUOUS`).
   - No `## Open Decisions` section, or empty → skip to the Worker delegation; don't interrupt.
   - Otherwise → present them **in a single batch** with `AskUserQuestion`, one question per
     decision, each with the Reviewer's options and its **recommended default first, marked
     "(Recommended)"**, so defaults can be confirmed in seconds. Write each answer into the
     `Resolution` column of that row; the Worker reads them back.

   This is the **only** human checkpoint — the rest of the pipeline runs autonomously.

   Each phase's rounds are counted independently (`<phase>-review-round-N.md`); none consumes
   another's budget.

**3 — Phase 1: Plan.** Delegate to a **Worker** (action: "Create a plan for roadmap task
<TASK-ID>"), then run the round loop.

**4 — Phase 2: Code.** Same shape. Initial Worker action: "Implement the approved plan for roadmap
task <TASK-ID>". Documentation is the Worker's job, not yours: it updates the affected docs as part
of this phase and the Reviewer reviews them with the code. **Never read the diff or edit docs
yourself** — that is what keeps your context flat across many tasks in a row.

**Arming a delegation.** Before *every* `Agent` call — Worker or Reviewer, every phase, including
re-dispatches — write `dispatched.md`:

```
role: WORKER
action: Implement the approved plan for roadmap task TASK-003
phase: CODE
round: 1
dispatched_at: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>
agent_id: <the id the Agent tool returned>
```

The file's lifecycle, in order. The first five keys are written before the `Agent` call;
`agent_id:` is appended from the call's return value the moment it returns, in the same step —
subagents are dispatched unnamed, so that id is the only handle you hold on the agent, and
`SendMessage` and `TaskStop` both take it (deferred tools: load them with
`ToolSearch("select:SendMessage,TaskStop")`, as for the cron tools). A `dispatched.md` with no
`agent_id:` line — a crash inside that window, or a file left by a session running an earlier
version of this protocol — is the invalid-handle witness: no send is attempted, and it takes the
death path of the recovery table's fresh-session row. At rung 1 of the liveness ladder, after the
send has returned, record one more line:
``messaged_at: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>``. It is a
single key: a send that returns on a file already carrying one rewrites that line, and the file
never holds two. `round:` at arming is the phase round — this phase's review-file count plus one at
every arming from the round loop, and on a re-dispatch the round the death-log entry quotes: the
same number, except when the dead Reviewer had already written file N (the replace state of
`references/reviewer.md` Step 2), where it is N, the count; both are "the round whose review is
file N".

Delete it the moment that agent's completion notification arrives. Two rules follow from it, and
they are what make an interrupted run recoverable:

- **`dispatched.md` is a lock.** Never start a second Worker or Reviewer for a task while it
  exists. If you believe the running one is dead, you must still resolve the lock deliberately
  (below) rather than dispatching alongside it. Two agents editing one tree is the worst outcome
  this skill can produce — worse than a stalled run — because neither one's work can afterwards be
  trusted or cleanly separated.
- **Never infer liveness from silence.** `progress.md` is milestone-based by design
  (`references/worker.md` Step 4: append when a unit of work is *finished*, never when starting
  one), so a Worker in a single long implementation step legitimately writes nothing for an hour or
  more. Silence is not evidence of death — it is what triggers a message. A message is not an
  inference: the liveness ladder below asks the agent, the stop follows a delivered message and
  never silence alone, and only a stop or an invalid handle ever ends a dispatch.

**How you actually learn an agent stopped: the harness tells you — and the result text, never the
status field, says what happened.** `Agent` calls in this harness are asynchronous and emit a
task-notification when the agent stops. Read the notification by its signature:

| Notification | What it is |
|---|---|
| `killed` | Produced only by `TaskStop`: the completion of the stop that issued it, never a verdict on the agent |
| `completed` or `failed` whose result text contains `Agent terminated early due to an API error` | A quota or session-limit kill. The agent is **resumable**: its transcript survives, and a `SendMessage` to its id resumes it from that transcript with full context. The identical failure reports `completed` on one path and `failed` on the other, so the **text** is the discriminator |
| `completed` or `failed` without that text | A normal completion: the agent finished, and the round loop reads what it wrote to `status.md` |
| nothing | The agent is running, or the process that would tell you is gone. The liveness ladder acts on elapsed time; the recovery table says which of the two you are in |

That notification is authoritative — wait for it, and act on it by the recovery table in
`### Resuming an interrupted run`, which is keyed on exactly this observation. Do not poll files,
and do not reason about `git status` mtimes to decide whether something is still alive.

**The liveness ladder.** Elapsed time is a read of the clock taken now, by the command the
Timestamps paragraph names, minus the recorded field — never a count of watchdog fires, because
fires are dropped, not queued. Two rungs, in order, never skipped, each acting on `agent_id`:

- **Rung 1** — no notification has arrived, `dispatched.md` has no `messaged_at:`, and 35 minutes or
  more have elapsed since `dispatched_at:` → `SendMessage(agent_id)` carrying the liveness message
  below. *Send, then record:* when the result has returned, record `messaged_at:` (above) and write
  the ladder line (below). A send that fails — your own limit, a tool error — leaves no
  `messaged_at:`, and the next fire sends again, however many fires preceded it; a crash between
  the send and the record costs one duplicate message, which the message itself makes harmless.
  The other order would cost rung 2 stopping an agent that was never messaged.
- **Rung 2** — no notification has arrived and 35 minutes or more have elapsed since `messaged_at:`
  → `TaskStop(agent_id)`. Its `killed` is the completion of this stop: write the death-log entry,
  delete `dispatched.md`, re-dispatch the same action (both defined in `### Resuming an
  interrupted run`).

Below rung 1's threshold a fire is a no-op, as the watchdog prompt defines the word. 35 minutes is
just over two watchdog periods, so a healthy agent is never messaged before a fire has had the
chance to land in silence, and a fire arriving after a blackout still takes rung 1, not rung 2; a
stop comes no earlier than 70 minutes after dispatch, one grace period per rung. The recovery
table's API-error row and fresh-session row take rung 1 on an observation instead of on elapsed
time; rung 2 then runs from their `messaged_at:`. A `SendMessage` or `TaskStop` result reporting
no such agent is the process-death witness — an invalid handle — and routes to the fresh-session
row's death path; that witness needs no pid bookkeeping (`owner_pid` or the like), and none is
kept. The surviving rule: **silence never triggers re-dispatch; silence triggers a message,
silence after a delivered message triggers the stop, and only a stop or an invalid handle triggers
re-dispatch.**

*The liveness message.* Every `SendMessage` the ladder or the fresh-session row issues carries this
text, its slots filled from `dispatched.md`:

> "SDLC liveness check from your Orchestrator. Your dispatch: `<action>`, phase `<phase>`, round `<round>`.
> If you have already written `status.md` as the last action of that dispatch, end your turn now without writing anything.
> Otherwise continue the dispatch from where your transcript ends — re-read any file you were
> writing when it ended before writing to it again — and finish by writing `status.md` as your
> last action. Do not reply to this message."

Each clause has a receiver: an agent mid-step continues its step, nothing being asked of it; an
agent resumed from its transcript continues its dispatch with the message as its next input; an
agent that had already finished when its notification was lost — the fresh-session row's commonest
case — ends its turn without a second `status.md` write and without a second review file, so the
arithmetic `references/reviewer.md` Step 2 rests on is not disturbed. It asks for no reply and says
so: nothing an agent could send back changes what the ladder does next — a completion notification
is the only signal you act on.

*The ladder line.* The `SendMessage` result is an observation, recorded as one line at the end of
`## Log` in `orchestrator-notes.md`, and it does not move rung 2. A result reporting the agent had
no active task and was resumed from its transcript is recorded as a *resume*, in that word — never
"still running", never "continued running", because the process is gone and the transcript is
replayed into a fresh one; a result reporting delivery to a running agent is recorded as
*delivered*: evidence that the harness holds an active task under that handle, not that the agent
is making progress. The line is

``- <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited> ladder rung 1 for <agent_id>: resumed from transcript``

with `delivered to a running agent` in place of `resumed from transcript` for the other outcome.
Neither outcome is a `## Interruptions` entry — nothing changes hands, so no successor is
authorized — and neither re-bases rung 2: an agent silent for 35 minutes after a delivered message
is stopped by design, because a delivered result cannot tell an agent inside a long unit of work
from one wedged in a tool call, and re-basing on delivery would message a wedged agent every 35
minutes for ever. The cost of a wrong stop is bounded by `progress.md`, which `references/worker.md`
Step 4 keeps for exactly this successor. The phrase `ladder rung 1 for` is reserved for this line;
no other line — in any template here or in the notes file — contains it.

**Model inheritance.** When spawning Worker or Reviewer agents via the `Agent` tool, pass the
current session's model via the `model` parameter. This ensures all agents in the SDLC pipeline —
orchestrator, Worker, and Reviewer — run on the same model tier. If the orchestrator is Fable 5,
workers and reviewers will be Fable 5. If Opus 5, they will be Opus 5, and so on.

**Round loop (each phase).** Only a normal completion enters it: a notification that is neither
`killed` nor carries the API-error text, as the recovery table in `### Resuming an interrupted
run` classifies it. After such a completion, read `status.md`:
- Worker returned `BLOCKED` → **blocked**, reason from `status.md`.
- Worker returned anything else that is not `AWAITING_REVIEW` → **blocked**, reason
  `WORKER_DID_NOT_SIGNAL`.
- Delegate to a **Reviewer**, filling the template's `<phase>` with the phase being reviewed — the
  one in `status.md`, which the Worker set when it submitted — and its `<action>` with the review
  action for that phase. Then read `status.md` again:
  - `DONE` → phase approved; advance. At `CODE`, first check the task's `ROADMAP.md` heading: if it
    is already `[DONE]`, the run has ended and you are a watchdog fire on a finished run —
    `CronDelete` the watchdog and stop.
  - `NEEDS_FIXES`, round < `MaxRounds` → delegate to Worker ("Address review findings for roadmap
    task <TASK-ID>"), verify `AWAITING_REVIEW` (its `round` is count + 1 by the definition above),
    re-review.
  - `NEEDS_FIXES`, round == `MaxRounds` → **blocked**, reason `MAX_ROUNDS_EXCEEDED`.
  - `BLOCKED` → **blocked**, reason from `status.md`.
  - Anything else, or unchanged → **blocked**, reason `REVIEWER_DID_NOT_SIGNAL`.

**5 — Commit.** The Reviewer runs `/verify` before approving, so `DONE` already means the change was
exercised against its real runtime surface — and the code is frozen between approval and here, so
do **not** re-run it. Instead confirm `handoff.md` has a `## Verification` section recording a green
`/verify`. If that evidence is missing, the approval is incomplete: do not commit — report it and
re-delegate the CODE review. (If the Reviewer reports it could not write `handoff.md`, transcribe
the content it returned into `handoff.md` yourself, then continue.)

Take the commit message verbatim from the `## Commit Message` section. **Stage explicit paths —
never `git add -A`.** Concurrent sessions share this checkout, so `-A` can commit another task's
uncommitted work as part of yours, which is both wrong and hard to unpick afterwards. Stage exactly
the path rows of `changed-files.md` — the manifest the Worker wrote (`references/worker.md` Step 5),
never the plan's `## Impact Map` — repository by repository, one approval commit in each repository
the rows name:

```
git -C <repo> add <path> <path> …
git -C <repo> commit -m "<message>"
```

**The region rule** — defined here, cited from `references/worker.md` and `references/reviewer.md`.
A path row whose note ends `(anchor: <text>)` claims a **shared file** — one other sessions may hold
uncommitted edits in at the same time, `ROADMAP.md` first among them, whose rows are read under the
anchor `<TASK-ID>:` whether or not they carry one. The anchor occurs in exactly one line of the file
in `HEAD` and in the working tree (`grep -c -F` = 1 in each; any other count halts, below). *The
task's region* starts at that line and ends before the next line whose first whitespace-delimited
token equals the anchor line's — or, when that token is a heading marker, is a heading marker of the
same or fewer `#` — else at end of file; compute it once in `HEAD` (`hl`…`hh`) and once in the tree
(`tl`…`th`). A hunk `@@ -r,n +a,m @@` of `git -C <repo> diff -U0 -- <path>` — an omitted count is 1:
`@@ -5 +5 @@` is r=5, n=1, a=5, m=1; `@@ -19,0 +20,5 @@` is n=0, m=5 — is **inside** when (n = 0 or
r…r+n−1 lies within `hl`…`hh`) and (m = 0 or a…a+m−1 lies within `tl`…`th`); **outside** when (n = 0
or r+n−1 < hl or r > hh) and (m = 0 or a+m−1 < tl or a > th); **straddling** otherwise. The arithmetic
is on the `@@` line alone — no hunk body is ever read. An inside hunk is this task's and is staged; an
outside hunk is a sibling's — its uncommitted flip on another entry is the case this rule exists for —
and stays in the tree, unstaged, as the sweep reported it, the anchored row still delivered in full
because it claims the region and nothing else; a straddle — two edits on adjacent lines, the only way
a zero-context diff merges them — cannot be split mechanically and halts. One idiom does the
selection, with the four bounds filled in:

```
git -C <repo> diff -U0 -- <path> | awk -v hl=… -v hh=… -v tl=… -v th=… '
  /^@@/ { h=1; split($2,R,","); split($3,A,","); r=substr(R[1],2)+0; n=(2 in R)?R[2]+0:1;
          a=substr(A[1],2)+0; m=(2 in A)?A[2]+0:1;
          keep = ((n==0)||(r>=hl && r+n-1<=hh)) && ((m==0)||(a>=tl && a+m-1<=th));
          if (keep) printf "@@ -%d,%d +%d,%d @@\n", r, n, a-d, m; else d+=m-n; next }
  !h || keep' | git -C <repo> apply --cached --unidiff-zero
```

The `diff --git`/`index`/`---`/`+++` header passes through, each kept hunk's body follows a header
the awk prints itself, and `apply --cached --unidiff-zero` accepts the result. Two lines are
load-bearing. The four `+0`: `substr()` returns a string and awk compares a string against a number
lexically, so without them `r>=hl` reads `"932" >= "1582"` as true and a sibling's hunk at a line
with fewer digits than the region's first is staged as the task's. The `d` line: `git apply` places
every hunk by its postimage start `+a`, which in the full diff counts the lines of every earlier hunk,
dropped siblings included — so `d` accumulates Σ(m − n) over the dropped hunks, each kept header is
printed with `a-d`, and `next` keeps the original `@@` line from the body rule; without it a
sibling's `+3` above the region lands every kept hunk three lines late, with exit 0. The same parse
classifies: print `inside` for `keep`, `outside` for the outside test above, `straddle` otherwise.
The lock's new-row case (step 1) is the same parse with `keep = (n==0) && (a>=tl-1 && a+m-1<=th+1)`
and, there being no `HEAD` region, `outside` in tree numbering only:
`(m==0 || a+m-1 < tl-1 || a > th+1)`; a hunk that is neither halts the lock. Hunk-splitting is the
shared-checkout fallback — a dedicated worktree, where no sibling's hunk sits beside yours, removes
the need for it.

The procedure. (1) Read `changed-files.md`: path rows only — a not-delivered row is accounting, never
staged — grouped by `<repo>`; a `ROADMAP.md` row is read under `<TASK-ID>:` whether or not it carries
an anchor; one row per path — a second anchored row for a path already rowed halts like a failed
anchor, since the first row's hunks in the index would shift the second's numbering. (2) **For every
repository that will receive an approval commit in step (3) — each named by a path row, and the
umbrella whenever any submodule is — before any commit:** first `grep -F 'approval commit <repo> '`
the notes' `## Log` — a fixed string, since an identifier can carry a regex metacharacter — and a hit
is a rebuilt session's earlier commit there: that repository is done, its rows already at `HEAD`; skip
it here and in step (3), never make a second. Then `git -C <repo> diff --cached --quiet`; a non-zero
exit is someone's staging, which `git commit` would carry into the approval commit — halt, naming the
repository and the output of `git -C <repo> diff --cached --name-only`, and never reset the index.
Then, for each anchored row, confirm the anchor count (1 in `HEAD`, 1 in the tree), compute both
regions, classify every hunk and count the inside ones. Any straddle, failed anchor count, non-empty
index, second row for a path, or anchored row with **zero** inside hunks — the row claims a change the
region does not hold, and a header-only patch makes `git apply` exit 128 — means no approval commit in
any repository: set `BLOCKED`, reason `DIRTY_WORKING_TREE`, naming the repository, the path and the
hunk's `@@` range (or "no hunk inside the region"), and stop. Selection for every repository first;
commits only after. (3) Commit in order — a repository after every repository whose identifier lies
under its path, so submodules before the umbrella — skipping the repositories step (2) found already
committed. Stage each unanchored row whole (`git -C <repo> add -- <path>`, deletions included), pipe
each anchored row through the idiom, and in the umbrella
`git add -- <submodule identifier>` for every submodule that received an approval commit in this step
— the gitlink, by this rule alone and never from a row; an umbrella with no rows still commits when a
submodule did, carrying the gitlink alone. Commit, then append to `## Log` one line containing
`approval commit <repo> <sha>`, `<sha>` the output of `git -C <repo> rev-parse HEAD`. (4) The `[DONE]`
flip, below. (5) Copy the sweep's reported list — the `unaccounted:` line of `handoff.md`
`## Review Notes` — into one `## Log` line; those paths stay in the tree, uncommitted.

Then mark the ROADMAP heading `[DONE]` — your transition per `references/roadmap-spec.md` — always
as a **follow-up** commit, never an amend, staged by the region rule under `<TASK-ID>:` (the
existing-row case), so the approval commit's path set stays the manifest's and nothing else. A
straddle here, with the approval commits already made, leaves the flip unstaged and the heading
`[IN_PROGRESS]`: report it to the user with the `@@` range; it does not block the run.

**6 — Integrate.** Commit on the project's **canonical branch** — never invent a per-task
`feature/<task>` or `sdlc/<TASK-ID>` branch. If that canonical branch is `master` (a solo project
where the PR flow is retired), committing there is correct; what is never automatic is the **push**.
Act on the `CreatePR` decision resolved at the start (do not re-ask):
- **false (default)** → stop at the local commit and report. The user reviews and pushes.
- **true** → push the branch and open a PR targeting the integration branch, building the body from
  `handoff.md` (`## What Changed`, `## Review Notes`). If a PR already exists, push to it instead of
  opening a duplicate. Report the URL.

**7 — Disarm.** When the last task in `TaskFilter` is done, `CronDelete` the watchdog before you
report.

**Blocked outcome (any step).** Set `status.md` to `BLOCKED` — rewriting every key of the `BLOCKED`
template, with `updated:` the stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now — **propagating the
subagent's own `reason:` whenever it wrote one** — never overwrite a reason already present with one
of your own, they mean different things. Mint a reason yourself, from the canonical list above, only
when the subagent left none at all — `MAX_ROUNDS_EXCEEDED` and `SPEC_TOO_AMBIGUOUS` are yours to
judge, and `WORKER_DID_NOT_SIGNAL` / `REVIEWER_DID_NOT_SIGNAL` exist for a subagent that wrote none.
Then revert the ROADMAP heading to `[PENDING]` (per `references/roadmap-spec.md`; block details
live in `status.md`) and continue to the next task if `ContinueOnBlocked` is true — otherwise
`CronDelete` the watchdog, stop, and report which task is blocked and why. The same
applies at the Phase 0 decision gate: if you are stopping to wait on the user, disarm first — the
watchdog exists to restart stalled *work*, not to nag someone who owes you an answer.

### Resuming an interrupted run

A run can stop dead at any point. The most common cause is an API session limit, and it does **not**
just kill the subagent — the error comes back as that subagent's tool result and then your own next
request fails too, ending the turn. The session sits idle until something restarts it. Crashes,
upgrades and machine restarts do the same thing.

So whenever you wake up on a task that already has a `.agents/sdlc/tasks/<TASK-ID>/` directory —
whether from the watchdog, a user's "continue", or a fresh session — **do not assume your context
reflects reality, and do not assume you dispatched what you think you dispatched.** Rebuild from
disk, in this order:

1. **`orchestrator-notes.md`** — binding user directives, the authorized round budget, and the
   `## Interruptions` section. Read it first; it is the only place earlier sessions' decisions
   survive.
2. **`dispatched.md`** — present or absent; then **`status.md`** for the phase and round.
3. **`git status --porcelain`** in the umbrella and in each repo the plan's `## Impact Map` or the
   manifest names —
   the repos your dead subagent could have touched. Changes elsewhere are a concurrent session's,
   not your casualty's; do not attribute them to it and do not act on them.

Then classify — the same table whether you are the session that dispatched or a fresh one, whether
the observation arrived as a notification or was rebuilt from disk — on one key: the notification
kind and its result **text**; whether this session is the one that armed `dispatched.md`; and the
disk state. Every notification or tool result is first matched by its `agent_id` against
`dispatched.md` and against the `agent_id` each death-log entry in `## Interruptions` quotes; one
from an id that neither names is one `## Log` line and nothing else, whatever its kind — it is not
this task's dispatch. Rows are tried top to bottom, and the first whose observation matches
applies. The order is load-bearing twice. `killed` is row 1, above the identity row, because a
`killed` is always the completion of a stop, and the stop that completes a second-writer step
arrives from the written-off agent's id — exactly the id row 2 matches — so any lower position
would re-classify that `killed` as "an agent you wrote off is alive" and order a second stop, this
time against the kept agent. The identity row is row 2, above the API-error row, because a
written-off agent that reports the API-error text is still a second writer: the liveness message
would resume it beside the kept agent.

| # | What you observe | What it means | What to do |
|---|---|---|---|
| 1 | A `killed` notification | The completion of the stop that issued it. Never a verdict on the agent. Which stop is read from the id: from an `agent_id` a death-log entry quotes and `dispatched.md` does not name, it is the second-writer stop of the written-off agent; from the `agent_id` `dispatched.md` names, it is the second-writer stop of the named agent when this session issued that stop at row 2, else rung 2's stop — and a `killed` this session did not issue (a human stopped the agent) is rung 2's stop. A `killed` lands only in the session holding the handle, so "which stop" is what this session issued moments before | Second-writer stop: write the second-writer entry and put `dispatched.md` in the post-state (below); stop nothing further. Rung 2's stop: write the death-log entry, delete `dispatched.md`, re-dispatch the same action |
| 2 | A `completed` or `failed` notification, or a `SendMessage` result reporting delivery or resume — never a `killed`, and never the result of the stop or message this step itself just issued — from an `agent_id` that `dispatched.md` does not name and that a death-log entry quotes | An agent you wrote off is alive: two writers on one tree | `TaskStop` one of them at once — which one, below; its `killed` is row 1's second-writer branch. If the surfacing observation was the *kept* agent's completion notification, classify it by this table at once; the stopped agent's own notification needs nothing further |
| 3 | A `completed` or `failed` notification whose result text contains `Agent terminated early due to an API error` | A quota or session-limit kill: the agent is resumable from its transcript. The text, never the status field, is the discriminator — the identical failure reports `completed` on one path and `failed` on the other | Rung 1 on the observation: `SendMessage(agent_id)` with the liveness message, before anything destructive. `dispatched.md` stays — the dispatch is still outstanding — and, after the send has returned, records `messaged_at:`; the resumed agent's eventual notification is classified by this table |
| 4 | No notification, `dispatched.md` present, and this session armed it | You have not received its completion notification; the liveness ladder decides whether to ask | The ladder, on elapsed time from the field it names. Never dispatch alongside it: message, and failing that, stop |
| 5 | `dispatched.md` present, and this session did not arm it (a fresh session — the run died with its Orchestrator) | The subagent is alive under a harness that outlived the session, or it died with the process; the handle decides, before the tree is touched | `SendMessage(agent_id)` with the liveness message. A result that resumes or delivers: wait as for any outstanding dispatch, with the ladder measured from the `messaged_at:` recorded after that send. A result reporting no such agent — or a file with no `agent_id:` — is the process-death witness, and only then: assess the tree (below), write the death-log entry, delete `dispatched.md`, re-dispatch the same action |
| 6 | No `dispatched.md`, and **none** of `progress.md`, `changed-files.md`, `plan.md`, `<phase>-review-round-N.md`, `handoff.md` exists | You wrote the handshake but the task's first dispatch was never made — no subagent has run | Make that first dispatch, with the role and phase the handshake names. It spends no round |
| 7 | No `dispatched.md`, and **any** of those artifacts exists | A subagent has run and finished | Continue the round loop from `status.md` |

Every notification that is neither `killed` nor carries the API-error text is a normal completion
and goes to the round loop, so `WORKER_DID_NOT_SIGNAL` and `REVIEWER_DID_NOT_SIGNAL` keep exactly
the meaning their `Used when` text states — a subagent that *finished* without signalling — and no
death reaches them; a `failed` without the text is a finished agent that did not signal, by design.
Rows 6 and 7 are discriminated by a single witness — whether any artifact the Artifact Protocol
table assigns exclusively to a subagent exists — because nothing in this protocol durably records
a dispatch once it has completed: `dispatched.md` is deleted on completion, and the handshake
record in `orchestrator-notes.md` covers the creation, not each dispatch. Row 5 is the whole of
what this skill owns of a dead Orchestrator: it cannot revive a dead process, and who starts the
fresh session is `docs/AUTONOMOUS_RUNS.md`'s question, not this protocol's.

**Assessing the tree after a death.** You cannot tell finished work from abandoned work by looking
at it. `progress.md` is the successor's only trustworthy record of what actually landed. Anything
the tree contains that `progress.md` does not account for has **unknown provenance** — a file may
be a real artifact or a half-written guess. Say so explicitly — in the death-log entry's *re-verify*
field, and in a `## Log` line in `orchestrator-notes.md` when it needs more words than the entry
holds — and name what the successor must re-do or re-verify, rather than letting the next Worker
inherit a file it will assume is good.

**Write the entry** under `## Interruptions` in `orchestrator-notes.md` before re-dispatching.
Every entry under that heading — a death-log entry or a second-writer entry — opens with `- `
followed by ``<stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>``, the time you
write it; then its kind and fields. In the block below, `<opener>` stands for that marker-plus-placeholder — a template by reference, not a field:

```
- <opener> death — dispatch: role `<role>`, action `<action>`, phase `<phase>`, round `<round>`, agent_id `<agent_id>`, dispatched_at `<dispatched_at>`[, messaged_at `<messaged_at>`] (quoted from dispatched.md before deleting it); left behind: <files, from progress.md and the tree and `changed-files.md`>; re-verify: <what the successor must not trust>
- <opener> second writer — stopped `<agent_id>` (touched: <files>); kept `<agent_id>` (touched: <files>)
```

The death-log entry's `dispatch:` fields are quotations of what `dispatched.md` recorded — every
field of the file it closes, `messaged_at` only when the file carried one — copied verbatim before
the file is deleted, because the entry is the only place the dispatch survives; they are recorded
facts, not clock reads, and the quoted `phase` and `round` are the phase *and the round* it died
in. `left behind` and `re-verify` belong to the death-log entry alone; the second-writer entry
carries the two ids and the files each had touched. **Append discipline:** insert the entry
immediately before the next `## ` line after `## Interruptions`, or at end of file when no `## `
line follows — never by `cat >>`, and never by re-emitting the heading. **Reader's rule,** once:
the entries are the lines between `## Interruptions` and the next `## ` heading (or end of file);
`references/worker.md` Step 0 reads the quoted `phase` there. Then delete `dispatched.md` and
delegate again, arming a fresh one for the new dispatch.

**If you are wrong about the death, the entry is what saves you.** An agent you wrote off can still
surface alive — it may simply have been inside one long, silent unit of work — and the moment it
does you have two writers on one tree: row 2 of the table, which stops *one* of them immediately.
The death-log entry carries the `agent_id` for exactly this: it is how a notification from a
written-off agent is recognized. On the stop's `killed`, record in `## Interruptions`,
as an entry in the format above, which one you stopped, which one you kept, and which files each
had touched.
*Which one to keep:* the agent whose handle this session holds — one it dispatched or resumed. An
agent it can neither message nor stop is one no rung can recover and whose notification will never
arrive, so keeping it re-enters the death path and dispatches a third agent beside it. When both
handles are held, keep whichever agent's context matches the tree as it now stands. *Post-state:*
after the stop, rewrite `dispatched.md`, in both branches, to exactly the kept agent's dispatch —
its `role`, `action`, `phase`, `round`, `agent_id` and `dispatched_at:`, quoted from the death-log
entry that wrote it off when the kept agent is the written-off one, and from the file's own lines
when the kept agent is the one the file already names — never carrying `messaged_at:`, so the
ladder starts again at rung 1 for the kept agent. A stopped agent's id never remains in the file: a
send to a stopped agent resumes it from its transcript, and there are two writers again. For a
kept written-off agent the copied `dispatched_at:` is long past 35 minutes, so rung 1 fires at the
next watchdog tick — harmless, since the message asks a finished agent to end its turn without
writing, and bounded by rung 2.

The death-log entry is not bookkeeping. It is the replacement Worker's **authorization** to start
against a dirty tree, and it must name the phase — the quoted `phase` — because a Worker with a
partial tree and no such entry is required to block with `DIRTY_WORKING_TREE`. Skip it and the
pipeline stops dead; write it loosely — "some work was in progress" — and the Worker inherits a
tree it cannot reason about.

**A subagent that died spends no round.** It produced no review and no submission; the round it was
dispatched for is still unspent, so never roll the round counter forward for it. The test: the
successor — re-dispatch or resume — carries the same `round:` as the dead dispatch's
`dispatched.md`, and when that successor returns, `status.md`'s `round:` equals that number and
this phase's `<phase>-review-round-N.md` count is no greater than it.

*Re-dispatch the same action* means: fill the same subagent template — Worker or Reviewer, below —
verbatim from the `role`, `action`, `phase` and `round` the death-log entry quotes, with `MaxRounds`
from the notes' `## Binding directives` as at every Reviewer dispatch, and arm a fresh
`dispatched.md` carrying the quoted `round` — unless `status.md` already carries that dispatch's
own completion write: a first line the round loop acts on for that role (a Worker's
`AWAITING_REVIEW` or `BLOCKED`; a Reviewer's `NEEDS_FIXES`, `DONE` or `BLOCKED`) with `round:`
equal to the quoted round. Then the agent finished before it was written off: say so in the
death-log entry's `left behind`, delete `dispatched.md`, and the round loop continues from
`status.md`, as row 7 provides. A Reviewer re-dispatched by this rule finds `status.md` at
`AWAITING_REVIEW` or at the `IN_REVIEW` its predecessor wrote, and `references/reviewer.md` Step 2
says what it does with each. A replacement Reviewer that itself dies between its Step 2 and Step 4
leaves the state the next replacement reports and stops on, so a double death blocks the run with
`REVIEWER_DID_NOT_SIGNAL` — two death-log entries for one round tell the human which history it
was.

### Subagent prompt templates

Use verbatim, filling every slot the template carries: `<TASK-ID>` and `<action>` for the Worker;
`<TASK-ID>`, `<phase>`, `<action>` and the run's `MaxRounds` for the Reviewer. Subagent calls are
**asynchronous**: the `Agent` tool returns immediately and a task-notification arrives when the
agent completes or is killed. Wait for that notification — never poll the filesystem to guess at
its state. The death path's re-dispatch fills these same templates; there is no separate
replacement slot.

**Worker:**
> "You are the Worker in the SDLC lifecycle for this project. Read
> `.agents/skills/sdlc/references/worker.md` for your full protocol. Your task: `<action>` — one of:
> 'Address spec review findings for roadmap task <TASK-ID>' | 'Create a plan for roadmap task
> <TASK-ID>' | 'Implement the approved plan for roadmap task <TASK-ID>' | 'Address review findings
> for roadmap task <TASK-ID>'. Artifacts are in `.agents/sdlc/tasks/<TASK-ID>/`."

**Reviewer:**
> "You are the Reviewer in the SDLC lifecycle for this project. Read
> `.agents/skills/sdlc/references/reviewer.md` for your full protocol. Review roadmap task
> <TASK-ID> at `phase: <phase>` — `SPEC` (the governing spec under `spec/`), `PLAN` (`plan.md`) or
> `CODE` (`git diff`). Your action: `<action>` — one of: 'Poke holes in the product spec for roadmap
> task <TASK-ID>' | 'Review the plan for roadmap task <TASK-ID>' | 'Review the code for roadmap task
> <TASK-ID>'. Artifacts are in `.agents/sdlc/tasks/<TASK-ID>/`. `MaxRounds` for this run is <N>. The
> phase in this prompt governs: if `status.md` names a different one, report the mismatch and stop
> without reviewing. `status.md` should say `AWAITING_REVIEW`, or `IN_REVIEW` left by a dead
> predecessor in one of the two states `reviewer.md` Step 2 admits — if it says anything else,
> report this and stop without writing a review."

## Critical Rules

1. **Never skip the plan.** However simple the task looks, `plan.md` is written and reviewed before
   any code.
2. **`status.md` is the handshake.** In a Worker or Reviewer session, always update it as the LAST
   action — updating it early or skipping it breaks the pipeline. The one exception is the
   Orchestrator's own handshake write, which happens mid-loop, before the task's first dispatch.
3. **Clean git state.** The Worker verifies `git status` before starting, and a dirty tree is debris
   unless its **action** explains it: the ROADMAP lock and uncommitted spec edits always, the
   previous round's code when addressing CODE findings, and a killed predecessor's partial work
   *only* when you wrote the death-log entry in `orchestrator-notes.md`. Otherwise `BLOCKED`, don't
   guess. Your half of this is writing that entry — without it the replacement Worker will
   correctly refuse to start.
4. **Assume you will be interrupted.** Only files survive a session limit. Arm the dispatch marker
   before delegating, keep `orchestrator-notes.md` current, and never let a decision live solely in
   your context.
5. **Reviewer reads ALL previous rounds** and says so explicitly ("I flagged X in round 1 and it
   remains unaddressed").
6. **Worker answers ALL findings** — fixed or explicitly rebutted, never silently dropped.
7. **Honor project rules.** Check `CLAUDE.md`, `GEMINI.md`, or an equivalent rules file for
   domain-specific criteria (financial precision, security policy, style mandates) and apply them
   in both implementation and review.
8. **Follow the project's own workflow** (e.g. `dev-flow.md`) during implementation. This skill adds
   review orchestration on top; it does not replace the project's methodology.
