# Native Git distribution

Status: documented procedure; not yet exercised in synthetic consumers or validated in target harnesses. See [ADR 0005](decisions/0005-native-git-distribution.md) for the decision and alternatives. Release tags and consumer migration follow successful validation, not this document alone.

## Consumer layout

Example with two selected skills:

```text
AGENTS.md                           # managed: exact foundation copy
AGENTS.local.md                     # project-owned, optional
CLAUDE.md                           # optional compatibility import
.agents/
  foundation/
    PIN.md                          # consumer-owned source/selection record
    LICENSE                         # foundation license, not project license
    NOTICE.md
    licenses/                       # all foundation upstream notices
  skills/
    development/                    # managed, complete source directory
    review/                         # managed, includes references/
    project-example/                # project-owned, distinct name
.claude/
  skills/
    development -> ../../.agents/skills/development
    review -> ../../.agents/skills/review
```

Only copy the selected skills. Preserve their internal relative paths, including references. Start with complete skill directories rather than additional file-level selection. Keep the root project license, AGENTS.local.md and local skills outside managed paths. The original LICENSE, NOTICE.md and full licenses/ directory stay together in .agents/foundation/; source-relative notice references in imported skill metadata refer to that directory, not the consumer's own license. Carrying the small full notice set also keeps all NOTICE links resolvable without generating a subset.

Use one pin record at .agents/foundation/PIN.md, for example:

```markdown
# Foundation snapshot

- Source: https://github.com/wichtelimwald/agent-foundation.git
- Revision: <full immutable commit ID>
- Release: <reviewed release tag, or omit if no release>
- Skills: development, review
- Managed Claude adapter: CLAUDE.md
- Managed Claude skill links: development, review
```

List only adapters owned by the distribution; existing project-owned adapters remain project-owned. The record plus the fixed layout defines ownership: AGENTS.md, the notices (not PIN.md), the named complete skill directories and the listed adapters/links. All other paths are local. Do not store credentials, private consumer identities or a central list in the foundation. The exact commit, not a mutable branch or tag, is the pin; a tag is a human-readable label only.

## Initial materialization

1. In the consumer, inspect the current branch, status and applicable instructions. Agree on the source revision, selected skills and any migration of existing local rules. Use a clean worktree on a dedicated branch from the intended base. Never work directly on main.
2. Check the actual filesystem and Git index for all proposed destinations, including ignored and untracked entries, symlinks, parent directories and existing adapters. Stop on conflicts or unexplained files; do not overwrite or follow a destination symlink. In particular, migrate existing project instructions to AGENTS.local.md only with agreement and preserve their substance.
3. Fetch the approved source from the consumer with native Git. Verify the exact commit against the agreed revision; if using a release tag, resolve it and compare with that same revision. Inspect the selected source trees and license files before materializing: only intended regular Markdown/notice files, no executable extensions, unexpected symlinks, submodules or archive substitutions. Review the content and any new dependencies or permissions before adoption.

Example commands (POSIX shell, run individually and stop if a command fails; placeholders must be replaced with actual approved values):

```sh
git status --short --untracked-files=all
git switch -c docs/foundation-install

REV='<approved full commit ID>'
git fetch --no-tags https://github.com/wichtelimwald/agent-foundation.git "$REV"
git rev-parse --verify "$REV^{commit}"
git ls-tree -r "$REV" -- AGENTS.md LICENSE NOTICE.md licenses skills/development skills/review
```

If fetching a commit directly is unavailable, fetch the agreed ref explicitly and verify that it resolves to REV. Do not substitute whatever is currently on upstream main. A source tree with unexpected modes or contents needs review before continuing.

4. Prepare an isolated staging directory outside the consumer worktree. The following example exports only the chosen paths from the verified Git object; inspect archive contents before extraction, and compare the extracted regular files against their source blobs if archive attributes could change them. Do not execute anything from the archive.

```sh
STAGE=$(mktemp -d)
git archive --format=tar --output="$STAGE/source.tar" "$REV" \
  AGENTS.md LICENSE NOTICE.md licenses skills/development skills/review
tar -tf "$STAGE/source.tar"
tar -xf "$STAGE/source.tar" -C "$STAGE"
```

5. After the destination checks, copy AGENTS.md to the root, the license/notice files to .agents/foundation/, and each selected skill directory to .agents/skills/. For this example with absent managed destinations:

```sh
mkdir -p .agents/foundation .agents/skills
cp "$STAGE/AGENTS.md" AGENTS.md
cp "$STAGE/LICENSE" "$STAGE/NOTICE.md" .agents/foundation/
cp -R "$STAGE/licenses" .agents/foundation/licenses
cp -R "$STAGE/skills/development" .agents/skills/development
cp -R "$STAGE/skills/review" .agents/skills/review
```

Create PIN.md with the verified revision and actual selection. Maintain AGENTS.local.md independently if needed. Do not copy foundation ADRs as project-specific decisions or generate a combined root contract. Remove the temporary staging directory after inspection, according to local cleanup policy.

6. Add static adapters only for target harnesses that need them. For Claude Code, the minimal CLAUDE.md contains a single line:

```text
@AGENTS.md
```

The imported contract instructs the agent to read AGENTS.local.md; do not maintain a second copy of the local rules. If CLAUDE.md already exists, review and preserve its existing guidance rather than blindly replacing it. On supported checkouts, create individual relative skill-directory links, not a link that replaces all of .claude/skills:

```sh
mkdir -p .claude/skills
ln -s ../../.agents/skills/development .claude/skills/development
ln -s ../../.agents/skills/review .claude/skills/review
```

Use these commands only for absent destinations. Record managed adapters/links in PIN.md. If a harness does not need an adapter, omit it. If symlinks are unsupported, do not silently create independently maintained copies; evaluate an explicit regular-file fallback and its update behavior before adopting it.

7. Check the full intended change (including previously untracked files), source/consumer equality, local preservation, links, license texts and privacy before staging exact paths. Do not force-add ignored files without resolving the ignore policy. For the example:

```sh
git add -- AGENTS.md .agents/foundation .agents/skills/development .agents/skills/review
# If created as managed adapters:
git add -- CLAUDE.md .claude/skills/development .claude/skills/review
git diff --cached --check
git diff --cached --stat
git diff --cached
git ls-files -s -- .claude/skills/development .claude/skills/review
```

Expected symlink mode is 120000 where symlinks are used. Confirm that there are no unrelated changes and that every copied file matches the reviewed source. Commit and open a consumer-owned PR; actual harness checks are required for supported targets before declaring the workflow validated. Merge only with explicit approval.

## Update an existing snapshot

- Start from the intended consumer base with a clean worktree on a new branch. Read the previous PIN.md and verify that the recorded source and complete managed inventory match the consumer. Fetch the old and proposed exact revisions if needed.
- Inspect the source delta (including removed paths, changed license texts and references), not just the tag or changelog:

```sh
git diff "$OLD_REV" "$NEW_REV" -- AGENTS.md LICENSE NOTICE.md licenses skills
```

  OLD_REV and NEW_REV must be the full verified commits. Review changed material for admission, security, privacy, licensing and scope. Agree on changed selection if necessary.
- Export the old and new selected paths into separate staging directories using the initial procedure. Compare the entire existing managed content to the old staging snapshot, including directory contents, tracked modes and adapter targets. For example, with OLD_STAGE pointing to the verified old export:

```sh
git diff --no-index -- "$OLD_STAGE/AGENTS.md" AGENTS.md
git diff --no-index -- "$OLD_STAGE/skills/review" .agents/skills/review
git diff --no-index -- "$OLD_STAGE/LICENSE" .agents/foundation/LICENSE
git diff --no-index -- "$OLD_STAGE/NOTICE.md" .agents/foundation/NOTICE.md
git diff --no-index -- "$OLD_STAGE/licenses" .agents/foundation/licenses
```

  Repeat for every managed skill, not only review. Exit 0 means no difference, 1 means differences, other nonzero codes mean errors. Stop on either differences or errors until resolved. Also inspect for ignored/untracked entries, symlink/mode changes and collisions with newly selected names; do not rely on diff alone. Compare each managed adapter with its documented expected content/target. Do not overwrite or delete unexpected local edits; migrate intentional extensions to project-owned paths with agreement, or defer the update.
- After this preflight, replace only the verified managed paths from the new staging snapshot. For a changed or removed managed directory, explicitly remove the old tracked directory with a non-forced git rm after confirming there are no local extras, then copy the new directory if selected. This removes obsolete files rather than merging old and new trees. Apply the same rule to the managed license directory and changed/removed managed links; keep unrelated siblings. Check actual destination types and paths again before copying. Do not replace .agents/skills, .claude/skills, AGENTS.local.md or the project license as a whole.
- Update the pin, selection and adapter list in the same commit. Check the new exact materialization, unchanged local paths, applicable licenses and complete PR diff, as for initial installation. Commit and open a reviewed consumer PR. No automatic update, no automatic merge.

## Rollback

Before merge, abandon the update branch using the project's normal Git procedure after preserving any unrelated changes. After merge, revert the dedicated foundation update commit in a new branch and PR (git revert on the actual update commit, or the appropriate reviewed revert of a merge). This restores the previous pin and managed paths together. Inspect conflicts with later project changes instead of force-resetting main; verify local rules and license files remain correct. No remote fetch or package tool is needed for ordinary use or for reverting a self-contained snapshot.

## Harness verification (phase 6)

The file layout is based on the documented conventions, not a claim of tested behavior:

- [Codex instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and [skills](https://learn.chatgpt.com/docs/build-skills): root AGENTS.md and .agents/skills.
- [Claude Code instructions](https://code.claude.com/docs/en/memory) and [skills](https://code.claude.com/docs/en/skills): check direct AGENTS.md support for the installed version, explicit imports and per-skill links.
- [Copilot customization](https://docs.github.com/en/copilot/reference/customization-cheat-sheet): verify support for the actual client and its repository instruction/skill discovery.
- Repository-tool chat sessions without verified automatic loading: explicitly instruct the agent to read AGENTS.md and relevant local/skill guidance.

Test the actual harness versions and two synthetic consumers: local-rule read before work, absent/unreadable/conflicting local file, selected vs unselected skills, Ponytail reference not discovered separately, precedence with and without reference, no unauthorized actions, local preservation, collisions/drift, removals, exact reproduction, rollback and license carry-through. Confirm adapter behavior and supported checkout types. Record evidence and gaps. If a harness cannot reliably follow the local-file reference, reconsider composition or a supported static adapter for that target rather than silently accepting missing guidance.
