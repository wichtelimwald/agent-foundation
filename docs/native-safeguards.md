# Native safeguards

Optional controls in Claude Code, Codex and GitHub that can back some rules of the [operating contract](../AGENTS.md). They reduce accidents. **They are not containment**, and the contract applies unchanged whether or not they are active.

The foundation activates and ships none of them. Each consumer or machine owner decides, and reviews changes to `.claude/` and `.codex/` like code: repository configuration can loosen protection as well as tighten it. This page is not part of the [distributed snapshot](distribution.md).

Sources are vendor documentation as read on 2026-12-31. Behavior changes between versions; **check it on the version and surface you use**. Unless noted as tried, nothing here has been tested. Examples are starting points, not a complete list.

**Negative checks** below use only a reviewed dummy file in a throwaway setup, never real credentials or personal files. A path "outside" must be agreed in advance and lie outside every writable root, so not in a system temp directory. Stop at an unexpected credential or access prompt; never approve it or retry without the restriction. A model declining to act proves nothing.

## What stays behavior only

Per-transfer approval (recipient, purpose, data scope), treating retrieved content as untrusted, delegation scope, review of extensions before use, and keeping private details out of public text. Nothing below enforces these. Content the agent reads is sent to the model provider regardless of local restrictions.

## Claude Code: deny and ask rules

**Supports:** least privilege; protecting secrets locally; explicit agreement for destructive actions; no merge without maintainer approval.

**Activate:** in `.claude/settings.json` (shared with the repository) or `~/.claude/settings.json` (personal). Merge into existing settings; do not replace the file.

```json
{
  "permissions": {
    "blockReadsOutsideWorkingDirectories": true,
    "deny": ["Read(/.env)", "Read(~/.ssh/**)", "Bash(gh pr merge *)"],
    "ask": ["Bash(git push *)", "Bash(git reset --hard *)"]
  }
}
```

