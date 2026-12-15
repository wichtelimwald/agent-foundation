# 0005 — Native Git distribution

Status: Accepted (direction); implementation not yet validated.

## Context

Consumers need selective, reproducible updates of rules and skills while preserving their local guidance. Already materialized guidance must work without package tooling.

## Decision

Start with native Git and open file conventions (AGENTS.md and SKILL.md). Use versioned releases (Semantic Versioning) and pin consumers to exact revisions. Commit materialized content; consumer-owned update PRs are reviewed and never auto-merged. Do not maintain a central consumer list. Prefer static harness adapters over executable tooling.

## Alternatives and consequences

Copier can help with template updates and local customization. A specialized agent package manager can provide dependency resolution and harness deployment. Neither is justified before a concrete need. Native Git reduces dependencies but leaves selection, drift and local composition to be validated.

Test two synthetic consumers, selective updates, local preservation, license carry-through, rollback, reproducibility and harness behavior. For the optional Ponytail reference, verify that it is not independently discovered or triggered as a skill, that review works with and without the reference, and that upstream output caps, verdicts and repository shortcut comments cannot suppress material findings or safeguards. Verify the reference's applicable license carry-through. Revisit Copier or another tool only if an actual limitation warrants it.
