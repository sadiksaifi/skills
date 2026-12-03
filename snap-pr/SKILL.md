---
name: snap-pr
description: >
  Use when the user asks to create or update a github pull request or the task requires it
---

Publish the current branch as a PR that explains what changed, why, and what reviewers need to know.

```
# direct PR request or manual invocation authorizes stage, commit, push, publish; otherwise ask first
state = inspect(branch, default, upstream, worktree, base...HEAD, unpushed, branch_pr)
if detached or on default: stop with one next action
route = update if branch_pr else create

paths = relevant(request, session)    # mixed scope: show candidate paths, ask once
commit(paths)                         # atomic Conventional Commits; subject only unless the why is not obvious
if no publishable diff: stop

evidence = read(base...HEAD, linked sources)   # check every material change, decision, and result against its source
title = Conventional Commits v1 subject that describes the PR's main outcome
body = PR description template   # keep repository-required fields and format; use comments for review rounds and per-push history
plain(title, body)                 # lead with the point in everyday words; use short paragraphs and brief bullets where they help reviewers scan

push
route(title, body)    # update the description in place when the change or its verification changes
if update and there is a fix, decision, verification result, or blocker worth recording:
    comment = PR comment template    # summarize what changed or needs attention since the last update
    plain(comment)                   # put the point first; fold supporting evidence when it is useful later
    post(comment)
apply requested draft, base, reviewers, labels, assignees, milestone

reread(title, body, base, head, state, url, any posted comment)
report url, route, branch, verification, blockers   # pending CI is fine
done = remote has the work, the PR describes the current change, its claims have evidence, and any update worth keeping is in a comment
```

Use [the PR description template](references/pr-template.md) for the body and [the PR comment template](references/pr-comment-template.md) when recording an update.
