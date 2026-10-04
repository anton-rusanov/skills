# Worker — SPEC phase (address spec review findings)

You are closing the gaps the Reviewer found in the **product spec**, not planning, designing, or
writing code. The output is an improved spec file under `spec/`, left unsubmitted for re-review. No
`plan.md` exists yet and you write none.

Read every `spec-review-round-N.md` (highest N = current findings, earlier rounds for context) and
the spec file the task references — that file is what you edit. Read `spec-template.md` first: new
text you write is held to its skeleton and its scope rule, and a legacy body is never restructured
to it (its legacy rule).

**First, apply the human's decisions.** In the latest `spec-review-round-N.md`, a filled-in
`Resolution` cell is a call the user already made through the Orchestrator's decision gate — in
`## Open Decisions` an answer to an asked call, in `## Assumed Decisions` an overturn that replaces
the Reviewer's answer. Treat each as ground truth: write it into the spec as a definite requirement.
Do not re-litigate it or substitute your own preference.

**Then write the ratified set of the round that reached you**, in the shape and location
`spec-template.md` (*The ratified set*) fixes: one numbered entry per call, in a subsection headed
`### Assumptions (<TASK-ID> only) — added in round M` (`M` the round you submit) — every row of that
review's `## Assumed Decisions` (`Provenance: user.` where a `Resolution` overturned it, otherwise
`Provenance: assumed.`) and every answered `## Open Decisions` row (`Provenance: user.`), each with
its `Source:`. Entries only: the subsection is the last thing in the section that holds it (your
response section, or the body's `## Assumptions` for a single-row spec), or is followed by a `###`
heading. If a call you recorded earlier as `assumed` was moved into
`## Open Decisions` and answered, delete your earlier entry (its extent in the template) and write
the `user` entry — one entry per call, by its latest classification.

Then work the remaining findings:

**Path A — Fix it.** Edit the spec so the gap is gone: make a vague requirement precise, reconcile
a contradiction, add the missing requirement, turn an unverifiable acceptance criterion into a
testable one. Match the spec's existing voice and structure — you are editing a document someone
will use, not pasting review text into it.

**Path B — Rebut it.** If the finding is wrong or the wording is already correct, add a
`## Spec Review Response — <TASK-ID>, Round N` section **to the spec file** explaining why — qualified
by the task, since one spec can govern several. Substantive
reasoning only: "I disagree" and "out of scope" are not acceptable against genuine ambiguities,
contradictions, or unverifiable criteria — those must be fixed.

**Record what you noticed.** Anything outside the task's scope that you may not act on goes as one
bullet under a `### Observations` subsection of your own `## Spec Review Response — <TASK-ID>, Round N`
section (add the section if you have no rebuttal to put in it). With no `plan.md` in this phase, that
is station (1) of the observation channel (`SKILL.md`): the next SPEC Reviewer reads it with the
spec, and the approval commit carries it. It never blocks.

**Hold your own calls to the test.** Any gap you close that is a call goes through the
ask-or-decide test of `review-spec.md` (*Asked or decided*), which defines both and which this file
does not restate:
- A call on the decided side is an entry of the ratified set with `Provenance: assumed.` and
  `Source: this response.` That entry is its only record: your response prose cites it by number
  ("decided; see Assumption 21") and never restates it as a call. This is the user's cheap second
  catch — they see which calls you made on their behalf without being interrupted for each one.
- A call on the asked side you do not decide. List it under a `### Calls for the user` subsection of
  your response section, with the question, concrete options and a recommended default. Wherever the
  spec text needs a value meanwhile, use that default and say that it awaits the user. The next SPEC
  Reviewer carries it into `## Open Decisions`.

Keep the spec on *what* and *why*: `spec-template.md`'s scope rule says where implementation sites may
go. The *how* belongs in `plan.md`, which comes later.

When the spec is sound, go to **Step 5** of `worker.md` and set `AWAITING_REVIEW` with
`phase: SPEC`. Do not advance to planning or code.
