---
name: sdlc
description: Orchestrate autonomous development with separate Worker and Reviewer agent sessions coordinated through filesystem artifacts. Use whenever the user asks to implement, plan, or review a roadmap task, address review findings, run the SDLC pipeline, or do plan-then-review development. Trigger phrases that start an Orchestrator run, which locks the task and dispatches every subagent itself: "work on the next roadmap task", "review the current roadmap task", "run the pipeline", "implement from the roadmap", "autonomous development". Trigger phrases carried by a dispatched Worker or Reviewer, which always name the task the Orchestrator dispatched them on: "create a plan for task X", "address review findings". No phrase authorizes an agent to pick its own task. Also use when the user mentions ROADMAP.md, code review rounds, or plan-review cycles.
---

# SDLC Lifecycle

Separates **spec hardening**, **planning**, **implementation**, and **review** into distinct agent
sessions coordinated through files in `.agents/sdlc/tasks/<TASK-ID>/`. Up to three review gates:
when a **product spec** governs the task, the Reviewer first pokes holes in that spec and the Worker
closes them; then the Reviewer critiques the **plan**; then the **code**. No code is written before
the plan is approved, however simple the task looks. Each session starts fresh — the Reviewer never
sees the Worker's reasoning, only the artifacts and diffs.

Two roles, auto-detected from the prompt:

| Mode | Trigger | Protocol file to read |
|------|---------|-----------------------|
| **WORKER** | "implement task X", "create a plan for task X", "address (spec) review findings for task X" | `references/worker.md` |
| **REVIEWER** | "review the plan for task X", "review the code for task X" | `references/reviewer.md` |

Every phrase in those two rows names a task, because the task ID always comes from the dispatch
prompt: an agent dispatched into either role without one reports that and stops, and no agent picks
a task for itself.

**Routing precedence.** A prompt that states its own role decides the mode: every subagent dispatch
names its role in its opening line, so a dispatched subagent never self-routes on the phrases its
action carries, and it reads its protocol file before doing anything else. A prompt that states no
role is a human at the pipeline entry point and routes to the Orchestrator, whether it names a task
ID (a bare "review the plan for TASK-052" starts an Orchestrator run, which then dispatches the
Reviewer) or names none ("work on the next roadmap task"). **That session is the Orchestrator**: it
follows the rest of this file and delegates the Worker and Reviewer sessions as subagents.

## Artifact Protocol

Everything lives in `.agents/sdlc/tasks/<TASK-ID>/` (gitignored) — except the run digest, one per
run under `.agents/sdlc/runs/` (gitignored with it):

