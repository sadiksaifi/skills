---
name: snap-tickets
description: >
  Use when the user asks to turn context, a plan, or a spec into GitHub issues or the task requires it
---

Turn the request into one GitHub issue that a reader can understand on its own, or into vertical slice issues only when one cannot fit:

```
source = current context      # fetch cited issues, PRs, docs, URLs, files only when missing
source += walk(source)   # follow linked issues, PRs, specs, and docs, then their links; skip anything already read; stop at items that don't bear on intent
ground in repo: domain language, current behavior, ADRs, interfaces, tests, tracker conventions
resolve decisions that change scope, outcome, or dependencies

issues = [one]
if user asked for one: keep one
elif one fresh agent context cannot implement, verify, and merge it:
    issues = vertical slices  # each independently mergeable, narrow end-to-end, fits one fresh context
    # wide mechanical refactor that cannot stay green: expand, migration batches, contract
blockers = hard blockers only # everything else stays parallel

if len(issues) > 1 and user has not authorized multiple issues:
    show titles, one-line outcomes, blockers; stop until approved

publish = the user has authorized creating issues
labels = read existing labels with gh label list --repo "$owner/$repo"
for issue in issues:
    category = uppercase prefix in square brackets that fits the issue  # [BUG], [FEAT], [CHORE], [DOCS], etc.
    label = existing repo label with the same meaning  # e.g. enhancement for [FEAT] or documentation for [DOCS]; use its exact name
if publish and any matching label is missing: ask whether to create it or file without it

for issue in issues, blockers first:
    title = [CATEGORY] + space + short, specific outcome
    body = issue template     # keep the problem, intended outcome, and acceptance criteria visible; link to existing sources when it saves repeating details
    plain(title, body)        # use everyday words, short paragraphs, and one short sentence per bullet so a reader can skim and understand the issue with Additional Details closed
    if publish: gh issue create --repo "$owner/$repo" --title "$title" --body-file "$body_file" --label "$label" --blocked-by "$blocker_numbers"
    # drop --blocked-by when empty; drop --label only if the user approved filing without it
    # follow repo assignee, milestone, issue-type, parent conventions; leave unset metadata unset
    # leave source and parent issues unchanged unless asked
    # when asked to record an update, use the comment template for decisions, verification, or open work needed later on the relevant issue

report drafts or issue links, blockers, and issues ready to start
done = each issue is drafted or published as authorized, with its title prefix, label status, and blockers recorded, and each published issue is linked
```

Use [the issue template](references/issue-template.md) for the issue body and [the comment template](references/issue-comment-template.md) when recording an update.
