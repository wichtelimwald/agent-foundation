# 0005 — Native Git distribution

Status: Accepted (direction); implementation not yet validated.

## Context

Consumers need selective, reproducible updates of rules and skills while preserving their local guidance. Already materialized guidance must work without package tooling.

## Decision

Start with native Git and open file conventions (AGENTS.md and SKILL.md). Use versioned releases (Semantic Versioning) and pin consumers to exact revisions. Commit materialized content; consumer-owned update PRs are reviewed and never auto-merged. Do not maintain a central consumer list. Prefer static harness adapters over executable tooling.

The consumer root `AGENTS.md` is an unchanged materialized copy of the foundation contract; it explicitly instructs the agent to read the optional project-owned root `AGENTS.local.md` before work. Keep selected complete skill directories under `.agents/skills/`, local skills separately owned, and the pin and full notices under `.agents/foundation/`. Use a minimal `CLAUDE.md` import and relative per-skill symlinks for compatibility where needed; never replace existing local instructions or adapters blindly. A single consumer-owned pin/selection record defines the managed paths. See [distribution procedure](../distribution.md).

Use a documented, manual Git-only materialization and update procedure first. No generator, marker-based section replacement, updater script or mandatory extra checkout. Abort on unexplained drift or path collisions; review an explicit revision change before updating. Include the small complete license set and unmodified provenance register to avoid broken notice links and per-skill license bookkeeping. Preserve the consumer's license separately.

## Alternatives and consequences

Copier can help with template updates and local customization. A specialized agent package manager can provide dependency resolution and harness deployment. Neither is justified before a concrete need. Native Git reduces dependencies but leaves selection and drift to be validated. A managed section in AGENTS.md or a generated combined file would avoid a model-driven local-file read but introduce replacement or generation logic and drift risks. Separate files have clear ownership and minimal update conflicts; loading the local file depends on the harness and agent following the instruction. If a target cannot reliably honor it, reconsider a composed file or supported static adapter for that target before migration.

Test two synthetic consumers, selective updates, local preservation, license carry-through, rollback, reproducibility and harness behavior. Explicitly test reading root AGENTS.local.md before work (present, absent, unreadable and conflicting cases), including direct repository-tool sessions and each supported harness. Check that adapters do not double-load conflicting instructions or discover local reference files as independent skills. For the optional Ponytail reference, verify that it is not independently discovered or triggered as a skill, that review works with and without the reference, and that upstream output caps, verdicts and repository shortcut comments cannot suppress material findings or safeguards. Verify the reference's applicable license carry-through. Revisit Copier or another tool only if an actual limitation warrants it.