| File | Written by | Read by | Purpose |
|---|---|---|---|
| `status.md` | Orchestrator (creates the handshake), then Worker and Reviewer | Orchestrator (the round loop, after every return); Worker (`worker.md` Step 2); Reviewer (`reviewer.md` Step 2) | The handshake (*`status.md` format*, below). Where a block is explained: the loop's *Blocked outcome*. |
| `plan.md` | Worker | Worker (`worker.md` Step 3 and its phase file); Reviewer (`reviewer.md` Step 1.1) | The implementation plan; also holds the Worker's rebuttals and its `## Observations for Future Tasks` (the observation channel, below). |
| `progress.md` | Worker | Worker (a successor, `worker.md` Step 4); Reviewer (CODE attribution, `reviewer.md` Step 1.4); Orchestrator (assessing the tree after a death; a Worker's block explanation, blocked outcome) | Append-only checkpoint log of typed entries (`DONE`, `START`, `NOTE` — `worker.md` Step 4). Lets a Worker killed mid-flight be replaced without redoing — or blindly trusting — its partial work. |
| `changed-files.md` | Worker | Worker (addressing CODE findings — its reviewed baseline, `worker.md` Step 0; rewriting it, Step 5); Reviewer (the CODE review scope, `reviewer.md` Step 1.4); Orchestrator (the staging list, loop step 5) | The manifest of what this task changed (`references/worker.md` Step 5). |
| `<phase>-review-round-N.md` | Reviewer | Reviewer (its phase's memory, `reviewer.md` Step 1.2); Worker (addressing findings, `worker.md` Step 3); Orchestrator (the decision gate, loop step 2c; the round named in a `MAX_ROUNDS_EXCEEDED` it mints) | Findings and `## Verification`, one file per round (`reviewer.md` Step 4). The next Reviewer session reads its own phase's files — this is how it "remembers". |
| `dispatched.md` | **Orchestrator only** | Orchestrator only (arming, the watchdog, `### Recovery`) | The in-flight marker and delegation lock (loop, *Arming a delegation*). |
| `orchestrator-notes.md` | **Orchestrator only** | Orchestrator (on resume, `references/orchestrator-resume.md`); Worker (`worker.md` Step 2); Reviewer (`reviewer.md` Step 0.3) | Created at loop step 1 from the template there, with five fixed headings. Binding directives, carry-forwards, the handshake creation record, the `## Interruptions` section (the death records and second-writer entries of `### Recovery`) and the `## Log` — only what no other artifact holds. Worker and Reviewer read `## Binding directives`, `## Carry-forwards` and `## Interruptions` on every dispatch (what each holds: loop step 1); no subagent writes the file. |
| `handoff.md` | Reviewer | Orchestrator (the commit gate, loop step 5; the blocked outcome; the run digest entry) | The Reviewer's terminal artifact. On CODE approval: commit message, what changed, verification, review notes, observations. On `BLOCKED`, in any phase: the decision the human must make, the unresolved findings, observations (`reviewer.md` Step 5). |
| `.agents/sdlc/runs/<run-start>.md` — the run digest | **Orchestrator only** | The user (named in every report that ends or pauses the run); Orchestrator (the append's skip test and recovery) | One entry per task at its terminal outcome, assembled from the artifacts above (`### Setup: the run digest`). Local, never committed. |

No role — the Orchestrator included — writes any other file into a task directory: scratch scripts,
fixtures and test output go to a scratchpad or temp directory outside it.

**The observation channel.** An *observation* is something a Worker or Reviewer noticed outside the
task's scope and may not act on; it never blocks. Its route is *the observation channel* — not
`orchestrator-notes.md`'s `## Carry-forwards`, which only the Orchestrator writes — and it runs by
heading through four stations. (1) The Worker writes each observation as one bullet under
`plan.md`'s `## Observations for Future Tasks` (PLAN and CODE); a SPEC-phase Worker, which has no
`plan.md`, writes them under `### Observations` in its own
`## Spec Review Response — <TASK-ID>, Round N` section of the governing spec, where the next SPEC
Reviewer reads them and the approval commit carries them. (2) The Reviewer carries them into
`handoff.md` (`reviewer.md` Step 5); the Worker writes nothing into `handoff.md`. (3) `handoff.md`'s
`## Observations` is distinct from `## Review Notes`, which holds accepted tradeoffs, review
caveats, one `- open recommendation:` line for each Recommendation still open at the CODE approval —
which no agent answers (`reviewer.md` Step 5) — and the sweep's `unaccounted:` line. (4) The run
digest carries the section to the user (`### Setup: the run digest`, *Shape*). A question the Worker
cannot proceed without is not an observation: it blocks (`worker.md`, *Who the Orchestrator is*).

**`status.md` format.** The handshake: the status on its first line, then `phase`, `round`,
`updated` and `task`, with `reason` added when the status is `BLOCKED`. The Orchestrator reads it
after every subagent returns:

```
AWAITING_REVIEW
phase: PLAN
round: 1
updated: 2026-04-27T21:43:00Z
task: TASK-003
```

The Orchestrator writes the first one (loop step 1, *Then write the handshake*). **`status.md`
carries no in-flight marker** — that marker lives in `dispatched.md`.

**Timestamps.** Every timestamp any role writes under `.agents/sdlc/tasks/<TASK-ID>/` — in
`status.md`, `progress.md`, `dispatched.md`, `orchestrator-notes.md`, a review file or `handoff.md`,
and on any line a role adds on its own initiative — is the stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`,
run as a tool call at the moment of each write — in the same step as the write, once per value
written — and pasted unedited: not rounded, adjusted, advanced, or reused from an earlier entry or
from earlier in the session. It is never derived from a value already on disk — `status.md`'s
`updated:` included. A value produced any other way is a guess, and a bare `date` emits the host's
local zone wearing a `Z` where a reader expects UTC.

**Line selectors.** Every regular expression this skill's documents tell you to match lines with,
in prose or inside a command, is an extended regular expression, and every `grep` that applies one
runs as `grep -E`.

**`round` is the *phase* round.** Round N of a phase is the round whose review is
`<phase>-review-round-N.md`, and `round:` is derived from that phase's own review files and no
other's: the count plus one at `AWAITING_REVIEW` and `IN_REVIEW`, the count at `NEEDS_FIXES` and
`DONE`. A submitting Worker and its Reviewer therefore write the same number, the handshake carries
`round: 1`, each phase starts at 1 whatever the previous phase's last round was, and none consumes
another's budget. The Orchestrator corrects an inherited `round:` that disagrees with the derivable
value before dispatching — every key of the file rewritten, `updated:` a timestamp of its own — and
records the correction as a `## Log` line in `orchestrator-notes.md`. One disagreement is evidence,
not a value to correct: `IN_REVIEW` with `round:` equal to the count and
`<phase>-review-round-<round>.md` strictly newer than `status.md` is a Reviewer that wrote its
review and died before its verdict; `references/reviewer.md` Step 2 replaces that review from
exactly this state, and correcting the round would destroy the witness. The miscount states —
`AWAITING_REVIEW` at `round:` equal to the count, and `IN_REVIEW` at `round:` equal to the count
with the review file not the strictly newer one — stay the corruption this paragraph corrects.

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

**Block reasons.** The `reason:` of a `BLOCKED` status comes from this list, whichever role writes
it. The list is **closed**: an agent that needs a reason it cannot find here blocks with the nearest
listed one and says so in its report.

| Reason | Used when |
|---|---|
| `DIRTY_WORKING_TREE` | The tree carries changes the agent's action does not explain, so finished work cannot be told from debris |
| `DEPENDENCY_NOT_MET` | A `Depends on:` / `Prerequisite:` task is not complete (`references/roadmap-spec.md`, *The completed index*) |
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

`CreatePR` is set only by the user's starting prompt: a prompt that does not ask for a PR means
false, setup never asks for it, and the value applies to every task in the run.

`MaxRounds` reaches the Reviewer through one channel only: the `MaxRounds` line of the Reviewer
prompt template (below), filled in at every Reviewer dispatch, Phase 0 included.

### Setup: checkouts and claims

*Terms.* The project's **repositories** are the umbrella and each submodule it records that has a
checkout. A repository's **shared checkout** is the one other sessions work in: the umbrella's main
worktree (the first `worktree` line of `git worktree list --porcelain`), and for a submodule the
checkout at its path inside that worktree. The run's **own checkout** is where this session runs; it
is the shared one when `git rev-parse --show-toplevel` prints that first line's path. **The branch
other sessions read** in a repository is the branch its shared checkout has checked out at setup
(`git -C <shared checkout> symbolic-ref --short -q HEAD`); no output, or no checkout there, means
the repository has none. A repository's **pull-request target** is the default branch of its
`origin`: `git -C <repo> symbolic-ref --short -q refs/remotes/origin/HEAD` with `origin/` removed,
`<repo>` being the repository's checkout inside the run's own checkout, the clone loop step 6 pushes
from; no output means the target cannot be determined.

*Where commits land.* Every commit of a run is made in the run's own checkout, on whatever is
checked out there (on `HEAD`, where no branch is); the pipeline creates and switches no branch. Only
a run whose own checkout is not the shared one does more, so that both claim commits reach the
branch other sessions read in the repository holding `ROADMAP.md`, where they read claims: it merges
the lock commit to that branch (loop step 1), and it commits a blocked task's return to `[PENDING]`
(*The revert commit*) and merges it the same way.

*The revert commit* — a blocked task's return to `[PENDING]`, committed in the run's own checkout
when that is not the shared one — carries the heading line and nothing else. The region rule is not
what stages it: by then the region usually holds a Worker's edits to the entry, which only an
approving review puts in a commit. After the heading edit, with `hl` and `tl` the number of the one
line holding `<TASK-ID>:` in `HEAD` and in the working tree: first `git diff --cached --quiet` exits
0; then one hunk of `git diff -U0 -- ROADMAP.md` is the heading's own, `@@ -hl +tl @@` — one line
out, one line in, both the anchor line. Stage that hunk alone, with loop step 5's idiom under
`keep = (r==hl && n==1 && a==tl && m==1)`, and commit. A non-empty index, or no such hunk — an edit
on the line next to the heading merges with it into one hunk, such as `@@ -hl,2 +tl,2 @@`, which
cannot be split mechanically — means **no commit**, and nothing is reset: the `[PENDING]` edit stays
in that working tree, the branch other sessions read keeps `[IN_PROGRESS]` until the user commits
the heading, and a `## Log` line and a line of the run's report say so, with the staged names or the
hunk's `@@` range. The task takes no second block.

*The `CreatePR` refusal* — only when `CreatePR` is true, once the options are resolved and before
any lock, in every repository. Tested against the repository's pull-request target: the branch the
run's own checkout has checked out there and, for a run outside the shared checkout, the branch
other sessions read there as well. A repository in which the run's own checkout is on no branch is
skipped whole, whatever its shared checkout has checked out; where only the shared checkout is on no
branch, the run's own branch is the one tested. A repository fails when a tested branch is its
target, and exactly the same when its target cannot be determined. If any repository fails, the run
ends at setup with nothing locked and one message. For each failed repository the message names it
and one of three causes: (1) the branch other sessions read is the target, naming the branch — also
what a run in the shared checkout is told, its own branch being that branch; (2) the branch of the
run's own checkout, outside the shared checkout, is the target, naming the branch; (3) the target
could not be determined. Where (1) and (2) both hold, (1) is reported. Only (2) has a remedy, and
the message says it: the repository passes from a checkout on another branch. For (1) and (3) it
says that no choice of checkout passes. It never asks for a branch name and never offers to continue
without the pull request.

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
the clock. The digest lives inside the gitignored `.agents/sdlc/`, so it is never staged, and it is
keyed by run, so concurrent Orchestrators on one checkout each create their own file; recovery may
append to another run's file. Then run the recovery pass (below) before the first lock.

*Where an entry goes.* Loop step 1 records the path, at each task's lock, as one `## Log` line of
that task's notes, `- <ts> digest .agents/sdlc/runs/<run-start>.md`. Every reader finds it with the
anchored pattern `^- [^ ]+ digest \.agents/sdlc/runs/` — the anchored form of
`grep -F 'digest .agents/sdlc/runs/'`, never another — and the **last** such line in a task's notes
is the one in force (a re-locked task holds one per run that locked it): the task's entry always
goes to the file it names, a resumed task's included, so run identity is never needed to place an
entry. A session holding no locked task and no `<run-start>` — a fresh session after a process death
— mints a new one as above, for the tasks it locks from then on.

*When.* One entry per task, written while its heading is still `[IN_PROGRESS]`: in loop step 5
between the approval commits and the `[DONE]` flip, and in the blocked outcome after its
`blocked <reason>:` `## Log` line and before the heading revert — except after a
`digest append deferred` or `digest append failed` line, when the heading turns terminal first and
recovery appends the entry. A death before the append leaves the task `[IN_PROGRESS]`, and the
session that resumes it re-runs the append as part of that step.

*Shape.* Heading `## <TASK-ID> — DONE` or `## <TASK-ID> — BLOCKED <reason>`; a line
`- written: <stdout of date -u +%Y-%m-%dT%H:%M:%SZ, run then>`; the task's
`approval commit <repo> <sha>` lines from the notes' `## Log` (matched by
`^- [^ ]+ approval commit `), or `- approval commit: none`; then, verbatim from `handoff.md` and
each demoted one heading level, `## What Changed`, `## Verification`, `## Review Notes` and
`## Observations` (DONE), or `## Decision Needed`, `## Unresolved Findings` and `## Observations` (a
Reviewer block). For a Worker or Orchestrator block:
`- explanation: <the explanation, quoted from its home>`, plus
`- observations: .agents/sdlc/tasks/<TASK-ID>/plan.md ## Observations for Future Tasks` when
`plan.md` exists. For a spec-governed task whose spec holds its ratified set —
`grep -c -E '^### Assumptions [(]<TASK-ID> only[)]' <spec>` is 1 or more (it counts headings, never
prose that quotes one) — one more line,
`- ratified set: <spec> — headings beginning ### Assumptions (<TASK-ID> only)`. You compose the
entry yourself from artifacts you have already read; it is not scripted. Two transformations only:
demotion adds one `#` to every heading line outside a fenced block, and a body line equal to
`SDLC_DIGEST_ENTRY_END` gets one leading space.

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

The path check refuses anything but a digest file: exit 2, nothing written. The lock is a directory
in `runs/`, never in a task directory; one older than ten minutes is a dead holder's and is broken,
and one held by anyone else is exit 75. Inside the lock, a missing digest file is recreated at the
same path with its header — not a collision, no clock read — and the entry is appended unless the
file already holds a `## <TASK-ID> — ` heading, so no task is ever appended twice. The quoted
delimiter disables every expansion, so text copied from `handoff.md` is never executed. Exit 0 is
appended-or-skipped, with the lock released; exit 1 is any other failure.

*A non-zero exit.* No retry: a wait buys nothing the next recovery pass does not. At a terminal
outcome, exit 75 → append `- <ts> digest append deferred: lock held` to the task's `## Log`; any
other non-zero exit → append `- <ts> digest append failed: exit <n>`; either way carry on to the
`[DONE]` flip or the revert, and name the deferral or failure, with its exit code, in the run's
report. Recovery keys on the terminal record and the heading, never on the append, so the first pass
after the fault clears restores the entry — except exit 2, which the report says aloud: a malformed
`digest` path stays `refused:` on every pass until the notes line is corrected by hand. During a
recovery pass a non-zero exit writes nothing (the task still qualifies, so the next pass retries it)
and holds up no lock; the report names each task still deferred or failed, with its exit code, in
one clause.

*The recovery pass* restores a lost digest entry, keyed on each task's own record, never on run
identity. It runs at setup, and immediately before every report that ends or pauses the run (step 7,
the blocked stop, the lock-halt stop, the decision-gate wait), always before the next task is
locked. A task qualifies when its notes hold a `digest` `## Log` line followed, below the **last**
such line, by a terminal record its working-tree `ROADMAP.md` heading agrees with — a line matching
`^- [^ ]+ approval commit ` with `### [DONE] <TASK-ID>:`, or one matching
`^- [^ ]+ blocked [A-Z_]+: ` with `### [PENDING] <TASK-ID>:` (the working tree is read, whether or
not the revert was committed) — and the file its last `digest` line names holds no `## <TASK-ID> — `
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

For each printed task, compose its entry (*Shape*) and append it to the printed path with the append
command, one tool call per task — a digest file missing at that path is recreated there, not a
collision. A `refused:` line is reported, never a target.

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
           dispatched.md absent otherwise: the run stalled and you are resuming — read
           references/orchestrator-resume.md of the sdlc skill, follow it and continue."
})
```

The prompt decides on disk, in three reads: `dispatched.md` present → the rung its elapsed time
selects, and no rung is the no-op; absent with `status.md` at `BLOCKED` → the no-op; absent
otherwise → the session is resuming (`### Recovery`, *Resuming*). A **no-op** is: no file write, no
message to the user, and no tool call beyond reading `dispatched.md`, `status.md` and the clock.
"The task this session has locked" is the directory whose `ROADMAP.md` heading this session flipped
at loop step 1.

