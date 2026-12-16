# 0005 — Native Git distribution

Status: Accepted (direction); implementation not yet validated.

## Context

Consumers need selective, reproducible updates of rules and skills while preserving their local guidance. Already materialized guidance must work without package tooling.

## Decision

Start with native Git and open file conventions (AGENTS.md and SKILL.md). Use versioned releases (Semantic Versioning) and pin consumers to exact revisions. Commit materialized content; consumer-owned update PRs are reviewed and never auto-merged. Do not maintain a central consumer list. Prefer static harness adapters over executable tooling.

Keep the unchanged materialized foundation contract separate from project-owned local rules. Use a consumer-owned selection and pin, and carry the full small notice set to avoid broken references and per-skill bookkeeping. Use one manual Git-only workflow with a temporary bare source clone: isolation keeps foundation Git objects out of the consumer's object store and removes the requirement for matching Git object formats. No generator, updater script or permanent extra checkout. The [distribution procedure](../distribution.md) is the canonical operational description.

## Alternatives and consequences

| Source retrieval | Matching object formats needed | Foundation objects isolated from consumer | Trade-off |
| --- | --- | --- | --- |
| Direct `git fetch` into consumer | Yes | No | Slightly simpler for matching formats; adds source objects to the consumer's object store, not to its branch history. |
| Temporary normal clone | No | Yes | Direct file copy is convenient, but a working-tree checkout is unnecessary and may apply conversion or filters. A clone without checkout is effectively equivalent here; bare makes that intent explicit. |
| **Temporary bare clone (chosen)** | No | Yes | No source checkout; local Git objects support exact revision, inventory and byte checks and old/new diffs. Temporary storage and source-clone setup are the cost. |
| Commit-pinned hosting archive | No | Yes | Simple download; provider-specific and no local source objects for independent blob verification or Git diffs. |
| `git archive --remote` | No | Yes | No source clone, but depends on server support and permitted revisions; the result alone does not provide local source objects. |

Prefer the bare clone even for newly created repositories with matching formats: its incremental cost is expected to be small for this Markdown collection, while one workflow removes the format prerequisite and keeps source objects separate. The actual cost and reliability are phase 6 validation topics. See Git's [object formats](https://git-scm.com/docs/git-init), [fetch](https://git-scm.com/docs/git-fetch), [clone](https://git-scm.com/docs/git-clone), [attributes](https://git-scm.com/docs/gitattributes) and [remote archives](https://git-scm.com/docs/git-archive); [commit-pinned GitHub archives](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives) are one example.

Copier can help with template updates and local customization. A specialized agent package manager can provide dependency resolution and harness deployment. Neither is justified before a concrete need. Native Git reduces dependencies but leaves selection and drift to be validated. A managed section in AGENTS.md or a generated combined file would avoid a model-driven local-file read but introduce replacement or generation logic and drift risks. Separate files have clear ownership and minimal update conflicts; loading the local file depends on the harness and agent following the instruction. If a target cannot reliably honor it, reconsider a composed file or supported static adapter for that target before migration.

Validate the approach against the [practical verification cases](../distribution.md#harness-verification-phase-6) before releasing or migrating consumers. Revisit Copier or another tool only if an actual limitation warrants it.
