---
name: snap-forge
description: >
  Use when the user asks to implement a feature, bug fix, or refactor, or the task requires it
---

Build and verify one vertical slice at a time, adding tests only when they catch a regression existing checks would miss.

```
checkout = current                # branch or worktree only when asked
keep unrelated changes untouched
context = walk(request)   # follow linked issues, PRs, specs, and docs, then their links; skip anything already read; stop at items that don't bear on intent
slices = split(request)           # one observable behavior per slice, across the layers it needs
# ask only if a gap changes observable behavior or the public interface

for slice in slices:
    if worth_test(slice) and testable(slice):
        red(slice)                # one test that fails on the missing behavior
        green(slice)              # smallest change that passes
    else:
        change
    verify(slice)                 # use the normal entry point and the smallest check or observation that proves the behavior
    commit(slice)                 # one Conventional Commit; subject only unless the why is not obvious
    if a refactor removes duplication or simplifies complexity exposed by the slice:
        refactor while green; verify the behavior again; commit separately

run checks scoped to the change; read the diff
done = every slice verified and committed, scoped checks pass

worth_test(slice) = a plausible regression in owned behavior that existing tests, types, linters, and inspection would miss
                    # never: coverage, declarations, wiring, constants, trivial accessors, third-party behavior
```

Tests

- one behavior, public interface, survives refactors
- extend the existing suite first
- real owned code; doubles only at network, time, randomness
- expected values derived independently of the code under test
- real boundaries; no test-only production seams

Design

- deep modules behind narrow interfaces
- intentional operations and typed, recoverable failures
- dependencies injected at boundaries
- explicit inputs, explicit results