Two limits to state to the user when you arm it: the job lives only in this session's memory, so
quitting Claude Code loses it, and recurring jobs auto-expire after 7 days.

**`CronDelete` it when the run ends** — completed, blocked, or handed back. A watchdog left armed
after the pipeline finishes will keep waking an idle session for a week.

### Loop

For each task in `TaskFilter` (ROADMAP.md order when "all"):

**1 — Find and lock the task.** Read `ROADMAP.md` and find `### [PENDING] <TASK-ID>: ...`. If it is
not `[PENDING]`, skip it with a note. Create `.agents/sdlc/tasks/<TASK-ID>/` if missing — and if
`.gitignore` does not cover `.agents/sdlc/`, add the line and stage `.gitignore` in the lock commit
below — and create `orchestrator-notes.md` in it from this template, filling `## Binding directives`
with the run's resolved options (below). A file already there (a resumed run, or a task re-locked
after a cleared block) is kept, never overwritten, and no other instruction in the pipeline creates
the file:

```
# Orchestrator notes — <TASK-ID>
This file holds only what no other artifact holds — directives, decisions, provenance. Never paraphrase a review, plan or progress file here.
## Binding directives
## Carry-forwards
## Handshake creation record
## Interruptions
## Log
```

These five are the file's only headings; add none — phases, round corrections, resumes and ladder
lines are `## Log` lines. No placeholder line goes under any heading: an empty `## Interruptions`
section *is* "no interruption", which `references/worker.md`'s "No entry, no revival" assumes.
`## Log` is the file's last section, so every other note is one line appended at the end of the
file, the one place `cat >>` is correct; `## Interruptions` has its own append discipline
(`### Recovery`, *The death record*), and so does `## Binding directives` (below). Keep the file
current: only files survive a session limit, so no decision lives solely in your context.

