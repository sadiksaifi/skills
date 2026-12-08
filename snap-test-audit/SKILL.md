---
name: snap-test-audit
description: >
  Use when the user asks to audit an existing test suite for low-value, slow, or flaky tests or test-only production seams, or the task requires it
---

Audit the requested tests for signal and return the plan in the conversation. Run whatever gathers evidence; the working tree ends as it started.

```
scope = requested project, subsystem, or files
signal = the plausible product regression a test's failure reveals
noise = a failure with no regression behind it

inventory = every test in scope with its production owner, baseline result, runtime, and noise marks
    # count parameterized cases that prove distinct behavior; where a test cannot run, record why
    # noise marks = retries, skips, and quarantines in the tests or CI configuration
categories = suspect patterns this suite shows, each with one example from the repo   # sample the slowest, noisiest, and largest files first

if the inventory is too large to trace in one pass and subagents are available:
    slices = inventory split by directory or production owner
    run the loop below in one subagent per slice, in parallel, on a fast, cheap model
        # give each the categories and the audit-only rule; it returns every test's decision, category, and evidence
    re-check every decision other than retain yourself before it enters the plan

for test in inventory:
    trace the production path from its assertions to the signal they give
    find the strongest other test with the same signal
    decision =
        retain        when it is the only evidence for distinct behavior
                      # public API, protocol, security, migration, storage, platform, package, and exact output contracts
        repair        when the signal is unique but the test is noisy or slow   # name a cheaper, deterministic boundary
        consolidate   when a stronger test shares the signal and this one holds assertions worth carrying over   # name the receiving test
        delete        when the signal is false, duplicated, or absent   # name the surviving test, or say why the behavior needs no test
    evidence = the file and line behind the decision

for seam in test-only exports, wrappers, or globals in production code:
    recommend removal when history and every caller show tests are its only use

plan = decisions grouped by behavior, each group applicable on its own
    # a group names the tests to keep, the assertions to carry over, and the check that proves nothing was lost

plain(report)   # lead with what should change and why it matters
size the win by category: tests removed, runtime saved, noise gone   # projected from the baseline
surface failing tests with real signal as possible product defects, and behavior still at risk
fold per-test decisions and evidence under Additional Details where supported
done = every in-scope test has a decision backed by evidence, and the working tree matches the start
```

## Suspect patterns

False signal: the test passes when its behavior breaks

- assertions with no behavioral check, self-comparisons, or expected values derived from the code under test
- mocks or fixtures that supply the asserted result
- negative cases that pass at the wrong guard or never reach the intended path
- names that promise behavior the assertions do not check

Duplicate signal: something else already catches the regression

- cases proved at a stronger boundary, or permutations with no new failure mode
- checks the type checker, compiler, or linter already enforces
- tests of the language, framework, platform, or a dependency instead of project code

Noise: the test fails when its behavior holds

- copied exports, manifests, fixtures, or source greps that mirror implementation details
- private call shapes, or reliance on a test-only seam
- real timers, sleeps, wall-clock time, network, or run order that vary the result between runs

Cost

- runtime out of proportion to the signal
