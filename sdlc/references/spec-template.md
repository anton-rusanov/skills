# Spec template

Read this before you write or edit a spec, whoever you are: the session that authors a spec at the
project's spec-authoring step, a SPEC Worker closing findings (`worker-spec.md`), or a SPEC Reviewer
checking one (`review-spec.md`). It fixes the sections a spec has, what may be written in each, and
where the decisions made while hardening a spec are recorded.

**Line selectors.** Every "a line matching `…`" in this file, and each of them another file of this
skill restates, reads the same as a basic and as an extended regular expression, so `grep`,
`grep -E` and awk select the same lines: a literal parenthesis is written `[(]` or `[)]`, and a
repetition `[0-9][0-9]*`, never with `+` or `{m,n}`. The scope rule's pattern is the one exception:
it is stated as the `grep -E` command it runs as.

## The skeleton

```markdown
# <Title>

## Value
What changes, for whom, and why now.

## Requirements
What the system must do, stated as observable behaviour.

## Acceptance criteria
How anyone can tell it is done: each criterion an observable, testable outcome.

## Non-goals
What this spec does not cover. `None.` when empty.

## Assumptions
What the author took as given. `None.` when empty.

## Context
Optional. Evidence: what exists today, measurements, prior incidents, file and code references.

## Spec Review Response — <TASK-ID>, Round N
## Ratified Decisions — <TASK-ID>
Appendices, in the order they are written.
```

The first five sections are mandatory and come in this order; `## Non-goals` and `## Assumptions`
hold `None.` when empty. `## Context` is optional and comes after them. Everything after that is an
appendix, and there are two kinds, both qualified by the task, since one spec can govern several:

- `## Spec Review Response — <TASK-ID>, Round N` — a SPEC Worker's response to round `N`'s review
  (`worker-spec.md`).
- `## Ratified Decisions — <TASK-ID>` — the parent heading an approving SPEC Reviewer writes before it
  transcribes its own decided calls (`review-spec.md`, *Transcription on approval*). It counts as a
  review-response appendix for every rule in this file.

Appendices are appended at end of file as they are written; none is moved or reordered later.

## The scope rule

A spec states what is built and why; the plan decides where. Two classes of reference are kept
apart:

- An **implementation site** is a `file:line` in any file, a source-code path, a function, class or
  other symbol internal to the implementation, or a placement choice (which module or document a new
  behaviour is put in). Example: a criterion that cites a line range of a Kotlin source file, such as
  "the assertion at `SignalExecutor.kt:219-226` is kept".
- A **named interface element** is something a user or another agent produces, reads or invokes at
  the system's boundary: an artifact and its shape, an endpoint, a config key, a CLI command, a log
  tag. Example: the config key `TRADE_BROKER_TYPE`, or the artifact `status.md` and its first line.

Implementation sites appear only in `## Context`, `## Non-goals` and the appendices (a
`## Ratified Decisions — <TASK-ID>` appendix included). `## Value`, `## Requirements`,
`## Acceptance criteria` and `## Assumptions` — the four outcome sections — state observable outcomes
and may name interface elements.

**The different-file test** — *would this still be satisfiable if the implementer chose a different
file?* — is applied to implementation sites only. A criterion that fails it has fixed a placement the
plan should have chosen; its remedy is the observable outcome the site stood for, never deleting the
criterion. One case is not a placement choice: naming the existing single authority a rule must live
in (for example, "the ROADMAP format specification defines the field") is the outcome itself.

The rule applies to a spec's sections as above and, for a spec-governed ROADMAP entry, to the
entry's acceptance criteria: the `- ` bullets under its `**Acceptance criteria:**` line
(`roadmap-spec.md`).

### The worked pair

Over-pinned:

> The `SELL_SHORT`-reaches-limit-router assertion (`SignalExecutor.kt:219-226`) is kept, and it still
> fails the build when a short-sell signal reaches the limit-order router.

Rewritten as an outcome:

