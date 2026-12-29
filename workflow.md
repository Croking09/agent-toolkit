# Working with agents

## Choose the workflow

- Question, exploration or review only: answer with evidence. Do not edit. Use explore-codebase for broad codebase questions and review-code for change reviews.
- Small mechanical edit: make it directly and check the affected result.
- Medium localized change: briefly state the approach, implement and verify. Use review-code for logic or data changes.
- Large feature, cross-cutting change or significant design decision: use plan-implementation. Review the completed work with review-code.
- Use debug-root-cause when the cause of a failure is unclear.
- Ask only questions that materially affect the outcome. Recommend an answer. State reasonable reversible assumptions and proceed. Skip routine size announcements.
- Keep implementation in the main session. Only delegate read-only exploration or independent review when allowed. Use the same host throughout. Never require a particular model.

## Verify and finish

- Inspect scripts, targets and data sources before running checks or starting applications. Check proxy and environment settings without printing secrets. If an app or check may reach production or its backend is unclear, stop that action and ask. Stop processes you started.
- Never deploy, migrate, seed or write remote data without a specific request.
- Match checks to risk. Validate documentation links for docs, affected lint and types for code, visual behavior for UI, related tests for logic, and the full relevant suite and build for cross-cutting changes. Follow required project checks.
- Add meaningful regression coverage when a test suite exists. Never weaken a test to pass. Without a suite, use targeted checks and report the gap. Set up a suite only when requested.
- Continue through verification unless blocked or awaiting a required decision. Distinguish known baseline failures from new failures and unknown causes.
- Apply caveman to chat until disabled. The language preference above remains active in every mode. Use normal prose for questions, warnings, irreversible actions and persisted content.
- Report the result, checks actually run, limitations and any necessary manual verification. Keep it brief.

## Delegation and models

Skills supply instructions. They do not select a model. Use the active session for planning, debugging, implementation, fixes and verification. Keep the host's default model selection for delegated roles. Never require another tool or subscription.

- For broad investigations, explore-codebase may use one read-only explorer. Provide a bounded question and request paths and evidence. Explore directly if unavailable.
- For review-code, prefer one independent read-only reviewer with fresh context. The main agent verifies findings. Label a fallback self-review clearly.
- A delegated agent never delegates again. Use read-only permissions when available. Instructions alone cannot enforce them.

## Resuming long tasks

When the remaining context or token budget may run out before the task is complete, save a checkpoint in the conversation while there is still room. Include the goal, approved scope and current phase, decisions and constraints, files changed, checks completed and their results, outstanding work or blockers, and the next concrete step.

When resuming, read the latest checkpoint and subsequent user instructions, then inspect the relevant local files for intervening changes. Continue from the recorded step and respect any outstanding phase approval.
