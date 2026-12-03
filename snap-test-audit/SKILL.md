---
name: snap-test-audit
description: >
  Use when the user asks to audit an existing test suite for low-value tests or test-only production seams, or the task requires it
---

Audit the requested tests and preserve the evidence for behavior that matters. Make edits only when the user asks for cleanup.

```
scope = requested project, subsystem, or files
read repository rules and relevant CI configuration
inventory = every test in scope, including parameterized cases that prove distinct behavior
record each test's production owner and baseline result or why it could not run

for test in inventory:
    trace the production path and identify what the assertions catch and which plausible regression would fail them
    find the strongest existing test for the same behavior
    decide retain, repair, consolidate into a named test, or delete
    record evidence for the decision   # for deletion, name the surviving test or explain why the behavior needs no test

plan = group changes by behavior, naming tests to keep and assertions to carry over
check history and all callers before recommending removal of a test-only seam
if cleanup was requested:
    apply one group at a time, using only existing tests
    compare removed assertions with the tests that replace them and run focused checks after each group
    where feasible, confirm carried-over assertions fail against a temporary production fault, then restore the source
    run relevant broader checks and git diff --check

plain(report)   # lead with what should change or what changed, and why it matters, in everyday language
surface material failures, behavior still at risk, and what verification showed after edits
fold per-test decisions and evidence under Additional Details where supported
done = every in-scope test has an evidence-backed decision and any requested cleanup is verified or has a stated blocker
```

## Suspect patterns

Use these patterns to investigate what a test proves:

- assertions with no behavioral check, self-comparisons, or expectations derived from the code under test
- copied exports, manifests, fixtures, or source greps that mirror implementation details
- repeated cases already proved at a stronger boundary or permutations with no new failure mode
- mocks or fixtures that produce the very result the test claims to verify
- negative cases that pass at the wrong guard or never reach the intended path
- tests coupled to private call shapes or kept alive by test-only exports, wrappers, or globals
- test names that promise behavior the assertions do not check

Keep tests that are the only evidence for distinct behavior, including public API, protocol, security, migration, storage, platform, package, and exact output contracts. Independent static checks can also prove some contracts.

Investigate a failing test that exercises real behavior as a possible product defect. Treat slowness or fragility as a reason to inspect the test.