> A `SELL_SHORT` signal that reaches the limit-order path is rejected before any order is submitted,
> and a test fails if that rejection is removed.

The different-file test fails the first — moving the check to another file breaks it although nothing
observable changed — and passes the second. The pattern below matches the first and not the second.

### The pattern

An aid for the Reviewer, not the rule. It detects the subset of implementation sites a regular
expression can see: a `file:line` not inside a URL, a bare `:line`, and a source-code path containing
a `/` with a named file before its extension.

```bash
grep -n -E '(^|[^A-Za-z0-9_/.:-])[A-Za-z0-9_/.-]*[A-Za-z0-9_-]\.[A-Za-z]{1,5}:[0-9]+|(^|[^A-Za-z0-9"]):[0-9]+|[A-Za-z0-9_.-]*/[A-Za-z0-9_/.-]*[A-Za-z0-9_-]\.(kt|kts|java|py|ts|tsx|js|go|rs|sql|gradle)\b'
```

It does not match a URL with a port, an ISO timestamp, a ratio such as `3:1`, a technology name such
as `Node.js`, a home-directory path such as `~/.gradle`, or a compact JSON body such as `{"qty":10}`.
It still matches three residual edges, each a false match the Reviewer dismisses by reading: a
scheme-less short `host:port`, a single-quoted compact pair such as `'ratio':1`, and a bare `:port`.
Symbols, placement choices and a bare file name with no directory and no line cannot be detected by
a pattern, so they stay with the Reviewer's reading.

## The legacy rule

Specs written before this template existed are not rewritten to it.

- **The cut-off `T`** is the author time of the skill commit that added this file, read in the skill's
  own repository: `git -C <skill repo> log --diff-filter=A --format=%at -- sdlc/references/spec-template.md | tail -1`.
  Author time survives rebase and cherry-pick; committer time does not.
- **When `T` cannot be computed** — the command fails or prints nothing (a skill installed as a plain
  copy, or this file not yet committed), or the skill repository is shallow
  (`git -C <skill repo> rev-parse --is-shallow-repository` prints `true`, where the graft commit
  "adds" every file and `T` reads late) — no text is legacy: everything is held in full. A SPEC
  Reviewer that applies this fallback records it under its review's `### Observations`. The cost is a
  finding the author rebuts by the original commit, never a silent pass.
- **Structure is judged per file.** A spec whose adding commit has an author time before `T`
  (`git log --diff-filter=A --format=%at -- <spec> | tail -1`) has a legacy body, which is never
  restructured to the skeleton.
- **The scope rule is judged per line.** A spec line is legacy when
  `git blame -M --line-porcelain -- <spec>` (working tree included) gives it an `author-time` before
  `T`; a scope departure on a legacy line is at most an Observation, never a finding. Every other
  line is held in full, whatever the file's age: a new appendix, a task's `### Assumptions (<TASK-ID> only)`
  subsection inside a legacy body, a requirement rewritten inside an old body — each blames as after
  `T` or as "Not Committed Yet". Text inherits nothing from the file it sits in.
- **An entry's acceptance criterion** is a line matching `^- ` inside the task's ROADMAP region, after
  its line matching `^\*\*Acceptance criteria:\*\*`, plus the lines that follow it up to, not
  including, the next line that is blank or matches `^- ` or `^\*\*`. It is legacy when every one of
  its lines, by `git blame -M --line-porcelain -- ROADMAP.md` (working tree included), has an
  `author-time` before `T`. Any other criterion — written after `T` and committed at approval, or
  changed by a SPEC Worker and so still uncommitted — is held in full. `-M` keeps a line moved within
  the file attributed to the commit that wrote it, so relocating an old entry does not make it new.

## The ratified set

Every call made while a spec is hardened ends up in the spec, in full text, so the approval commit
carries the decisions with the requirements they shaped.

