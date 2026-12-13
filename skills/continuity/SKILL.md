---
name: continuity
description: Resume interrupted work, hand off a task or capture durable improvements without relying on chat history or duplicating repository state.
---

# Continuity

## Resume

1. Read the relevant repository guidance and existing entry point or handover, if present. Inspect current branch state, relevant PRs, diffs, review threads, decisions and checks; protect work already in progress.
2. Recover the last accepted baseline, the unresolved task and any actual blocker. Treat chat summaries, old SHAs, check counts, mergeability and scratch locations as leads rather than current facts. A computed PR merge commit is not a completed merge.
3. Read only the canonical documents needed for the task. If the active work is ambiguous after checking the repository, surface the missing decision instead of guessing.
4. Give a compact re-entry: verified state, next concrete action and blocker if any. Continue authorized work rather than asking for the same permission again.

## Persist changes where they belong

| Information | Canonical location |
| --- | --- |
| Implementation, review, checks and task authorization | Relevant PR |
| Backlog and proposed durable improvements | Issue tracker |
| Accepted consequential decisions | Decision records |
| Product behavior and supported setup | Existing product or setup documentation |
| Dependency provenance and license evidence | Applicable notices and evidence |
| Generic rules or task methods | Owning rule or skill, through reviewed changes |
| Personal context | Appropriately scoped user-owned configuration or content repository |

For recurring problems, check existing issues before proposing a new one. Record the observed failure, impact, evidence and suggested improvement in the owning repository. Keep confidential context out of public reports, including upstream issues. When an improvement is approved and implemented at its canonical location, close the issue rather than maintaining a second knowledge store.

## Pause or hand over

Check that the relevant PR describes the real state and unresolved findings, and that material decisions or changes are recorded. Update a stable handover only when the entry point, ownership, blocker or next action changes in a way not evident from the linked sources. Replace obsolete state; do not append routine status snapshots. A PR link and next action can suffice.

Keep authorization scoped to its task. Recheck validation after relevant changes, and distinguish implemented, verified, merged and explicitly accepted states.
