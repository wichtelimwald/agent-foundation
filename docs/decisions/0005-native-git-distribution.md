# 0005 — Native Git distribution

Status: Accepted (direction); implementation not yet validated.

## Context

Consumers need selective, reproducible updates of rules and skills while preserving their local guidance. Already materialized guidance must work without package tooling.

## Decision

Start with native Git and open file conventions (AGENTS.md and SKILL.md). Use versioned releases (Semantic Versioning) and pin consumers to exact revisions. Commit materialized content; consumer-owned update PRs are reviewed and never auto-merged. Do not maintain a central consumer list. Prefer static harness adapters over executable tooling.

Keep the unchanged materialized foundation contract separate from project-owned local rules. Use a consumer-owned selection and pin, and carry the full small notice set to avoid broken references and per-skill bookkeeping. Use one manual Git-only workflow with a temporary bare source clone: isolation avoids importing foundation history or requiring matching Git object formats in consumers. No generator, updater script or permanent extra checkout. The [distribution procedure](../distribution.md) is the canonical operational description.

## Alternatives and consequences

Copier can help with template updates and local customization. A specialized agent package manager can provide dependency resolution and harness deployment. Neither is justified before a concrete need. Native Git reduces dependencies but leaves selection and drift to be validated. A managed section in AGENTS.md or a generated combined file would avoid a model-driven local-file read but introduce replacement or generation logic and drift risks. Separate files have clear ownership and minimal update conflicts; loading the local file depends on the harness and agent following the instruction. If a target cannot reliably honor it, reconsider a composed file or supported static adapter for that target before migration.

Validate the approach against the [practical verification cases](../distribution.md#harness-verification-phase-6) before releasing or migrating consumers. Revisit Copier or another tool only if an actual limitation warrants it.
