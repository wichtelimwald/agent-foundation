# 0002 — External skill admission and updates

Status: Accepted (design).

## Context

External skills can reduce reinvention but may duplicate existing rules, add context cost, impose unwanted workflows or request unauthorized actions.

## Decision

Evaluate individual skills for concrete additional value, scope, compatibility, security, provenance, licensing, maintenance and reversibility. Prefer unchanged upstream material where it fits; otherwise adapt, integrate principles, or omit it. No full collection installation by default. Pin adopted material, review upstream changes periodically, and use reviewed PRs for updates. Monthly review is an initial cadence, not an automated job.

## Alternatives and consequences

Installing whole collections is convenient but broadens the trust and maintenance surface. Rewriting everything loses useful upstream work. Selective admission preserves value without competing rules, at the cost of review effort. Record origin and local changes in the provenance register.

Revisit cadence or tooling when actual maintenance cost warrants it.
