# Native Git distribution

Status: exercised with synthetic SHA-1 and SHA-256 consumers, including live retrieval of the pinned revision and Claude Code sessions in the Claude desktop app; a manual run by a person, other harnesses and platforms without symlink checkouts are not yet validated. See [phase 6 evidence and remaining checks](https://github.com/wichtelimwald/agent-foundation/issues/8) and [ADR 0005](decisions/0005-native-git-distribution.md). Release tags and consumer migration follow successful validation, not this document alone.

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

## Running the command blocks

The blocks work in sh, bash and zsh. Blocks that check or change something are wrapped in `( set -eu … )`: the first failed command or guard ends the block with a nonzero status, without closing your shell, and nothing after it in the block runs. Rules:

- Run one block at a time and check its exit status. After a nonzero status, do not run any later block until the cause is resolved. Never delete an unexpected file just to make a guard pass.
- Do not append `&&` or `||` to a block, use it as an `if` condition or remove its parentheses: `set -e` is ignored in the first two cases, and `exit` closes the shell in the last.
- Variables are lost in a new shell, which includes every separate command call of many agent tools. Set them again there with the same values, using the printed TEMP path; do not call `mktemp` again. An unset variable stops the block.
- Adapt the example skill names in every block to the agreed selection. Omit the Claude paths if no managed Claude adapter is used, and only CLAUDE.md if that file is project-owned.

## Initial materialization

1. In the consumer, inspect the current branch, status and applicable instructions. Agree on the source revision, selected skills and any migration of existing local rules. Use a clean worktree on a dedicated branch from the intended base. Never work directly on main.
2. Check the actual filesystem and Git index for all proposed destinations, including ignored and untracked entries, symlinks, parent directories and existing adapters. Stop on conflicts or unexplained files; do not overwrite or follow a destination symlink. In particular, migrate existing project instructions to AGENTS.local.md only with agreement and preserve their substance. Resolve an existing AGENTS.md through an agreed migration before copying. A symlink between AGENTS.md and CLAUDE.md in either direction must be resolved explicitly without losing local rules. Preserve a regular project-owned CLAUDE.md as described in step 6; do not remove or overwrite it as part of the managed copy.
3. Use a temporary bare clone of the approved source outside the consumer worktree. Keep all source Git operations in that clone: consumer and foundation need not share an object format, and the consumer object store does not acquire foundation history. No checkout or permanent additional repository is needed. Verify the exact commit against the agreed revision; if using a release tag, resolve it and compare with that same revision. Inspect the selected source trees and license files before materializing: only intended regular Markdown/notice files, no executable extensions, unexpected symlinks, submodules or archive substitutions. Review the content and any new dependencies or permissions before adoption.

Example commands (replace placeholders with actual approved values). Inspect the state, then create the branch:

```sh
git status --short --untracked-files=all --ignored
```

```sh
(
  set -eu
  changes=$(git status --porcelain --untracked-files=all)
  test -z "$changes" || { echo "STOP: worktree is not clean" >&2; exit 1; }
  git switch -c docs/foundation-install
)
```

Set the variables. Confirm that the printed TEMP path is absolute and outside the consumer worktree:

```sh
REV='<approved full commit ID>'
TEMP=$(mktemp -d)
SOURCE="$TEMP/foundation.git"
STAGE="$TEMP/snapshot"
echo "TEMP=$TEMP"
```

```sh
(
  set -eu
  test -d "$TEMP" || { echo "STOP: TEMP is not a directory" >&2; exit 1; }
  git clone --bare --no-tags https://github.com/wichtelimwald/agent-foundation.git "$SOURCE"
)
```

Verify the pin and that every selected path exists at that revision, then list the inventory. The existence check is needed because `ls-tree` silently omits missing paths:

```sh
(
  set -eu
  test "$(git -C "$SOURCE" rev-parse --verify "${REV}^{commit}")" = "$REV" || { echo "STOP: revision mismatch" >&2; exit 1; }
  for p in AGENTS.md LICENSE NOTICE.md licenses skills/development/SKILL.md skills/foundation-review/SKILL.md; do
    git -C "$SOURCE" cat-file -e "${REV}:${p}" || { echo "STOP: $p is missing at $REV" >&2; exit 1; }
  done
  git -C "$SOURCE" ls-tree -r "$REV" -- AGENTS.md LICENSE NOTICE.md licenses skills/development skills/foundation-review
)
```

If the commit is missing from the clone, use `git -C "$SOURCE" fetch --no-tags origin "$REV"`. If direct commit fetching is unavailable, fetch the agreed ref explicitly in that clone and verify that `FETCH_HEAD^{commit}` resolves to REV. When a release tag is specified, fetch that tag explicitly and make the same check. Never substitute whatever is currently on upstream main. A source tree with unexpected modes or contents needs review before continuing.

4. Prepare an isolated staging directory inside TEMP, outside the consumer worktree. The following example exports only the chosen paths from the verified source clone. Inspect archive contents before extraction; verify the complete extracted inventory and file bytes against the source tree and blobs with the [byte check](#byte-check) (archive attributes or conversion settings can omit, substitute or convert content). Do not execute anything from the archive.

```sh
(
  set -eu
  git -C "$SOURCE" archive --format=tar --output="$TEMP/source.tar" "$REV" \
    AGENTS.md LICENSE NOTICE.md licenses skills/development skills/foundation-review
  tar -tf "$TEMP/source.tar"
)
```

After inspecting the listing:

```sh
(
  set -eu
  mkdir "$STAGE"
  tar -xf "$TEMP/source.tar" -C "$STAGE"
)
```

If `git archive` fails, it can leave an empty or partial tar file; do not extract it.

5. After the destination checks, copy AGENTS.md to the root, the license/notice files to .agents/foundation/, and each selected skill directory to .agents/skills/. Recheck existing ancestors before creating directories; parent directories must be real directories, not symlinks. Recheck that every destination is absent (neither an existing entry nor a dangling symlink) immediately before copying: `cp` writes through a destination symlink, and `cp -R` into an existing directory can silently nest the source. The block checks all destinations, including the pin and the adapters of step 6, before it writes anything, so a conflict leaves the worktree unchanged:

```sh
(
  set -eu
  for d in .agents .agents/foundation .agents/skills .claude .claude/skills; do
    if [ -L "$d" ] || { [ -e "$d" ] && [ ! -d "$d" ]; }; then
      echo "STOP: $d is not a real directory" >&2; exit 1
    fi
  done
  for p in AGENTS.md .agents/foundation/PIN.md .agents/foundation/LICENSE \
    .agents/foundation/NOTICE.md .agents/foundation/licenses \
    .agents/skills/development .agents/skills/foundation-review \
    CLAUDE.md .claude/skills/development .claude/skills/foundation-review; do
    if [ -e "$p" ] || [ -L "$p" ]; then
      echo "STOP: $p already exists" >&2; exit 1
    fi
  done
  mkdir -p .agents/foundation .agents/skills
  cp "$STAGE/AGENTS.md" AGENTS.md
  cp "$STAGE/LICENSE" .agents/foundation/LICENSE
  cp "$STAGE/NOTICE.md" .agents/foundation/NOTICE.md
  cp -R "$STAGE/licenses" .agents/foundation/licenses
  cp -R "$STAGE/skills/development" .agents/skills/development
  cp -R "$STAGE/skills/foundation-review" .agents/skills/foundation-review
)
```

Create PIN.md with the verified revision, the source object format and the actual selection. Maintain AGENTS.local.md independently if needed. Do not copy foundation ADRs as project-specific decisions or generate a combined root contract. Keep TEMP (including the bare clone and staging directory) until final verification, then clean it up according to local cleanup policy.

6. Add static adapters only for target harnesses that need them. For Claude Code, the managed CLAUDE.md contains exactly these two imports:

```text
@AGENTS.md
@AGENTS.local.md
```

Claude Code loads both files into its instructions at session start, so the local rules no longer depend on the agent following the contract's read instruction. The contract keeps that instruction for harnesses without such imports. Do not maintain a second copy of the local rules. Include the second import even if AGENTS.local.md does not exist yet: in the tested Claude Code version a missing import is skipped without error or warning. This also means that a missing or misnamed local file goes unnoticed; an unreadable file is skipped silently too, and only the contract's read instruction made the agent report it in the tested run. Start Claude Code sessions at the consumer root: in a nested Git repository (for example a submodule or a separately cloned tool directory) the tested version loaded the parent's CLAUDE.md without resolving its imports, so neither the contract nor the local rules were loaded, and the nested repository's own AGENTS.local.md was not applied. A nested repository that is worked on separately needs its own reviewed adapter; this case is not resolved. A managed CLAUDE.md contains only the imports shown above; create it only if CLAUDE.md is absent and not a symlink (`test ! -e` and `test ! -L`). If an existing CLAUDE.md contains project guidance, preserve it as project-owned and, with agreement, add or maintain both imports there. Verify the imports, not equality to the standalone adapter, and do not list that file as managed in PIN.md. On supported checkouts, create individual relative skill-directory links, not a link that replaces all of .claude/skills:

```sh
(
  set -eu
  for p in CLAUDE.md .claude/skills/development .claude/skills/foundation-review; do
    if [ -e "$p" ] || [ -L "$p" ]; then
      echo "STOP: $p already exists" >&2; exit 1
    fi
  done
  mkdir -p .claude/skills
  printf '@AGENTS.md\n@AGENTS.local.md\n' > CLAUDE.md
  ln -s ../../.agents/skills/development .claude/skills/development
  ln -s ../../.agents/skills/foundation-review .claude/skills/foundation-review
)
```

Record managed adapters/links in PIN.md. If a harness does not need an adapter, omit it. If symlinks are unsupported, do not silently create independently maintained copies; evaluate an explicit regular-file fallback and its update behavior before adopting it.

7. Check the full intended change (including previously untracked files), source/consumer equality, local preservation, links, license texts and privacy before staging exact paths. Do not force-add ignored files without resolving the ignore policy. The first block stages only if the worktree matches the staging directory, the pin names REV and no managed file is left out by an ignore rule:

```sh
(
  set -eu
  diff "$STAGE/AGENTS.md" AGENTS.md
  diff "$STAGE/LICENSE" .agents/foundation/LICENSE
  diff "$STAGE/NOTICE.md" .agents/foundation/NOTICE.md
  diff -r "$STAGE/licenses" .agents/foundation/licenses
  diff -r "$STAGE/skills/development" .agents/skills/development
  diff -r "$STAGE/skills/foundation-review" .agents/skills/foundation-review
  grep -qxF -e "- Revision: $REV" .agents/foundation/PIN.md || { echo "STOP: PIN.md does not name REV" >&2; exit 1; }
  ignored=$(git ls-files --others --ignored --exclude-standard -- AGENTS.md .agents/foundation .agents/skills/development .agents/skills/foundation-review)
  test -z "$ignored" || { echo "STOP: ignored files: $ignored" >&2; exit 1; }
  git add -- AGENTS.md .agents/foundation/PIN.md .agents/foundation/LICENSE \
    .agents/foundation/NOTICE.md .agents/foundation/licenses \
    .agents/skills/development .agents/skills/foundation-review
)
```

If created as managed adapters:

```sh
(
  set -eu
  printf '@AGENTS.md\n@AGENTS.local.md\n' | cmp - CLAUDE.md
  test "$(readlink .claude/skills/development)" = ../../.agents/skills/development || { echo "STOP: development link" >&2; exit 1; }
  test "$(readlink .claude/skills/foundation-review)" = ../../.agents/skills/foundation-review || { echo "STOP: foundation-review link" >&2; exit 1; }
  git add -- CLAUDE.md .claude/skills/development .claude/skills/foundation-review
)
```

Then inspect the staged change:

```sh
git diff --cached --check
git diff --cached --stat
git diff --cached
git ls-files -s -- AGENTS.md CLAUDE.md .agents .claude
```

`git diff --cached --check` finds only whitespace errors and conflict markers. It does not detect outdated or wrong content; the byte check below does.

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

Equal IDs mean equal bytes; compare modes with `git ls-files -s`. Use `HEAD:<path>` instead of `:<path>` for committed content. A staged or staging-directory mismatch blocks the change. Accept a worktree-only mismatch only after verifying that it is an expected line-ending conversion (for example `core.autocrlf` or `eol` attributes) that preserves the actual guidance; record it instead of editing the file. If you loop over the inventory, do not name a variable `path`: zsh ties it to `PATH`, and every later command fails. Stop on any unexplained difference. This check has been exercised in synthetic consumers; see the phase 6 evidence linked above.

## Update an existing snapshot

An update removes the complete old managed content and then repeats the initial copy with the new revision. Replacing everything, not only what seems to have changed, avoids missed files; unchanged files do not appear in the diff. The example updates `development` and replaces `review` with its renamed successor `foundation-review`. In every block, use the old names for the old revision and the new names for the new one.

1. Start from the intended consumer base with a clean worktree. Read PIN.md for the old revision, selection and adapters. Agree on the new revision and selection. Create the branch as in initial step 3, for example `docs/foundation-update`, and set the variables. REV and STAGE mean the **new** revision, so the initial blocks can be reused unchanged:

```sh
OLD_REV='<full commit ID from PIN.md>'
REV='<approved new full commit ID>'
TEMP=$(mktemp -d)
SOURCE="$TEMP/foundation.git"
OLD_STAGE="$TEMP/old-snapshot"
STAGE="$TEMP/snapshot"
echo "TEMP=$TEMP"
```

2. Run the clone, verification and export blocks of initial steps 3 and 4 for the new revision; never fetch foundation objects into the consumer. Then verify and export the old revision with the **old** selection:

```sh
(
  set -eu
  grep -qxF -e "- Revision: $OLD_REV" .agents/foundation/PIN.md || { echo "STOP: PIN.md does not name OLD_REV" >&2; exit 1; }
  test "$(git -C "$SOURCE" rev-parse --verify "${OLD_REV}^{commit}")" = "$OLD_REV" || { echo "STOP: revision mismatch" >&2; exit 1; }
  git -C "$SOURCE" archive --format=tar --output="$TEMP/old.tar" "$OLD_REV" \
    AGENTS.md LICENSE NOTICE.md licenses skills/development skills/review
  mkdir "$OLD_STAGE"
  tar -xf "$TEMP/old.tar" -C "$OLD_STAGE"
)
```

   Verify both staging directories with the [byte check](#byte-check).

3. Inspect the source delta (including removed paths, changed license texts and references), not just the tag or changelog. It includes this procedure, because the managed adapter content is defined here and not in a separate source file:

```sh
git -C "$SOURCE" diff "$OLD_REV" "$REV" -- AGENTS.md LICENSE NOTICE.md licenses skills docs/distribution.md
```

   Review changed material for admission, security, privacy, licensing and scope. Follow the procedure as of the new revision (`git -C "$SOURCE" show "${REV}:docs/distribution.md"`). If the documented adapter content changed, update managed adapters in the same commit; for a project-owned CLAUDE.md, agree on the changed imports.

4. Check the entire existing managed content for local drift against the old staging directory. List every managed skill and link. The expected CLAUDE.md content is the one documented when the old snapshot was installed; if it was the former single import, use `printf '@AGENTS.md\n'` here:

```sh
(
  set -eu
  git diff --no-index -- "$OLD_STAGE/AGENTS.md" AGENTS.md
  git diff --no-index -- "$OLD_STAGE/LICENSE" .agents/foundation/LICENSE
  git diff --no-index -- "$OLD_STAGE/NOTICE.md" .agents/foundation/NOTICE.md
  git diff --no-index -- "$OLD_STAGE/licenses" .agents/foundation/licenses
  git diff --no-index -- "$OLD_STAGE/skills/development" .agents/skills/development
  git diff --no-index -- "$OLD_STAGE/skills/review" .agents/skills/review
  printf '@AGENTS.md\n@AGENTS.local.md\n' | cmp - CLAUDE.md
  test "$(readlink .claude/skills/development)" = ../../.agents/skills/development || { echo "STOP: development link" >&2; exit 1; }
  test "$(readlink .claude/skills/review)" = ../../.agents/skills/review || { echo "STOP: review link" >&2; exit 1; }
)
```

   For `git diff --no-index`, exit 0 means no difference, 1 means differences and other nonzero codes mean errors; the block stops on both. Where the consumer applies checkout conversion, decide drift with the [byte check](#byte-check) on committed blobs against OLD_REV instead. Also inspect tracked modes and ignored/untracked entries; do not rely on diff alone. Do not overwrite or delete unexpected local edits; migrate intentional extensions to project-owned paths with agreement, or defer the update. Land any such migration separately before the dedicated update commit (in a separate PR if squash merging), preserving content and establishing the agreed baseline before repeating preflight.

5. Remove the old managed paths, using the **old** selection. First check that newly selected names are free, so that a collision stops the update before anything is removed:

```sh
(
  set -eu
  for p in .agents/skills/foundation-review .claude/skills/foundation-review; do
    if [ -e "$p" ] || [ -L "$p" ]; then
      echo "STOP: $p already exists" >&2; exit 1
    fi
  done
  extra=$(git ls-files --others -- .agents/foundation .agents/skills/development .agents/skills/review)
  test -z "$extra" || { echo "STOP: untracked or ignored files: $extra" >&2; exit 1; }
  git rm -r -- AGENTS.md .agents/foundation/PIN.md .agents/foundation/LICENSE \
    .agents/foundation/NOTICE.md .agents/foundation/licenses \
    .agents/skills/development .agents/skills/review \
    CLAUDE.md .claude/skills/development .claude/skills/review
)
```

   Never use `git rm -f`. Do not remove .agents/skills, .claude/skills, AGENTS.local.md or the project license as a whole. Until the next step is complete the consumer has no contract file; to abandon the update here, restore exactly these paths with `git restore --source=HEAD --staged --worktree -- <removed paths>`.

6. Run initial steps 5 to 7 with the new selection. Their guards now also prove that nothing was left behind. Create PIN.md with the new revision, selection and adapter list; carry over consumer-owned notes from `git show HEAD:.agents/foundation/PIN.md`. In the staged diff, check that obsolete skills and links are gone, local paths are unchanged and licenses still apply. Commit everything as one update commit and open a reviewed consumer PR. No automatic update, no automatic merge.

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
