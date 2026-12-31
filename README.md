# agent-foundation

Reusable, vendor-independent rules and skills for AI-assisted development and collaboration.

The foundation is a small, versioned collection of Markdown guidance, not an agent runtime. It favors native Git and open file conventions over mandatory installers, plugins or orchestration layers.

## Documentation

| Location | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Always-on operating contract |
| [docs/native-safeguards.md](docs/native-safeguards.md) | Native settings that support the contract's privacy and authorization requirements, with limits and checks |
| [docs/decisions/](docs/decisions/) | Decision rationale and consequences; consult when relevant |
| [NOTICE.md](NOTICE.md) | Provenance, licensing and review status of external influences and adopted material |
| [LICENSE](LICENSE) | License of original foundation content |

Task-specific skills in [skills/](skills/) provide methods, not new permissions. Load only the skills relevant to the task. Generic skills: decision-making, technology-evaluation, development, systematic-debugging, foundation-review and continuity. Cross-references are optional; preserve the required outcome even when a related skill is absent. Framework and project instructions belong in their owning repositories; personal settings belong in user-owned configuration or appropriately scoped content repositories.

Optional skills (select for the relevant domain): `apple-design` for web interface design and motion, `accessibility` for accessible interfaces, and `agent-security-hardening` for runtime trust boundaries. The generic `foundation-review` skill can optionally consult a pinned Ponytail Audit reference for deeper repository-wide audits; it remains independently usable. Upstream guidance remains subject to AGENTS.md; examples and tool or dependency suggestions do not grant permissions. A complexity audit is not a substitute for correctness or security review.

## Distribution status

[Native Git distribution](docs/distribution.md) documents the consumer layout, selection, installation, update and rollback procedure. The consumer commits an exact foundation revision, an unchanged root `AGENTS.md`, selected skills and their notices. Project-owned `AGENTS.local.md` is separate and never replaced by a foundation update. No foundation tool is needed to use an already materialized snapshot. In a consumer, `Please update Agent Foundation` is enough to request an [update PR](docs/distribution.md#update-request-and-default-target). See the guide for the observed compatibility scope and limits. A release and consumer migration each require explicit approval. See [NOTICE.md](NOTICE.md) for provenance and license requirements.

No installer, hooks, plugins, MCP servers, CI workflow or runtime dependency is introduced by this initial contract.

## Contributing

Use issues for durable improvement proposals and focused PRs for changes. Consult the operating contract and applicable decision records. Use synthetic examples and review the complete payload for confidential information before publishing anything, including draft branches and issues.

License: original foundation content is MIT; third-party material retains its applicable terms.
