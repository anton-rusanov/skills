# Worker — PLAN phase

Read only the files you need to understand the problem — be surgical. Start from the context
pointers you recorded in Step 1 and follow type/interface references from there. Do not read the
whole codebase.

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
section. Nothing is carried, either, when the highest-`N` `spec-review-round-N.md` is absent or its
verdict is not `APPROVED`: the plan then has no such section.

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
approval: the CODE Worker never edits it. What the CODE Worker owes each row at handoff is in
`worker-code.md` (*Gate before handoff*); what the CODE Reviewer makes of a row left without it, in
`review-code.md` (*What's missing*). `Repo` and `Target File` are the manifest's `<repo>` and
`<path>` (`worker.md` Step 5).

## Test Plan
<For each acceptance criterion: what test covers it>
<What error paths and boundary conditions are tested>
<What the tests verify — not just that they exist, but what behavior they assert>

## Risks & Open Questions
<Anything you're uncertain about — be honest, not confident-sounding>
<Edge cases you identified but are not explicitly handling, and why>

## Observations for Future Tasks
<One bullet per thing you noticed outside this task's scope and may not act on — an adjacent defect,
a smell, a stale doc — or `none`: station (1) of the observation channel (`SKILL.md`). CODE-phase
observations are added here too.>
```

The plan alone must let a Reviewer judge whether the approach is sound. Plans for typical tasks run
about **150–300 lines**. The range describes typical complexity and is not a review criterion: a
Reviewer never raises a finding on a plan's length.

## Addressing PLAN-phase review findings

For each finding, either fix the plan or rebut it in a `## Review Response — Round N` section of
`plan.md` explaining why the current approach is correct, what property of the system makes the
concern inapplicable, and what tradeoff you are accepting. "I disagree", "later", "out of scope",
and "it works" are not rebuttals. Then re-run the dimension gate above.