*What each section holds.* Worker and Reviewer read `## Binding directives`, `## Carry-forwards` and
`## Interruptions` on every dispatch, immediately after finding `status.md` (`references/worker.md`
Step 2, `references/reviewer.md` Step 0.3); `## Handshake creation record` and `## Log` are yours
alone.

- `## Binding directives` holds the resolved run options and the user decisions (below), and nothing
  else. Every user decision for the task is recorded there, pre-authorised scope included, and in no
  other section. A resolved option the user set quotes their words; one they did not set says that
  it is the default and names the rule that supplied it. A new line — a later user decision, or a
  resuming session's setup answer that differs from the one recorded — is inserted at the section's
  end, immediately before the `## Carry-forwards` line, never by `cat >>` and never by rewriting; a
  run that locks a task whose notes already exist inserts its resolved options the same way.
- `## Carry-forwards` holds context an earlier task or phase hands this one — items left for the
  Reviewer to triage, an earlier task's leftovers.
- Nothing else goes in either. Your own records — the digest path, the session model, the watchdog,
  each dispatch, each block — are `## Log` lines; a restatement of a rule of this file (e.g. "never
  dictate `round:`") is not written at all: the rule already binds you where it stands.

*User decisions.* A **user decision** is a line of `## Binding directives` that quotes the user's
words or names where the user gave them — the in-session message, or a `Resolution` cell by file,
section and row. Every user decision recorded for the task, in whichever run, binds Worker and
Reviewer over `plan.md`, the ROADMAP entry and the governing spec, whether it narrows, widens or
alters the scope as written; neither re-litigates it. Any other line — a run option the user never
set, anything under `## Carry-forwards` — authorises nothing (a triage item is a prompt to triage,
not permission): where it seems to, the entry and the spec govern, and the agent records the
discrepancy as an observation. Of two user decisions that cannot both be satisfied, the one recorded
later governs; later is lower in the section, and an option recorded more than once is read from its
lowest line. The Worker or Reviewer that meets a user decision contradicting a Non-goal of the
governing spec or a rule in the project's rules files blocks `NEEDS_HUMAN_DECISION`.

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

Then mark the task's `ROADMAP.md` heading `[IN_PROGRESS]` — your transition,
`references/roadmap-spec.md` — and **commit that flip immediately, on its own, before dispatching
anything**; when your own checkout is not the shared one, merge it to the branch other sessions read
too (`### Setup: checkouts and claims`). Other sessions read that branch, not your working tree: an
uncommitted flip signals nothing, and stashing the lock to get a merge through deletes the signal —
never do it.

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
`- <ts> lock-halt blocked <REASON>: <detail>`, with `<REASON>` from *Block reasons* —
`DIRTY_WORKING_TREE` for a staging halt, the conflict's own reason otherwise — and `<detail>` naming
what halted it: the staged names, the path and the hunk's `@@` range, or the conflict and its paths.
The leading `lock-halt` keeps the line out of the anchored `^- [^ ]+ blocked [A-Z_]+: ` pattern the
blocked outcome and recovery read, so a never-locked task is never taken for a blocked one; (d)
write no digest entry — a never-locked task has no `digest` line; (e) as the blocked outcome's step
(5): go to the next task if `ContinueOnBlocked` is true — the halt then reaches the user through the
lock-halt roll-up of the run's final report (loop step 7) — otherwise `CronDelete` the watchdog, run
the recovery pass, stop, and report the halt's reason and detail, the digest path, any task whose
entry is still deferred or failed, and the lock-halt roll-up.

**Right after the lock commit**, in this order. First append the task's `digest` line to `## Log`,
`- <ts> digest .agents/sdlc/runs/<run-start>.md` (`### Setup: the run digest`). Then, if the task
directory already holds `handoff.md`, move it to
`.agents/sdlc/archive/<TASK-ID>/handoff-blocked-<stdout of date -u +%Y%m%dT%H%M%SZ>.md` (`mkdir -p`
the directory first). Any such file is a leftover block, whatever its heading: a `[DONE]` task is
never locked again and a task resumed after an interruption is not re-locked, so an approving
`handoff.md` awaiting its commit is never moved, and loop step 5 never reads a stale one.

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
`phase: PLAN`). Then record the creation under `## Handshake creation record` — **the time you write
this record (a timestamp of its own), the phase you dispatched, and the first line you wrote** — so
a later session can tell a handshake you wrote from one a subagent left behind.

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
   - `## Open Decisions` is `None.` → no stop, even when decided calls exist: skip to the Worker
     delegation. Those decided calls reach the user through the spec, where the ratified set records
     them, and through the run digest; a later stop does not show them again.
   - Otherwise → put the asked calls to the user with `AskUserQuestion`, one question per row, each
     with the Reviewer's options and its **recommended default first, marked "(Recommended)"**, so
     defaults can be confirmed in seconds — in as many consecutive prompts as the tool's per-call
     question limit requires: one checkpoint, several prompts. Render that review's decided calls
     alongside, in a closing "any of these wrong?" question, in a prompt of its own when the last is
     full. Write each answer to an asked call into its row's `Resolution` cell. From the closing
     question write only an overturn, into the overturned `## Assumed Decisions` row's `Resolution`
     cell; "none wrong" writes nothing. If the answer does not make clear which row it overturns,
     ask again at the same checkpoint; never guess. Each answer written is a user decision: insert
     it into `## Binding directives` with a pointer to the file, the section and the row (loop step
     1).

   This is the **only** human checkpoint — the rest of the pipeline runs autonomously.

