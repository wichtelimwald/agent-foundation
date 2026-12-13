---
name: systematic-debugging
description: Investigate bugs, unexpected behavior, build failures, regressions and performance problems before choosing a corrective change.
---

# Systematic debugging

## 1. Locate the failure

Read relevant errors and warnings completely. Establish expected versus actual behavior, the affected version and environment, and reproduction conditions. Compare recent code, configuration, dependency and environment changes.

For multi-component failures, trace the input, output and state across the relevant interfaces to isolate where behavior first diverges. Use minimal diagnostics, redacted values and synthetic inputs; do not print secrets or disclose private data. Trace the offending state back to its origin rather than treating the final exception as the cause.

## 2. Compare

Find a known-good case, implementation or revision. Compare the relevant differences and prerequisites, including data, configuration, versions and timing. Read enough of the reference to understand why it works rather than copying its surface pattern.

## 3. Test an explanation

State a concrete hypothesis, the evidence supporting it and an observation that would distinguish it from alternatives. Change one relevant variable in a controlled, reversible experiment. If the result contradicts the hypothesis, discard it and use the new evidence to narrow the investigation. Do not accumulate speculative fixes.

## 4. Correct and verify

Once the cause is supported, reproduce it with a regression check where practical, then use development for a focused correction. Verify the original symptom and affected sibling paths. Distinguish a confirmed fix from a mitigation or an unconfirmed explanation.

If evidence remains insufficient, record what is known, what was ruled out and the smallest next investigation. Repeated failed fixes are a reason to reassess assumptions, boundaries and architecture rather than repeat the same approach. Discuss material changes before expanding scope. If urgent containment is necessary, make its temporary nature and authorization explicit; do not present containment as root-cause resolution.
