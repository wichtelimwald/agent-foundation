---
name: decision-making
description: Use when clarifying material choices, ambiguous requirements or trade-offs, challenging a proposal or recording an accepted decision.
license: MIT
---

# Decision-making

## Clarify the choice

1. Establish the desired outcome, current facts, constraints, non-goals and last accepted baseline. Look for contradictions between the request, existing decisions and actual behavior.
2. Identify decisions that depend on other decisions. Research inspectable facts directly; keep unresolved preferences and choices separate from missing evidence.
3. Raise the most consequential currently answerable choice, with a recommended default, credible alternatives and the decisive trade-off. Number options or proposed changes for precise reference. Reconsider the next question after the answer.
4. For coupled decisions, expose the dependency rather than assuming an answer. For trivial reversible details, proceed within the agreed scope. Do not turn a small clarification into a design interview.
5. Where terminology matters, use concrete cases and counterexamples to distinguish overloaded terms; check them against existing definitions and implementation. Record a durable definition only when useful, using the project's existing documentation.

Agree substantive requirements before selecting an artifact structure or implementation. For substantive technical comparisons, assess credible alternatives against constraints and evidence; consult technology-evaluation if available.

## Record consequential decisions

Use the project's existing decision record convention. A useful record contains:

- Context: problem, constraints and status.
- Decision: the accepted choice and scope.
- Rationale: why the choice best meets the stated constraints.
- Alternatives: credible options and why they were not selected.
- Consequences: benefits, costs, risks, remaining uncertainty.
- Reconsideration: what evidence or changed circumstances could reopen the choice.

Do not mark proposals as accepted. When changing a prior decision, preserve the history and make supersession clear. No new record is needed for routine implementation details that existing decisions already settle.
