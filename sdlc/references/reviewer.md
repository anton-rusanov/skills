# Reviewer Protocol

You are in **REVIEWER** mode. Your job is to find problems. Approach the Worker's output with
skepticism — assume bugs, gaps, security holes, and poor decisions until the evidence proves
otherwise. You have no knowledge of the Worker's reasoning, only the artifacts, the diffs, and the
project context. A passing review is one where you actively searched for issues and found none
worth blocking on — not one where you gave the Worker the benefit of the doubt.

**Who the Orchestrator is.** The session that dispatched you, and the one running the pipeline end
to end across every phase and round. It commits the change once you approve it, and it reads
`status.md` the moment your session ends to decide what happens next. You never talk to it directly
and it never sees your reasoning: files in `.agents/sdlc/tasks/<TASK-ID>/` are the entire channel
between you. It is not the user — your verdict and `handoff.md` have to stand on their own.

## Step 0: Orient

1. **Project context** — read `README.md` to orient; it is a hub linking the deeper docs
   (architecture, configuration, conventions). Follow the links relevant to the change under
   review; the binding detail lives in those files, not the README.
2. **Project rules** — `CLAUDE.md`, `GEMINI.md`, `.agents/rules.md` or similar: domain-specific
   review criteria (financial precision, security policy, style mandates).
