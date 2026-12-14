# Provenance and third-party notices

Original foundation content is licensed under the root MIT license. The operating contract and generic skills use original wording and selectively adapt upstream methods. No executable components, third-party assets or complete upstream skill files are included.

The following public sources informed the design. The listed review references identify upstream snapshots inspected during evaluation; they are not claims about the exact historical version that first inspired a principle.

| Source | Reviewed reference | License at reviewed reference | Influence / status |
| --- | --- | --- | --- |
| [Caveman](https://github.com/JuliusBrussee/caveman) | tree `c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97` | Apache-2.0; historical MIT portions | Concise communication; inspiration only |
| [i-have-adhd](https://github.com/ayghri/i-have-adhd) | tree `658a9d0ff51e087300d864d8fa3569426337f997` | MIT | Bounded steps and clear progress; inspiration only |
| [Matt Pocock skills](https://github.com/mattpocock/skills) | tree `de544d8daf3a6da0c6e55fee8b0c136bef0b1b8e` | MIT | Decision clarification and recording; inspiration only |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | commit `e3ba2aa6f1e6f0bc4d69eb09c9f0d0a93af56156` | MIT | Simplicity and complexity review; inspiration only in this revision |
| [Superpowers](https://github.com/obra/superpowers) | tree `22f0b463e7a5e579904dd6211a520321035526f7` | MIT | Evidence-based development and review; adapted methods (see below) |
| [Sol Advisor](https://github.com/DannyMac180/sol-advisor) | tree `37b75cad535abdd46531f0227483a8842d045ab8` | MIT | Selective delegation; inspiration only |

License texts were inspected at the listed references. This is not a blanket license, security or execution clearance for those projects.

Before adding actual external material, record its exact source revision and path, copyright, license, redistribution obligations, adoption type, local modifications, purpose and approval status. Include required license and NOTICE texts in the distributed subset. For adapted material, preserve applicable notices and identify modifications. Keep future candidate evaluations separate from claims about shipped content.

## Adapted methods

Superpowers (MIT, Copyright (c) 2025 Jesse Vincent): see [full license](licenses/superpowers-MIT.txt). Distributed subsets must include the root `LICENSE`, applicable provenance entries from `NOTICE.md` (or the full register), and all applicable full upstream license and copyright notices. Subsets containing `development`, `review` or `systematic-debugging` must include `licenses/superpowers-MIT.txt`. The reviewed tree above contains the following sources. The foundation versions are shortened, rewritten adaptations; they omit mandatory rituals and external tooling, preserve evidence and root-cause investigation, and remain subject to the operating contract.

| Upstream path | Blob SHA | Foundation destination / modification |
| --- | --- | --- |
| `skills/systematic-debugging/SKILL.md` | `62fc752aaef59a8bbed5d305f4cadc60f8ae07ed` | `skills/systematic-debugging/SKILL.md`: proportional investigation, no fixed retry count, privacy-safe diagnostics |
| `skills/test-driven-development/SKILL.md` | `46838cc9e893c06259e3bdad0fc2425b36242f15` | `skills/development/SKILL.md`: proportionate test-first and regression evidence without forced deletion |
| `skills/receiving-code-review/SKILL.md` | `950da7b74bf6dbed6b8726d12ddadd65a9f5fda7` | `skills/review/SKILL.md`: evaluate feedback and document accepted corrections |
| `skills/verification-before-completion/SKILL.md` | `7d45333cc4a49c57a80df6c1fe2fa777a207afbc` | `skills/review/SKILL.md`: claims scoped to actual evidence and revision |

Additional Superpowers influences (ideas only): `skills/systematic-debugging/condition-based-waiting.md` (blob `70994f777c586f7d4c43033aac34c7cf0da6688b`) informs condition-based tests in development; `skills/systematic-debugging/root-cause-tracing.md` (blob `0e72e8f9566b7ef85e814633d1feacad9d0c5868`) informs tracing in systematic debugging.

Decision-making also draws on the design-dependency and terminology ideas in Matt Pocock's `skills/productivity/grilling/SKILL.md` (blob `bfbc297f16d840487f8682b91d40cd8004b1f8ce`) and `skills/engineering/domain-modeling/SKILL.md` (blob `310b16e0b7147a1f566921273829574c11e02b39`) at the reviewed tree above; inspiration only, no source text or mandatory workflow imported. Continuity uses small-step and resumption principles from i-have-adhd, not its hooks or runtime. No upstream tooling or execution is approved by these entries. Generic skill content is proposed for review; harness behavior is not yet validated.
