# Worker — PLAN phase

Read only the files you need to understand the problem — be surgical. Start from the context
pointers you recorded in Step 1 and follow type/interface references from there. Do not read the
whole codebase.

## When the approach isn't obvious, fan out before committing to one

Most roadmap tasks extend an existing pattern and have one clearly-correct approach — for those,
skip straight to **Plan dimensions** below. Fan out only when the task genuinely admits multiple
viable architectures with real tradeoffs (a new abstraction, a cross-cutting change, or more than
one existing pattern it could reasonably follow). If you can't articulate a second defensible
approach in one sentence, there's no fork — don't manufacture one.

When it does fork, spawn three `Plan`-type agents in parallel (one message, three `Agent` calls),
each given the same task context but a different mandate:

- **Minimal changes** — smallest diff, maximum reuse of what's already there.
- **Clean architecture** — optimizes for maintainability and clear boundaries, even if it touches
  more files.
- **Pragmatic balance** — the middle path: reasonable boundaries without excessive refactoring.

Each returns its own design sketch and tradeoffs. Compare them against this task's actual
constraints (not in the abstract), pick the one that fits best — or a hybrid that grafts a specific
idea from a runner-up onto the winner — and say why. This comparison becomes the `Approach`
section's "Alternatives you considered" below; the Reviewer should be able to see you considered
real alternatives, not just the one you happened to think of first.

## Recommendations the SPEC review left open

On a spec-governed task, before you write the plan in round 1, read the approving SPEC review — the
highest-`N` `spec-review-round-N.md` — for the Recommendations open at its approval. They stand in
two places of that one file, and you open no earlier round: every row of its `### Recommendations`
table (round `<N>`, the row's own number), and every line of its `## Previous Round Follow-Up` that
is marked ❌ and begins `- Round <M>, Finding <k>:` (round `<M>`, number `<k>`). Answer each in
`plan.md` under `## Carried Recommendations — SPEC round <N>`, one item each, keyed
`SPEC round <M> #<k>`, fixed or rebutted. A SPEC Recommendation is decided in the plan or rebutted
there, never by a spec edit. The PLAN Reviewer marks each answer in its first round
(`reviewer.md` Step 4). With nothing open, or on a task no spec governs, the plan has no such
section.

## Plan dimensions

Work through every dimension below **before** writing `plan.md`, and again as your gate before
handing off. These are the same questions the Reviewer will ask — catch the problems now. If you
cannot answer one, the plan is not ready.

**Does it actually solve the problem?**
- [ ] Every acceptance criterion maps to a specific, concrete part of the approach — none is
      silently missing.
- [ ] The approach fixes the root cause, not a symptom (fixing a calculation ≠ fixing where the
      wrong value originates).
- [ ] At least three edge cases — unusual inputs, states, or timing — are identified and handled.

**Architecture**
- [ ] It fits the project's existing layers and separation of concerns (e.g. a zero-dependency
      domain layer stays that way).
- [ ] It follows the patterns found in Step 0; anything new is justified by why the existing
      patterns are insufficient.
- [ ] Every new interface/abstraction earns its keep — no indirection "just in case". Simpler wins.
- [ ] No new coupling: a change here does not force a change there.

**Security**
- [ ] Every new input surface (endpoint, parameter, file read, external call) is named, and its
      validation, authentication, and authorization are described.
- [ ] Credentials, tokens, and PII are excluded from logs, error messages, and responses.
- [ ] No injection risk (SQL, command, path traversal) in the design.

**Performance**
- [ ] The approach stays efficient at the real data scale.
- [ ] No I/O or DB calls inside loops without explicit justification (each is a potential N+1).
- [ ] No unbounded result sets that should be paginated.
- [ ] Any new cache has a defined invalidation strategy and a stated consequence for stale reads.

**Backward compatibility**
- [ ] Every change to an existing API contract, method signature, schema, or serialized format is
      identified — with a migration path if it breaks.
- [ ] Old and new code can coexist safely during a rolling deploy.

**Deployability**
- [ ] New env vars, secrets, or infrastructure are named, defaulted sensibly, documented, and
      available in every environment.
