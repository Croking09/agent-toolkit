---
name: explore-codebase
description: Map an unfamiliar repository, trace a behavior or assess the impact of a proposed change without editing.
---

# Explore a project

Work read-only. Identify relevant instructions, entry points and tests. Trace one representative path from input to output.
Check the code behind each claim. Distinguish observed behavior from assumptions.
For broad investigations, the main session may delegate one bounded read-only question to a same-host subagent when allowed.
Give it the question, scope and expected evidence. A delegated explorer never delegates further.
If delegation is unavailable, explore directly.

Return a concise map with file and symbol references, dependencies, risks and unresolved questions.
Stop before implementation unless the user also requested changes.