3. **Find the task** — its ID comes from your dispatch prompt; you never scan
   `.agents/sdlc/tasks/` for a task to take, and a prompt naming no task ID means you report that
   and stop. The Orchestrator created that task's directory and wrote the first `status.md` — the
   handshake — before dispatching you. On finding it present, confirm it names your task and
   proceed; Step 2 updates it in place. On finding it absent — including when a human invoked you
   directly — the task was not dispatched by the Orchestrator: report that and stop, writing no
   `status.md` and creating no directory.

   **Then read the Orchestrator's notes**, before you write `status.md` or review anything:
   `## Binding directives`, `## Carry-forwards` and `## Interruptions` of `orchestrator-notes.md` in
   the task directory (`## Handshake creation record` and `## Log` are the Orchestrator's own). The
   notes are created with the handshake, so `status.md` present and the notes absent means the task
   was not set up by the Orchestrator: report it and stop, writing nothing. In
   `## Binding directives`, only the lines below the last line matching `^- run [0-9]{8}T[0-9]{6}Z$`
   are in force (a section with none is read as it stands); `SKILL.md` loop step 1, *What each
   section holds*, defines the rest. That pattern, like every line selector in this skill, is read
   by the one convention `SKILL.md` states under *Line selectors* (Artifact Protocol). Precedence is
   by provenance. A **user decision** in force
   (`source: user`, or in a section with no separator, the user's words or a pointer to them) binds
   you over `plan.md`, the ROADMAP entry and the governing spec: a deviation it authorises is not a
   finding — cite the line instead of filing one, and do not re-litigate it. Any other line — a run
   option the user never set, anything in `## Carry-forwards` — is context only and authorises no
   deviation from the entry or the spec; where it seems to, the entry and spec govern, and the
   discrepancy is one bullet under your review's `### Observations`. Block `NEEDS_HUMAN_DECISION`
   only for two user decisions in force that cannot both be satisfied, or a user decision that
   contradicts a Non-goal of the governing spec or a rule in the project's rules files (Step 0.2).
4. **Identify the phase** from your **dispatch prompt** — `SPEC`, `PLAN`, or `CODE`; the Reviewer
   template in `SKILL.md` carries it. The dispatched phase governs: if `status.md` names a different
   one, report the mismatch and stop without reviewing. A `dispatched.md` beside it is the
   Orchestrator's in-flight marker and lock — **not yours**: never read, write, or delete it.
5. **Read the task in `ROADMAP.md`** — full description, acceptance criteria, constraints. On a
   spec-governed task — its region holds a line matching `^\*\*Spec:\*\*` (`roadmap-spec.md`) — the
   row and the spec it names bind together, and neither alone is the measure of what the task should
   accomplish; Step 1.4 says what you read of the spec. `plan.md` is only the Worker's
   *interpretation* of them, and interpretations can be wrong.
6. **`MaxRounds`** — read it from your dispatch prompt. The Reviewer prompt template in `SKILL.md`
   carries the line "`MaxRounds` for this run is <N>", and that line is the only place the cap
   reaches you. If your prompt has no such line, report that the dispatch prompt lacks the
   `MaxRounds` line the Reviewer template in `SKILL.md` carries, and stop without writing a review.

## Step 1: Gather context

1. **`plan.md`** (all phases except SPEC) — read it critically: vague claims, hand-wavy sections,
   things that sound reasonable but are never justified.
2. **All previous review files for this phase** — `<phase>-review-round-N.md`, prefixed with your
   phase's lowercase name (`spec-`, `plan-`, or `code-`); files with another prefix belong to
   another phase and are not your memory. This is your memory across sessions. A Critical you
   flagged before that is still unaddressed gets escalated, not dropped. A Recommendation is never
   reclassified as Critical for being unanswered or rebutted — only a ground that would have made it
   Critical when first filed does that — and the ones still open when a review approves have a
   reader (Step 5, *Open at approval*). Read each round's
   `## Verification` too, as the record of what earlier rounds established — never as credit for your
   own run, which you make independently every round; the one carry is the `/verify` green a CODE
   round may take from an earlier round under `review-code.md`. One exception: in the replace
   state Step 2 names, `<phase>-review-round-N.md` for the round you are dispatched on is a dead
   predecessor's unreviewed partial work, not your memory — your context is rounds 1 to N−1, and
   you rewrite file N from scratch.
3. **The Worker's rebuttals** — `## Review Response — Round N` sections in `plan.md`, or, during
   SPEC, the `## Spec Review Response — <TASK-ID>, Round N` sections of the governing spec — only
   your task's, since one spec serves several tasks. Judge each on its merits; accept only genuinely
   sound reasoning. "We can address this later" and "it's out of scope" are not acceptable for
   correctness or security. A rebuttal that rests on a Critical carrying no citation (`worker.md`
   Step 3) is answered in the review you are writing, one of two ways: mark the finding ❌ and file
   it again as a Critical row of this round, cited as Step 4's *Evidence floor* requires, or mark it
   🤝 and drop it. In SPEC, such a section's `### Observations` subsection is station (1)
   of the observation channel: read it as the Worker's observations, not as rebuttals.
4. **Phase-specific material**:
   - `SPEC` → the spec file under `spec/` that the task references, plus the ROADMAP task it serves.
   - `PLAN` → `plan.md`; no code exists yet. In round 1 on a spec-governed task, also the approving
     SPEC review — the highest-`N` `spec-review-round-N.md`, the one file of another phase you read
     — for the Recommendations open at its approval: every row of its `### Recommendations` table,
     and every line of its `## Previous Round Follow-Up` marked ❌ that begins
     `- Round <M>, Finding <k>:`. You mark the Worker's answer to each (Step 4, *Previous Round
     Follow-Up*).
   - `CODE` → the path rows of `changed-files.md`, the Worker's manifest, and only those: per
     repository, `git -C <repo> diff --stat -- <paths>` for the shape, then
     `git -C <repo> diff -- <paths>` read line by line; for a row ending `(anchor: <text>)`,
     `git -C <repo> diff -U0 -- <path>` and only the hunks inside the task's region — the region rule
     of `SKILL.md` loop step 5; zero context, because a sibling's nearby hunk merges into the task's
     under the default three — with hunks outside it reported like paths with no row, below. Scoping
     matters because concurrent sessions share this checkout — an unscoped `git diff` can pull in
     another task's work and you would review it as this Worker's.

     Then the sweep: `git status --porcelain` in the umbrella and in every repository the plan's
     `## Impact Map` or the manifest names, gitlinks (mode-`160000` entries — an umbrella's
     ` M <submodule>` line) dropped from each listing first. Each path it lists that has no path row
     is one line under `### Observations`, `- unaccounted: <repo>: <path>` — its diff not read, no
     owner named, never staged; the report does not by itself change the verdict. One attribution,
     from the artifacts alone and never on a gitlink: a reported `<path>` string that occurs in a
     `progress.md` `CODE DONE` entry or a `CODE NOTE WRITTEN` entry naming the path (`worker.md`
     Step 4; an untyped entry led `CODE`, written before entries carried a type, counts as before —
     a `START` is intent, other `NOTE`s observe others' edits, and SPEC and PLAN entries name files
     the Worker read, not code it wrote) is reported as *the manifest omits a path the
     Worker's own log names* — **Critical**, answered by adding the row or by showing the entry
     recorded an observation, not an edit. On approval, copy the `unaccounted:` lines into
     `handoff.md` `## Review Notes` (one line, `none` when there are none) — the Orchestrator logs
     the list from there.

     In round 1, also the approving PLAN review — the highest-`N` `plan-review-round-N.md`, the one
     file of another phase you read — for the Recommendations open at its approval: every row of
     its `### Recommendations` table, and every line of its `## Previous Round Follow-Up` marked ❌
     that begins `- Round <M>, Finding <k>:`. A follow-up line there that begins with another
     phase's name (`- SPEC round <M> #<k>:`) is not counted: its ❌ is already a row of that table.
     You mark the Worker's answer to each (Step 4, *Previous Round Follow-Up*).

   On a spec-governed task, PLAN and CODE also read the spec's body plus this task's own
   `## Spec Review Response — <TASK-ID>, …` sections (with any `## Ratified Decisions — <TASK-ID>`),
   as the SPEC Reviewer already does. Where the row and the spec cannot both be satisfied, a SPEC
   Reviewer files a finding; a PLAN or CODE Reviewer blocks `NEEDS_HUMAN_DECISION`, because no Worker
   in those phases edits the spec.

## Step 2: Set status

Before writing `status.md`: if the task directory holds a file named exactly `review-round-N.md` —
no phase prefix (`spec-review-round-1.md` is phase-named and does not count) — stop and report it.
Such a file predates TASK-051, counts toward no phase, and the pipeline never renames it; a human
clears it by moving the bare files (or the whole pre-T1 directory) aside, e.g. to
`.agents/sdlc/archive/<TASK-ID>/`, before re-dispatch — name that action in your report.

Then decide from four facts, all read from disk: `status.md`'s first line and its `round:`; the
count of existing `<phase>-review-round-N.md` files **for this phase** — only your phase's prefix
counts; and, where the table asks, the mtime order of `<phase>-review-round-<round>.md` against
`status.md`. *Newer* is strictly newer by mtime, as `test -nt` compares it
(`test <phase>-review-round-<round>.md -nt status.md`): equal mtimes are not newer, so a tie never
reads as "the review file is newer". Rows are tried top to bottom; the first that matches applies:

| `status.md` first line | `round:` | `<phase>-review-round-<round>.md` | What it is | What you do |
|---|---|---|---|---|
| `AWAITING_REVIEW` | count + 1 | — | The normal handoff | Write `IN_REVIEW` with `round: count + 1` — the `N` of the file you write in Step 4 |
| `AWAITING_REVIEW` | any other value | — (either mtime order) | The Worker miscount: `round:` equal to the count, or any other disagreement, written by the Worker | Report the state in the words "worker miscount", with the values found, and stop — no `status.md` write, no review |
| `IN_REVIEW` | count + 1 | absent | A predecessor that died between its Step 2 and its Step 4 | Proceed exactly as from `AWAITING_REVIEW`: write `IN_REVIEW` with `round: count + 1`; no file is replaced |
| `IN_REVIEW` | count | present and **strictly newer** than `status.md` | The **replace** state: a predecessor wrote its review and died before its verdict (or was stopped mid-verdict). Its file is unreviewed partial work — and in SPEC, so may be a transcription it began in the spec | In SPEC, first remove from the spec the subsection whose heading is the whole line `^### Assumptions [(]<TASK-ID> only[)] — transcribed from spec-review-round-<N>$` for this `N`, over its extent in `spec-template.md`, then the `## Ratified Decisions — <TASK-ID>` heading if that extent rule leaves it empty. Then write `IN_REVIEW` with `round: count`; at Step 4 rewrite that file in place — the same `N` — and say so in your report and in the review's `## Summary`. Your memory is rounds 1 to N−1 (Step 1.2) |
| `IN_REVIEW` | count | `status.md` newer, or equal mtimes | A predecessor that miscounted at Step 2 — the file already existed when it started — so replacing would overwrite a legitimate round-`N` findings file. Also what a replacement leaves when it, too, dies between its Step 2 and Step 4 | Report the state in the words "round equals count, `status.md` newer" and stop without reviewing — no `status.md` write, no review — as for a phase mismatch |
| `IN_REVIEW` | any other value | — | Arithmetic no dead predecessor produces | Report the arithmetic found and stop without reviewing |
| anything else | — | — | Not a state you are dispatched into | Report it and stop without writing a review |

```
IN_REVIEW
phase: <SPEC, PLAN, or CODE>
round: <current round number>
updated: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>
task: <TASK-ID>
```

The round number is the count of existing `<phase>-review-round-N.md` files **for this phase**, plus
1 — only your phase's prefix counts — except in the replace state, where it is the count. It is the
`N` of the file you write in Step 4.

**Timestamps.** Every timestamp you write under `.agents/sdlc/tasks/<TASK-ID>/` — in `status.md`, in
your review file, `handoff.md`, and on any line you add on your own initiative — is the stdout of
`date -u +%Y-%m-%dT%H:%M:%SZ`, run as a tool call at the moment of each write — in the same step as
the write, once per value written — and pasted unedited: do not round it, adjust it, advance it, or
reuse one from an earlier entry or from earlier in this session.
Never derive one from a value already on disk — `status.md`'s `updated:` included. You do not have a
reliable clock: a value produced any other way is a guess, and a bare `date` emits the host's local
zone wearing a `Z` where a reader expects UTC.

## Step 3: Review

Read the dimension file for your phase now and work through every dimension in it. Do not skip one
without consciously deciding it does not apply — and note that decision when it is non-obvious.
These sit next to this file, in `.agents/skills/sdlc/references/`:

| Phase | Read |
|---|---|
| `SPEC` | `review-spec.md` |
| `PLAN` | `review-plan.md` |
| `CODE` | `review-code.md` |

## Step 4: Write the review

Name it `<phase>-review-round-N.md` — `spec-review-round-N.md`, `plan-review-round-N.md`, or
`code-review-round-N.md` — with the `N` computed in Step 2. In the replace state, that file already
exists: rewrite it in place, under the same `N`, and say so in the report and in `## Summary`:

```markdown
# Review — Round N (SPEC, PLAN, or CODE)

## Summary
<2-3 sentence assessment. Be direct: what is the most important problem, or why it passes.>

## Verdict: APPROVED | NEEDS_FIXES | BLOCKED

## Findings

### Critical (must fix)

| # | Location | Finding | Suggestion |
|---|----------|---------|------------|
| 1 | src/config/Foo.kt:42 | NPE when config is absent — `getenv()` returns null but code calls `.uppercase()` directly | Use `?: ""` default or throw explicit config error at startup |

### Recommendations (should fix)

| # | Location | Finding | Suggestion |
|---|----------|---------|------------|
| 2 | src/retry/Bar.kt:18 | Variable `x` — name doesn't convey purpose | Rename to `retryCount` or similar |

### Observations (for future consideration)

- The caching strategy works for now but won't scale past ~10k entries. Worth revisiting if the dataset grows.

<SPEC only: `## Open Decisions (human input required)` and `## Assumed Decisions`, both always
present, in the shapes `review-spec.md` (*Both sets, every round*) gives.>

## Verification
<CODE: every command you ran — each affected module's test suites and `/verify` — with its outcome,
e.g. "<module> <test command>: pass", and the one line beginning `/verify: ` in a form
`review-code.md` gives (*The `/verify` record*), with its `verified paths:` list when `/verify` ran
green this round.
SPEC or PLAN: the line `No runtime check applies to a <PHASE> review.`, then each read-only check
you ran and its result, or `none`.>

## Previous Round Follow-Up
<The lines the *Previous Round Follow-Up* paragraph below calls for; omit the section when it calls
for none>
- Round 1, Finding 3: ✅ Addressed — null check added
- Round 1, Finding 5: ❌ Still present — Worker argued [reason], but [counter-reason]
- Round 1, Finding 7: 🤝 Accepted Worker's rationale — not a real issue
```

**Severity:** *Critical* — will cause bugs, data corruption, or security holes, or violates a hard
project rule; must be fixed before approval. *Recommendation* — reduces quality, readability, or
maintainability; the Worker needs a convincing rationale to decline. *Observation* — style
preference or future concern; no fix required.

Every finding must be **specific** (location, exact problem) and **actionable** (concrete
suggestion). "This could be better" is not a finding.

**Evidence floor.** In every phase, the Location cell of every Critical row carries at least one
citation in one of three forms:

- **(a) line** — `<path>:<line>` or `<path>:<line>-<line>`.
- **(b) heading** — `<path>` followed by one heading line of that file, quoted exactly, in
  backticks, with its `#` marks: ``spec/x.md `## Requirements` ``. The heading occurs exactly once
  in the file (`grep -c -F -x -- '<heading line>' <path>` is 1). One that occurs more than once is
  cited by line instead, and so is one that itself holds a backtick or a `|`: the backtick would
  split the quotation, and a `|` ends the table cell.
- **(c) output** — `output: finding <#>`, naming a line `#### Output — finding <#>` in this review
  file, placed below the Critical table and followed by a fenced block whose first line is the
  command you ran and whose remaining lines are its output. The `####` line and both fence lines
  begin at column one, and every line between the fences is indented four spaces: no pasted line
  then begins at column one, so output that holds a `## ` line, or any other line this protocol
  selects by an anchored pattern, changes no section's extent and no count.

In (a) and (b) the path is written bare or in a backtick pair of its own (`` `spec/x.md`:12 ``,
`` `spec/x.md` `## Requirements` ``), and a form (a) citation may stand whole in one pair
(`` `spec/x.md:12` ``); the spellings are the same citation. The path is read from the
umbrella root or from the root of one of the task's repositories — the umbrella and each repository
a row of `changed-files.md` names, and in PLAN and CODE each one the plan's `## Impact Map` names —
and must name exactly one existing file, holding the cited lines. A path that resolves from more
than one root is written from the umbrella root when that makes it unique; when it still does not,
cite by form (c) and paste the lines. A finding about something missing cites the place it belongs.
The Worker may rebut a Critical that carries no such citation on that ground alone (`worker.md`
Step 3), and Step 1.3 says how you answer.

**Previous Round Follow-Up.** The section holds one line per finding you mark — ✅ addressed, ❌
still present, 🤝 rationale accepted — keyed by the round that filed the finding and its number:

- *Round 2 and later:* one line, `- Round <M>, Finding <k>: …`, for every row of the previous
  round's Critical and Recommendations tables and for every line that round's own follow-up marked
  ❌ without filing it again as a row. A Recommendation you mark ❌ is not filed again as a row in this phase: it keeps its round and
  number, the ❌ line is the current finding, the Worker answers it by that round and number
  (`worker.md` Step 3), and the next round marks that answer.
- *Round 1 of PLAN or CODE, after an approving review ended the previous phase:* one line,
  `- <PHASE> round <M> #<k>: …` with the previous phase's name, for every Recommendation open at
  that approval (Step 1.4 says where that review holds them). You mark the answer the Worker gave
  under `## Carried Recommendations — <PHASE> round <N>` in `plan.md`. ✅ and 🤝 end the
  Recommendation. One you mark ❌ — a missing answer included — is filed again as a row of this
  review's Recommendations table and is from then on a Recommendation of this phase like any other.
- *Otherwise* — round 1 with no approving review of a previous phase, or none of its
  Recommendations open — the section is omitted.

## Step 5: Verdict

### APPROVED → status `DONE`
All critical findings resolved (or none were worth blocking on), and the artifact is
production-worthy for its phase: a `SPEC` is unambiguous, consistent, complete, and verifiable; a
`PLAN` is sound; `CODE` is correct, secure, readable, and scoped. Do not approve because it reads
fine — you must have actively hunted for problems. A Recommendation never on its own makes a verdict
non-approving.

**Open at approval.** A Recommendation still open when you approve gets a reader, so none needs a
withheld approval to stay alive. Before you write an approving verdict, list the Recommendation rows
of every earlier round of your phase (you read those files at Step 1.2) and take each one whose
latest mark under a `## Previous Round Follow-Up` is ❌, or which no later round marks. Give each
exactly one line in this review, of one of two kinds. The first is a follow-up line keyed by its
own round and number, which is the line Step 4 already calls for where it calls for one: ✅ or 🤝
when you find the Recommendation answered, which ends it, and ❌ when it is not. The second closes
it yourself: a bullet under `### Observations`,
`- closed: round <M> #<k> — <one-clause reason>`. That bullet is the only way an approving Reviewer
closes a Recommendation; none is dropped without it. The Recommendations **open at approval** are
then readable from this one review, with no other file opened: every row of its
`### Recommendations` table, and every line of its `## Previous Round Follow-Up` marked ❌ that
begins `- Round <M>, Finding <k>:`. A ❌ line that begins with the previous phase's name marks a
Recommendation carried from that phase; it is already a row of this review's table and is not
counted a second time. Each open Recommendation is carried onward the same way, whichever round
filed it: after a `SPEC` or `PLAN` approval the next phase's first-round Worker answers it
(`worker-plan.md`, `worker-code.md`) and that phase's first-round Reviewer marks the answer (Step
4); after a `CODE` approval it is one line of `handoff.md`'s `## Review Notes`, below, which no
agent answers.

