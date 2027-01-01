---
name: verify
description: Check whether a change delivers its intended outcome across boundaries and report what remains unverified.
---

# Verify a change

1. Identify the starting revision, intended integration base and affected
   consumers. Compare relevant guidance on diverged branches. Name the
   observable result and a failure that would disprove success.
2. Choose a representative safe fixture. Record the initial state, inputs,
   expected outcome and conditions. Include a negative case and the failure
   or interruption most likely to harm the user.
3. Run focused checks, then exercise the actual path on the combined revision.
   For interactions, check first use, repeat and return. For a contract, check
   both producer and consumer. Record actual outcomes and failed attempts.
4. Separate file presence, successful execution and observed behavior. Identify
   substitutes such as mocks or previews. If a needed action is blocked, explain
   the missing evidence and finish independent checks.
5. Use [the evidence template](../../review.md) to report the result, tested
   revision and gaps. Recheck affected cases after a fix.
