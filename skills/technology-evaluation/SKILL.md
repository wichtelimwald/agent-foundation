---
name: technology-evaluation
description: Use when selecting or comparing tools, libraries, frameworks, services or architectures; evaluate evidence, hard constraints and trade-offs before adoption.
license: MIT
---

# Technology evaluation

## Establish viability

1. Describe the capability in user terms. Establish must-haves, non-goals, operating environment and acceptable trade-offs.
2. Include doing nothing, existing repository mechanisms, native facilities and maintained third-party options where credible. Consider custom implementation when it is a real alternative.
3. Inspect current primary sources, supported versions and actual integration requirements. Record source references and distinguish documented claims, tested behavior and unknowns.

Before treating a serious candidate as viable, check:

- Rights to use, modify, host and distribute code, SDKs, services, models, data and assets; check commercial restrictions, copyleft, required notices and transitive terms as applicable. A repository license alone does not establish clearance.
- Data flows, storage, retention, network destinations, credentials, telemetry, trust boundaries, privileges and supply-chain exposure.
- Maintenance and security response, compatibility, deployment and packaging, runtime and resource requirements, accessibility and recovery where relevant.
- Operational cost, integration effort, migration, lock-in and exit options.

Unresolved must-have constraints or licensing/security gates remain unresolved; do not score them away.

## Compare and decide

Select decision-specific criteria. Agree subjective weights before applying a weighted matrix; show evidence for ratings and keep unknowns visible. If plausible changes in weights reverse the ranking, expose that sensitivity. Do not use a matrix where a short trade-off comparison suffices.

Prototype only decision-changing unknowns. Keep evaluation isolated, use synthetic inputs and respect the operating contract's execution and disclosure gates. Test the actual version, expected deployment and integration with existing choices.

Recommend the simplest viable option, explain what it gains and sacrifices, and state when another option would be better. Include lifecycle cost and reversibility for a custom solution. Record the consequential choice with rationale, alternatives, consequences and reconsideration conditions in the project's decision records; consult decision-making if available. Distinguish a candidate, a successful experiment and an approved dependency.
