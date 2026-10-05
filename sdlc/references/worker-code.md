# Worker — CODE phase

Follow the project's own development workflow (`dev-flow.md` or equivalent) if it has one. General
shape: **Atomic** work (typo/docs/config) is a direct edit → verify → done; **Structural** work
(logic/features) goes through the TDD loop below.

## Recommendations the PLAN review left open

In round 1, before you write code, read the approving PLAN review — the highest-`N`
`plan-review-round-N.md` — for the Recommendations open at its approval. They stand in two places of
that one file, and you open no earlier round: every row of its `### Recommendations` table (round
`<N>`, the row's own number), and every line of its `## Previous Round Follow-Up` that is marked ❌
and begins `- Round <M>, Finding <k>:` (round `<M>`, number `<k>`). A follow-up line that begins
with another phase's name, `- SPEC round <M> #<k>:`, is not counted: a Recommendation carried from
the SPEC phase and marked ❌ there is already a row of that table. Answer each in `plan.md` under
`## Carried Recommendations — PLAN round <N>`, one item each, keyed `PLAN round <M> #<k>`, fixed in
what you deliver or rebutted. The CODE Reviewer marks each answer in its first round (`reviewer.md`
Step 4). With nothing open there is no such section.

## TDD loop

Tests are not an afterthought — writing them first forces you to define the contract before the
implementation, which is what prevents code that only works inside the scaffolding you built for it.

**A — Define the contract in tests.** For each item in your Test Plan, write a test that calls the
interface the way a caller would (not the way you intend to implement it) and asserts the
externally observable outcome — not internal state. Create minimal stubs (empty interface, skeleton
with `TODO()`) so the suite compiles and fails.

**B — Run them and confirm they fail (Red).** A new test that passes before the implementation
exists is testing nothing — rewrite it. If *existing* tests fail, your stubs broke something — fix
that first. Tests must verify the behavior the **task** specifies, not merely that your particular
implementation doesn't crash: one that passes because you wrote both sides to agree with each other
is not a test.

**C — Implement until they pass.** Resist writing more than the tests require; over-implementation
is scope creep the Reviewer will flag.

**D — Refactor** with the tests as a safety net: naming, extraction, duplication. Re-run after each
step — if something breaks you changed behavior, not structure.

**E — Confirm everything passes, then verify end-to-end.** Run every test suite the change can
affect, not just the changed module's unit tests — a change in one module breaks another module's
integration or e2e suite (`./gradlew test`, `npm test`, … per affected module). Then run `/verify`
to exercise the change through its real runtime surface. Zero failures is the requirement; one
failure anywhere is a blocker.

## Scope discipline

Every line you write must trace to one of:
1. an acceptance criterion;
2. a supporting detail an acceptance criterion requires;
3. a test for those;
4. a doc update for structure, logic, configuration, or behavior **this task** changed.

If it traces to none of these, don't write it. This is not mechanical rule-following — it is about
not introducing unreviewed change. Source 4 is the one carve-out: keeping docs honest is in-scope
work, bounded to the parts your change actually affects.

Noticed a bug or a smell in code the task didn't authorize you to touch? **Do not fix it.** Note it
as one bullet in `plan.md` under `## Observations for Future Tasks` — station (1) of the observation
channel (`SKILL.md`), which carries it to the user through `handoff.md` and the run digest.

## Code quality bar

- **Naming** conveys purpose, not type: `retryCount`, not `n`; `tradingDay`, not `item`. Match the
  vocabulary of neighboring files. A name that forces the reader into the function body to learn
  its role is a bug in the code's communication.
- **Error handling** is explicit on every path. Trace each external call, nullable return, and
  partial write. Eliminate both "implicitly ignored" and "propagates unexpectedly": crash
  deliberately with a message, or degrade deliberately — never swallow silently.
- **No dead code, no commented-out code**, no unused imports or variables. If a redesign orphaned a
  helper, delete it.
- **No defensive code for impossible conditions.** `if (result != null)` on a function documented
  never to return null is noise. If the invariant is wrong, fix the invariant; if null is real, use
  a nullable type.
- **Observability**: errors at ERROR, expected conditions at DEBUG/INFO. Failure logs say what
  failed, why, and on which input — enough to diagnose from the log alone. Never log credentials,
  tokens, or PII.
- **Magic values** get a name; non-obvious logic gets a comment explaining *why*, not *what*.
- **Money** takes the exact numeric type the project mandates. If it mandates `BigDecimal` (check the
  README/domain rules), floating point is a correctness bug, not a style choice.

## Documentation

If the change altered structure, logic, an API contract, configuration, or documented behavior,
update the docs **in the same diff** — they go through review with the code. You are the right
agent for it: you have the whole change in context, and nothing downstream does.

- Every doc row of the Impact Map ends with a path row or a not-delivered row in `changed-files.md`.
  `README.md` is a hub linking deeper docs — edit the file that owns the topic (configuration
  reference for a new env var, architecture for a structural change, conventions for a new
  pattern), and the README itself only if its summary changed.
- For consequential decisions only, add a brief rationale linking the governing spec (e.g.
  `[rationale](spec/spec-20260525-xyz.md)`) so it can be revisited later. Don't annotate routine
  changes.
- Match the voice and altitude of the doc you're editing. Never paste plan text into docs — the
  plan is internal, the docs are for readers who never saw it.

## Addressing CODE-phase review findings

Work every finding in the latest `code-review-round-N.md`. For each, choose:

**Path A — Fix it**, and verify the fix with tests.

**Path B — Rebut it** in a `## Review Response — Round N` section of `plan.md`: why the current
approach is correct, what property of the system or task makes the concern inapplicable, and what
tradeoff you accept. Not acceptable: "I disagree" (no reasoning); "we can address this later" (for
correctness or security, later means broken code ships); "it's out of scope" (if it's in code you
touched, you own it); "it works" (working is not the standard).

**These cannot be rebutted — fix them** (when the finding carries a citation; a Critical whose
Location carries none is answered as `worker.md` Step 3 says, and may be rebutted on that ground
alone): correctness failures (logic errors, unhandled error paths,
wrong edge-case behavior); security vulnerabilities (injection, auth bypass, credential exposure —
"unlikely to be exploited" is not a defense); test-suite failures; violations of hard project rules
(monetary precision, layering invariants). Recommendation-level findings (style, naming,
readability) can be rebutted if a senior engineer on this project would read your rationale and
agree.

## Gate before handoff

- [ ] All tests pass for **every** affected module — zero failures — and `/verify` is green.
- [ ] No lint errors or warnings.
- [ ] Changes are visible in `git diff` (do NOT `git add` or `git commit`).
- [ ] `plan.md` reflects what was actually implemented (update it if the plan drifted) — the Impact
      Map excepted: it is frozen at PLAN approval, and a non-delivery is a not-delivered row in
      `changed-files.md`.
- [ ] Every doc row of the Impact Map has a path row or a not-delivered row in `changed-files.md`;
      the omission's reason is that row's note.
- [ ] Every finding from every review round is fixed or rebutted in `plan.md`.
- [ ] Every acceptance criterion is demonstrably implemented — trace each one to the code.
- [ ] Every error path has explicit handling; no unprotected races in async/concurrent code.
- [ ] Every line traces to a task requirement — no "while I was in here" improvements, no dead
      code, no commented-out code.
- [ ] Names are precise and consistent with the codebase; no unexplained hardcoded values.
- [ ] Error logs carry what failed, why, and the triggering input; no sensitive data; levels sane.
- [ ] No API contract or schema change without a migration path; no existing test removed or
      weakened to make new tests pass.