**3 — Phase 1: Plan.** Delegate to a **Worker** (action: "Create a plan for roadmap task
<TASK-ID>"), then run the round loop.

**4 — Phase 2: Code.** Same shape. Initial Worker action: "Implement the approved plan for roadmap
task <TASK-ID>". **Never read the diff or edit docs yourself**: documentation is the Worker's job in
this phase, and the Reviewer reviews it with the code.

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

The file's lifecycle, in order. The first five keys are written before the `Agent` call, with one
`## Log` line in `orchestrator-notes.md` in the same step,
`- <ts> dispatched <role> <phase> round <N> dispatched_at <value>` — `<role>`, `<phase>`, `<N>` and
`<value>` copied verbatim from the `role:`, `phase:`, `round:` and `dispatched_at:` just written,
`<ts>` a timestamp of its own. That line keeps `dispatched_at:` readable after the file is deleted,
for the blocked outcome's choice of a Worker's explanation. `agent_id:` is appended from the call's
return value the moment it returns, in the same step: subagents are dispatched unnamed, so that id
is the only handle you hold on the agent, and `SendMessage` and `TaskStop` both take it (deferred
tools: load them with `ToolSearch("select:SendMessage,TaskStop")`, as for the cron tools). A
`dispatched.md` with no `agent_id:` line — a crash inside that window, or a file left by a session
running an earlier version of this protocol — is an invalid handle: no send is attempted, and it
takes the death path (`### Recovery`). At rung 1 of the liveness ladder, after the send has
returned, record one more line,
``messaged_at: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>`` — a single key:
a send that returns on a file already carrying one rewrites that line, and the file never holds two.
`round:` at arming is the phase round — this phase's review-file count plus one
(*`round` is the phase round*) — at every arming from the round loop, and on a re-dispatch the round
the death record quotes: the same number, except when the dead Reviewer had already written file N
(the replace state of `references/reviewer.md` Step 2), where it is N, the count. Delete the file
the moment that agent's completion notification arrives.

**The four recovery rules.** Every Orchestrator applies these, resuming or not; each is stated here
and nowhere else:

1. **Never start a second Worker or Reviewer for a task while `dispatched.md` exists.** The file is
   a lock: if you believe the running agent is dead, resolve the lock deliberately (`### Recovery`)
   rather than dispatching alongside it. Two agents editing one tree is the worst outcome this skill
   can produce — worse than a stalled run — because neither one's work can afterwards be trusted or
   cleanly separated.
2. **An agent ended by a usage limit is resumed by a message to its id, not replaced.**
3. **Silence alone never leads to a replacement.** A silent agent is sent a message; an agent still
   silent after a delivered message is stopped; a replacement is dispatched only once that stop has
   completed or the agent's handle has been reported invalid. Silence is not evidence of death:
   `progress.md`'s `DONE` entries are milestone-based by design (`references/worker.md` Step 4), so
   a Worker in a single long step legitimately writes nothing for an hour or more.
4. **A successor starts on a partial tree only with a written record of the death** — the death
   record under `## Interruptions` (`### Recovery`, *The death record*), naming the phase. Written
   loosely — "some work was in progress" — it leaves the successor a tree it cannot reason about.

**How you learn an agent stopped.** The harness tells you: `Agent` calls here are asynchronous and
emit a task-notification when the agent stops. The result text, never the status field, says what
happened:

| Notification | What it is |
|---|---|
| `killed` | Produced only by `TaskStop`: the completion of the stop that issued it, never a verdict on the agent |
| `completed` or `failed` whose result text contains `Agent terminated early due to an API error` | A quota or session-limit kill — the end by usage limit of rule 2. Its transcript survives, which is what a `SendMessage` to its id resumes it from, with full context. The identical failure reports `completed` on one path and `failed` on the other, so the **text** is the discriminator |
| `completed` or `failed` without that text | A normal completion: the agent finished, and the round loop reads what it wrote to `status.md` |
| nothing | The agent is running, or the process that would tell you is gone. The liveness ladder acts on elapsed time; a session that armed the file itself is at row 4 of `### Recovery`'s table, and one that did not is resuming (*Resuming*) |

That notification is authoritative — wait for it, and classify it as `### Recovery` says
(*Classifying a notification*). Do not poll files, and do not reason about `git status` mtimes to
decide whether something is still alive.

**The liveness ladder.** Elapsed time is a read of the clock taken now, by the command *Timestamps*
names, minus the recorded field — never a count of watchdog fires, because fires are dropped, not
queued. Two rungs, in order, never skipped, each acting on `agent_id`:

- **Rung 1** — no notification has arrived, `dispatched.md` has no `messaged_at:`, and 35 minutes or
  more have elapsed since `dispatched_at:` → `SendMessage(agent_id)` carrying the liveness message
  below. *Send, then record:* when the result has returned, record `messaged_at:` (above) and write
  the ladder line (below). A send that fails — your own limit, a tool error — leaves no
  `messaged_at:`, and the next fire sends again, however many fires preceded it; a crash between the
  send and the record costs one harmless duplicate message, where the other order would cost rung 2
  stopping an agent that was never messaged.
- **Rung 2** — no notification has arrived and 35 minutes or more have elapsed since `messaged_at:`
  → `TaskStop(agent_id)`. Its `killed` is the completion of this stop and enters the death path
  (`### Recovery`).

Below rung 1's threshold a fire is a no-op, as the watchdog section defines the word; a fire
arriving after a blackout still takes rung 1, not rung 2, so a stop comes no earlier than 70 minutes
after dispatch. Row 3 of `### Recovery`'s table takes rung 1 on an observation instead of on elapsed
time; rung 2 then runs from its `messaged_at:`. A `SendMessage` or `TaskStop` result reporting no
such agent is the process-death witness — an invalid handle — and takes the death path
(`### Recovery`); that witness needs no pid bookkeeping (`owner_pid` or the like), and none is kept.

*The liveness message.* Every `SendMessage` that carries the liveness check carries this text, its
slots filled from `dispatched.md`:

> "SDLC liveness check from your Orchestrator. Your dispatch: `<action>`, phase `<phase>`, round `<round>`.
> If you have already written `status.md` as the last action of that dispatch, end your turn now without writing anything.
> Otherwise continue the dispatch from where your transcript ends — re-read any file you were
> writing when it ended before writing to it again — and finish by writing `status.md` as your
> last action. Do not reply to this message."

The message suits every receiver: an agent mid-step continues its step; an agent resumed from its
transcript continues its dispatch with the message as its next input; an agent that had already
finished when its notification was lost ends its turn without a second `status.md` write and without
a second review file. It asks for no reply: nothing an agent could send back changes what the ladder
does next.

*The ladder line.* The `SendMessage` result is an observation, recorded as one line at the end of
`## Log` in `orchestrator-notes.md`; it does not move rung 2. A result reporting that the agent had
no active task and was resumed from its transcript is recorded as a *resume*, in that word — never
"still running", never "continued running": the process is gone. A result reporting delivery to a
running agent is recorded as *delivered*, which is evidence of an active task under that handle, not
of progress. The line is

``- <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited> ladder rung 1 for <agent_id>: resumed from transcript``

with `delivered to a running agent` in place of `resumed from transcript` for the other outcome.
Neither outcome is a `## Interruptions` entry — nothing changes hands — and neither re-bases rung 2:
an agent silent for 35 minutes after a delivered message is stopped by design, the cost of a wrong
stop being bounded by `progress.md` (`references/worker.md` Step 4). The phrase `ladder rung 1 for`
is reserved for this line; no other line — in any template here or in the notes file — contains it.

**Model inheritance.** When spawning Worker or Reviewer agents via the `Agent` tool, pass the
current session's model via the `model` parameter, so that Orchestrator, Worker and Reviewer all run
on the same model tier.

**Round loop (each phase).** Only a normal completion enters it, as `### Recovery` classifies one
(*Classifying a notification*). After such a completion, read `status.md`:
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
    task <TASK-ID>"), verify `AWAITING_REVIEW` (its `round` as *`round` is the phase round* gives
    it), re-review.
  - `NEEDS_FIXES`, round == `MaxRounds` → **blocked**, reason `MAX_ROUNDS_EXCEEDED`.
  - `BLOCKED` → **blocked**, reason from `status.md`.
  - Anything else, or unchanged → **blocked**, reason `REVIEWER_DID_NOT_SIGNAL`.

