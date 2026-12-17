---
name: snap-loop
description: Use when the user asks to take issues or context to one merge-ready PR through fresh Codex review rounds.
argument-hint: "<issues | context> [worktree | branch] [budget] [reserve]"
disable-model-invocation: true
---

Take the request to one PR and run review rounds until it is ready to merge; reach the user only in preflight, then run unattended to a verdict.

```
issues = issue refs from the request      # any number; they all land in one PR
checkout = worktree | branch from the request   # default branch
# invoking this skill authorizes creating the issue, committing, pushing, opening the PR, posting review comments, replying, and resolving threads

# preflight: the only point that reaches the user
ask only what would change scope or the outcome
# run: unattended; resolve every later problem yourself and record it in the verdict

if no issues: issues = snap-tickets(context)   # exactly one issue
snap-forge(issues, checkout)
snap-pr                                        # one ready-for-review PR that closes every issue

size = additions + deletions in base...HEAD, excluding lockfiles and generated files
budget, reserve = from the request, else 2, 1 when size < 2500, else 4, 2
round = one fresh review plus resolving what it finds
# the budget is a commitment: plan to finish within it, and replan after each round
# the reserve is an emergency: rounds past the budget start only when the budget ends without a ready PR

reviewed = none
for round in 1..budget + reserve:
    make head mergeable with base; wait for CI; snap-resolve any failure   # before the review, so it sees these commits
    scope = full      when round 1, or the fixes since `reviewed` touched shared interfaces or spanned modules,
                      or the last review raised architecture findings
            focused   otherwise: every commit since `reviewed`, plus the code that calls it
    report = review(scope, head)               # a failed run is not a round: retry once, else stop with the blocker
    reviewed = head
    if report has no P0-P2 findings: defer its P3 findings; break
    snap-resolve(PR, report)                   # include report findings that did not post as threads
        # fix every finding at its root cause and its whole class, so the next review comes back clean
        # fix a P3 only when a later round can review the fix, else defer it

ready = the last review covered the current head with no P0-P2 findings; CI green; mergeable; no open review threads
if ready and anything deferred: follow_up = snap-tickets(deferred)   # exactly one issue, filed as the last change
verdict = verdict template; plain(verdict)
post verdict as a PR comment; return it as the final message
# leave the merge to the user

done = one PR linked to every issue; every commit on it reviewed at least once; verdict posted and returned;
       follow-up issue filed when ready with deferred findings
```

## Review

`review(scope, head)` runs a new Codex agent through the `codex-subagent` skill every round, so each review is fresh and adversarial. Give it this prompt and nothing else: no earlier findings, fixes, or opinions.

```markdown
Use the snap-review skill to review PR [url] at head [full SHA].

Scope: [the full PR | commits [from SHA]..[to SHA] and the code that calls them].

You are authorized to post every inlineable finding as a review comment on the PR. Report all findings, or exactly "No Findings".
```

## Verdict

```markdown
**[Ready to merge | Not ready: one-line reason]**

- PR: [url] at [short SHA]
- Rounds: [used] of [budget], reserve [used] of [reserve]
- CI: [passing | the failing checks]
- Follow-up: [issue link. Omit when nothing was deferred.]
- Blockers: [one line per open P0-P2 finding or failed ready condition. Omit when ready.]

<details>
<summary>Details</summary>

[One line per round: scope, reviewed SHA, findings by priority, and how each was fixed, explained, or deferred. Add any problem resolved without the user.]

</details>
```
