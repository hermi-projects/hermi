---
name: bug-fix
description: Use when fixing bug, debugging failures, regressions, or test breakage to trace symptoms to their upstream root cause.
---

# Bug Fix

Trace the failure to its root cause—code, contract, or systemic—fix it at the right boundary rather than applying a workaround, keep diffs scoped, verify with regression coverage, and deliver a complete bug-fix report.

## Core Principles

Read `references/principles.md` for the governing invariants and forbidden workarounds.

## Process
1. **Investigate & fix (`agents/fixer.md`)**
   - Read `references/principles.md` and `agents/fixer.md`, then hand off the user-provided failure context (no ticket required), constraints, and a retry cap (default: max 2 cycles).
   - Require the 5 handoff fields: `Symptom`, `Root Cause`, `Boundary & Workarounds`, `Files Changed`, and `Suggested Regression Focus`.
2. **Verify independently (`agents/verifier.md`)**
   - Read `references/principles.md` and `agents/verifier.md`, then hand off the diff, fixer summary, and the forbidden-workaround checklist.
   - Require `Status` (`PASS`, `FAIL`, or `BLOCKED`), `Regression Proof`, `Checks Executed`, `Blast Radius`, and `Risks & Rollback`.
3. **Gate & loop**
   - If `Status` is `FAIL`, route the failure output back to `agents/fixer.md` until `PASS` or the retry cap is reached.
   - If `Status` is `BLOCKED`, halt edits, surface blockers and captured state, and avoid fabricating verification results.
4. **Handoff to commit skill**
   - Pass the finalized diff, optional issue ID, and summary facts to the dedicated commit skill rather than inventing repository-specific commit conventions here.
5. **Emit required report**
   - Assemble the final report under all stated length and bullet caps.
   
## Report

Always include these sections in the final bug-fix report within the stated length limits:

- **Issue / Ticket** (include title and linked issue/ticket ID if provided, otherwise `N/A`; max 10 words): Short summary title and optional ticket reference.
- **Symptom** (max 200 words): Observable failure, error message, trigger path, and reproduction result.
- **Root Cause** (max 100 words): Exact file/symbol, whether code or systemic, and the earliest fault or violated contract.
- **Fix Plan** (up to 5 bullets, max 50 words per bullet): What changed, why it resolves the root cause vs. a workaround, sibling occurrences checked, and any stopgap or follow-ups.
- **Blast Radius** (1–2 sentences or up to 3 bullets, max 50 words): Affected modules, APIs/contracts, data/state, concurrency/permissions, and backwards compatibility.
- **Verification** (1–2 sentences or up to 3 bullets, max 55 words): Regression tests, commands executed, pass/fail results, and residual risks or rollback notes.