**5 — Commit.** The approving CODE review records how `/verify` stands, in one of the forms
`references/review-code.md` gives (*The `/verify` record*), and the code is frozen between approval
and here, so do **not** re-run it. Read the record instead, in `handoff.md`'s `## Verification`
section (`references/reviewer.md` Step 5), from that heading to the next line beginning `## `. From
the umbrella root, this prints `accept` or the refusal:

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
paths — is an incomplete approval: do not commit — report it and re-delegate the CODE review. (If
the Reviewer reports it could not write `handoff.md`, transcribe the content it returned into
`handoff.md` yourself, then continue.)

Take the commit message verbatim from the `## Commit Message` section. **Stage explicit paths —
never `git add -A`**: concurrent sessions share this checkout, so `-A` can commit another task's
uncommitted work as part of yours. Stage exactly the path rows of `changed-files.md` — the manifest
the Worker wrote (`references/worker.md` Step 5), never the plan's `## Impact Map` — repository by
repository, one approval commit in each repository the rows name:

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

Two lines of it are load-bearing. The four `+0` make awk compare numbers: without them
`"932" >= "1582"` is true, and a sibling's hunk at a line with fewer digits than the region's first
is staged as the task's. The `d` line re-bases each kept hunk's postimage start `+a` by Σ(m − n)
over the dropped hunks: without it a sibling's `+3` above the region lands every kept hunk three
lines late, with exit 0. The same parse classifies: print `inside` for `keep`, `outside` for the
outside test above, `straddle` otherwise. The lock's new-row case (step 1) is the same parse with
`keep = (n==0) && (a>=tl-1 && a+m-1<=th+1)` and, there being no `HEAD` region, `outside` in tree
numbering only: `(m==0 || a+m-1 < tl-1 || a > th+1)`; a hunk that is neither halts the lock.
Hunk-splitting is the shared-checkout fallback: in a dedicated worktree no sibling's hunk sits
beside yours.

*The procedure.* (1) Read `changed-files.md`: path rows only — a not-delivered row is accounting,
never staged — grouped by `<repo>`; one row per path — a second anchored row for a path already
rowed halts like a failed anchor, since the first row's hunks in the index would shift the second's
numbering. (2) **For every repository that will receive an approval commit in step (3) — each named
by a path row, and the umbrella whenever any submodule is — before any commit:** first
`grep -F 'approval commit <repo> '` the notes' `## Log` — a fixed string, since an identifier can
carry a regex metacharacter — and a hit is an earlier session's commit there: that repository
is done, its rows already at `HEAD`; skip it here and in step (3), never make a second. Then
`git -C <repo> diff --cached --quiet`; a non-zero exit is someone's staging, which `git commit`
would carry into the approval commit — halt, naming the repository and the output of
`git -C <repo> diff --cached --name-only`, and never reset the index. Then, for each anchored row,
confirm the anchor count (1 in `HEAD`, 1 in the tree), compute both regions, classify every hunk and
count the inside ones. Any straddle, failed anchor count, non-empty index, second row for a path, or
anchored row with **zero** inside hunks — the row claims a change the region does not hold, and a
header-only patch makes `git apply` exit 128 — means no approval commit in any repository: set
`BLOCKED`, reason `DIRTY_WORKING_TREE`, naming the repository, the path and the hunk's `@@` range
(or "no hunk inside the region"), and stop. Selection for every repository first; commits only
after. (3) Commit in order — a repository after every repository whose identifier lies under its
path, so submodules before the umbrella — skipping the repositories step (2) found already
committed. Stage each unanchored row whole (`git -C <repo> add -- <path>`, deletions included), pipe
each anchored row through the idiom, and in the umbrella `git add -- <submodule identifier>` for
every submodule that received an approval commit in this step — the gitlink, by this rule alone and
never from a row; an umbrella with no rows still commits when a submodule did, carrying the gitlink
alone. Commit, then append to `## Log` one line containing `approval commit <repo> <sha>`, `<sha>`
the output of `git -C <repo> rev-parse HEAD`. (4) The digest entry: compose `## <TASK-ID> — DONE`
and append it with the append command (`### Setup: the run digest`), a deferral or failure handled
as that section says; a resumed step 5 re-runs it under its skip test. (5) The `[DONE]` flip, below.
(6) Copy the sweep's reported list — the `unaccounted:` line of `handoff.md` `## Review Notes` —
into one `## Log` line; those paths stay in the tree, uncommitted.

