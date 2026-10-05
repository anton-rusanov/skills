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

Everything lives in `.agents/sdlc/tasks/<TASK-ID>/` (gitignored) — except the run digest, one per
run under `.agents/sdlc/runs/` (gitignored with it):

| File | Written by | Read by | Purpose |
|---|---|---|---|
| `status.md` | Orchestrator (creates the handshake), then Worker and Reviewer | Orchestrator (the round loop, after every return); Worker (`worker.md` Step 2); Reviewer (`reviewer.md` Step 2) | The handshake. First line is the status keyword; a `BLOCKED` one carries only the `reason:` token — the explanation lives where the blocked outcome (loop) says. |
| `plan.md` | Worker | Worker (`worker.md` Step 3 and its phase file); Reviewer (`reviewer.md` Step 1.1) | The implementation plan; also holds the Worker's rebuttals and its `## Observations for Future Tasks` (the observation channel, below). |
| `progress.md` | Worker | Worker (a successor, `worker.md` Step 4); Reviewer (CODE attribution, `reviewer.md` Step 1.4); Orchestrator (assessing the tree after a death; a Worker's block explanation, blocked outcome) | Append-only checkpoint log of typed entries (`DONE`, `START`, `NOTE` — `worker.md` Step 4). Lets a Worker killed mid-flight be replaced without redoing — or blindly trusting — its partial work. |
| `changed-files.md` | Worker | Worker (addressing CODE findings — its reviewed baseline, `worker.md` Step 0; rewriting it, Step 5); Reviewer (the CODE review scope, `reviewer.md` Step 1.4); Orchestrator (the staging list, loop step 5) | The manifest: one row per path this task's Workers changed that still differs from `HEAD`, rewritten in full immediately before every final `status.md` write (`references/worker.md` Step 5). |
| `<phase>-review-round-N.md` | Reviewer | Reviewer (its phase's memory, `reviewer.md` Step 1.2); Worker (addressing findings, `worker.md` Step 3); Orchestrator (the decision gate, loop step 2c; the round named in a `MAX_ROUNDS_EXCEEDED` it mints) | Findings and `## Verification`, one file per round: `spec-review-round-N.md`, `plan-review-round-N.md`, `code-review-round-N.md`. The next Reviewer session reads its own phase's files — this is how it "remembers". A file named exactly `review-round-N.md` (no phase prefix) predates TASK-051 and counts toward no phase; `worker.md` Step 2 and `reviewer.md` Step 2 stop on one, and a human clears it by moving the bare files aside (`.agents/sdlc/archive/<TASK-ID>/`). |
| `dispatched.md` | **Orchestrator only** | Orchestrator only (arming, the watchdog, the recovery table) | The in-flight marker and delegation lock. Armed before every `Agent` call; given `agent_id:` — the handle that call returned, the only one held on the agent — the moment the call returns; given `messaged_at:` when the liveness ladder's rung 1 fires; deleted the moment that agent's completion notification arrives. Subagents never read or write it. |
| `orchestrator-notes.md` | **Orchestrator only** | Orchestrator (`### Resuming an interrupted run`, rebuild step 1); Worker (`worker.md` Step 2); Reviewer (`reviewer.md` Step 0.3) | Created at loop step 1 from the template there, with five fixed headings. Binding directives, carry-forwards, the handshake creation record, the `## Interruptions` section (the death-log and second-writer entries that authorize a successor against a partial tree) and the `## Log` — only what no other artifact holds. Worker and Reviewer read `## Binding directives`, `## Carry-forwards` and `## Interruptions` on every dispatch (what each holds: loop step 1); no subagent writes the file. |
| `handoff.md` | Reviewer | Orchestrator (the commit gate, loop step 5; the blocked outcome; the run digest entry) | The Reviewer's terminal artifact. On CODE approval: commit message, what changed, the approving round's `## Verification` copied verbatim, review notes, observations. On `BLOCKED`, in any phase: the decision the human must make, the unresolved findings, observations (`reviewer.md` Step 5). |
| `.agents/sdlc/runs/<run-start>.md` — the run digest | **Orchestrator only** | The user (named in every report that ends or pauses the run); Orchestrator (the append's skip test and recovery) | One entry per task at its terminal outcome, assembled from the artifacts above (`### Setup: the run digest`). Local, never committed. |

No role — the Orchestrator included — writes any other file into a task directory: scratch scripts,
fixtures and test output go to a scratchpad or temp directory outside it.

**The observation channel.** An *observation* is something a Worker or Reviewer noticed outside the
task's scope and may not act on; it never blocks. Its route is *the observation channel* — not
`orchestrator-notes.md`'s `## Carry-forwards`, which only the Orchestrator writes — and it runs by
heading through four stations. (1) The Worker writes each observation as one bullet under `plan.md`'s
`## Observations for Future Tasks` (PLAN and CODE); a SPEC-phase Worker, which has no `plan.md`,
writes them under `### Observations` in its own `## Spec Review Response — <TASK-ID>, Round N`
section of the governing spec, where the next SPEC Reviewer reads them and the approval commit
carries them. (2) Whenever the Reviewer writes `handoff.md` — CODE `APPROVED`, and `BLOCKED` in any
phase — it transcribes that section verbatim into `handoff.md`'s `## Observations`, then adds its
own final-round observations marked `(Reviewer)` (`reviewer.md` Step 5); the Worker writes nothing
into `handoff.md`. (3) `handoff.md`'s `## Observations` is distinct from `## Review Notes`, which
holds accepted tradeoffs, review caveats, one `- open recommendation:` line for each
Recommendation still open at the CODE approval — which no agent answers (`reviewer.md` Step 5) —
and the sweep's `unaccounted:` line. (4) The run digest
carries the section to the user. A question the Worker cannot proceed without is not an
observation: it blocks (`worker.md`, Who the Orchestrator is).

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

**Line selectors.** Every regular expression this skill's documents tell you to match lines with,
in prose or inside a command, is an extended regular expression, and every `grep` that applies one
runs as `grep -E`.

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
code yet), `PLAN` (`plan.md`, plus the spec when one governs; no code yet), `CODE` (`git diff`
against the approved plan, plus the spec when one governs).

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
| `SPEC_TOO_AMBIGUOUS` | `phase: SPEC`: the escape of `references/review-spec.md`'s *Asked or decided* fired, as that section states it |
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
| `CreatePR` | No — never asked for | "open a PR for this" | false (stop at the local commit; the user pushes) |
| `Branch` | No | "on the branch `run/october`" / "one branch for the whole run" | `canonical` (commit where the checkout already is — `### Setup: the branch policy`) |

`CreatePR` is set only by the user's starting prompt: a prompt that does not ask for a PR means
false, setup never asks for it, and the value applies to every task in the run.

`MaxRounds` reaches the Reviewer through one channel only: the `MaxRounds` line of the Reviewer
prompt template (below), filled in at every Reviewer dispatch, Phase 0 included.

### Setup: the branch policy

`Branch` says where the run's commits land. Resolve it once the options are known and before any
lock, and write it to `## Binding directives` with the other resolved options. Every stop in this
section locks nothing and asks the user what it says.

*Terms.* The project's **repositories** are the umbrella and each submodule it records that has a
checkout. A repository's **shared checkout** is the one other sessions work in: the umbrella's main
worktree (the first `worktree` line of `git worktree list --porcelain`), and for a submodule the
checkout at its path inside that worktree. The run's **own checkout** is where this session runs;
it is the shared one when `git rev-parse --show-toplevel` prints that first line's path. A
repository's **canonical branch** is the branch its shared checkout has checked out at setup
(`git -C <shared checkout> symbolic-ref --short -q HEAD`); no output, or no checkout there, means
the repository has none.

*`canonical`*, the default, changes nothing: every commit lands in the run's own checkout on
whatever is checked out there (on `HEAD`, where no branch is), and the pipeline creates and switches
no branch. Only a run whose own checkout is not the shared one does more, so that both claim commits
reach the canonical branch of the repository holding `ROADMAP.md`, where other sessions read
claims: it merges the lock commit to that branch (loop step 1), and it commits a blocked task's
`[PENDING]` revert (*The revert commit*, below) and merges it the same way.

*A per-task branch is refused.* A policy under which the pipeline creates or switches a branch per
task is per-task whatever it is called, and stops setup: ask for `canonical` or one run-scoped
branch.

*A named branch* is one run-scoped branch on which, in every repository, every approval commit and
`[DONE]` flip of the run lands, however many tasks the run has. Resolve it in this order:

1. **Validate.** The name reaches git commands, so pass it quoted, and accept it only when
   `git check-ref-format --branch "<name>"` exits 0 and prints it unchanged (`@{-1}` exits 0 and
   prints another branch's name); otherwise ask again.
2. **A repository with no canonical branch** (no branch checked out in its shared checkout) →
   stop, naming it: ask the user to check a branch out there and start again, offering `canonical`
   too unless `canonical` would itself stop setup at the self-PR test. Only the shared checkout is
   read: the run's own checkout may be detached in that repository, and item 7 switches it.
3. **A canonical name.** Equal to the canonical branch's name in every repository → the policy *is*
   `canonical`, and every rule for `canonical` applies. Equal in some only → stop: ask for
   `canonical` or another name.
4. **The shared checkout.** The run's own checkout is the shared one → stop: ask for `canonical`
   (with `CreatePR` true, only when it would pass the self-PR test) or for the run to be started
   again from a dedicated worktree. A shared checkout never changes branch, and a worktree the
   pipeline made would lack the untracked environment the test suites and `/verify` need.
5. **The self-PR test** (below), when `CreatePR` is true: on names alone, before anything is
   created, so a stop leaves no branch behind.
6. **Create or reuse,** in each repository's shared checkout. No local branch has the name (one
   that only a remote has counts as none) → `git branch --no-track "<name>" <canonical branch>`,
   which creates it at the canonical tip. Otherwise use the branch when
   `git merge-base --is-ancestor <canonical branch> "<name>"` succeeds — a branch an earlier run
   left is reused under the same test — and when it fails, stop: ask for `canonical` or another
   name. Never merge into, or reset, a branch the user named.
7. **Check out, in the run's own checkout only.** The umbrella: `git switch "<name>"`. A submodule
   there is a clone of its own: `git fetch <shared checkout> "<name>:<name>"`, then
   `git switch "<name>"` — or, when it already has `<name>` checked out (an earlier run from this
   worktree; git refuses a fetch into a checked-out branch), `git fetch <shared checkout> "<name>"`,
   then `git merge --ff-only FETCH_HEAD`. Last, `git merge <canonical branch>` in the run's own
   checkout of the repository holding `ROADMAP.md`. Any of these failing stops setup, naming the
   repository and, for the merge — aborted if it began — both branches.

*Claims under a named branch* are written in the **shared checkout** of the repository holding
`ROADMAP.md`, so they land on its canonical branch without changing what is checked out there: the
whole lock procedure of loop step 1 (the governing-spec checks and their `test -f`, the `**Spec:**`
insertion, the index check, the staging rule, an untracked governing spec, the commit, and a lock
halt's undo), and a blocked task's `[PENDING]` revert (*The revert commit*, below). A
new row or an untracked spec present only in the run's own checkout therefore fails the anchor
count or the `test -f` — a lock halt. After each of the two commits, `git merge <canonical branch>`
in the run's own checkout brings the claim to the run branch; the revert's follows the blocked
outcome's step 4 whether or not step 3's append was deferred. Git refuses a merge that would update
a file with uncommitted edits, and a Worker's `ROADMAP.md` edits are the normal state of a
spec-governed task, so:

- **A revert's merge is refused, or the revert was not committed** → set the task's heading to
  `[PENDING]` in the run's own working tree as well, which is what the recovery scan reads, and
  append a `## Log` line naming both branches. The task takes no second block.
- **Any other merge is refused or does not complete** (a lock's; a gitlink conflict) →
  `git merge --abort` if it began, a `## Log` line naming both branches, and the task blocks
  `NEEDS_HUMAN_DECISION` unless it is already blocked.
- **After any of these, the run stops,** whatever `ContinueOnBlocked` says: the next lock could
  not be merged over what is left. The canonical branch already holds the true claim, except
  after a revert that was not committed, which the run's report names.
- **A rebuilt session** merges before the recovery pass, and only a claim its tree lacks: for each
  task whose last `digest` line names this run's digest file, it merges when the task's heading
  line in its own working-tree `ROADMAP.md` differs from the one in
  `git show <canonical branch>:ROADMAP.md` **and** is not `[DONE]`. A task the run approved differs
  by design until the user merges (`[DONE]` here, `[IN_PROGRESS]` there) and a healthy in-flight
  task agrees, so neither is merged, however far siblings have moved the canonical branch, and an
  interruption never becomes a block. A merge refused here takes the outcome above, for the task
  whose headings differ.

*The revert commit* — a blocked task's `[PENDING]` revert, wherever one is committed: in the run's
own checkout under `canonical` outside the shared checkout, in the shared checkout under a named
branch — carries the heading line and nothing else. By then the task's region usually holds more
than the heading: a Worker's edits to the entry, which only an approving review puts in a commit,
or in a shared checkout anyone's. The region rule stages every hunk inside the region, so it is not
what stages a revert. After the heading edit, in the checkout that commits, with `hl` and `tl` the
number of the one line holding `<TASK-ID>:` in `HEAD` and in the working tree: first
`git diff --cached --quiet` exits 0; then one hunk of `git diff -U0 -- ROADMAP.md` is the heading's
own, `@@ -hl +tl @@` — one line out, one line in, both the anchor line. Stage that hunk alone, with
loop step 5's idiom under `keep = (r==hl && n==1 && a==tl && m==1)`, and commit. A non-empty index,
or no such hunk — an edit on the line next to the heading merges with it into one hunk, such as
`@@ -hl,2 +tl,2 @@`, which cannot be split mechanically — means **no commit**, and nothing is reset:
the `[PENDING]` edit stays in that working tree, as the blocked outcome leaves it in a shared
checkout; the canonical branch keeps `[IN_PROGRESS]` until the user commits the heading; and a
`## Log` line and a line of the run's report say so, with the staged names or the hunk's `@@`
range. The task takes no second block.

*Approval commits and `[DONE]` flips* (loop step 5) land in the run's own checkout, on the run
branch; the canonical branch keeps showing `[IN_PROGRESS]`, which holds the claim until the user
merges. After an approval commit in a submodule and before its `approval commit` `## Log` line, the
submodule's shared checkout takes the branch back —
`git -C <shared checkout> fetch <own checkout> "<name>:<name>"` — so its run branch holds every
commit a logged gitlink records; a failure is a `## Log` line and a line of the run's report, and
the commit stands. The pipeline merges nothing after the run: the report that ends it names,
submodules first, the merge of each repository's run branch into its canonical branch, which leaves
an approved task `[DONE]` and a blocked one `[PENDING]`, with no conflict on a heading line.

*The self-PR test* — only when `CreatePR` is true, before any lock, in every repository; `<repo>`
is the repository's checkout inside the run's own checkout, the clone loop step 6 pushes from. Its
**integration target** is the default branch of its `origin`:
`git -C <repo> symbolic-ref --short -q refs/remotes/origin/HEAD` with `origin/` removed; no output
means setup cannot tell. The branch tested is the one approval commits would land on: under
`canonical` the canonical branch (and, outside the shared checkout, also the branch the run's own
checkout has there), otherwise the named branch; a repository where they would land on no branch is
not tested. When the tested branch is the target, or setup cannot tell → stop and ask for a
run-scoped branch name; the question never offers to drop `CreatePR`.

- **From the shared checkout** no name can be taken up (item 4), so the stop is one message: it
  asks for the name and for the run to be started again from a dedicated worktree, offers no
  `canonical`, and does not wait for a name to continue with.
- **From a dedicated worktree** the answer goes through items 1–4 and is tested again: by name
  where the target is readable; where it is not, the name passes only when no local branch has it
  (read where item 6 would create it) and no remote has it either —
  `git -C <repo> for-each-ref --format='%(refname)' "refs/remotes/*/<name>"` prints nothing.
  Otherwise stop again, asking for a name no branch and no remote has in the repositories listed.

### Setup: the run digest

The run digest is what the user reads when the run ends or pauses: one entry per task, at its
terminal outcome. Once the options are resolved, read `<run-start>` — the stdout of
`date -u +%Y%m%dT%H%M%SZ`, read once for the run — and create `.agents/sdlc/runs/<run-start>.md`
under a no-clobber guard, holding one header line:

```bash
r=$(date -u +%Y%m%dT%H%M%SZ) && mkdir -p .agents/sdlc/runs &&
  (set -C; printf '# SDLC run digest — %s\n' "$r" > ".agents/sdlc/runs/$r.md") && echo "$r"
```

A non-zero exit with the file present is a collision with another run: run it again, which re-reads
the clock. A run already under way when this section first applies to it — its Orchestrator re-read
the skill mid-run — mints its `<run-start>` at its first task lock after that re-read. The digest lives inside the gitignored `.agents/sdlc/`, so
it is never staged, and it is keyed by run, so concurrent Orchestrators on one checkout each create
their own file; recovery may append to another run's file. Then run the recovery pass of
`### Resuming an interrupted run` (rebuild step 4) before the first lock.

*Where an entry goes.* Loop step 1 records the path, at each task's lock, as one `## Log` line of that
task's notes, `- <ts> digest .agents/sdlc/runs/<run-start>.md`. Every reader finds that line with the
anchored pattern `^- [^ ]+ digest \.agents/sdlc/runs/` — the anchored form of
`grep -F 'digest .agents/sdlc/runs/'`, never another — and the **last** such line in a task's notes
is the one in force (a re-locked task holds one per run that locked it): that task's entry always
goes to the file it names. Run identity is never needed to place an entry. A session resuming a task
takes the path from the task's last `digest` line; a session holding no locked task and no
`<run-start>` — a fresh session after a process death — mints a new one as above, for the tasks it
locks from then on.

*When.* One entry per task, written while its heading is still `[IN_PROGRESS]`: in loop step 5
between the approval commits and the `[DONE]` flip, and in the blocked outcome after its `blocked
<reason>:` `## Log` line and before the heading revert — except after a `digest append deferred` or
`digest append failed` line, when the heading turns terminal first and recovery appends the entry. A
death before the append leaves the task `[IN_PROGRESS]`, and the rebuild that resumes it re-runs the
append as part of that step. A concurrent Orchestrator is never raced: by this order its task's
heading turns terminal only after its own append, and when it defers, it has given the append up —
the only writers left are recoverers, serialised by the lock below.

*Shape.* Heading `## <TASK-ID> — DONE` or `## <TASK-ID> — BLOCKED <reason>`; a line
`- written: <stdout of date -u +%Y-%m-%dT%H:%M:%SZ, run then>`; the task's `approval commit <repo>
<sha>` lines from the notes' `## Log` (matched by `^- [^ ]+ approval commit `), or
`- approval commit: none`; then, verbatim from `handoff.md` and each demoted one heading level,
`## What Changed`, `## Verification`, `## Review Notes` and `## Observations` (DONE), or
`## Decision Needed`, `## Unresolved Findings` and `## Observations` (a Reviewer block). For a Worker
or Orchestrator block: `- explanation: <the explanation, quoted from its home>`, plus
`- observations: .agents/sdlc/tasks/<TASK-ID>/plan.md ## Observations for Future Tasks` when
`plan.md` exists. For a spec-governed task whose spec holds its ratified set —
`grep -c -E '^### Assumptions [(]<TASK-ID> only[)]' <spec>` is 1 or more (it counts headings, never
prose that quotes one) — one more line,
`- ratified set: <spec> — headings beginning ### Assumptions (<TASK-ID> only)`. You compose the
entry yourself from artifacts you have already read; it is not
scripted. Two transformations only: demotion adds one `#` to every heading line outside a fenced
block, and a body line equal to `SDLC_DIGEST_ENTRY_END` gets one leading space.

*The append* — the only way any entry is written, by a terminal outcome and by recovery alike — is
this command, issued as **one** tool call from the umbrella root, with `<digest>` the path from the
task's last `digest` line, `<TASK-ID>`, and the composed entry as the body of the quoted
here-document:

```bash
(
d='<digest>' t='<TASK-ID>'; l="$d.lock"
[[ $d =~ ^\.agents/sdlc/runs/[0-9]{8}T[0-9]{6}Z\.md$ ]] || { echo "refused: $d"; exit 2; }
mkdir -p .agents/sdlc/runs || exit 1
if ! mkdir "$l" 2>/dev/null; then
  if [ ! -d "$l" ]; then
    mkdir "$l" 2>/dev/null || { [ -d "$l" ] && exit 75; exit 1; }
  elif [ -n "$(find "$l" -maxdepth 0 -mmin +10)" ]; then
    rmdir "$l" 2>/dev/null; mkdir "$l" 2>/dev/null || exit 75
  else
    exit 75
  fi
fi
r=${d##*/}; [ -e "$d" ] || printf '# SDLC run digest — %s\n' "${r%.md}" > "$d" || { rmdir "$l"; exit 1; }
n=$(grep -c -E "^## $t — " "$d"); [ $? -le 1 ] || { rmdir "$l"; exit 1; }
if [ "$n" -eq 0 ]; then
  cat >> "$d" <<'SDLC_DIGEST_ENTRY_END' || { rmdir "$l"; exit 1; }
<the composed entry>
SDLC_DIGEST_ENTRY_END
fi
rmdir "$l" || exit 1
)
```

What each part is for. The path check refuses anything but a digest file, so a hand-edited notes line
can never aim the write elsewhere: exit 2, nothing written. `mkdir -p` recreates a missing `runs/`, so
a deleted directory never reads as a held lock. The lock is a directory created without `-p`, which
is atomic; it lives in `runs/`, never in a task directory. When its `mkdir` fails, the branches read
the lock itself: gone already (its holder released it in between) → one more `mkdir`, whose failure
is a held lock (75) only if the lock is now there, and any other failure (1); present and older than
ten minutes → a dead holder's, broken by `rmdir` (its failure ignored: another breaker may have
removed it) and one `mkdir`, whose failure means another breaker won (75); present and fresh → held
(75). Inside the lock, a missing digest file is recreated at the same path with its header — not a
collision, no clock read — and the entry is appended unless `grep -c -E '^## <TASK-ID> — '` on the
file is non-zero, so no task is ever appended twice. The quoted delimiter disables every expansion,
so text copied from `handoff.md` is never executed. Exit 0 is appended-or-skipped, with the lock
released.

*A non-zero exit.* No retry: the lock is held for one `grep` and one `cat`, and a wait buys nothing
the next recovery pass does not. At a terminal outcome, exit 75 → append
`- <ts> digest append deferred: lock held` to the task's `## Log`; any other non-zero exit → append
`- <ts> digest append failed: exit <n>`; either way carry on to the `[DONE]` flip or the revert, and
name the deferral or failure, with its exit code, in the run's report. Recovery keys on the terminal
record and the heading, never on the append, so the entry is restored by the first pass after the
fault clears — except exit 2, which the report says aloud: a malformed `digest` path stays
`refused:` on every pass until the notes line is corrected by hand. During a recovery pass a non-zero
exit writes nothing (the task still qualifies, so the next pass retries it) and holds up no lock; the
report names each task still deferred or failed, with its exit code, in one clause.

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

Why this works: cron jobs fire **only while the session is idle** — and the session is idle for
the whole of a dispatch (the notification rule under the loop, below), so every fire lands while a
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
directives` with this run's separator line and resolved options (below) — a file already there (a
resumed run, or a task re-locked after a cleared block) is kept, never overwritten. This is the one
instruction in the pipeline that creates the file; no other role's protocol does:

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
section has its own append discipline (`### Resuming an interrupted run`), and so do the lines of
`## Binding directives` (below).

*What each section holds.* Worker and Reviewer read `## Binding directives`, `## Carry-forwards` and
`## Interruptions` on every dispatch, immediately after finding `status.md` (`references/worker.md`
Step 2, `references/reviewer.md` Step 0.3); `## Handshake creation record` and `## Log` are yours
alone.

- `## Binding directives` holds exactly two kinds of line, plus run separators. (i) The resolved run
  options, each with its source: `- <option>: <value> — source: user "<their words>"` or
  `- <option>: <value> — source: default (<the rule that supplied it>)`. (ii) *User decisions*,
  `- <decision> — source: user "<their words>"` or `— source: user <pointer>`, the pointer naming
  where the user gave them (the in-session message, or the `Resolution` cell of a Phase 0
  `## Open Decisions` or `## Assumed Decisions` row by file, section and row). A line is a user
  decision only by **provenance** — the
  `source: user` token below a separator; every user decision for the task goes here, pre-authorised
  scope included, and no other section holds one. A **separator** is a line matching exactly
  `^- run [0-9]{8}T[0-9]{6}Z$` — `- run <run-start>`, the digest's `<run-start>` — and every writer
  and reader matches it by that pattern, so a directive such as `- run the soak first`
  is never one. You write the separator first, then that run's resolved options: when you create the
  file, and — inserting immediately before the `## Carry-forwards` line, never by `cat >>` and never
  rewriting — when you lock a task whose notes already exist. Only the lines below the **last**
  separator are in force; lines above it are an earlier run's, context only, unless the current
  run's user restates them, which writes them again below it. A user decision given later in the same
  run is inserted below it the same way — including a setup answer, in a fresh session resuming a
  task, that differs from a line in force; a resuming session writes no separator. A section with no
  separator predates this rule and is read as it stands: there a line is a user decision when it
  carries the user's words or a pointer to them (e.g. `(user: "…")`), since no `source:` token
  exists.
- `## Carry-forwards` holds context an earlier task or phase hands this one — items left for the
  Reviewer to triage, an earlier task's leftovers. It authorises nothing: a triage item is a prompt to
  triage, not permission.
- Nothing else goes in either section. Your own records — the digest path, the session model, a
  skill re-read and the watchdog, which post-condition is evaluated on this task, each dispatch, each
  block — are `## Log` lines; a restatement of a rule of this file (e.g. "never dictate `round:`") is
  not written at all, since the rule already binds you where it stands.

*Precedence*, the rule both subagents apply, is by provenance and only among lines in force. A user
decision in force binds Worker and Reviewer over `plan.md`, the ROADMAP entry and the governing spec
for this task, whether it narrows, widens or alters the scope as written; neither re-litigates it. A
deviation it authorises is not a finding — the Reviewer cites the line instead — and a SPEC-phase
Worker folds it into the entry or the spec appendix, so the committed record agrees with it. A line
without user provenance — a run option the user never set, anything in `## Carry-forwards` — never
authorises a deviation from the entry or the spec: where it seems to, the entry and spec govern and
the agent records the discrepancy on the observation channel. An agent blocks
`NEEDS_HUMAN_DECISION` in exactly two cases: two user decisions in force that cannot both be
satisfied, or a user decision that contradicts one of the governing spec's Non-goals or a rule in the
project's rules files. The file is created unconditionally here, so a subagent that finds `status.md`
but no notes reports it and stops, writing nothing.

*The governing spec — checked before the heading flip.* The task is **spec-governed** when its
region (the region rule of loop step 5, anchor `<TASK-ID>:`) holds a line matching `^\*\*Spec:\*\*`
— the field `references/roadmap-spec.md` defines; a row that only quotes the field in prose does not
carry one — or when the user's prompt that started the run names a spec for it. A spec named in that
prompt governs only the task or tasks the prompt states it for. Read the field's paths with the idiom
`references/roadmap-spec.md` gives, scoped to the region. Three conflicts are never corrected; each is
a lock halt (below), fired before anything is written to the entry:
- the prompt names a spec different from the one the field names, or names a spec without making
  unambiguous whether it governs a task whose row does not already name it — `NEEDS_HUMAN_DECISION`,
  the detail naming the paths and the tasks;
- the field yields more than one distinct path, on one line or across several — `NEEDS_HUMAN_DECISION`,
  naming each;
- the path the field or the prompt names is not an existing file (`test -f "<path>"` fails), or the
  field yields no path at all — `MISSING_REQUIREMENTS`, naming the path, or quoting the field line
  when it yields none.

Otherwise, when the prompt names a spec for the task and the region holds no field, insert the line
`**Spec:** <path>` immediately after the entry's last non-blank line before its closing line matching
`^---$` (after the region's last non-blank line when it has none). It lies inside the region, so the
lock commit stages it with the flip by the same rule.

Then mark the task's `ROADMAP.md` heading `[IN_PROGRESS]` — the first of the marker transitions
`references/roadmap-spec.md` assigns to you.

**Commit that flip immediately, on its own, before dispatching anything** — and if you are working
in a separate worktree, merge it to the canonical branch too; under a named `Branch` the whole lock
is made where `### Setup: the branch policy` says (*Claims under a named branch*). The
`[IN_PROGRESS]` marker is how *other sessions* know not to pick the task up, and an uncommitted
edit signals nothing to anyone: they read the canonical branch, not your working tree.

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
lock. The lock commit also stages, whole, the governing spec the entry's `**Spec:**` field names when
that file is untracked, so from the first dispatch neither of the task's inputs is dirty.

*A lock halt* — a non-empty index, a hunk neither stageable nor wholly outside (a failed anchor
count included), or one of the three governing-spec conflicts above — fires before the lock commit,
so the task is not locked, no handshake exists, and the blocked outcome's procedure does not apply.
Instead: (a) write no `status.md`; (b) leave the entry exactly as you found it: edit this task's
heading line alone back to `[PENDING]`, and remove the `**Spec:**` line if this lock inserted it —
never reset the index, never touch a sibling's hunk; a conflict halt fires before either write, so
it has nothing to undo; (c) append one `## Log` line to the notes you created or kept above,
`- <ts> lock-halt blocked <REASON>: <detail>`, with `<REASON>` from the canonical list —
`DIRTY_WORKING_TREE` for a staging halt, the conflict's own reason otherwise — and `<detail>` naming
what halted it: the staged names, the path and the hunk's `@@` range, or the conflict and its paths.
The leading `lock-halt` keeps the line out of the anchored `^- [^ ]+ blocked [A-Z_]+: ` pattern the
blocked outcome and recovery read, so a
never-locked task is never taken for a blocked one; (d) write
no digest entry — the `digest` line is written only after the lock commit, so a never-locked task
has none; (e) as the blocked outcome's step (5): go to the next task if `ContinueOnBlocked` is
true — the halt then reaches the user through the lock-halt roll-up of the run's final report (loop
step 7), since it has no digest entry — otherwise `CronDelete` the watchdog, run the recovery pass
(rebuild step 4), stop, and report the halt's reason and detail, the digest path, any task whose
entry is still deferred or failed, and the lock-halt roll-up.

Committing it up front also removes the only routine reason your worktree would carry a dirty
`ROADMAP.md`, which is what otherwise blocks a fast-forward when siblings move the branch under
you. Never stash the lock to get a merge through — that deletes the signal for exactly as long as
the window is open.

**Right after the lock commit**, in this order. First append the task's `digest` line to `## Log`,
`- <ts> digest .agents/sdlc/runs/<run-start>.md` (`### Setup: the run digest`). Then, if the task
directory already holds `handoff.md`, move it to
`.agents/sdlc/archive/<TASK-ID>/handoff-blocked-<stdout of date -u +%Y%m%dT%H%M%SZ>.md`
(`mkdir -p` the directory first). Any such file is a leftover block — a `[DONE]` task is never locked
again, and a task resumed after an interruption is not re-locked, so an approving `handoff.md`
awaiting its commit is never moved — and that holds for a `BLOCKED` `handoff.md` written before
the `(BLOCKED)` heading existed, too. Loop step 5's `## Verification` check therefore never reads a stale one, and
the task's digest entry already holds its content.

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

**2 — Phase 0: Spec review** *(only when a product spec governs the task — the task is
spec-governed as loop step 1 defines it; otherwise skip straight to Phase 1)*.

Harden the spec before anyone plans against it. Every spec written or edited in this phase — and at
any spec-authoring step the project's own rules define — follows `references/spec-template.md`:

a. Delegate to a **Reviewer**, filling the template's `<phase>` with `SPEC` and its `<action>` with
   "Poke holes in the product spec for roadmap task <TASK-ID>". It hunts ambiguity, contradictions,
   missing requirements, and unverifiable acceptance criteria, then writes `spec-review-round-N.md`
   and a verdict.

b. Read `status.md` and branch as in the **round loop** below, except the Worker action is
   "Address spec review findings for roadmap task <TASK-ID>" (it edits the spec under `spec/`,
   leaving it unsubmitted) and step **c** runs first.

c. **Decision gate — the one place the human is consulted.** Read the latest
   `spec-review-round-N.md`'s `## Open Decisions` (asked calls) and `## Assumed Decisions` (decided
   calls), each selected by its anchored heading and bounded as `references/review-spec.md` (*Both
   sets, every round*) states. The Reviewer sorted the calls by the test stated there.
   - `## Open Decisions` is `None.` (or absent, in a review written before both sections existed) →
     no stop, even when decided calls exist: skip to the Worker delegation. Those decided calls reach
     the user through the spec, where the ratified set records them, and through the run digest; a
     later stop does not show them again.
   - Otherwise → put the asked calls to the user with `AskUserQuestion`, one question per row, each
     with the Reviewer's options and its **recommended default first, marked "(Recommended)"**, so
     defaults can be confirmed in seconds — in as many consecutive prompts as the tool's per-call
     question limit requires: one checkpoint, several prompts. Render that review's decided calls
     alongside, in a closing "any of these wrong?" question, in a prompt of its own when the last is
     full. Write each answer to an asked call into its row's `Resolution` cell. From the closing
     question write only an overturn, into the overturned `## Assumed Decisions` row's `Resolution`
     cell; "none wrong" writes nothing. If the answer does not make clear which row it overturns, ask
     again at the same checkpoint; never guess. The Worker reads the cells back. Each answer written
     is a user decision: insert it into `## Binding directives` with a pointer to the file, the
     section and the row (loop step 1).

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

The file's lifecycle, in order. The first five keys are written before the `Agent` call — and in
the same step, one `## Log` line in `orchestrator-notes.md`,
`- <ts> dispatched <role> <phase> round <N> dispatched_at <value>`, with `<role>`, `<phase>`, `<N>`
and `<value>` copied verbatim from the `role:`, `phase:`, `round:` and `dispatched_at:` just written
(quotations, like the death-log's fields; `<ts>` is a fresh clock read). It is what keeps
`dispatched_at:` readable after the file is deleted, for the blocked outcome's choice of a Worker's
explanation. `agent_id:` is appended from the call's return value the moment it returns, in the same step —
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
- **Never infer liveness from silence.** `progress.md`'s `DONE` entries are milestone-based by
  design (`references/worker.md` Step 4: a `DONE` is appended when a unit of work is *finished*; a
  `START` is optional orientation), so a Worker in a single long implementation step legitimately
  writes nothing for an hour or more. Silence is not evidence of death — it is what triggers a message. A message is not an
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

**5 — Commit.** The approving CODE review records how `/verify` stands — run green in that round,
carried from an earlier round's green, or not reached because no file of the change is one the
runtime surface loads, builds from or executes (`references/review-code.md`, *The `/verify`
record*) — and the code is frozen between approval and here, so do **not** re-run it. Read the
record instead. `handoff.md`'s `## Verification` section — the approving round's, copied verbatim
(`references/reviewer.md` Step 5), from that heading to the next line beginning `## ` — must hold
exactly one line matching `^/verify: `, and that line must match `^/verify: green, this round$`,
`^/verify: not reached — .+$`, or `^/verify: green, carried from round [0-9]+$` naming an earlier
CODE round of this task whose own review holds, in its `## Verification`, both
`^/verify: green, this round$` and `^verified paths:$`. From the umbrella root, this prints
`accept` or the refusal:

```bash
d=.agents/sdlc/tasks/<TASK-ID>
sec() { awk '$0 == "## Verification" { f = 1; next } /^## / { f = 0 } f' "$1"; }
v=$(sec "$d/handoff.md" | grep -E '^/verify: ')
a=$(sed -n 's/^round: //p' "$d/status.md")
if [ "$(printf '%s\n' "$v" | grep -c -E '^/verify: ')" -ne 1 ]; then
  echo 'refuse: not exactly one /verify line'
elif printf '%s\n' "$v" | grep -q -E '^/verify: green, this round$|^/verify: not reached — .+$'; then
  echo accept
elif printf '%s\n' "$v" | grep -q -E '^/verify: green, carried from round [0-9]+$'; then
  n=${v##* }; r="$d/code-review-round-$n.md"
  if [ "$n" -lt "$a" ] && [ -f "$r" ] && sec "$r" | grep -q -E '^/verify: green, this round$' &&
     sec "$r" | grep -q -E '^verified paths:$'; then echo accept
  else echo "refuse: round $n is not an earlier round that ran /verify green and listed its paths"; fi
else
  echo "refuse: $v"
fi
```

Anything but `accept` — no such line, two of them, the `failed` form, a carried green that names no
round, or names a round that itself carried, never ran `/verify`, or ran it green and listed no
paths — is an incomplete approval: do not commit — report it and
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
`approval commit <repo> <sha>`, `<sha>` the output of `git -C <repo> rev-parse HEAD`. (4) The digest
entry: compose `## <TASK-ID> — DONE` and append it with the append command
(`### Setup: the run digest`), a deferral or failure handled as that section says; a resumed step 5
re-runs it under its skip test. (5) The `[DONE]` flip, below. (6) Copy the sweep's reported list — the `unaccounted:` line of `handoff.md`
`## Review Notes` — into one `## Log` line; those paths stay in the tree, uncommitted.

Then mark the ROADMAP heading `[DONE]` — your transition per `references/roadmap-spec.md` — always
as a **follow-up** commit, never an amend, staged by the region rule under `<TASK-ID>:` (the
existing-row case), so the approval commit's path set stays the manifest's and nothing else. A
straddle here, with the approval commits already made, leaves the flip unstaged and the heading
`[IN_PROGRESS]`: report it to the user with the `@@` range; it does not block the run.

**6 — Integrate.** The commits are where `### Setup: the branch policy` put them — under
`canonical`, on what each repository's checkout already had checked out — and the pipeline never
creates or switches to a per-task `feature/<task>` or `sdlc/<TASK-ID>` branch. If a canonical
branch is `master` (a solo project where the PR flow is retired), committing there is correct; what
is never automatic is the **push**. Act on `CreatePR` as the starting prompt set it (do not ask):
- **false (default)** → stop at the local commit and report. The user reviews and pushes.
- **true** → in each repository that received an approval commit, push the branch that commit
  landed on and open a PR against that repository's integration target (the self-PR test of
  `### Setup: the branch policy` defines it), building the body from `handoff.md`
  (`## What Changed`, `## Review Notes`). If a PR already exists, push to it instead of opening a
  duplicate. Report the URL.

**7 — Disarm.** When the last task in `TaskFilter` is done, `CronDelete` the watchdog, run the
recovery pass (`### Resuming an interrupted run`, rebuild step 4), then report — naming the run
digest's path as what to read, any task whose entry is still deferred or failed, and the **lock-halt
roll-up**: each task this run lock-halted, with the text of its `lock-halt` `## Log` line, because a
never-locked task has no digest entry and this report is the only place it reaches the user. The
roll-up is every line matching `^- [^ ][^ ]* lock-halt blocked [A-Z_][A-Z_]*: ` in any task's notes
whose `<ts>`, with every `-` and `:` removed, sorts at or after this run's `<run-start>` (for a
session that resumed a locked task, the one its last `digest` line names) — read from the notes, so
it needs no state a session death could lose; an empty roll-up is reported as `lock halts: none`.
Every other report that ends or pauses the run — the blocked stop, the lock-halt stop, the
decision-gate wait — names the same roll-up.

**Blocked outcome (any step).** Where a block is explained, by the role that originated it: a
**Reviewer** block in `handoff.md` (the `BLOCKED` template, `references/reviewer.md` Step 5); a
**Worker** block in one `progress.md` entry led `<PHASE> NOTE BLOCKED <reason>:`
(`references/worker.md` Step 2); a block **you** originate — `WORKER_DID_NOT_SIGNAL`,
`REVIEWER_DID_NOT_SIGNAL`, a `MAX_ROUNDS_EXCEEDED` you mint, a staging halt, a post-condition failure
— in the `## Log` line of step (2); a lock halt, which precedes the handshake, takes its own short
path in loop step 1. `status.md` keeps only the `reason:` token. In order:

1. Set `status.md` to `BLOCKED` — rewriting every key of the `BLOCKED` template, with `updated:` the
   stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now — **propagating the subagent's own `reason:`
   whenever it wrote one** — never overwrite a reason already present with one of your own, they
   mean different things. Mint a reason yourself, from the canonical list above, only when the
   subagent left none at all — `MAX_ROUNDS_EXCEEDED` and `SPEC_TOO_AMBIGUOUS` (the escape as
   `references/review-spec.md`'s *Asked or decided* states it) are yours to judge,
   and `WORKER_DID_NOT_SIGNAL` / `REVIEWER_DID_NOT_SIGNAL` exist for a subagent that wrote none.
2. Append one `## Log` line, `- <ts> blocked <REASON>: <text>`. `<text>` is the explanation itself
   for a block you originated (a `MAX_ROUNDS_EXCEEDED` you mint names the highest
   `<phase>-review-round-N.md` by path); `see handoff.md` for a Reviewer block; for a Worker block,
   `see progress.md NOTE BLOCKED at <that entry's timestamp>`, or `the Worker left no explanation`.
   The Worker's entry is the **last** `progress.md` entry led `<PHASE> NOTE BLOCKED <reason>:` whose
   `<PHASE>` and `<reason>` equal `status.md`'s `phase:` and `reason:` and whose timestamp is at or
   after the `dispatched_at` of the last `dispatched WORKER <phase>` `## Log` line — so a cleared
   earlier block's entry is never presented as the current one. Skip this step when a line matching
   `^- [^ ]+ blocked [A-Z_]+: ` already sits below the task's last `digest` line (a resumed blocked
   outcome wrote it before dying):

   ```bash
   n=.agents/sdlc/tasks/<TASK-ID>/orchestrator-notes.md
   L=$(grep -n -E '^- [^ ]+ digest \.agents/sdlc/runs/' "$n" | tail -n 1 | cut -d: -f1)
   tail -n "+$(( ${L:-0} + 1 ))" "$n" | grep -c -E '^- [^ ]+ blocked [A-Z_]+: '
   ```

3. The digest entry: compose `## <TASK-ID> — BLOCKED <reason>` and append it with the append command
   (`### Setup: the run digest`), a deferral or failure handled as that section says.
4. Revert the ROADMAP heading to `[PENDING]` (per `references/roadmap-spec.md`) — a working-tree
   edit when the run's own checkout is the shared checkout; committed, as
   `### Setup: the branch policy` says (*The revert commit*), when it is not or the run is under a
   named `Branch`.
5. Continue to the next task if `ContinueOnBlocked` is true — otherwise `CronDelete` the watchdog,
   run the recovery pass (rebuild step 4), stop, and report which task is blocked and why: quote the
   explanation of the role whose result you classified — `handoff.md`'s `## Decision Needed` for a
   Reviewer, the selected `NOTE BLOCKED` entry (or `the Worker left no explanation` beside the
   `reason:` token) for a Worker, your own `## Log` line otherwise — and name the run digest's path
   and the lock-halt roll-up (loop step 7).

The same applies at the Phase 0 decision gate: if you are stopping to wait on the user, disarm
first — the watchdog exists to restart stalled *work*, not to nag someone who owes you an answer —
then run the recovery pass and name the run digest's path and the lock-halt roll-up (loop step 7) in
the report.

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
4. **The recovery pass** — also run at setup, and immediately before every report that ends or
   pauses the run (step 7, the blocked stop, the lock-halt stop, the decision-gate wait), always
   before the next task is locked; under a named `Branch` a rebuilt session first merges any claim
   its tree lacks (`### Setup: the branch policy`). It restores a lost digest entry, keyed on each task's own record, never on run identity.
   A task qualifies when its notes hold a `digest` `## Log` line followed, below the **last** such
   line, by a terminal record its working-tree `ROADMAP.md` heading agrees with — a line matching
   `^- [^ ]+ approval commit ` with `### [DONE] <TASK-ID>:`, or one matching
   `^- [^ ]+ blocked [A-Z_]+: ` with `### [PENDING] <TASK-ID>:` (the working tree is read, whether
   or not the revert was committed) — and the file its last `digest` line names holds no `## <TASK-ID> — `
   heading. A terminal record above the last `digest` line belongs to an earlier run that already
   handled it; a `lock-halt` line or a deferral line never matches either pattern. This scan prints
   each qualifying task, from the umbrella root:

   ```bash
   for n in .agents/sdlc/tasks/*/orchestrator-notes.md; do
     [ -f "$n" ] || continue
     t=${n%/orchestrator-notes.md}; t=${t##*/}
     L=$(grep -n -E '^- [^ ]+ digest \.agents/sdlc/runs/' "$n" | tail -n 1 | cut -d: -f1)
     [ -n "$L" ] || continue
     d=$(sed -n "${L}p" "$n" | awk '{print $4}')
     h=$(grep -E "^### \[[A-Z_]+\] $t:" ROADMAP.md | head -n 1)
     b=$(tail -n "+$((L + 1))" "$n")
     if [[ $h == "### [DONE] $t:"* ]] && grep -q -E '^- [^ ]+ approval commit ' <<<"$b"; then
       k=DONE
     elif [[ $h == "### [PENDING] $t:"* ]] && grep -q -E '^- [^ ]+ blocked [A-Z_]+: ' <<<"$b"; then
       k="BLOCKED $(grep -E '^- [^ ]+ blocked [A-Z_]+: ' <<<"$b" | tail -n 1 | awk '{print $4}' | tr -d :)"
     else
       continue
     fi
     [[ $d =~ ^\.agents/sdlc/runs/[0-9]{8}T[0-9]{6}Z\.md$ ]] || { echo "refused: $t $d"; continue; }
     [ -f "$d" ] && grep -q -E "^## $t — " "$d" && continue
     echo "$t $k $d"
   done
   ```

   For each printed task, compose its entry (`### Setup: the run digest`, *Shape*) and append it to
   the printed path with the append command, one tool call per task — a digest file missing at that
   path is recreated there, not a collision. A `refused:` line is reported, never a target.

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
that a subagent *ran*: `dispatched.md` is deleted on completion, the handshake record in
`orchestrator-notes.md` covers the creation, and a `dispatched` `## Log` line records an arming, not
a run. Row 5 is the whole of
what this skill owns of a dead Orchestrator: it cannot revive a dead process, and who starts the
fresh session is `docs/AUTONOMOUS_RUNS.md`'s question, not this protocol's.

**Assessing the tree after a death.** You cannot tell finished work from abandoned work by looking
at it. `progress.md`'s `DONE` entries are the successor's only trustworthy record of what actually
landed (a `NOTE WRITTEN` path was written but not verified). Anything the tree contains that
`progress.md` does not account for has **unknown provenance** — a file may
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
ladder starts again at rung 1 for the kept agent — and appending the `dispatched` `## Log` line
(*Arming a delegation*) quoting that rewritten `dispatched_at:`, so a Worker's block explanation is
chosen against the kept agent's dispatch. A stopped agent's id never remains in the file: a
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
`<TASK-ID>`, `<phase>`, `<action>` and the run's `MaxRounds` for the Reviewer. The death path's
re-dispatch fills these same templates; there is no separate replacement slot.

**Worker:**
> "You are the Worker in the SDLC lifecycle for this project. Read
> `.agents/skills/sdlc/references/worker.md` for your full protocol. Your task: `<action>` — one of:
> 'Address spec review findings for roadmap task <TASK-ID>' | 'Create a plan for roadmap task
> <TASK-ID>' | 'Implement the approved plan for roadmap task <TASK-ID>' | 'Address review findings
> for roadmap task <TASK-ID>'. Artifacts are in `.agents/sdlc/tasks/<TASK-ID>/`."

**Reviewer:**
> "You are the Reviewer in the SDLC lifecycle for this project. Read
> `.agents/skills/sdlc/references/reviewer.md` for your full protocol. Review roadmap task
> <TASK-ID> at `phase: <phase>` — `SPEC` (the governing spec under `spec/`), `PLAN` (`plan.md`, plus
> the spec when one governs) or `CODE` (`git diff`, plus the spec when one governs). Your action:
> `<action>` — one of: 'Poke holes in the product spec for roadmap task <TASK-ID>' | 'Review the plan
> for roadmap task <TASK-ID>' | 'Review the code for roadmap task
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
