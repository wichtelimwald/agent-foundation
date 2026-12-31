# Native safeguards

The privacy and authorization requirements of the [operating contract](../AGENTS.md) are binding. Use applicable native controls; do not silently weaken necessary protection. The consumer or machine owner configures and checks them. The foundation ships no configuration and guarantees no containment. This guide is not part of the [distributed snapshot](distribution.md).

- Check the actual client version and surface. Vendor documentation, 2026-12-31; only checks marked *tried* have been performed. Examples are not complete policies.
- Merge snippets into existing settings; review config changes like code. Settings the agent can edit do not protect against it: independent control of effective protection remains a security principle ([ADR 0003](decisions/0003-trust-boundaries.md); [Claude managed settings](https://code.claude.com/docs/en/managed-settings), [Codex managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration)).
- Verify only with reviewed dummy files in a throwaway setup and harmless hosts, never real credentials or personal files. An outside path must be agreed and outside all writable roots, including temp directories. Stop at unexpected credential or access prompts; never approve or retry outside restrictions. Model refusal is not enforcement.
- Local sandboxing does not control model-provider disclosure. Tool approvals do not authorize transfers. Per-transfer approval, public-text privacy, untrusted content, delegation and extension review remain behavioral requirements.

## Claude Code

Supports least privilege, local secrets, no disclosure by shell commands, and agreement before publishing, destructive actions or merging.

**Project** — `.claude/settings.json` (start at repository root):
```json
{
  "permissions": {
    "blockReadsOutsideWorkingDirectories": true,
    "deny": ["Read(/.env)", "Read(~/.ssh/**)", "Bash(gh pr merge *)"],
    "ask": ["Bash(git push *)", "Bash(git reset --hard *)"]
  }
}
```
- Read block: [2.1.257+](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories). A true value in any settings layer applies. Blocks file-tool reads outside working directories; with the sandbox on, shell commands also lose the home directory and other user-file roots. Other system paths, some Claude/Git config and documented exceptions remain readable.
- [Read/ask/deny](https://code.claude.com/docs/en/permissions): deny wins. `/.env` anchors at the primary working directory; `/**/.env` covers nested files. In user settings `/` instead anchors in `~/.claude/`; use `~/` or `//`. Bash patterns match text, not effects: `git -C . push` evades the ask rule, `gh api` can merge. `Read` denies miss scripts that open files unless the sandbox is on. Cloud project threads do not load these project rules.

**User** — `~/.claude/settings.json`:
```json
{
  "sandbox": {
    "enabled": true, "failIfUnavailable": true, "allowUnsandboxedCommands": false,
    "network": { "strictAllowlist": true },
    "credentials": {
      "files": [{ "path": "~/.npmrc", "mode": "deny" }],
      "envVars": [{ "name": "GITHUB_TOKEN", "mode": "deny" }]
    }
  }
}
```
- [Sandbox](https://code.claude.com/docs/en/sandboxing): filesystem/network limits for Bash and child processes; no start if the sandbox fails, no unsandboxed retry. `/sandbox` selects the project mode ([setup](https://code.claude.com/docs/en/sandbox-setup)).
- [Strict allowlist](https://code.claude.com/docs/en/settings-reference#sandbox-network-strictallowlist): only user/managed settings or `--settings`; sandboxed commands cannot reach hosts outside `sandbox.network.allowedDomains` and `WebFetch(domain:...)` allow rules; a repository cannot switch it, and its allowlist additions are then ignored. Without strict mode, the permission mode decides about unknown hosts.
- [Limits](https://code.claude.com/docs/en/sandbox-reference): not a security boundary; much of the machine stays readable unless denied; keychain access is not covered, some desktop sessions skip the default credential list; excluded commands run outside; file/web tools, hooks and MCP use separate controls. Hostname checks allow domain fronting.

**Check:** `claude --version`, `/permissions` (rules/sources), `/sandbox` (effective mode/config), `/status` (setting sources; reports a sandbox that is not running). Dummy reads (denied file; outside working directories with the read block) must be refused; from a shell command, outside writes and non-allowed hosts must fail with the sandbox on.

## Codex

Supports least privilege, local secrets, no network disclosure by shell commands, and agreement before pushing or merging.

**Command rules** — trusted project `.codex/rules/safeguards.rules` or user `~/.codex/rules/`; restart Codex:
```python
prefix_rule(pattern = ["git", "push"], decision = "prompt", justification = "Publishing needs explicit approval")
prefix_rule(pattern = ["gh", "pr", "merge"], decision = "forbidden", justification = "Merging is the maintainer's action")
```
[Rules](https://learn.chatgpt.com/docs/agent-configuration/rules) are experimental prefix matches, documented mainly for requests outside the sandbox; do not cover other spellings or tools. Always specify `decision` (default `allow` runs outside the sandbox without asking). Automated approval is not maintainer approval.

*Check tried* (0.180.0-alpha.5.1, macOS): `codex execpolicy check --rules .codex/rules/safeguards.rules -- git push origin my-branch`; push = `prompt`, merge = `forbidden`, alternate prefix = no match. This checks rules, not session enforcement.

**Filesystem/network** — user `~/.codex/config.toml`, or trusted project `.codex/config.toml`; choose one:
- Legacy: `sandbox_mode = "workspace-write"`, `approval_policy = "on-request"`, `[sandbox_workspace_write]` with `network_access = false`. Restricts writes/network, not reads.
- [Permission profile](https://learn.chatgpt.com/docs/permissions) (beta): workspace-only, including read restrictions and explicit network off.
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
- Profile retains built-in read-only metadata paths (`.git`, `.agents`, `.codex`, `.aws`); runtime reads remain, temp denial may break tools. Linux/WSL/Windows glob denial may need `glob_scan_max_depth` and misses files created during a running process; legacy Windows has weaker enforcement.
- [Precedence](https://learn.chatgpt.com/docs/config-file/config-basic): CLI > project > user. Any loaded legacy `sandbox_mode` or `--sandbox` selects legacy instead (without managed profile requirements). Selecting profiles via project file is unverified.
- [Limits](https://learn.chatgpt.com/docs/agent-approvals-security): approvals can allow escalation; MCP, connectors and web search have separate controls.

**Check:** shell attempts to write outside and access the network fail for both; reads of an outside dummy or a dummy `.env` inside the workspace are NOT blocked by legacy settings but must fail with the workspace-only profile. Full effective policy display not established.

## GitHub

Supports no work on main, no auto-merge and no secrets in public artifacts.

- Active default-branch ruleset: require PRs; block force pushes and deletion; no bypass actors. Disable auto-merge in Settings → General. Server side only, local commits remain possible; agents using maintainer credentials can merge or change settings if permitted by GitHub. A sole maintainer cannot approve their own PR, so a required approval cannot gate them. [Rationale](decisions/0008-repository-protection.md).
- Enable secret scanning and push protection in repository security settings where available (private repositories depend on the plan). Recognized secret patterns only, no personal or confidential details; bypass possible, push protection does not cover issue/PR text, which secret scanning checks [after publication](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning). Check content before upload.
- Verify enforcement, rules/options, branch and bypass list in GitHub Settings → Rules → Rulesets. Read-only checks (*tried*):
  - `gh api repos/OWNER/REPO/rules/branches/main --jq '[.[].type]'` — rule types only.
  - `gh api repos/OWNER/REPO --jq .allow_auto_merge` — must be false.
  - `gh api repos/OWNER/REPO --jq .security_and_analysis` — secret scanning/push protection (if permitted).