Then mark the ROADMAP heading `[DONE]` — your transition per `references/roadmap-spec.md` — always
as a **follow-up** commit, never an amend, staged by the region rule under `<TASK-ID>:` (the
existing-row case), so the approval commit's path set stays the manifest's and nothing else. A
straddle here, with the approval commits already made, leaves the flip unstaged and the heading
`[IN_PROGRESS]`: report it to the user with the `@@` range; it does not block the run.

**6 — Integrate.** The commits are where *Where commits land* put them
(`### Setup: checkouts and claims`). If that is `master` (a solo project where the PR flow is
retired), committing there is correct; what is never automatic is the **push**. Act on `CreatePR` as
the starting prompt set it (do not ask):
- **false (default)** → stop at the local commit and report. The user reviews and pushes.
- **true** → in each repository that received an approval commit, push the branch that commit landed
  on and open a PR against that repository's pull-request target (*Terms*), building the body from
  `handoff.md` (`## What Changed`, `## Review Notes`). If a PR already exists, push to it instead of
  opening a duplicate. Report the URL.

**7 — Disarm.** When the last task in `TaskFilter` is done, `CronDelete` the watchdog, run the
recovery pass (`### Setup: the run digest`), then report — naming the run digest's path as what to
read, any task whose entry is still deferred or failed, and the **lock-halt roll-up**: each task
this run lock-halted, with the text of its `lock-halt` `## Log` line — the only place a never-locked
task reaches the user. The roll-up is every line matching
`^- [^ ][^ ]* lock-halt blocked [A-Z_][A-Z_]*: ` in any task's notes whose `<ts>`, with every `-`
and `:` removed, sorts at or after this run's `<run-start>` (for a session that resumed a locked
task, the one its last `digest` line names); an empty roll-up is reported as `lock halts: none`.
Every other report that ends or pauses the run — the blocked stop, the lock-halt stop, the
decision-gate wait — names the same roll-up.

**Blocked outcome (any step).** Where a block is explained, by the role that originated it: a
**Reviewer** block in `handoff.md` (the `BLOCKED` template, `references/reviewer.md` Step 5); a
**Worker** block in one `progress.md` entry led `<PHASE> NOTE BLOCKED <reason>:`
(`references/worker.md` Step 2); a block **you** originate — `WORKER_DID_NOT_SIGNAL`,
`REVIEWER_DID_NOT_SIGNAL`, a `MAX_ROUNDS_EXCEEDED` you mint, a staging halt — in the `## Log` line
of step (2); a lock halt, which precedes the handshake, takes its own short path in loop step 1.
`status.md` keeps only the `reason:` token and holds no explanation. In order:

1. Set `status.md` to `BLOCKED` — rewriting every key, `reason:` included (*`status.md` format*),
   with `updated:` a timestamp of its own — **propagating the subagent's own `reason:` whenever it
   wrote one**: never overwrite a reason already present with one of your own, they mean different
   things. Mint a reason yourself, from *Block reasons*, only when the subagent left none at all:
   `MAX_ROUNDS_EXCEEDED` and `SPEC_TOO_AMBIGUOUS` are yours to judge, and `WORKER_DID_NOT_SIGNAL` /
   `REVIEWER_DID_NOT_SIGNAL` are for a subagent that wrote none.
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
   edit when the run's own checkout is the shared checkout; committed, as *The revert commit* says
   (`### Setup: checkouts and claims`), when it is not.
5. Continue to the next task if `ContinueOnBlocked` is true — otherwise `CronDelete` the watchdog,
   run the recovery pass, stop, and report which task is blocked and why: quote the explanation of
   the role whose result you classified — `handoff.md`'s `## Decision Needed` for a Reviewer, the
   selected `NOTE BLOCKED` entry (or `the Worker left no explanation` beside the `reason:` token)
   for a Worker, your own `## Log` line otherwise — and name the run digest's path and the lock-halt
   roll-up (loop step 7).

The same applies at the Phase 0 decision gate: if you are stopping to wait on the user, disarm
first, then run the recovery pass and name the run digest's path and the lock-halt roll-up (loop
step 7) in the report.

### Recovery

*Resuming.* You are **resuming** when either of two things holds: (1) you are asked to act on a task
whose `ROADMAP.md` heading reads `[IN_PROGRESS]` and whose handshake you did not write in this
session — a session that cannot tell is resuming, and so is a woken session that can no longer name
the task it locked; or (2) you are woken, by the watchdog or by the user, and find your locked task
with no `dispatched.md` while the run has neither ended nor stopped to wait for the user. A resuming
Orchestrator reads `references/orchestrator-resume.md` before anything else; no other session reads
it. Everything below is what every Orchestrator applies, resuming or not.

*Classifying a notification.* Every notification or tool result is first matched by its `agent_id`
against `dispatched.md` and against the `agent_id` each death record in `## Interruptions` quotes;
one from an id that neither names is one `## Log` line and nothing else, whatever its kind — it is
not this task's dispatch. Then classify it on its kind, its result **text** and the disk state: rows
are tried top to bottom, and the first whose observation matches applies. The order is load-bearing
twice: the `killed` that completes a second-writer stop arrives from the written-off agent's id —
exactly the id row 2 matches — so below row 2 it would order a second stop, this time against the
kept agent; and a written-off agent that reports the API-error text is still a second writer, which
row 3's message would resume beside the kept agent.

| # | What you observe | What it means | What to do |
|---|---|---|---|
| 1 | A `killed` notification | The completion of the stop that issued it. Never a verdict on the agent. Which stop is read from the id: from an `agent_id` a death record quotes and `dispatched.md` does not name, it is the second-writer stop of the written-off agent; from the `agent_id` `dispatched.md` names, it is the second-writer stop of the named agent when this session issued that stop at row 2, else rung 2's stop — and a `killed` this session did not issue (a human stopped the agent) is rung 2's stop. A `killed` lands only in the session holding the handle, so "which stop" is what this session issued moments before | Second-writer stop: write the second-writer entry and put `dispatched.md` in the post-state (*A second writer*); stop nothing further. Rung 2's stop: the death path (below) |
| 2 | A `completed` or `failed` notification, or a `SendMessage` result reporting delivery or resume — never a `killed`, and never the result of the stop or message this step itself just issued — from an `agent_id` that `dispatched.md` does not name and that a death record quotes | An agent you wrote off is alive: two writers on one tree | `TaskStop` one of them at once — which one, *A second writer*; its `killed` is row 1's second-writer branch. If the surfacing observation was the *kept* agent's completion notification, classify it by this table at once; the stopped agent's own notification needs nothing further |
| 3 | A `completed` or `failed` notification whose result text contains `Agent terminated early due to an API error` | The end by usage limit of rule 2 (*The four recovery rules*). The text, never the status field, is the discriminator — the identical failure reports `completed` on one path and `failed` on the other | Rung 1 on the observation: `SendMessage(agent_id)` with the liveness message, before anything destructive. `dispatched.md` stays — the dispatch is still outstanding — and, after the send has returned, records `messaged_at:`; the resumed agent's eventual notification is classified by this table |
| 4 | No notification, `dispatched.md` present, and this session armed it | You have not received its completion notification; the liveness ladder decides whether to ask | The ladder, on elapsed time from the field it names, under rules 1 and 3 |