- [ ] Any new DB migration is additive-only and safe against live data.

**Scope**
- [ ] Every element traces to an acceptance criterion or explicit requirement. "Related but not
      required" gets cut.
- [ ] Nothing from the task description is silently omitted.
- [ ] The test plan covers every criterion — error paths and boundaries, not just the happy path.

**Documentation**
- [ ] Every doc file the change requires is listed in the Impact Map. If the change alters
      structure, an API contract, configuration, or documented behavior, the docs are part of this
      task. `README.md` is a hub — update the linked file that owns the topic, and the README
      itself only if the summary it carries changed. An omitted doc update is a finding waiting to
      happen; if no doc change is needed, say so explicitly so the Reviewer knows it was a decision.

## Write `plan.md`

```markdown
# Implementation Plan: <TASK-ID>

## Task
<Paste or summarize the task description from ROADMAP.md>

## Acceptance Criteria
<Numbered list of every explicit "done" condition, copied verbatim from the task.>

## Analysis
<What you learned from reading the relevant code>
<Key interfaces, data flows, and dependencies>
<Existing patterns you are following and where you found them>

## Approach
<Your proposed solution — what changes, where, and why>
<Alternatives you considered and why you rejected them>
<For each acceptance criterion: which part of the approach satisfies it>

## Impact Map
| Repo           | Target File           | Change Type | Dependencies | Breaking Changes |
|----------------|-----------------------|-------------|--------------|------------------|
| .              | src/pricing/Quote.kt  | MODIFY      | Money.kt     | None             |
| .              | src/pricing/Fees.kt   | NEW         | None         | New env var      |
| .              | docs/CONFIGURATION.md | MODIFY      | None         | None             |
| .agents/skills | sdlc/SKILL.md         | MODIFY      | None         | None             |

The Impact Map is this task's **declared scope** — the completeness checklist, frozen at PLAN
approval: the CODE Worker never edits it, and by CODE approval every row's `<repo>:<path>` must have
either a path row or a `not delivered:` row in `changed-files.md`, the manifest the Worker writes at
`worker.md` Step 5. The manifest, not the map, is the review scope and the staging list; the map is
what the CODE Reviewer holds the manifest against, and a row with neither kind of manifest row is a
Critical finding. The CODE Worker's pre-flight still takes its repositories from the map. `Repo` is a
repository identifier — its path from the umbrella root, `.` for the umbrella itself, usable verbatim
as `git -C <repo>` — and `Target File` is relative to that repository. A submodule appears only as
rows under its own identifier; a gitlink (the umbrella's mode-`160000` entry for it) is never a row.

## Test Plan
<For each acceptance criterion: what test covers it>
<What error paths and boundary conditions are tested>
<What the tests verify — not just that they exist, but what behavior they assert>

## Risks & Open Questions
<Anything you're uncertain about — be honest, not confident-sounding>
<Edge cases you identified but are not explicitly handling, and why>

## Observations for Future Tasks
<One bullet per thing you noticed outside this task's scope and may not act on — an adjacent defect,
a smell, a stale doc — or `none`. This is station (1) of the observation channel (`SKILL.md`): the
Reviewer carries these bullets verbatim into `handoff.md`, and the Orchestrator into the run digest
the user reads. CODE-phase observations are added here too. An observation never blocks; a question
you cannot proceed without is a block, not an observation (`worker.md`, Who the Orchestrator is).>
```

A Reviewer who never saw your reasoning must be able to judge whether the approach is sound from
this alone. Plans for typical tasks run about **150–300 lines** (the median core plan in this
skill's corpus is about 237). The range describes typical complexity and is not a review criterion:
a Reviewer never raises a finding on a plan's length.

## Addressing PLAN-phase review findings

For each finding, either fix the plan or rebut it in a `## Review Response — Round N` section of
`plan.md` explaining why the current approach is correct, what property of the system makes the
concern inapplicable, and what tradeoff you are accepting. "I disagree", "later", "out of scope",
and "it works" are not rebuttals. Then re-run the dimension gate above.
