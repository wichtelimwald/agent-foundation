# Native safeguards

Optional controls in Claude Code, Codex and GitHub that can back some rules of the [operating contract](../AGENTS.md). They reduce accidents. **They are not containment**, and the contract applies unchanged whether or not they are active.

The foundation activates and ships none of them. Each consumer or machine owner decides, and reviews changes to `.claude/` and `.codex/` like code: repository configuration can loosen protection as well as tighten it. This page is not part of the [distributed snapshot](distribution.md).

Sources are vendor documentation as read on 2026-12-31. Behavior changes between versions; **check it on the version and surface you use**. Unless noted as tried, nothing here has been tested. Examples are starting points, not a complete list.

## What stays behavior only

Per-transfer approval (recipient, purpose, data scope), treating retrieved content as untrusted, delegation scope, review of extensions before use, and keeping private details out of public text. Nothing below enforces these. Content the agent reads is sent to the model provider regardless of local restrictions.

## Claude Code: deny and ask rules

**Supports:** protecting secrets locally; explicit agreement for destructive actions; no merge without maintainer approval.

**Activate:** in `.claude/settings.json` (shared with the repository) or `~/.claude/settings.json` (personal). Merge into existing settings; do not replace the file.

```json
{
  "permissions": {
    "deny": ["Read(.env)", "Read(~/.ssh/**)", "Bash(gh pr merge *)"],
    "ask": ["Bash(git push *)", "Bash(git reset --hard *)"]
  }
}
```

Deny is evaluated before ask and allow, so another settings level cannot re-allow a denied call. In project settings a leading `/` is relative to the project; use `//` for a filesystem-absolute path. See [permissions](https://code.claude.com/docs/en/permissions).

**Limits:** Bash rules match command text: `git -C . push` evades `Bash(git push *)`, and `gh api` can merge without `gh pr merge`. A `Read` deny does not stop a script that opens the file itself. Web and MCP tools need their own rules. The documentation states that repository permission rules do not apply in cloud threads in a project.

**Verify:** `/permissions` lists the rules in effect and the file each comes from; `/status` lists the loaded setting sources. In a throwaway repository with a dummy `.env`, ask for it to be read and confirm that the tool call is denied by the permission system, not merely declined by the model.

## Claude Code: Bash sandbox

**Supports:** least privilege; protecting secrets; limiting disclosure by shell commands.

**Activate:** `/sandbox` for one project (saved in `.claude/settings.local.json`), or in `~/.claude/settings.json`:

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "credentials": {
      "files": [{ "path": "~/.npmrc", "mode": "deny" }],
      "envVars": [{ "name": "GITHUB_TOKEN", "mode": "deny" }]
    }
  }
}
```

`failIfUnavailable` stops the start if the sandbox cannot run; `allowUnsandboxedCommands: false` removes the unsandboxed retry. Allowed hosts are set under `sandbox.network`; `strictAllowlist` is honored only from user or managed settings. See [sandbox setup](https://code.claude.com/docs/en/sandbox-setup) and [reference](https://code.claude.com/docs/en/sandbox-reference).

**Limits:** covers Bash and its child processes, not file tools, hooks or MCP servers. Much of the machine stays readable unless denied, and keychain access is not covered. Excluded commands run outside it. Some desktop sessions do not apply the default credential list. Anthropic states that it is [not a security boundary](https://code.claude.com/docs/en/sandboxing).

**Verify:** `/sandbox` shows mode and configuration; `/status` reports when the sandbox is not running. Then run a harmless negative case, for example writing a file outside the project from a shell command, and confirm that it fails.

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

Sandbox settings restrict writes and network, not reads of secrets:

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"

[sandbox_workspace_write]
network_access = false
```

A [permission profile](https://learn.chatgpt.com/docs/permissions) (beta) can also deny reads:

```toml
default_permissions = "project-edit"

[permissions.project-edit.filesystem]
":minimal" = "read"

[permissions.project-edit.filesystem.":workspace_roots"]
"." = "write"
"**/*.env" = "deny"
```

**Limits:** CLI flags override project configuration, which overrides user configuration ([precedence](https://learn.chatgpt.com/docs/config-file/config-basic)). If `sandbox_mode` appears in any loaded layer or `--sandbox` is passed, the profile is not used. Whether a project file can select a profile is not clearly documented. Approved escalation can leave the sandbox. MCP servers and connectors are not covered by the command sandbox. See [approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security).

**Verify:** no documented command that shows the complete effective policy was found. In a throwaway repository with a dummy `.env`, have the session run harmless commands that should fail (read the file, write outside the workspace) and confirm the failure.

## GitHub: branch ruleset and auto-merge

**Supports:** never work directly on main; no auto-merge.

**Activate:** repository *Settings → Rules → Rulesets*: target the default branch, require pull requests, block force pushes and deletion, and keep the bypass list empty. Leave *Allow auto-merge* off under *Settings → General*. This repository's choices are in [ADR 0008](decisions/0008-repository-protection.md).

**Limits:** server side only; local commits on main still happen. An agent using the maintainer's credentials can merge, or change the settings if those credentials allow it. A required approving review is not available as a gate to a sole maintainer who authors the PRs.

**Verify** (tried on this repository):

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
