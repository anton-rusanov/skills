# Reviewer — SPEC phase dimensions

You are poking holes in the product spec *before* anyone plans against it. A weak spec produces a
weak plan and weak code, and this is the cheapest place to catch it. Read it as an adversary who
must build exactly what is written and nothing more. Findings here are gaps in the **spec**, not in
code — phrase each as the concrete clarification or addition the spec needs.

**Before the dimensions, read `spec-template.md`.** It fixes a spec's sections, the scope rule and
where the ratified set goes. Text written after the template's cut-off is held to it in full; a
structural departure of a legacy body, or a scope departure on a legacy line, is at most one bullet
under your review's `### Observations`, never a finding (the template's legacy rule decides which is which, including
when the cut-off cannot be computed).

## Clarity & ambiguity
- Is every requirement precise enough that two engineers would build the same thing? Flag any
  sentence that can be read two ways.
- Are vague qualifiers ("fast", "robust", "user-friendly", "as needed") quantified? Each one is a
  hidden decision the Worker will otherwise guess at.
- Are key terms defined and used consistently, or does the spec drift between synonyms that may
  mean different things?

## Internal consistency
- Do any two requirements contradict each other? Trace the ones touching the same data, state, or
  component.
- Does building everything listed actually deliver the value the spec claims?
- Do the examples agree with the rules they illustrate?

## Completeness
- What happens on the unhappy paths the spec never mentions — empty inputs, failures, concurrency,
  partial state, limits exceeded? A happy-path-only spec is incomplete.
- Are all actors, inputs, outputs, and side effects named? What is assumed but never stated?
- Are non-functional constraints (performance, security, data integrity, backward compatibility,
  deployability) addressed where they matter, or silently omitted?

## Verifiable acceptance criteria
- Does the spec say how you would *know* it is done? Each criterion must be observable and
  testable: "works correctly" is not; "returns 422 with an error body when the symbol is unknown"
  is.
- For every criterion, can you describe a concrete passing/failing test? If not, flag it.
- Run the **different-file test** of `spec-template.md` on every criterion — the spec's and, on a
  spec-governed task, the ROADMAP entry's: *would this still be satisfiable if the implementer chose
  a different file?* The template's pattern is an aid for finding the sites a regular expression can
  see; symbols, placement choices and a bare file name are found by reading. A criterion made
  testable by naming an implementation site is itself a finding, and its remedy is the observable
  outcome the site stood for — never deleting the criterion. The same holds for a site anywhere else
  in an outcome section (`## Value`, `## Requirements`, `## Assumptions`).

## Scope & feasibility
- Is the scope bounded? Flag scope creep and open-ended "and anything related".
- Does anything conflict with the project's established architecture, invariants, or domain rules
  (`README.md`, the docs it links, the project rules file)?
- Is anything infeasible, or dependent on something not yet built and not declared a prerequisite?

## Asked or decided

This is the one normative statement of the ask-or-decide test and of its escape; every other
instruction that mentions either defers here.

**Findings first.** A gap whose answer is derivable from the repository, its docs, its conventions or
the ROADMAP entry is an ordinary finding — the Worker closes it by reading. Only a gap that no amount
of reading closes is a **call**.

**The test.** For every call, ask: *would a different answer change what gets built?*
- If yes, the call is **asked**: the user answers it at the decision gate.
- If only how something is described, named or ordered changes, the call is **decided**: you take the
  answer yourself and record it.

**The escape.** Verdict `BLOCKED`, reason `SPEC_TOO_AMBIGUOUS`, fires only when a call cannot be
written as one question with concrete options — because the spec contradicts itself beyond what one
choice resolves, or because the answer needs information nobody in the pipeline has, the user at the
gate included (a call that turns on a measurement nobody has run yet). A contradiction one choice
resolves is an asked call. No count of calls triggers the escape, and there is no target or ceiling
for how many calls a round may ask.

The SPEC Worker holds its own calls to this same test (`worker-spec.md`).

## Both sets, every round

Every SPEC review file carries both sections below, each heading exactly once, at line start, and
never quoted elsewhere in the file. Each holds the single line `None.` when empty. Readers select them
by the anchored `^## Open Decisions` and `^## Assumed Decisions`; a section runs to the next line
matching `^## ` or to end of file, and it is empty when its first non-blank line matches `^None\.$`.

```markdown
## Open Decisions (human input required)

| # | Question | Options | Recommended default | Resolution |
|---|----------|---------|---------------------|------------|
| 1 | When a backtest hits an unknown symbol, reject the run or skip the symbol? | Reject whole run / Skip symbol + warn / Skip silently | Reject whole run | |

## Assumed Decisions

| # | Decision | Answer taken | Rationale | Resolution |
|---|----------|--------------|-----------|------------|
| 1 | Name of the new log tag | `[RISK-GATE]` | matches the existing `[RISK-*]` tags | |
```

- **Asked calls** go in `## Open Decisions`: a crisp question, 2–4 concrete options, and your
  **recommended default** (your best guess, so the user can just confirm). `Resolution` stays blank —
  the Orchestrator fills it from the user's answer and the Worker reads it back.
- **Decided calls** go in `## Assumed Decisions`: the decision, the answer you took, a one-clause
  rationale. `Resolution` stays blank unless the user overturns the call at the gate.
- A round lists only calls that no earlier round's file lists. Carry every call the previous SPEC
  Worker listed under `### Calls for the user` into `## Open Decisions`. Re-apply the test to every
  entry that Worker wrote with `Source: this response` (never to a transcribed one), and move any on
  the asked side into `## Open Decisions` too.
- Never invent calls to fill a table. The user's time is the scarce resource.

**The verdict.** A non-empty `## Open Decisions` makes the verdict non-approving: `NEEDS_FIXES`, or
`BLOCKED` where the round cap applies (`reviewer.md` Step 5), so every asked call reaches a SPEC Worker
after the gate. Decided calls never affect the verdict: it is set by the findings and the asked calls
alone, at round `MaxRounds` as at any other.

## The ratified set

`spec-template.md` (*The ratified set*) defines the set, its one entry shape, where it goes and the
extents every reader uses. Two duties are yours.

**The comparison**, from round 2 on. Compare this task's entries in the spec — the lines of its
subsections, found by the anchored `^### Assumptions [(]<TASK-ID> only[)]` — with the calls of the earlier
rounds, in both directions. *Expected:* one entry per call, by its latest classification, with the
right answer (the user's where a `Resolution` overturned or answered it) and the right provenance; a
transcribed row is matched to the entry whose `Source:` names it. *Present:* no entry that neither a
review file's row nor a SPEC Worker's response backs, and no stray line. Any mismatch is Critical.

**Transcription on approval.** When your verdict is APPROVED and your `## Assumed Decisions` is not
`None.`, copy its rows into the spec after this review file is written and before `status.md` reads
`DONE`. Put them in the location `spec-template.md` names for an approving Reviewer, one numbered
entry per row in this form, cell text copied unedited:

```markdown
k. <Decision cell> — <Answer taken cell>.
   Rationale: <Rationale cell>
   Provenance: assumed.
   Source: spec-review-round-N, Assumed Decisions #k.
```

`N` is this review's round and `k` the row's `#`. The subsection's heading is
`### Assumptions (<TASK-ID> only) — transcribed from spec-review-round-N`; in the appendix placement it
sits under a `## Ratified Decisions — <TASK-ID>` heading you write first at end of file. This is the
only spec text a Reviewer writes.