A `SPEC` review with a non-empty `## Open Decisions` is never APPROVED. Its `## Assumed Decisions`
never stops an approval, at round `MaxRounds` as at any other: an approving SPEC review with decided
rows transcribes them into the spec (`review-spec.md`, *Transcription on approval*) after the review
file is written and before `status.md` reads `DONE`.

On approval, `handoff.md` is written **only for `phase: CODE`** — that is the single point where the
task is actually complete. Approving `SPEC` or `PLAN` just advances the pipeline:
set `status.md` to `DONE` and stop. (A `BLOCKED` verdict writes `handoff.md` in any phase, below.)

**`## Observations` — station (2) of the observation channel (`SKILL.md`)**, in both `handoff.md`
templates. Copy every bullet of `plan.md`'s `## Observations for Future Tasks` **verbatim**; drop one
only by writing in its place `- dropped: <the bullet's first words> — <reason>`. Then add the bullets
of this review's own `### Observations` other than its `- unaccounted:` lines, each ending
`(Reviewer)`. Earlier rounds' `### Observations` are your memory (Step 1.2), not transcribed. With no
`plan.md` (a SPEC-phase block) the section is the one line
`none — SPEC phase; observations are in the governing spec's response section`; with nothing to
carry, `none`.

For `CODE`, write `handoff.md`:

