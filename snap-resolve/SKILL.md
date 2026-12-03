---
name: snap-resolve
description: >
  Use when the user asks to resolve PR review feedback, failing checks, or open threads, or the task requires it
---

Take every open review item and failing check on the PR to done: fix or explain, reply, resolve:

```
pr = owner, repo, number from branch or session   # ask only when none

if this session reviewed this PR and the reviewed head SHA == PR head:   # warm handoff
    reuse its evidence, findings, and posted review
    refresh only: local status and HEAD, PR head SHA, checks, feedback newer than the review, thread state
    # everything else is cached; fetch a source only to fill a specific gap
else:                                                                     # cold start
    gather body, comments, reviews, threads and replies, commits, checks, failed logs
    context += walk(pr)   # follow linked issues, PRs, specs, and docs, then their links; skip anything already read; stop at items that don't bear on intent
# a changed head, other target, failed review post, or conflicting evidence invalidates only the affected evidence; refresh that
threads = capture query
ci = ci items

items = dedupe(findings and feedback + ci)   # merge a CI failure with feedback on the same defect; keep that feedback's ids
classify each open item after checking the available evidence:
    FIX                 # code, docs, or test change
    EXPLAIN             # explain why the current behavior is correct or show where the issue was already fixed
    CI                  # check failure
    Blocked             # name the missing evidence, permission, or decision

if the user asked to approve first: show the worklist and run only approved items
else: work every in-scope item that can proceed

for each selected item that needs a change:
    if trivial:                 # typo, import, mechanical rename
        edit; verify; commit
    else:
        red(item)               # extend the existing test owner; add one public-interface regression only when existing coverage misses the former failure; fails on pre-fix code for the reported reason; asserts behavior, not implementation; coverage alone never justifies it
        green(item)             # smallest change that passes; no unrelated refactoring
        run targeted test, lint, type, build; fix every local failure
        commit                  # fix(scope): address <issue>; keep the full SHA for the reply
refactor while green when fixes exposed duplication, brittle seams, or an awkward interface   # refactor(scope): <improvement>, separate commit

push once if there are changes to publish
# fix notes go in replies; leave the PR body unchanged
for each completed FIX or EXPLAIN item with user authorization to reply or resolve:
    reply = reply template
    plain(reply)   # lead with the result in everyday words, using short paragraphs or bullets where helpful
    post through the item's channel
    if the user authorized resolution and the reply posted in the thread: resolve the thread
rerun the capture query   # finish any actionable threads in scope and identify the blocker for each thread that should close but remains open

report commits, local checks, replies, pending CI, and what keeps any thread open   # pending CI is reported, not awaited
done = every authorized thread in scope is fixed or explained and resolved, or has a named blocker; every failed check maps to an item or blocker
```

## CI items

```
gh pr checks "$pr" --repo "$owner/$repo" --json name,state,bucket,link,workflow
# keep bucket "fail", newest run per workflow; record pending checks for the report

gh run view "$run_id" --repo "$owner/$repo" --log-failed   # run_id from /actions/runs/<run-id>
# per job, the first root failure: assertion or compiler output, error code, test name, file:line
# inaccessible log -> blocker

item = CI | <check name> | <specific error> | <files>   # one per independent root cause; CI-only items get no reply
```

## Threads

Capture query, paginated past 100 threads. Keep each thread's `id`, `isResolved`, and its root comment `databaseId` (`replyTo: null`) and `url`. Replies target the root; the REST endpoint rejects replies to replies.

```bash
gh api graphql --paginate -f query='
  query($owner: String!, $repo: String!, $pr: Int!, $endCursor: String) {
    repository(owner: $owner, name: $repo) {
      pullRequest(number: $pr) {
        reviewThreads(first: 100, after: $endCursor) {
          nodes {
            id
            isResolved
            path
            comments(first: 50) {
              nodes {
                databaseId
                body
                url
                author { login }
                replyTo { databaseId }
              }
            }
          }
          pageInfo { hasNextPage endCursor }
        }
      }
    }
  }
' -F owner="$owner" -F repo="$repo" -F pr="$pr"
```

```
channel(item):
    review thread or line comment -> gh api --method POST "repos/$owner/$repo/pulls/$pr/comments/$comment_id/replies" -f body="$body"
    top-level PR comment          -> gh pr comment "$pr" --repo "$owner/$repo" --body "$body"   # link back to the original feedback
    CI only                       -> no reply   # a merged CI item uses its feedback's channel
# inline reply fails: report the failure and keep the thread open; use a top-level reply only when it still helps the reviewer

resolve(thread):   # only for an authorized open thread after its reply succeeds, including replies that show it was already fixed
    gh api graphql -f query='mutation($threadId: ID!) { resolveReviewThread(input: { threadId: $threadId }) { thread { id isResolved } } }' -F threadId="$thread_id"
# permission failure: report and continue
```

Use [the reply template](references/reply-template.md) for fixes and explanations.
