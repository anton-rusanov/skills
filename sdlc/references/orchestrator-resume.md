# Resuming an interrupted run

Read this when `SKILL.md` says you are resuming (`### Recovery`, *Resuming*), and at no other time.
It holds what only a resuming Orchestrator does; every other rule you apply is in `SKILL.md`, cited
here by its label and not repeated.

A run can stop dead at any point. The most common cause is an API session limit, and it does **not**
just kill the subagent — the error comes back as that subagent's tool result and then your own next
request fails too, ending the turn. The session sits idle until something restarts it. Crashes,
upgrades and machine restarts do the same thing. So **do not assume your context reflects reality,
and do not assume you dispatched what you think you dispatched.**

## Rebuild from disk

In this order:

1. **`orchestrator-notes.md`** — binding user directives, the authorized round budget, and the
   `## Interruptions` section. Read it first; it is the only place earlier sessions' decisions
   survive.
2. **`dispatched.md`** — present or absent; then **`status.md`** for the phase and round.
3. **`git status --porcelain`** over the tree that `SKILL.md` scopes under *Assessing the tree after
   a death*.
4. **The recovery pass** (`SKILL.md`, `### Setup: the run digest`).

## What you find

Then act on what the disk shows. The first row that matches applies:

| What you find | What it means | What to do |
|---|---|---|
| `dispatched.md` present, and this session did not arm it — the run died with its Orchestrator | The subagent is alive under a harness that outlived the session, or it died with the process; the handle decides, before the tree is touched | A handle already invalid (`SKILL.md`, *Arming a delegation*): the death path. Otherwise rung 1 of the liveness ladder on this observation instead of on elapsed time: the send, `messaged_at:` and the ladder line, as `SKILL.md` gives them. A result that resumes or delivers: wait as for any outstanding dispatch, with the ladder measured from the `messaged_at:` recorded after that send. A result that reports the handle invalid: the death path (`SKILL.md`, `### Recovery`) |
| No `dispatched.md`, and **none** of `progress.md`, `changed-files.md`, `plan.md`, `<phase>-review-round-N.md`, `handoff.md` exists | You wrote the handshake but the task's first dispatch was never made — no subagent has run | Make that first dispatch, with the role and phase the handshake names. It spends no round |
| No `dispatched.md`, and **any** of those artifacts exists | A subagent has run and finished | Continue the round loop from `status.md` |

The last two rows are told apart by a single witness — whether any artifact the Artifact Protocol
table assigns exclusively to a subagent exists — because nothing in the protocol durably records
that a subagent *ran*: `dispatched.md` is deleted on completion, the handshake record in
`orchestrator-notes.md` covers the creation, and a `dispatched` `## Log` line records an arming, not
a run.