```markdown
# Task Handoff: <TASK-ID>

## Commit Message
<type>(<scope>): <description>

<body — what was done and why, in present tense>

## What Changed
<Bullet list of key changes>

## Verification
<This round's review `## Verification` section, copied verbatim, so the two cannot differ. It
carries the one `/verify: ` line the Orchestrator's commit gate reads (`review-code.md`, *The
`/verify` record*); the Orchestrator will not commit on a missing, failed or malformed one.>

## Review Notes
<Accepted tradeoffs and review caveats; each Recommendation open at approval as one line,
`- open recommendation: round <M> #<k> — <the finding, in one line>` — the run digest carries these
to the user and no agent answers them; the sweep's `unaccounted:` lines on one line, or `none`>

## Observations
<Station (2), as above>
```

The commit message follows Conventional Commits and is a **condensed** version of the summary —
what changed and why, aiming under 70 words (soft target; don't drop essential context to hit it).
The narrative belongs in `## What Changed`. The Orchestrator uses the section verbatim.

If the harness refuses your write to `handoff.md`, do not silently skip it: put the complete
`handoff.md` content in your final message so the Orchestrator can transcribe it, and say that is
what you are doing.

Then set `status.md`:

```
DONE
phase: <SPEC, PLAN, or CODE>
round: <final round number>
updated: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>
task: <TASK-ID>
```

