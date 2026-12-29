---
name: plan-implementation
description: Plan a large feature, cross-cutting change or significant design decision before implementation.
---

# Plan substantial changes

1. Read relevant project rules and existing implementations. Use explore-codebase for broad investigation. Verify files you will edit yourself.
2. Ask only about unresolved choices that materially affect scope, behavior, permissions, risk or user experience. Include a recommendation and reason. State reversible assumptions.
3. Propose a short plan in chat covering the goal, exclusions, approach, affected files, independently verifiable phases, risks and tests. Save it only on request.
4. Wait for explicit approval before implementation. A direct request to apply an already proposed plan counts as approval. A reply clarifying requirements alone does not.
5. Implement and verify each phase in the main session. Continue automatically unless the user requested checkpoints, scope changes, a significant new decision arises or an action requires permission.
6. Review the full change with review-code. Report remaining risks and verification gaps.
