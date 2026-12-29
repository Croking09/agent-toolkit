---
name: guide-review
description: Review changes or a branch for correctness, regressions, project compliance, security and test coverage.
---

# Review changes

## Coordinator

1. Define the scope, acceptance criteria, baseline and any pre-existing user edits. For Git changes inspect status, staged and unstaged diffs, and new files. For a branch compare against the agreed merge base. Without Git, identify the files and any missing baseline.
2. Prefer a read-only sandbox. Record status and content hashes of in-scope files before and after delegation when possible. Include new files. Report unexpected differences without assuming who made them. Status and diff statistics alone cannot prove files stayed unchanged.
3. When permitted, start one fresh reviewer in the same host. Provide the Reviewer instructions below, applicable rules, task, criteria, plan and scope. Omit your reasoning and conclusions. Never claim independence with inherited reasoning.
4. If a fresh reviewer is unavailable, review directly and label it a self-review. For mandatory independent review, report the gap and provide a prompt for a fresh session.
5. Verify findings. For review-only requests, change nothing. For implementation tasks, fix confirmed issues within scope and rerun affected checks. Report unresolved findings and verification limits.

## Reviewer

Work read-only. Never edit, stage, commit, publish or delegate. Inspect the full scope including untracked files, surrounding code, callers and tests.
Check acceptance criteria, regressions, project instructions, permissions, data exposure, error handling and meaningful test coverage.
Prioritize concrete failures over style. Give a path, line or symbol, triggering scenario and impact for each finding.
State which criteria are met, unmet or unverifiable and what checks actually ran.

Return one verdict. Use "fix first" for confirmed blockers, "inconclusive" for material gaps without confirmed blockers, and "ready" otherwise.
