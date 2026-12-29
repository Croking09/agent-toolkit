---
name: debug-root-cause
description: Find and prove the root cause of a bug before changing code. Use for errors, failing tests or unexpected behavior whose cause is not evident. If the project has its own debugging skill, use that one instead.
---

# Debug

The project's rules win over this skill. No fix before the cause is proven.

1. **Reproduce.** Get the exact steps, the input and the relevant error with sensitive values redacted. Never reproduce against production data. If you cannot reproduce it, say so and ask for what is missing.
2. **Narrow down.** Follow the wrong value back to where it first goes wrong. Compare with a similar case that works, and read the recent history of the files involved.
3. **One hypothesis at a time.** State it as "X causes Y because Z" and find the cheapest check that could prove it false. If it fails, revert only your own temporary changes before the next one.
4. **Prove it.** The cause must explain every symptom. If it leaves one unexplained, keep looking.
5. **Fix the cause, not the symptom.** Smallest change that removes it. Look for the same mistake elsewhere and report it; fix it only if it is part of the task.
6. **Verify.** Repeat the original steps. Add a regression test if the project has tests and allows them: it must fail without the fix.

After three failed hypotheses, summarize the evidence and reassess. Continue only if new evidence supports a different approach. Otherwise ask for the missing information.

Remove any logging or temporary code you added. Report the cause, the evidence, the fix and how it was verified.