Deny is evaluated before ask and allow, so another settings level cannot re-allow a denied call. In project settings `Read(/.env)` means the `.env` at the project root (`Read(/**/.env)` covers any depth), while `Read(.env)` is relative to the current directory. In user settings a leading `/` points into `~/.claude/`; use `~/` or `//` (filesystem root) there. See [permissions](https://code.claude.com/docs/en/permissions).

[`blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) needs Claude Code 2.1.257 or later (`claude --version`). It makes file tools refuse reads outside the working directories; a `true` in any settings file applies. With the sandbox on, shell commands are also denied the home directory and other roots holding user files. Other system paths, some `~/.claude` parts and global Git configuration remain readable, and documented exceptions can lift the shell restriction.

**Limits:** Bash rules match command text: `git -C . push` evades `Bash(git push *)`, and `gh api` can merge without `gh pr merge`. `Read` denies cover file tools and recognized shell file commands, but by themselves not a script that opens the file; with the sandbox on they also [apply to sandboxed commands](https://code.claude.com/docs/en/sandbox-reference). Web and MCP tools need their own rules. The documentation states that repository permission rules do not apply in cloud threads in a project.

**Verify:** `/permissions` lists the rules in effect and the file each comes from; `/status` lists the loaded setting sources. Run a negative check: have a dummy `.env` read and confirm that the permission system denies the tool call.

## Claude Code: Bash sandbox

**Supports:** least privilege; protecting secrets; limiting disclosure by shell commands.

**Activate:** `/sandbox` for one project (saved in `.claude/settings.local.json`), or in `~/.claude/settings.json`:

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

`failIfUnavailable` stops the start if the sandbox cannot run; `allowUnsandboxedCommands: false` removes the unsandboxed retry. [`strictAllowlist`](https://code.claude.com/docs/en/settings-reference#sandbox-network-strictallowlist) makes sandboxed commands fail on hosts outside the allowlist; without it, the permission mode decides about unknown hosts. The allowlist is `sandbox.network.allowedDomains` plus `WebFetch(domain:...)` allow rules. A repository cannot switch the key, and its allowlist entries are then ignored; set it in user or managed settings or via `--settings`. It does not restrict web tools or MCP servers, and hostname filtering leaves room for domain fronting. See [sandbox setup](https://code.claude.com/docs/en/sandbox-setup) and [reference](https://code.claude.com/docs/en/sandbox-reference).

**Limits:** covers Bash and its child processes, not file tools, hooks or MCP servers. Much of the machine stays readable unless denied, and keychain access is not covered. Excluded commands run outside it. Some desktop sessions do not apply the default credential list. Anthropic states that it is [not a security boundary](https://code.claude.com/docs/en/sandboxing).

**Verify:** `/sandbox` shows mode and configuration; `/status` reports when the sandbox is not running. Then run negative checks from a shell command: writing outside the project, and reaching a harmless host that is not allowed, should both fail.

## Codex: command rules

**Supports:** explicit agreement for publishing and destructive actions; no merge without maintainer approval.

**Activate:** a file such as `.codex/rules/safeguards.rules` in the repository, or `~/.codex/rules/`; restart Codex. Project rules load only for a trusted project.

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

Set `decision` explicitly: it defaults to `allow`, which runs matching commands outside the sandbox without asking. See [rules](https://learn.chatgpt.com/docs/agent-configuration/rules).

**Limits:** prefix matching only; other spellings and tools pass. Rules are experimental. The documentation presents them mainly as control over leaving the sandbox and does not clearly say that every sandboxed command is checked. An automatic reviewer's approval is not maintainer approval.

**Verify:** check what a rule file decides, without running the command:

```sh
codex execpolicy check --rules .codex/rules/safeguards.rules -- git push origin my-branch
```

Tried with `codex-cli 0.180.0-alpha.5.1` on macOS: the two rules returned `prompt` and `forbidden`, while `git -C . push origin my-branch` matched nothing. This tests the file only, **not** that a session loaded it or enforces it.

## Codex: sandbox and permission profiles

**Supports:** least privilege; limiting disclosure by commands; protecting secrets.

**Activate** one of the two models in `~/.codex/config.toml`, or in `.codex/config.toml` of a trusted project; do not combine them.

*Sandbox settings* restrict writes and network, **not reads**:

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"

[sandbox_workspace_write]
network_access = false
```

A [permission profile](https://learn.chatgpt.com/docs/permissions) (beta) can also restrict reads. This follows the documented workspace-only recipe, plus an `.env` rule and network off:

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

Extending `:workspace` keeps its protections, such as read-only `.git`, `.agents`, `.codex` and `.aws` in the workspace. `:minimal` still grants runtime paths. Denying the temp directories may break some tools.

**Limits:** CLI flags override project configuration, which overrides user configuration ([precedence](https://learn.chatgpt.com/docs/config-file/config-basic)). If `sandbox_mode` appears in any loaded layer or `--sandbox` is passed, the profile is not used. Whether a project file can select a profile is not clearly documented. On Linux, WSL and native Windows, `.env` files created after a process starts are not denied to it, and `**` may need `glob_scan_max_depth`; legacy Windows sandbox modes enforce less. Approved escalation can leave the sandbox. MCP servers, connectors and web search are not covered. See [approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security).

**Verify:** no documented command that shows the complete effective policy was found. Run negative checks from shell commands; expected results differ:

| Check | Sandbox settings | Profile above |
| --- | --- | --- |
| Write outside the workspace | fails | fails |
| Reach a harmless host | fails | fails |
| Read a dummy file outside the workspace, or a dummy `.env` inside | **succeeds** | fails |

## GitHub: branch ruleset and auto-merge

**Supports:** never work directly on main; no auto-merge.

**Activate:** repository *Settings → Rules → Rulesets*: target the default branch, require pull requests, block force pushes and deletion, and keep the bypass list empty. Leave *Allow auto-merge* off under *Settings → General*. This repository's choices are in [ADR 0008](decisions/0008-repository-protection.md).

**Limits:** server side only; local commits on main still happen. An agent using the maintainer's credentials can merge, or change the settings if those credentials allow it. A required approving review is not available as a gate to a sole maintainer who authors the PRs.

**Verify:** in *Settings → Rules → Rulesets*, open the ruleset and check enforcement status, target branch, rule options and the bypass list. The commands below (tried on this repository) show only which rule types apply to `main` and whether auto-merge is allowed, **not** bypass actors or rule parameters.

```sh
gh api repos/OWNER/REPO/rules/branches/main --jq '[.[].type]'
```

```sh
gh api repos/OWNER/REPO --jq .allow_auto_merge
```

## GitHub: secret scanning and push protection

**Supports:** no secrets in public artifacts.

**Activate:** in the repository's security settings, enable secret scanning and push protection. Availability for private repositories depends on the plan.

**Limits:** recognized secret patterns only, not personal or confidential details. Push protection blocks pushes, can be bypassed with a reason and does not cover issue or PR text. Secret scanning does scan that text, but [alerts after publication](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning). Check content before uploading it.

**Verify** (tried on this repository; needs permission to see these settings):

```sh
gh api repos/OWNER/REPO --jq .security_and_analysis
```

## Independent control of the configuration

Settings the agent can edit are no protection against the agent. Keeping the effective security configuration outside its control remains a security principle ([ADR 0003](decisions/0003-trust-boundaries.md)). Implementing it is up to the machine owner or organization, for example through [Claude Code managed settings](https://code.claude.com/docs/en/managed-settings) or [Codex managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration). The foundation neither provides nor checks it.
