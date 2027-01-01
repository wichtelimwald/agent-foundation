# 0007 — Initial skill scope

Status: Accepted; initial generic and optional content reviewed ([#3](https://github.com/wichtelimwald/agent-foundation/pull/3), [#5](https://github.com/wichtelimwald/agent-foundation/pull/5)); bounded selected-skill distribution and harness evidence in [#8](https://github.com/wichtelimwald/agent-foundation/issues/8), not validation of all optional skills' behavior.

## Context

The initial foundation should consolidate common methods without importing competing process bundles or platform-specific guidance.

## Decision

Start with generic methods for decision-making, technology evaluation, development, systematic debugging, review and continuity. Treat these names as working scopes, not a fixed taxonomy.

Integrate communication, small-step collaboration, selective delegation, simplicity and evidence-based development principles. Adapt useful systematic-debugging and test-first methods; consolidate decision clarification and review rather than loading overlapping skills. Do not adopt entire Caveman, Superpowers, Ponytail, ECC or Sol Advisor collections. Retain the unchanged Ponytail audit skill as an optional candidate approved for inclusion subject to redistribution checks (refined below). Do not add its separate debt workflow.

Optional design and accessibility skills are candidates for selective distribution. Keep platform-specific skills in the relevant projects. Do not introduce a mandatory context router, memory bank, or agent orchestration layer. Track durable learning through issues and reviewed updates at the owning repository, not a second knowledge store.

ProjectAtlas and Graphify are useful optional candidates but not approved runtime dependencies. Test their isolated local operation, data flows, delegation, telemetry and installation boundaries before proposing adoption. Graphify semantic extraction and external providers are out of scope for the initial offline candidate. Security-bounty guidance requires further review.

## Phase 4 refinement (accepted direction; implementation reviewed in #5)

Refine the original optional-skill decision: Ponytail Audit remains unchanged at a reviewed newer upstream pin, but is an optional local reference of `foundation-review`, not a separately discoverable skill. Its scope has expanded to quality, safety, scale and complexity. Keep the complete generic review method independently usable so upstream removals or missing references cannot weaken it; accept bounded overlap only when a deeper audit calls for the reference. Review upstream updates before changing the pin. No runtime fetch or automatic update.

Admit adapted Apple Design and Accessibility guidance for distinct UI tasks, plus an adapted Agent Security Hardening skill for deterministic runtime enforcement at tool, credential, network and workspace boundaries. The latter complements generic security review with implementation and verification methods, not new agent permissions. A separate generic review framework or a complete ECC installation would duplicate capabilities and broaden the trust surface. Keep framework-specific implementation details beyond cross-platform accessibility mappings in the owning projects. Source and modification details belong in NOTICE.md; verify reference loading and distribution in the subsequent phases.

## Alternatives and consequences

Wholesale installation increases overlapping instructions and trust surface. A minimal shared set preserves task-specific expertise but requires deliberate selection. Use application scenarios to test quality rather than building speculative test infrastructure.

Revisit when a concrete consumer need or evaluation evidence justifies a new skill.

## Phase 6 update: `review` renamed to `foundation-review`

In Claude Code a project skill named `review` replaced the built-in `/review` command in consumers (phase 6, T6 in [#9](https://github.com/wichtelimwald/agent-foundation/pull/9)). Rename the skill and its directory to `foundation-review` so that native review functions stay available and generic names do not collide with harness commands or other skills. Do not add an alias: it would bring the collision back and create a second name to maintain. Content and scope are unchanged; consumers select and link `foundation-review` instead. Prefer distinctive names for future foundation skills whose generic names may collide with harness commands.

## Model-specific prompting reference

Ship reviewed per-version prompt recommendations as an on-demand reference of `continuity` ([#4](https://github.com/wichtelimwald/agent-foundation/issues/4)), not as a separate skill or in the always-loaded contract. A pointer to vendor documentation alone would leave every agent to repeat the research. The cost is dated content: entries carry a review date and sources, and are corrected through reviewed PRs when real use or a new relevant version shows a need, without routine vendor research. Reconsider the location if prompts are regularly written without `continuity` being loaded.