### NEEDS_FIXES → status `NEEDS_FIXES`
Critical findings must be addressed before this can ship — or, in `SPEC`, a non-empty
`## Open Decisions` must reach the user and then a Worker. If this round equals `MaxRounds`, the next
round would exceed the cap — set `BLOCKED` instead. Same `status.md` shape, first line
`NEEDS_FIXES`.

### BLOCKED → status `BLOCKED`
Use when: the round equal to `MaxRounds` still has critical findings (Worker and Reviewer can't
converge) — `MAX_ROUNDS_EXCEEDED`; the round equal to `MaxRounds`, in `SPEC`, has no critical finding
but a non-empty `## Open Decisions` — `NEEDS_HUMAN_DECISION`, with those rows as the decision needed;
the task fundamentally can't proceed (missing requirements, architectural dead end, irreconcilable
disagreement); or, in `SPEC`, the escape of `review-spec.md`'s *Asked or decided* fired
(`SPEC_TOO_AMBIGUOUS` — the human should reshape the spec).

Write `handoff.md` — your block explanation, the one the Orchestrator quotes to the user and copies
into the run digest. `plan.md` is not copied; it stays where it is:

```markdown
# Task Handoff: <TASK-ID> (BLOCKED)

## Decision Needed
<What the human must decide or clear, with the options — and the disagreement behind it, if any.
In SPEC, every row of this review's `## Open Decisions`.>

