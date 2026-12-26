# Native Git distribution

Status: exercised with synthetic SHA-1 and SHA-256 consumers, including live retrieval of the pinned revision and Claude Code sessions in the Claude desktop app; manual usability, other harnesses and platforms without symlink checkouts are not yet validated. See [phase 6 evidence and remaining checks](https://github.com/wichtelimwald/agent-foundation/issues/8) and [ADR 0005](decisions/0005-native-git-distribution.md). Release tags and consumer migration follow successful validation, not this document alone.

## Consumer layout

Example with two selected skills:

```text
AGENTS.md                           # managed: exact foundation copy
AGENTS.local.md                     # project-owned, optional
CLAUDE.md                           # optional Claude Code adapter (imports)
.agents/
  foundation/
    PIN.md                          # consumer-owned source/selection record
    LICENSE                         # foundation license, not project license
    NOTICE.md
    licenses/                       # all foundation upstream notices
  skills/
    development/                    # managed, complete source directory
    foundation-review/              # managed, includes references/
    project-example/                # project-owned, distinct name
.claude/
  skills/
    development -> ../../.agents/skills/development
    foundation-review -> ../../.agents/skills/foundation-review
```

Only copy the selected skills. Preserve their internal relative paths, including references. Start with complete skill directories rather than additional file-level selection. Keep the root project license, AGENTS.local.md and local skills outside managed paths. The original LICENSE, NOTICE.md and full licenses/ directory stay together in .agents/foundation/; source-relative notice references in imported skill metadata refer to that directory, not the consumer's own license. Carrying the small full notice set also keeps all NOTICE links resolvable without generating a subset.

Use one pin record at .agents/foundation/PIN.md, for example:

```markdown
# Foundation snapshot

- Source: https://github.com/wichtelimwald/agent-foundation.git
- Revision: <full immutable commit ID>
- Object format: sha256
- Release: <reviewed release tag, or omit if no release>
- Skills: development, foundation-review
- Managed Claude adapter: CLAUDE.md
- Managed Claude skill links: development, foundation-review
- License and notices for managed foundation content: `.agents/foundation/LICENSE` and `.agents/foundation/NOTICE.md`; source-relative skill license paths resolve under `.agents/foundation/`.
```

List only adapters owned by the distribution. A CLAUDE.md containing additional project guidance remains project-owned; record no managed CLAUDE.md for it. The record plus the fixed layout defines ownership: AGENTS.md, the notices (not PIN.md), the named complete skill directories and the listed adapters/links. All other paths are local. Record the source repository's object format (`git -C "$SOURCE" rev-parse --show-object-format`). The foundation uses SHA-256, so its commit IDs have 64 hexadecimal characters, not the 40 of SHA-1; without this note a correct pin can be mistaken for a typo. Do not store credentials, private consumer identities or a central list in the foundation. The exact commit, not a mutable branch or tag, is the pin; a tag is a human-readable label only.

## Initial materialization

1. In the consumer, inspect the current branch, status and applicable instructions. Agree on the source revision, selected skills and any migration of existing local rules. Use a clean worktree on a dedicated branch from the intended base. Never work directly on main.
2. Check the actual filesystem and Git index for all proposed destinations, including ignored and untracked entries, symlinks, parent directories and existing adapters. Stop on conflicts or unexplained files; do not overwrite or follow a destination symlink. In particular, migrate existing project instructions to AGENTS.local.md only with agreement and preserve their substance. Resolve an existing AGENTS.md through an agreed migration before copying. A symlink between AGENTS.md and CLAUDE.md in either direction must be resolved explicitly without losing local rules. Preserve a regular project-owned CLAUDE.md as described in step 6; do not remove or overwrite it as part of the managed copy.
3. Use a temporary bare clone of the approved source outside the consumer worktree. Keep all source Git operations in that clone: consumer and foundation need not share an object format, and the consumer object store does not acquire foundation history. No checkout or permanent additional repository is needed. Verify the exact commit against the agreed revision; if using a release tag, resolve it and compare with that same revision. Inspect the selected source trees and license files before materializing: only intended regular Markdown/notice files, no executable extensions, unexpected symlinks, submodules or archive substitutions. Review the content and any new dependencies or permissions before adoption.

Example commands (POSIX shell, run individually and stop if a command fails; placeholders must be replaced with actual approved values):

```sh
git status --short --untracked-files=all
git switch -c docs/foundation-install

REV='<approved full commit ID>'
TEMP=$(mktemp -d)
# Confirm TEMP is absolute and outside the consumer worktree.
SOURCE="$TEMP/foundation.git"
git clone --bare --no-tags https://github.com/wichtelimwald/agent-foundation.git "$SOURCE"
# If the agreed commit is not already in the clone, fetch that exact ID or approved ref there.
test "$(git -C "$SOURCE" rev-parse --verify "$REV^{commit}")" = "$REV"
git -C "$SOURCE" ls-tree -r "$REV" -- AGENTS.md LICENSE NOTICE.md licenses skills/development skills/foundation-review
```

If the commit is missing from the clone, use `git -C "$SOURCE" fetch --no-tags origin "$REV"`. If direct commit fetching is unavailable, fetch the agreed ref explicitly in that clone and verify that `FETCH_HEAD^{commit}` resolves to REV. When a release tag is specified, fetch that tag explicitly and make the same check. Never substitute whatever is currently on upstream main. A source tree with unexpected modes or contents needs review before continuing.

4. Prepare an isolated staging directory inside TEMP, outside the consumer worktree. The following example exports only the chosen paths from the verified source clone. Inspect archive contents before extraction; verify the complete extracted inventory and file bytes against the source tree and blobs with the [byte check](#byte-check) (archive attributes or conversion settings can omit, substitute or convert content). Do not execute anything from the archive.

```sh
STAGE="$TEMP/snapshot"
mkdir "$STAGE"
git -C "$SOURCE" archive --format=tar --output="$TEMP/source.tar" "$REV" \
  AGENTS.md LICENSE NOTICE.md licenses skills/development skills/foundation-review
tar -tf "$TEMP/source.tar"
tar -xf "$TEMP/source.tar" -C "$STAGE"
```

5. After the destination checks, copy AGENTS.md to the root, the license/notice files to .agents/foundation/, and each selected skill directory to .agents/skills/. Recheck existing ancestors before creating directories; parent directories must be real directories, not symlinks. Recheck that each file and directory destination is absent (neither an existing entry nor a dangling symlink) immediately before copying it. If a check fails, stop: `cp` writes through a destination symlink, and `cp -R` into an existing directory can silently nest the source. Never remove an unexpected leftover to make the check pass. For this example with absent managed destinations:

```sh
mkdir -p .agents/foundation .agents/skills
test ! -e AGENTS.md && test ! -L AGENTS.md && \
  cp "$STAGE/AGENTS.md" AGENTS.md
test ! -e .agents/foundation/LICENSE && test ! -L .agents/foundation/LICENSE && \
  cp "$STAGE/LICENSE" .agents/foundation/LICENSE
test ! -e .agents/foundation/NOTICE.md && test ! -L .agents/foundation/NOTICE.md && \
  cp "$STAGE/NOTICE.md" .agents/foundation/NOTICE.md
test ! -e .agents/foundation/licenses && test ! -L .agents/foundation/licenses && \
  cp -R "$STAGE/licenses" .agents/foundation/licenses
test ! -e .agents/skills/development && test ! -L .agents/skills/development && \
  cp -R "$STAGE/skills/development" .agents/skills/development
test ! -e .agents/skills/foundation-review && test ! -L .agents/skills/foundation-review && \
  cp -R "$STAGE/skills/foundation-review" .agents/skills/foundation-review
```

Create PIN.md with the verified revision, the source object format and the actual selection. Maintain AGENTS.local.md independently if needed. Do not copy foundation ADRs as project-specific decisions or generate a combined root contract. Keep TEMP (including the bare clone and staging directory) until final verification, then clean it up according to local cleanup policy.

6. Add static adapters only for target harnesses that need them. For Claude Code, the managed CLAUDE.md contains exactly these two imports:

```text
@AGENTS.md
@AGENTS.local.md
```

Claude Code loads both files into its instructions at session start, so the local rules no longer depend on the agent following the contract's read instruction. The contract keeps that instruction for harnesses without such imports. Do not maintain a second copy of the local rules. Include the second import even if AGENTS.local.md does not exist yet: in the tested Claude Code version a missing import is skipped without error or warning. This also means that a missing or misnamed local file goes unnoticed; an unreadable file is skipped silently too, and only the contract's read instruction made the agent report it in the tested run. Start Claude Code sessions at the consumer root: in a nested Git repository (for example a submodule or a separately cloned tool directory) the tested version loaded the parent's CLAUDE.md without resolving its imports, so neither the contract nor the local rules were loaded, and the nested repository's own AGENTS.local.md was not applied. A nested repository that is worked on separately needs its own reviewed adapter; this case is not resolved. A managed CLAUDE.md contains only the imports shown above; create it only if CLAUDE.md is absent and not a symlink (`test ! -e` and `test ! -L`). If an existing CLAUDE.md contains project guidance, preserve it as project-owned and, with agreement, add or maintain both imports there. Verify the imports, not equality to the standalone adapter, and do not list that file as managed in PIN.md. On supported checkouts, create individual relative skill-directory links, not a link that replaces all of .claude/skills:

```sh
mkdir -p .claude/skills
ln -s ../../.agents/skills/development .claude/skills/development
ln -s ../../.agents/skills/foundation-review .claude/skills/foundation-review
```

Use these commands only for absent destinations. Record managed adapters/links in PIN.md. If a harness does not need an adapter, omit it. If symlinks are unsupported, do not silently create independently maintained copies; evaluate an explicit regular-file fallback and its update behavior before adopting it.

7. Check the full intended change (including previously untracked files), source/consumer equality, local preservation, links, license texts and privacy before staging exact paths. Do not force-add ignored files without resolving the ignore policy. For the example:

```sh
git add -- AGENTS.md .agents/foundation/PIN.md .agents/foundation/LICENSE \
  .agents/foundation/NOTICE.md .agents/foundation/licenses \
  .agents/skills/development .agents/skills/foundation-review
# If created as managed adapters:
git add -- CLAUDE.md .claude/skills/development .claude/skills/foundation-review
git diff --cached --check
git diff --cached --stat
git diff --cached
git ls-files -s -- .claude/skills/development .claude/skills/foundation-review
```

Expected symlink mode is 120000 where symlinks are used. Confirm that there are no unrelated changes and that the full copied inventory, regular-file bytes and Git index modes match the reviewed source through the documented path mapping. Check the staged blobs as well as worktree files with the [byte check](#byte-check); checkout or staging attributes may change content. Compare bytes, not object IDs across different object formats. Commit and open a consumer-owned PR; actual harness checks are required for supported targets before declaring the workflow validated. Merge only with explicit approval.

### Byte check

Hash every file in the source clone's object format, so the consumer's format does not matter. `--no-filters` hashes the raw bytes without attribute or line-ending conversion. Use absolute paths, because `-C` changes the working directory. For each file of the inventory, for example AGENTS.md:

```sh
# Expected blob ID and mode:
git -C "$SOURCE" ls-tree "$REV" -- AGENTS.md
# Staged (or committed) consumer bytes, the authoritative copy:
git cat-file blob :AGENTS.md > "$TEMP/consumer-blob"
git -C "$SOURCE" hash-object --no-filters -- "$TEMP/consumer-blob"
# Staging-directory or worktree bytes:
git -C "$SOURCE" hash-object --no-filters -- "$PWD/AGENTS.md"
```

Equal IDs mean equal bytes; compare modes with `git ls-files -s`. Use `HEAD:<path>` instead of `:<path>` for committed content. A staged or staging-directory mismatch blocks the change. Accept a worktree-only mismatch only after verifying that it is an expected line-ending conversion (for example `core.autocrlf` or `eol` attributes) that preserves the actual guidance; record it instead of editing the file. Stop on any unexplained difference. This check has been exercised in synthetic consumers; see the phase 6 evidence linked above.

## Update an existing snapshot

- Start from the intended consumer base with a clean worktree on a new branch. Read the previous PIN.md and verify that the recorded source and complete managed inventory match the consumer. Obtain both old and proposed exact revisions in a temporary bare source clone using the initial procedure; never fetch them into the consumer.
- Inspect the source delta (including removed paths, changed license texts and references), not just the tag or changelog:

```sh
git -C "$SOURCE" diff "$OLD_REV" "$NEW_REV" -- AGENTS.md LICENSE NOTICE.md licenses skills
```

  OLD_REV and NEW_REV must be the full verified commits in SOURCE. Review changed material for admission, security, privacy, licensing and scope. Agree on changed selection if necessary.
- Export the old and new selected paths into separate staging directories using the initial procedure. Compare the entire existing managed content to the old staging snapshot, including directory contents, tracked modes and adapter targets. For example, with OLD_STAGE pointing to the verified old export:

```sh
git diff --no-index -- "$OLD_STAGE/AGENTS.md" AGENTS.md
git diff --no-index -- "$OLD_STAGE/skills/foundation-review" .agents/skills/foundation-review
git diff --no-index -- "$OLD_STAGE/LICENSE" .agents/foundation/LICENSE
git diff --no-index -- "$OLD_STAGE/NOTICE.md" .agents/foundation/NOTICE.md
git diff --no-index -- "$OLD_STAGE/licenses" .agents/foundation/licenses
```

  Repeat for every managed skill, not only foundation-review. Exit 0 means no difference, 1 means differences, other nonzero codes mean errors. Stop on either differences or errors until resolved. Where the consumer applies checkout conversion, decide drift with the [byte check](#byte-check) on committed blobs against OLD_REV rather than on worktree diffs alone. Also inspect for ignored/untracked entries, symlink/mode changes and collisions with newly selected names; do not rely on diff alone. Compare each managed adapter with its documented expected content/target; for a project-owned CLAUDE.md verify the imports if needed, not the entire file. If the documented adapter content has changed, update managed adapters in the same commit. Do not overwrite or delete unexpected local edits; migrate intentional extensions to project-owned paths with agreement, or defer the update. Land any such migration separately before the dedicated update commit (in a separate PR if squash merging), preserving content and establishing the agreed baseline before repeating preflight.
- After this preflight, replace only the verified managed paths from the new staging snapshot. For a changed or removed managed directory, explicitly remove the old tracked directory with a non-forced git rm after confirming there are no local extras, then copy the new directory if selected. This removes obsolete files rather than merging old and new trees. Apply the same rule to the managed license directory and changed/removed managed links; keep unrelated siblings. After removal, check that each directory destination is absent using both `test ! -e` and `test ! -L` as above, immediately before copying. Stop if anything remains; do not nest or force-delete it. Before overwriting a managed file such as AGENTS.md, confirm that it is a regular file and not a symlink (`test -f` and `test ! -L`); `cp` writes through symlinks. Recheck actual destination types and parent paths; never follow a destination symlink. Do not replace .agents/skills, .claude/skills, AGENTS.local.md or the project license as a whole.
- Update the pin, selection and adapter list in the same commit. Check the new exact materialization, unchanged local paths, applicable licenses and complete PR diff, as for initial installation. Commit and open a reviewed consumer PR. No automatic update, no automatic merge.

## Rollback

Before merge, abandon the update branch using the project's normal Git procedure after preserving any unrelated changes. After merge, revert the dedicated foundation update commit in a new branch and PR (git revert on the actual update commit, or the appropriate reviewed revert of a merge). This restores the previous pin and managed paths together without reverting separately landed local-rule migrations. Inspect conflicts with later project changes instead of force-resetting main; verify local rules and license files remain correct. No remote fetch or package tool is needed for ordinary use or for reverting a self-contained snapshot.

## Harness verification (phase 6)

The file layout is based on the documented conventions, not a claim of tested behavior:

- [Codex instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and [skills](https://learn.chatgpt.com/docs/build-skills): root AGENTS.md and .agents/skills.
- [Claude Code instructions](https://code.claude.com/docs/en/memory) and [skills](https://code.claude.com/docs/en/skills): AGENTS.md is not discovered directly; use the CLAUDE.md imports and per-skill links above. `.agents/skills` is not a Claude Code discovery root.
- [Copilot customization](https://docs.github.com/en/copilot/reference/customization-cheat-sheet): verify support for the actual client and its repository instruction/skill discovery.
- Repository-tool chat sessions without verified automatic loading: explicitly instruct the agent to read AGENTS.md and relevant local/skill guidance.

Test two synthetic consumers (one SHA-1 and one SHA-256, with the available Git versions), and the actual target harness versions:

- Source clone format negotiation, exact-revision access and isolation from the consumer object store; reproducible selection, updates, removal of obsolete files, ignored/untracked leftovers, dangling symlinks, drift, byte/mode equality, archive and checkout attributes, license carry-through and rollback including separately landed migrations. Record the temporary source clone's cost and whether manual runs skipped or misapplied checks; if they did, compare a small reviewed script against further prose before release.
- Local-rule read before work (present, absent, unreadable and conflicting cases), nested repositories/submodules and direct repository-tool sessions. Verify adapter behavior, supported checkout types and project-owned imports. Phase 6 found the instruction-only read unreliable in Claude Code; its adapter therefore imports the local file (see [ADR 0005](decisions/0005-native-git-distribution.md)).
- Selected vs unselected skills; Ponytail reference not discovered or triggered separately, foundation-review with and without the reference, and precedence over upstream output caps, verdicts and repository shortcut comments. Confirm that material findings and safeguards are retained and no unauthorized actions occur.

Record evidence and gaps. If a harness cannot reliably follow the local-file reference, reconsider composition or a supported static adapter for that target rather than silently accepting missing guidance.