**What it holds**, after overturns: every decided call a SPEC Reviewer listed, with the user's answer
in place of the Reviewer's for any call the user overturned; every asked call the user answered; and
every call a SPEC Worker decided itself while closing findings. Provenance is `user` for an answered
asked call and for an overturned decided call, `assumed` for the rest.

**One entry shape, for every writer.** An entry is one numbered item — a line matching `^[0-9][0-9]*\. ` —
that states the call and the answer in full text, then a line `Provenance: user.` or
`Provenance: assumed.`, then a line `Source:` naming what backs it: `spec-review-round-M, Open
Decisions #k`, `spec-review-round-M, Assumed Decisions #k`, or `this response` for a SPEC Worker's own
call. The source is a reference added after the full text, never a substitute for it. An entry wraps
only onto continuation lines indented by at least one space:

```markdown
21. **Lock halts name the conflict in the log line.** The detail carries the paths involved.
    Provenance: assumed.
    Source: this response.
```

A reviewer's transcription has a fixed form: `## Assumed Decisions` row `k` becomes

```markdown
k. <Decision cell> — <Answer taken cell>.
   Rationale: <Rationale cell>
   Provenance: assumed.
   Source: spec-review-round-N, Assumed Decisions #k.
```

with the cell text copied unedited. The `Resolution` cell is not copied: it is always empty when an
approving Reviewer transcribes, which precedes any gate.

**Each call has exactly one entry, by its latest classification.** A SPEC Worker's own decided call
is recorded only as its `Source: this response` entry; its response prose cites the entry by number
("decided; see Assumption 21") and never restates the call. When a Reviewer moves such a call into
`## Open Decisions` and the user answers it, the next SPEC Worker deletes the earlier `assumed` entry
(its extent, below) and writes the `user` entry in its own subsection. That deletion is allowed only
inside its own task's subsections, which stay uncommitted until the approval commit.

**Where it goes.** Always in subsections whose heading begins `### Assumptions (<TASK-ID> only)`; a
task's subsections are exactly the lines matching `^### Assumptions [(]<TASK-ID> only[)]`, so prose
that quotes a heading never counts.

- A **single-row** spec — exactly one ROADMAP row names it, counted as `roadmap-spec.md` defines — whose
  body has a line matching `^## Assumptions` takes every subsection at the end of that section, before
  its next line matching `^## `. The author's own assumptions are items written directly under
  `## Assumptions`, before any task subsection; they belong to no task's set.
- **Every other spec** — named by more than one row, or a legacy body with no `## Assumptions` — takes
  it in the task's appendix, and its body stays unchanged. A SPEC Worker's subsection goes inside its
  own `## Spec Review Response — <TASK-ID>, Round N` section, headed
  `### Assumptions (<TASK-ID> only) — added in round M`, `M` being the round it submits (its
  `status.md` `round:`). An approving Reviewer's goes at end of file,
  under a `## Ratified Decisions — <TASK-ID>` heading it writes first (every time, a round-1 approval
  included), headed `### Assumptions (<TASK-ID> only) — transcribed from spec-review-round-N`.

A subsection holds entries only — no preamble, no closing prose — and it is the last thing in the
section that holds it, or is followed by a `###` heading. Text written below it without a heading of
its own would be read as part of it.

**Extents**, used by every reader and every remover:

- A **subsection** runs from its heading line up to, not including, the next line matching
  `^## ` or `^### `, or to end of file.
- An **entry** is a line matching `^[0-9][0-9]*\. ` inside a task's subsections plus the lines after it
  that are blank or begin with a space, up to the next entry line, the first non-blank unindented
  line, or the subsection's end.
- Any non-blank line of a subsection outside its heading and every entry is a **stray line**: a
  mismatch for the comparison `review-spec.md` runs, so content in any other shape (a `- ` bullet, a
  table row, an unindented paragraph) escapes no check.
- A `## Ratified Decisions — <TASK-ID>` heading, selected as the whole line, is removed only when no
  line matching `^### ` remains between it and the next `^## ` line or end of file.
