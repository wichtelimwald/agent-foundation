---
name: review
description: Review code, architecture, documentation, agent instructions and pull requests; evaluate findings and substantiate readiness claims.
---

# Review

## Establish scope and evidence

Identify the exact base and head revision, requested behavior, applicable decisions and affected paths. Inspect the full relevant change and surrounding behavior; use existing check results only for the revision and scope they cover. Separate reviewing from implementing corrections.

## Review dimensions

Choose dimensions proportionate to the change:

- Correctness: requirements, edge cases, failure modes, state, concurrency, resource use and recovery.
- Simplicity: unnecessary behavior, abstractions, configuration, duplicated rules, dependencies or files; existing mechanisms that can replace them.
- Architecture: justified boundaries and dependency direction, credible alternatives, compatibility, migration, maintenance and reversibility.
- Security and privacy: input validation, injection, privilege escalation, credentials, retention, egress, telemetry, supply chain and unauthorized actions. Instructions alone are not a security boundary; check actual enforcement where relevant.
- Usability and accessibility: meaningful workflows, error feedback, interaction and platform constraints.
- Evidence: regression coverage, relevant tests and unverified paths; docs, licenses and decisions consistent with the actual change.

Do not reward a smaller diff that removes an explicit safeguard or required behavior.

## Findings and follow-up

Number findings. Give severity, exact location, evidence, plausible impact and smallest effective correction; put blockers first. Distinguish defects from suggestions and open questions. For text changes, show the original and proposed wording when useful. Record PR findings and resolutions in the relevant discussion or review thread.

On receiving feedback, inspect the actual issue before applying a suggestion. Explain disagreements with evidence; ask about unresolved material choices. Preserve rejected suggestions as unchanged. Group related approved corrections, verify the affected class of cases, and document each resolution.

## Readiness

For each material success claim, identify evidence that can actually establish it. Run the relevant check when possible, read its result and exit status, and verify that it covers the actual revision. Inspect a worker's diff rather than relying on a completion report. Name checks not run, failures and limitations; do not imply independent review from self-review.

State whether the change is ready for maintainer consideration, needs changes, or is blocked. Readiness is not merge authorization or user acceptance.
