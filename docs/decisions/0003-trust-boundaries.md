# 0003 — Privacy and executable extensions

Status: Accepted (policy); technical controls remain to be validated.

## Context

Markdown can request tool execution, delegation or external data transfer. Public Git history and issues can expose material before review or merge. Runtime packages can add network behavior beyond their stated purpose.

## Decision

Apply the trust and approval gates in the operating contract before any transfer or execution. Each confidential transfer requires a current, targeted authorization. Public artifacts must be generic and sanitized before upload. Markdown adoption does not authorize scripts, hooks, plugins, binaries or MCP servers. Disable external telemetry. Evaluate executable tools in an isolated environment with synthetic data, least privilege and denied or explicitly bounded network access; prefer technically enforced boundaries.

## Alternatives and consequences

Trusting a skill or its vendor documentation alone is insufficient. Broad standing consent reduces friction but risks unexpected disclosure. Explicit gates and isolation cost some convenience while preserving control. No tool is cleared merely by a static review.

Revisit implementation controls when a concrete tool or harness is proposed; never weaken the boundary implicitly.
