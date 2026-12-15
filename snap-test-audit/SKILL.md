---
name: snap-test-audit
description: >
  Use when the user asks to audit an existing test suite for low-value, slow, or flaky tests or test-only production seams, or the task requires it
---

Audit the requested tests with parallel workers and return an evidence-backed plan in the conversation; reach the user only in preflight, then run unattended to done. Leave the working tree as you found it.

```
scope = requested project, subsystem, or files
signal = the plausible product regression a test's failure reveals
noise = a failure with no regression behind it

# preflight: the only point that reaches the user
inventory = every test in scope with its production owner   # count parameterized cases that prove distinct behavior
slices = partition inventory into small independent groups by owner and behavior
    # split complex groups further so each worker can trace its tests thoroughly
slots = the host's concurrent subagent limit   # unknown when the host hides it
if subagents are unavailable, slices outnumber slots, or one coordinator cannot reconcile and verify the inventory within its context:
    report the blocker, ask the user how to proceed, and end the turn
        # slots: give both counts, and the setting, location, and value that raises slots, or say the limit is fixed or the fix unknown
        # context: propose independent runs split by owner, each with its scope and test count

# run: unattended to done; resolve every later problem yourself and record it in the report
start one worker per slice concurrently with its slice, the suspect patterns, and the audit-only rule
    # prefer a fast, smaller model that traces behavior reliably, otherwise the host's default
    # a refused start waits for a free slot; confirm every slice started

while workers trace production paths:
    collect baseline results and runtimes once   # record why any test cannot run
    mark retries, skips, and quarantines in tests or CI configuration
    categories = suspect patterns this suite shows, each with one example from the repo   # sample the slowest, noisiest, and largest files first
    share the baseline, noise marks, and categories with workers before they decide

in each worker, for test in its slice:
    trace the production path from its assertions to the signal they give
    find the strongest other test with the same signal
    decision =
        retain        when it is the only evidence for distinct behavior
                      # public API, protocol, security, migration, storage, platform, package, and exact output contracts
        repair        when the signal is unique but the test is noisy or slow   # name a cheaper, deterministic boundary
        consolidate   when a stronger test shares the signal and this one holds assertions worth carrying over   # name the receiving test
        delete        when the signal is false, duplicated, or absent   # name the surviving test, or say why the behavior needs no test
    an ambiguous case resolves to retain, with its uncertainty recorded
    evidence = the file and line behind the decision
    report a certain retain as its name, one-line signal, and evidence
    report every other decision with its signal, category, evidence, and uncertainty   # the coordinator verifies these

match worker results to the inventory
restart a failed slice, or the tests missing from its results, as two smaller slices
    # tests that fail again go in the report as unaudited, with the cause
reconcile overlapping signals across slices and resolve disagreements against production code
personally verify every repair, consolidation, and deletion   # confirm each proposed surviving test stays in the plan
    # a proposal that fails verification becomes retain

for seam in test-only exports, wrappers, or globals in production code:
    recommend removal when history and every caller show tests are its only use

plan = decisions grouped by behavior, each group applicable on its own
    # a group names the tests to keep, the assertions to carry over, and the check that proves nothing was lost

plain(report)   # lead with what should change and why it matters
size the win by category: tests removed, runtime saved, noise gone   # projected from the baseline
surface failing tests with real signal as possible product defects, and behavior still at risk
list each problem the run resolved on its own and how
fold per-test decisions and evidence under Additional Details where supported
done = every in-scope test has an evidence-backed decision or an unaudited entry with its cause, and the working tree matches the start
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