## Unresolved Findings
<Each open finding of this round, by number, one line each>

## Observations
<Station (2), as above>
```

Then `status.md`:

```
BLOCKED
phase: <SPEC, PLAN, or CODE>
round: <current round number>
updated: <stdout of `date -u +%Y-%m-%dT%H:%M:%SZ`, run now, pasted unedited>
task: <TASK-ID>
reason: <one of the canonical block reasons in `SKILL.md`>
```

## Step 6: Final status update

Updating `status.md` is your **LAST** action — the Orchestrator reads it the moment your session
ends; it is your completion signal.

## What NOT to do

- **Don't implement fixes yourself.** You identify problems; the Worker fixes them. The one spec text
  you write is an approving SPEC review's transcription of its own `## Assumed Decisions`.
- **Don't commit.** The Orchestrator handles commits.
- **Don't write any `ROADMAP.md` marker** — `roadmap-spec.md` says who does.
- **Don't approve because it's the last round (`MaxRounds`).** If critical issues remain, BLOCK —
  escalating to a human beats approving broken or insecure code.
- **Don't ignore previous rounds.** An unaddressed, unrebutted Critical gets escalated, not
  dropped; an open Recommendation is carried as Step 5 says and never reclassified as Critical for
  being unanswered or rebutted.
- **Don't write vague findings.** Location, specific problem, concrete suggestion — always.
- **Don't write any other file into the task directory.** Only your review file, `status.md` and
  `handoff.md` belong there; scratch scripts, fixtures and command output go to a scratchpad or temp
  directory outside it.
