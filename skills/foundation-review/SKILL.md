---
name: foundation-review
description: Use when reviewing a change, architecture, documentation, agent instructions or a pull request, auditing a repository for quality or complexity, assessing feedback or verifying readiness.
license: MIT (see NOTICE.md and licenses/superpowers-MIT.txt for required upstream notices)
---

# Review

## Establish scope and evidence

Identify the exact base and head revision, requested behavior, applicable decisions and affected paths. Inspect the full relevant change and surrounding behavior; use existing check results only for the revision and scope they cover. Separate reviewing from implementing corrections.

For a deeper repository-wide quality or complexity audit, optionally consult the pinned [Ponytail Audit](references/ponytail-audit.md) when available. Apply its methods only within the authorized scope; this skill's review dimensions, evidence, safeguards, language, findings and readiness requirements take precedence over upstream output limits, verdicts and shortcut conventions. A complexity-only audit is not a full review. The review method remains complete without the reference.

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

Number findings. Give severity (for example, blocker, major, minor or nit), exact location, evidence, plausible impact and smallest effective correction; put blockers first. Distinguish defects from suggestions and open questions. For text changes, show the original and proposed wording when useful. Record PR findings and resolutions in the relevant discussion or review thread.

On receiving feedback, inspect the actual issue before applying a suggestion. Clarify unclear items before implementing related changes. Explain disagreements with evidence; ask about unresolved material choices. Leave rejected suggestions unapplied and document why. Group related approved corrections, verify the affected class of cases, and document each resolution.

## Readiness

For each material success claim, identify evidence that can actually establish it. Run the relevant check when possible and permitted, read its result and exit status, and verify that it covers the actual revision. Inspect a worker's diff rather than relying on a completion report. Name checks not run, failures and limitations; do not imply independent review from self-review.

Running code from the change under review, including its tests, build or install steps, hooks, scripts and newly added dependencies, executes it with your permissions; importing a module runs its top-level code. Decide by actual provenance and authorization, not by who authored or submitted the change: author, committer and pull request metadata can be spoofed, and an authorized author's change can still contain third-party, generated or fetched code. Run such code only if each executed part has a verified origin that the user has authorized for execution in this task, or with the user's explicit approval in an isolated environment without credentials, secrets or network access. Otherwise rely on reading, reasoning and existing check results for the exact revision, and report what was not run.

State whether the change is ready for maintainer consideration, needs changes, or is blocked. Readiness is not merge authorization or user acceptance.
