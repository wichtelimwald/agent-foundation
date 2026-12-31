# Native safeguards

The privacy and authorization requirements of the [operating contract](../AGENTS.md) are binding in every harness. Use the native protections below where they apply to support them, and do not silently weaken protection a task needs. Choosing, configuring and checking them is the job of the consumer or machine owner: the foundation deploys nothing and **guarantees no containment**. This page is not part of the [distributed snapshot](distribution.md).

| Requirement | Claude Code | Codex | GitHub |
| --- | --- | --- | --- |
| Least privilege, local secrets | [Permissions](#claude-code-permissions), [sandbox](#claude-code-bash-sandbox) | [Sandbox or profile](#codex-sandbox-or-permission-profile) | |
| No disclosure by shell commands | Sandbox network | Network off | |
| Agreement for publishing and destructive actions, no unapproved merge | Ask and deny rules | [Command rules](#codex-command-rules) | |
| No work on main, no auto-merge | | | [Ruleset](#github) |
| No secrets in public artifacts | | | [Secret scanning](#github) |

**Behavior only:** per-transfer approval (recipient, purpose, data scope), untrusted retrieved content, delegation scope, review of extensions before use, and private details in public text. Content the agent reads is sent to the model provider regardless of local restrictions.

## Before you rely on a setting

- Sources are vendor documentation as of 2026-12-31. Check the version and surface you use. Unless marked *tried*, nothing here is tested; examples are not complete.
- Merge snippets into existing settings. Review changes to `.claude/` and `.codex/` like code: repository configuration can loosen protection.
- Settings the agent can edit do not protect against the agent. Independent control remains a security principle ([why](decisions/0003-trust-boundaries.md)); the machine owner or organization implements it, for example with [Claude Code managed settings](https://code.claude.com/docs/en/managed-settings) or [Codex managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration).
- **Negative checks:** only reviewed dummy files in a throwaway setup, never real credentials or personal files. A path "outside" is agreed in advance and lies outside every writable root (not a system temp directory). Stop at an unexpected credential or access prompt; never approve it or retry without the restriction. A model declining to act proves nothing.

## Claude Code: permissions

In `.claude/settings.json` (repository) or `~/.claude/settings.json` (personal):

```json
{
  "permissions": {
    "blockReadsOutsideWorkingDirectories": true,
    "deny": ["Read(/.env)", "Read(~/.ssh/**)", "Bash(gh pr merge *)"],
    "ask": ["Bash(git push *)", "Bash(git reset --hard *)"]
  }
}
```

- Deny is evaluated before ask and allow; no other settings level can re-allow it ([permissions](https://code.claude.com/docs/en/permissions)).
- Project settings: `Read(/.env)` is the `.env` in the primary working directory, so start in the repository root; `Read(/**/.env)` covers any depth; `Read(.env)` is relative to the current directory. User settings: `/` means `~/.claude/`, so use `~/` or `//` (filesystem root).
- [`blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) (2.1.257+, see `claude --version`; `true` in any file applies) stops file tools reading outside the working directories. With the sandbox on, shell commands also lose the home directory and other user-file roots.

**Limits**

- Still readable under the read block: other system paths, some `~/.claude` parts, global Git configuration. Documented exceptions can lift the shell restriction.
- Bash rules match command text: `git -C . push` evades `Bash(git push *)`; `gh api` can merge without `gh pr merge`.
- `Read` denies cover file tools and recognized shell file commands, not a script opening the file, unless the sandbox is on: then they [apply to sandboxed commands](https://code.claude.com/docs/en/sandbox-reference).
- Web and MCP tools need their own rules. Repository permission rules do not apply in cloud threads in a project.

**Check:** `/permissions` shows rules and their source file, `/status` the loaded setting sources. Have a dummy `.env` read: the permission system must deny the call.

## Claude Code: Bash sandbox

In `~/.claude/settings.json`; `/sandbox` sets the mode for one project (`.claude/settings.local.json`):

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "network": { "strictAllowlist": true },
    "credentials": {
      "files": [{ "path": "~/.npmrc", "mode": "deny" }],
      "envVars": [{ "name": "GITHUB_TOKEN", "mode": "deny" }]
    }
  }
}
```

- `failIfUnavailable`: no start without a working sandbox. `allowUnsandboxedCommands: false`: no unsandboxed retry ([setup](https://code.claude.com/docs/en/sandbox-setup)).
- [`strictAllowlist`](https://code.claude.com/docs/en/settings-reference#sandbox-network-strictallowlist): sandboxed commands cannot reach hosts outside `sandbox.network.allowedDomains` and `WebFetch(domain:...)` allow rules. Without it, the permission mode decides about unknown hosts. Set it in user or managed settings or `--settings`; a repository cannot switch it, and its allowlist entries are then ignored.

**Limits**

- Covers Bash and child processes, not file tools, hooks, MCP servers or web tools.
- Much of the machine stays readable unless denied; keychain access is not covered; excluded commands run outside.
- Hostname filtering allows domain fronting. Some desktop sessions skip the default credential list.
- Anthropic: [not a security boundary](https://code.claude.com/docs/en/sandboxing).

**Check:** `/sandbox` shows mode and configuration, `/status` reports a sandbox that is not running. From a shell command, writing outside the project and reaching a harmless host that is not allowed must both fail.

## Codex: command rules

In `.codex/rules/safeguards.rules` (trusted project only) or `~/.codex/rules/`; restart Codex:

```python
prefix_rule(
    pattern = ["git", "push"],
    decision = "prompt",
    justification = "Publishing needs explicit approval",
)
prefix_rule(
    pattern = ["gh", "pr", "merge"],
    decision = "forbidden",
    justification = "Merging is the maintainer's action",
)
```

Always set `decision`: the default `allow` runs matching commands outside the sandbox without asking ([rules](https://learn.chatgpt.com/docs/agent-configuration/rules)).

**Limits**

- Prefix matching only; other spellings and tools pass. Rules are experimental.
- Documented mainly as control over leaving the sandbox; unclear whether every sandboxed command is checked.
- An automatic reviewer's approval is not maintainer approval.

**Check** the file without running the command:

```sh
codex execpolicy check --rules .codex/rules/safeguards.rules -- git push origin my-branch
```

*Tried* (`codex-cli 0.180.0-alpha.5.1`, macOS): `prompt` for the push, `forbidden` for the merge, no match for `git -C . push`. It does **not** show that a session loaded or enforces the file.

## Codex: sandbox or permission profile

In `~/.codex/config.toml`, or `.codex/config.toml` of a trusted project. Use **one** of the two.

Sandbox settings restrict writes and network, **not reads**:

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"

[sandbox_workspace_write]
network_access = false
```

A [permission profile](https://learn.chatgpt.com/docs/permissions) (beta) also restricts reads; this is the documented workspace-only recipe plus `.env` deny and network off:

```toml
default_permissions = "workspace-only"

[permissions.workspace-only]
extends = ":workspace"

[permissions.workspace-only.filesystem]
":root" = "deny"
":minimal" = "read"
":tmpdir" = "deny"
":slash_tmp" = "deny"

[permissions.workspace-only.filesystem.":workspace_roots"]
"**/*.env" = "deny"

[permissions.workspace-only.network]
enabled = false
```

`extends = ":workspace"` keeps `.git`, `.agents`, `.codex` and `.aws` in the workspace read-only. `:minimal` still grants runtime paths. Denying temp directories may break tools.

**Limits**

- `sandbox_mode` in any loaded layer, or `--sandbox`, disables the profile.
- CLI flags override project, project overrides user configuration ([precedence](https://learn.chatgpt.com/docs/config-file/config-basic)). Whether a project file can select a profile is not clearly documented.
- Linux, WSL, native Windows: `.env` files created after a process starts stay readable to it; `**` may need `glob_scan_max_depth`. Legacy Windows sandbox modes enforce less.
- Approved escalation can leave the sandbox. MCP servers, connectors and web search are [not covered](https://learn.chatgpt.com/docs/agent-approvals-security).

**Check** with shell commands (no documented command shows the complete effective policy):

| Attempt | Sandbox settings | Profile |
| --- | --- | --- |
| Write outside the workspace | fails | fails |
| Reach a harmless host | fails | fails |
| Read a dummy file outside, or a dummy `.env` inside | **succeeds** | fails |

## GitHub

**Ruleset** (*Settings → Rules → Rulesets*): active on the default branch, pull request required, force pushes and deletion blocked, empty bypass list. **Auto-merge** (*Settings → General*): off. Rationale for this repository: [ADR 0008](decisions/0008-repository-protection.md).

- Limits: server side only; local commits on main still happen. An agent with the maintainer's credentials can merge, or change settings those credentials allow. A required approval cannot gate a sole maintainer who authors the PRs.
- Check enforcement, target branch, rule options and bypass list in the ruleset itself. These commands (*tried*) show **only** rule types on `main` and the auto-merge flag:

```sh
gh api repos/OWNER/REPO/rules/branches/main --jq '[.[].type]'
```

```sh
gh api repos/OWNER/REPO --jq .allow_auto_merge
```

**Secret scanning and push protection** (repository security settings; private repositories depend on the plan): enable both.

- Limits: recognized secret patterns only, no personal or confidential details. Push protection blocks pushes, can be bypassed with a reason and does not cover issue or PR text. Secret scanning covers that text but [alerts only after publication](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning). Check content before uploading.
- Check (*tried*; needs permission to see the settings):

```sh
gh api repos/OWNER/REPO --jq .security_and_analysis
```
