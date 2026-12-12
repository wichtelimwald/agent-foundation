# 0004 — Selective delegation

Status: Accepted (initial policy).

## Context

Delegation can improve independent review, parallel work and model cost, but duplicated context and coordination can increase total cost. Small tasks often gain little.

## Decision

Default to solo work. Allow a bounded delegation scope approved by the maintainer, rather than asking for each call inside that scope. Define purpose, allowed agents or providers, access, and verification. Additional scope needs approval; confidential transfers require separate targeted consent. Judge the overall cost and expected quality gain, not only the price per model token.

## Alternatives and consequences

Mandatory per-task delegation is expensive and may create conflicting changes. Prohibiting all delegation loses useful specialization and independent review. A bounded scope balances flexibility with control. No custom router or rigid cost formula is introduced; the optimum is not established.

Revisit when observed cost or quality provides evidence for a better policy.
