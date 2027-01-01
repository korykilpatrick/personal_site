---
name: diagnose
description: Reproduce a defect, check related surfaces and protect the narrowest shared cause with a regression test.
---

# Diagnose a recurring failure

1. Describe expected and observed behavior separately. Capture the smallest
   safe reproduction, including starting state, event order and revision.
   Record uncertainty if reproduction is intermittent.
2. Trace ownership across boundaries. Compare a failing case with a working
   one. Change one condition at a time to distinguish plausible causes.
   Use redacted diagnostics and synthetic fixtures.
3. Search for siblings that share the same contract, component or assumption.
   Check whether they fail for the same reason. Preserve deliberate differences.
4. Make a check fail for the original reason. Fix the narrowest shared cause.
   Re-run the reproduction, the sibling cases and the integrated path. If a
   reliable automated check is impractical, record a repeatable manual one.
5. Report the evidence and remaining exposure. Propose any lesson to the owner
   of the narrowest applicable guidance. Include a counterexample where the
   rule should not apply. Keep promotion separate from the fix.