Every other notification — neither `killed` nor carrying the API-error text — is a normal completion
and goes to the round loop, so no death ever reaches `WORKER_DID_NOT_SIGNAL` or
`REVIEWER_DID_NOT_SIGNAL`; a `failed` without the text is a finished agent that did not signal, by
design.

*The death path.* Two things enter it, and nothing else does (rule 3): the `killed` of rung 2's stop
(row 1), and an invalid handle in either of its forms (*The liveness ladder*; *Arming a
delegation*). Whichever session meets one — the session that armed the dispatch or a resuming one —
then does four things, in this order, each as the paragraph below it says: assess the tree, write
the death record, delete `dispatched.md`, re-dispatch the same action.

*Assessing the tree after a death.* The tree is the umbrella and each repository the plan's
`## Impact Map` or the manifest names — the repositories the dead subagent could have touched.
Changes elsewhere are a concurrent session's, not your casualty's; do not attribute them to it and
do not act on them. You cannot tell finished work from abandoned work by looking at it:
`progress.md`'s `DONE` entries are the successor's only trustworthy record of what landed (a
`NOTE WRITTEN` path was written but not verified), and anything else the tree contains has **unknown
provenance**. Say so explicitly — in the death record's *re-verify* field, and in a `## Log` line in
`orchestrator-notes.md` when it needs more words than the entry holds — and name what the successor
must re-do or re-verify.

*The death record* is written under `## Interruptions` in `orchestrator-notes.md` before
re-dispatching. Every entry under that heading — a death record or a second-writer entry — opens
with `- ` followed by ``<stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>``, the
time you write it; then its kind and fields. In the block below, `<opener>` stands for that
marker-plus-placeholder — a template by reference, not a field:

```
- <opener> death — dispatch: role `<role>`, action `<action>`, phase `<phase>`, round `<round>`, agent_id `<agent_id>`, dispatched_at `<dispatched_at>`[, messaged_at `<messaged_at>`] (quoted from dispatched.md before deleting it); left behind: <files, from progress.md and the tree and `changed-files.md`>; re-verify: <what the successor must not trust>
- <opener> second writer — stopped `<agent_id>` (touched: <files>); kept `<agent_id>` (touched: <files>)
```

The death record's `dispatch:` fields are quotations of what `dispatched.md` recorded — every field
of the file it closes, `messaged_at` only when the file carried one — copied verbatim before the
file is deleted, because the entry is the only place the dispatch survives; they are recorded facts,
not clock reads, and the quoted `phase` and `round` are the phase *and the round* it died in.
`left behind` and `re-verify` belong to the death record alone; the second-writer entry carries the
two ids and the files each had touched. **Append discipline:** insert the entry immediately before
the next `## ` line after `## Interruptions`, or at end of file when no `## ` line follows — never
by `cat >>`, and never by re-emitting the heading. **Reader's rule,** once: the entries are the
lines between `## Interruptions` and the next `## ` heading (or end of file); `references/worker.md`
Step 0 reads the quoted `phase` there.

*A second writer.* An agent you wrote off can still surface alive — it may simply have been inside
one long, silent unit of work — and then there are two writers on one tree: row 2 of the table,
which stops *one* of them at once. On the stop's `killed`, record in `## Interruptions`, as an entry
in the format above, which one you stopped, which one you kept, and which files each had touched.
*Which one to keep:* the agent whose handle this session holds — one it dispatched or resumed; an
agent it can neither message nor stop is one no rung can recover, and keeping it re-enters the death
path and dispatches a third agent beside it. When both handles are held, keep whichever agent's
context matches the tree as it now stands. *Post-state:* after the stop, rewrite `dispatched.md`, in
both branches, to exactly the kept agent's dispatch — its `role`, `action`, `phase`, `round`,
`agent_id` and `dispatched_at:`, quoted from the death record that wrote it off when the kept agent
is the written-off one, and from the file's own lines when the kept agent is the one the file
already names — never carrying `messaged_at:`, so the ladder starts again at rung 1 for the kept
agent — and appending the `dispatched` `## Log` line (*Arming a delegation*) quoting that rewritten
`dispatched_at:`, so a Worker's block explanation is chosen against the kept agent's dispatch. A
stopped agent's id never remains in the file: a send to a stopped agent resumes it from its
transcript, and there are two writers again. (For a kept written-off agent rung 1 fires at the next
watchdog tick, its copied `dispatched_at:` being long past: harmless, and bounded by rung 2.)

*Re-dispatch.* A subagent that died spends no round: it produced no review and no submission, so
never roll the round counter forward for it. The test: the successor — re-dispatch or resume —
carries the same `round:` as the dead dispatch's `dispatched.md`, and when that successor returns,
`status.md`'s `round:` equals that number and this phase's `<phase>-review-round-N.md` count is no
greater than it. *Re-dispatch the same action* means: fill the same subagent template — Worker or
Reviewer, below — verbatim from the `role`, `action`, `phase` and `round` the death record quotes,
with `MaxRounds` from the notes' `## Binding directives` as at every Reviewer dispatch, and arm a
fresh `dispatched.md` carrying the quoted `round` — unless `status.md` already carries that
dispatch's own completion write: a first line the round loop acts on for that role (a Worker's
`AWAITING_REVIEW` or `BLOCKED`; a Reviewer's `NEEDS_FIXES`, `DONE` or `BLOCKED`) with `round:` equal
to the quoted round. Then the agent finished before it was written off: say so in the death record's
`left behind`, delete `dispatched.md`, and the round loop continues from `status.md`. A Reviewer
re-dispatched by this rule finds `status.md` at `AWAITING_REVIEW` or at the `IN_REVIEW` its
predecessor wrote, and `references/reviewer.md` Step 2 says what it does with each. A replacement
Reviewer that itself dies between its Step 2 and Step 4 leaves the state the next replacement
reports and stops on, so a double death blocks the run with `REVIEWER_DID_NOT_SIGNAL` — two death
records for one round tell the human which history it was.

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
