---
name: systematic-debugging
description: Enforce evidence-based root cause analysis before making any fix. Use whenever diagnosing bugs, test failures, crashes, build errors, or unexpected behavior.
---

# Systematic Debugging

Iron Law: **NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.** Never guess-and-patch.

## Mandatory Phases

1. **Reproduce & Gather Evidence**
   - Establish a deterministic reproduction path (command, input, or test case).
   - Read the full stack trace, error logs, and actual surrounding source code. Check recent changes (`git diff` / `git log`) if the bug is a regression.
2. **Single Hypothesis & Verification**
   - State ONE concrete hypothesis for the root cause and what evidence would prove or disprove it.
   - Verify by inspecting code paths, adding targeted temporary logs, or running a minimal test. If disproven, discard it immediately—do not stack guesses.
3. **Fix the Root Cause, Not the Symptom**
   - Apply the smallest fix that resolves the proven root cause.
   - BANNED band-aids: swallowing exceptions with empty `catch`, adding blind null-checks without knowing why a value is null, inserting arbitrary `sleep`/delays, or weakening tests to make CI green.
4. **Verify & Clean Up**
   - Re-run the exact reproduction and related tests to confirm the fix and check for regressions. Remove all temporary debug logs.

## Circuit Breaker (2-Strike Rule)

If **2 consecutive fix attempts** fail to resolve the issue:
- **STOP editing code immediately.**
- Revert speculative changes, challenge your initial architectural assumptions, and report to the user: (a) what was tested, (b) what was ruled out, and (c) the remaining unknowns before proceeding.