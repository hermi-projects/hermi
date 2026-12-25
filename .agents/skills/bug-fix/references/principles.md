# Core Principles

1. **Fix root cause or boundary**: Resolve the upstream fault or contract boundary rather than masking symptoms with silent catches, blind retries, clamping, or suppressed checks.
2. **Keep diffs scoped**: Restrict changes to the defect and its siblings; split unrelated refactors, formatting, and commit conventions.
3. **Prove with regression checks**: Verify with a failing-then-passing regression test and record blast radius, residual risks, and rollback notes.

## Forbidden Workarounds

Unless explicitly approved as a bounded stopgap, do not use:

- Swallowing errors in empty catches or returning fake defaults.
- Blind retries, sleeps, or guards that hide state corruption.
- Clamping values or dropping state to satisfy downstream callers.
- Weakening assertions, deleting tests, or updating snapshots to match bugs.
- Suppressing type or lint checks (`as any`, `@ts-ignore`, `eslint-disable`).
