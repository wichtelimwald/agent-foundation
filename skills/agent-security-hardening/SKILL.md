---
name: agent-security-hardening
description: Use when designing or reviewing AI agent runtimes, tool gateways, memory, workspace access, credential handling or multi-tenant isolation; require enforced trust boundaries and evidence.
license: MIT (see NOTICE.md and licenses/ecc-MIT.txt for required upstream notices)
---

# Agent security hardening

For systems that convert untrusted content or model decisions into privileged actions. This skill addresses runtime enforcement, not merely agent instructions or general application security.

## Establish boundaries

Map relevant flows from input through parsing, validation, authorization and side effect. Include model output, retrieved content, persisted memory, tool responses, environment values and cross-agent messages. Identify the authenticated principal, resource, action, permitted destination, scope, limits and recovery path. Every write, command, network mutation and credential use needs a named authorization boundary. Derive bounds from requirements and deployment constraints, not arbitrary constants. If an essential bound is unspecified, surface the decision and verify that unbounded configuration is rejected.

Use read-only integration scopes by default. Grant mutation capabilities separately. Enforce authorization in deterministic code immediately before the action; a prompt, model-generated approval or upstream schema alone cannot authorize it. For irreversible operations, the real entry point must verify authorization for the exact operation and resource scope and require explicit confirmation or valid scoped pre-approval; block the action when evidence is missing. Fail closed if ownership, authorization or containment is uncertain. Apply the operating contract's approval and disclosure gates for agent work; the product must enforce its own agreed security requirements. Keep untrusted content separate from trusted authorization and control messages.

## Enforce containment

- **Identifiers and commands:** validate identifiers against the permitted format and length for their actual use; reject missing, malformed and oversized inputs. Use structured argument APIs rather than building shell commands from untrusted text. Separate options from data where supported.
- **Network and credentials:** deny destinations outside the approved purpose and scope. Validate schemes, origins, resolved and connected addresses, redirects and transport at the connection boundary; reject URLs containing embedded credentials. Prevent DNS rebinding and unauthorized access to internal services; explicitly scoped internal integrations are distinct from arbitrary user-controlled URLs. Do not forward credentials across origins without authorization. Use verified encrypted transport for sensitive remote requests.
- **Filesystem:** restrict access to authorized workspace resources. Reject unintended absolute or traversal paths, ambiguous platform-specific names and alternate path encodings. Check component-aware containment, not string prefixes. Address symlink and check/use races using appropriate OS primitives or sandboxing; path normalization alone is insufficient. Verify the actual opened resource where required.
- **Secrets and temporary data:** use the platform's credential store or scoped injection, minimal privileges and restrictive storage permissions. Keep secrets out of model context, arguments, diagnostics and public artifacts. Redact before logging; minimize retention, prefer private runtime directories to shared temporary storage, create sensitive resources atomically and clean up on failure. Record cleanup failures without exposing secrets and rotate exposed credentials. Treat memory wiping as best effort, not a guarantee. Do not add product telemetry or other egress beyond agreed product requirements; secrets must never enter telemetry. The operating contract still governs agent-work telemetry.
- **Tool I/O:** bound requests, output, processing time and resource usage. Parse structured data, reject invalid encoding or schema and neutralize unsafe control sequences for display. Represent truncation and failures explicitly, not as successful empty output. Keep only necessary redacted audit evidence within the authorized scope.

## Demonstrate enforcement

Using isolated synthetic inputs and authorized resources, exercise the actual action boundary with representative valid and invalid cases. Show that unauthorized actions, cross-resource or cross-tenant access, path escapes, unsafe destinations or redirect changes, and untrusted instructions cannot cause prohibited side effects. Test rejection of irreversible actions missing operation/resource authorization or confirmation/pre-approval and verify no side effect occurred. Check rejection of unbounded configurations, failure cleanup, credential redaction using synthetic sentinel secrets across emitted channels, and handling of malformed or oversized responses.

Confirm applicable operating-system and network isolation through actual enforcement checks, not mocks alone. Record the revision, environment, observed behavior, evidence of absence of prohibited effects and unverified boundaries. Preserve relevant safeguards when simplifying. If an essential control or limit is missing, report the gap; do not claim the system is hardened until the applicable enforcement checks pass.

No offensive testing, external scanning, new tools or execution permissions are granted by this skill.
