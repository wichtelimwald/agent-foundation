# 0005 — Native Git distribution

Status: Accepted (direction); Claude Code adapter updated after phase 6 validation. Bounded Codex desktop and direct repository-tool chat evidence recorded in [#8](https://github.com/wichtelimwald/agent-foundation/issues/8); first release and consumer migration require separate approval.

## Context

Consumers need selective, reproducible updates of rules and skills while preserving their local guidance. Already materialized guidance must work without package tooling.

## Decision

Start with native Git and open file conventions (AGENTS.md and SKILL.md). Pin consumers to exact revisions; releases (Semantic Versioning) are optional labels (see the update on the default target below). Commit materialized content; consumer-owned update PRs are reviewed and never auto-merged. Do not maintain a central consumer list. Prefer static harness adapters over executable tooling.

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

Copier can help with template updates and local customization. A specialized agent package manager can provide dependency resolution and harness deployment. Neither is justified before a concrete need. Native Git reduces dependencies but leaves selection and drift to be validated. A managed section in AGENTS.md or a generated combined file would avoid a model-driven local-file read but introduce replacement or generation logic and drift risks. Separate files have clear ownership and minimal update conflicts. Without a harness import, loading the local file depends on the agent following the instruction. If a target cannot reliably honor it, reconsider a composed file or supported static adapter for that target before migration.

Validate the approach against the [practical verification cases](../distribution.md#harness-verification-phase-6) before releasing or migrating consumers. Revisit Copier or another tool only if an actual limitation warrants it.

## Update: Claude Code adapter imports the local file (phase 6)

Phase 6 tested new sessions of Claude Code in the Claude desktop app (version 2.1.358, Sonnet 5.6) with synthetic consumers ([evidence](https://github.com/wichtelimwald/agent-foundation/pull/9)). With the one-line adapter `@AGENTS.md`, the contract was always loaded, but the agent did not reliably read AGENTS.local.md: the same question once ignored the local rule and once applied it. With an additional `@AGENTS.local.md` import, the local rules were part of the loaded instructions in every run, were loaded once, and a missing file was skipped without error.

Decision: the managed Claude Code adapter imports both AGENTS.md and AGENTS.local.md, as described in the [distribution procedure](../distribution.md). The contract keeps its read instruction for harnesses without such imports. The local file stays project-owned and is not copied.

Alternatives considered:

- Rely on the contract's read instruction alone. No adapter change, but not deterministic in the target harness.
- Broaden the contract trigger (for example to questions about the repository). It may raise the rate, but it remains model-driven and changes the shared contract for every harness.
- A composed or generated root file. Deterministic, but it brings back generation, replacement and drift logic.

Consequences: a static, tool-free adapter with deterministic loading in Claude Code. A missing or misnamed local file is not reported by the harness. The adapter now names a project-owned path. Existing consumers would update the managed adapter with their next foundation update; none exist yet.

Reconsider if Claude Code changes its import semantics (for example, a missing import becomes an error, or files are loaded twice), if an unreadable local file is skipped silently where the contract requires a report, or if a target harness offers a supported native way to load AGENTS.local.md.

## Update: one-request consumer update from main (2026-12-31)

Decision ([#20](https://github.com/wichtelimwald/agent-foundation/issues/20)): for an explicit request to update a consumer, the default target is the current head of the source's protected `main`, resolved once to an exact commit. An explicitly requested revision takes precedence. The [distribution procedure](../distribution.md#update-request-and-default-target) defines the request and its gates.

Alternative: default to the latest release tag. It adds a release step before reviewed changes reach consumers.

Consequences: a short request is sufficient; the target can contain unreleased changes, so the source delta review and [repository protection](0008-repository-protection.md) matter. No continuous tracking or automatic merge.

Reconsider if `main` loses its protection or a consumer needs release-only updates.
