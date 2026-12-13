---
name: development
description: Implement authorized changes with the smallest sufficient solution, proportionate regression tests and revision-specific evidence.
---

# Development

## Prepare

Trace the actual flow, interfaces and callers. Establish the behavior to preserve and the requested delta. Read existing guidance and decisions. Inspect current working changes before editing; preserve unrelated or uncommitted work.

Apply the operating contract's simplicity order. For shared behavior, inspect sibling paths; prefer removal or reuse over another abstraction. For substantive dependency or architecture choices, use technology-evaluation before adoption. Keep a single focused branch and PR for the coherent change.

## Implement and test

- For non-trivial behavior, define a check that distinguishes the desired result from the existing behavior. Prefer a failing regression test before changing implementation when practical.
- Verify that the initial failure is the expected missing behavior or defect, not broken test setup. Implement the smallest correction, rerun the check and simplify only while preserving behavior.
- Test observable behavior, boundaries, error cases and recovery in proportion to risk. Use real components when practical; isolate external dependencies with appropriate test doubles. Avoid testing only the test double, incidental implementation details, or timing through arbitrary sleeps.
- If a test-first approach is impractical (for example, exploratory work or documentation-only changes), choose suitable evidence and explain any remaining regression gap. Do not discard existing work merely to follow a test ritual.
- For unexpected failures, use systematic-debugging. Do not hide failures by weakening tests or checks.
- Update existing canonical docs for changed behavior, decisions, dependencies or setup. Preserve approved interfaces and requirements; propose unrelated improvements separately.

## Complete

Inspect the actual diff for needless concepts, files, dependencies and duplicated mechanisms. Run focused checks and relevant broader regression checks using the repository's existing commands. Report pre-existing failures separately from introduced failures; do not claim a green suite from a partial run.

Use review for the final evidence and risk check. Record the actual revision, results and remaining unverified behavior in the PR. For tasks requiring local execution by the maintainer, provide a complete bounded command sequence and request the relevant results together.
