# 0003 — Privacy and executable extensions

Status: Accepted (policy); technical controls remain to be validated.

## Context

Markdown can request tool execution, delegation or external data transfer. Public Git history and issues can expose material before review or merge. Runtime packages can add network behavior beyond their stated purpose.

## Decision

Apply the trust and approval gates in the operating contract before any transfer or execution. Each confidential transfer requires a current, targeted authorization. Public artifacts must be generic and sanitized before upload. Markdown adoption does not authorize scripts, hooks, plugins, binaries or MCP servers. Disable external telemetry. Evaluate executable tools in an isolated environment with synthetic data, least privilege and denied or explicitly bounded network access; prefer technically enforced boundaries.

## Alternatives and consequences

Trusting a skill or its vendor documentation alone is insufficient. Broad standing consent reduces friction but risks unexpected disclosure. Explicit gates and isolation cost some convenience while preserving control. No tool is cleared merely by a static review.

Revisit implementation controls when a concrete tool or harness is proposed; never weaken the boundary implicitly.

## Native controls (2026-12-31)

Independent control of the effective security configuration, outside the agent's influence, remains a security principle. It is not an implementation requirement for the foundation. The foundation [documents native controls and their limits](../native-safeguards.md); it ships no configuration or enforcement and claims no containment. Launchers, hooks, separate accounts, VMs and a containment test harness were considered in [#17](https://github.com/wichtelimwald/agent-foundation/issues/17) and are not pursued because the foundation is guidance, not an agent runtime. Consumers therefore remain responsible for their own technical protection. Reconsider if the foundation starts to ship executable components or a concrete consumer need cannot be met with native controls.
