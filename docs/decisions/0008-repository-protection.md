# 0008 — Repository protection

Status: Accepted; branch ruleset active and verified through the GitHub API. Merge behavior not yet tested under the new ruleset.

## Context

The operating contract requires reviewable changes and explicit maintainer approval before merging. Instructions alone cannot enforce the repository workflow or protect a public repository against unauthorized changes.

## Decision

Protect the default branch with an active ruleset, no bypass actors, no deletions or force pushes, linear history, required pull requests and resolved review threads. Allow squash merges only; disable automatic merging.

Require zero approving reviews while there is only one maintainer, because GitHub does not allow authors to approve their own pull requests. Explicit maintainer authorization remains mandatory under the operating contract; it is not technically enforced by the review count. Revisit this setting when independent reviewers are available.

Keep the repository's attack surface small: disable unused Wiki, Projects and Actions features. Use private vulnerability reporting and secret scanning with push protection where available. If Actions becomes necessary, review permissions and dependencies before enabling it, use least-privilege tokens and review execution of workflows from external contributors. Do not introduce CI or required checks without an actual need.

Delete merged head branches automatically and use the pull request title and description for squash commit messages. Record security reports through the private reporting channel described in SECURITY.md.

## Alternatives and consequences

Relying only on agent instructions leaves direct branch changes possible. Mandatory independent approval would block normal work with a single maintainer. The selected ruleset enforces the PR workflow without that deadlock, but does not prevent an authorized account from merging without the maintainer's explicit instruction or changing repository settings.

Retain the GitHub-provided additional-approval setting for unattributed changes; its detailed behavior is not established by this decision. Investigate any actual merge blocker before changing protection. Avoid destructive tests against the default branch.

Repository settings are authoritative in GitHub; this record captures the policy rather than duplicating a configuration export. Verify the actual settings after changes. Revisit when maintainership, automation, dependencies or threat exposure materially changes.
