# Native Git distribution

Status: native Git distribution exercised with synthetic SHA-1 and SHA-256 consumers, including live retrieval, installation, update and rollback. Bounded behavior checks cover Claude Code desktop and Codex desktop on macOS and explicit-loading repository-tool chats. See [phase 6 evidence, supported scope and limits](#harness-verification-phase-6) and [ADR 0005](decisions/0005-native-git-distribution.md). A release and consumer migration each require explicit maintainer approval.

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
- Stopping is not undoing: completed file operations stay in place, and `git add` itself can fail after staging some paths. The blocks therefore check everything first; for failures after that, use the documented recovery instead of rerunning a block.
- Adapt the example skill names in every block to the agreed selection. Set ADAPTER to `managed` (CLAUDE.md and skill links are managed), `project` (CLAUDE.md is project-owned, only the links are managed) or `none` (no Claude Code files).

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
ADAPTER=managed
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

4. Prepare an isolated staging directory inside TEMP, outside the consumer worktree. The following example exports only the chosen paths from the verified source clone. Inspect archive contents before extraction; verify the complete extracted inventory and file bytes against the source with the exported-files block of the [byte check](#byte-check) (archive attributes or conversion settings can omit, substitute or convert content). Do not execute anything from the archive.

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

5. After the destination checks, copy AGENTS.md to the root, the license/notice files to .agents/foundation/, and each selected skill directory to .agents/skills/. Recheck existing ancestors before creating directories; parent directories must be real directories, not symlinks. Recheck that every destination is absent (neither an existing entry nor a dangling symlink) immediately before copying: `cp` writes through a destination symlink, and `cp -R` into an existing directory can silently nest the source. The block checks all destinations, including the pin and the managed adapters of step 6, before it writes anything, so a conflict leaves the worktree unchanged:

```sh
(
  set -eu
  for d in .agents .agents/foundation .agents/skills .claude .claude/skills; do
    if [ -L "$d" ] || { [ -e "$d" ] && [ ! -d "$d" ]; }; then
      echo "STOP: $d is not a real directory" >&2; exit 1
    fi
  done
  set -- AGENTS.md .agents/foundation/PIN.md .agents/foundation/LICENSE \
    .agents/foundation/NOTICE.md .agents/foundation/licenses \
    .agents/skills/development .agents/skills/foundation-review
  case "$ADAPTER" in
    managed) set -- "$@" CLAUDE.md .claude/skills/development .claude/skills/foundation-review ;;
    project) set -- "$@" .claude/skills/development .claude/skills/foundation-review ;;
    none) ;;
    *) echo "STOP: ADAPTER must be managed, project or none" >&2; exit 1 ;;
  esac
  for p in "$@"; do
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
  case "$ADAPTER" in
    managed) set -- CLAUDE.md .claude/skills/development .claude/skills/foundation-review ;;
    project) set -- .claude/skills/development .claude/skills/foundation-review ;;
    *) echo "STOP: no adapter to create for ADAPTER=$ADAPTER" >&2; exit 1 ;;
  esac
  for p in "$@"; do
    if [ -e "$p" ] || [ -L "$p" ]; then
      echo "STOP: $p already exists" >&2; exit 1
    fi
  done
  mkdir -p .claude/skills
  ln -s ../../.agents/skills/development .claude/skills/development
  ln -s ../../.agents/skills/foundation-review .claude/skills/foundation-review
  if [ "$ADAPTER" = managed ]; then
    printf '@AGENTS.md\n@AGENTS.local.md\n' > CLAUDE.md
  fi
)
```

The block never writes a project-owned CLAUDE.md; add the agreed imports there by hand. Record managed adapters/links in PIN.md. If a harness does not need an adapter, skip this block. If symlinks are unsupported, do not silently create independently maintained copies; evaluate an explicit regular-file fallback and its update behavior before adopting it.

7. Check the full intended change (including previously untracked files), source/consumer equality, local preservation, links, license texts and privacy before staging exact paths. Do not force-add ignored files without resolving the ignore policy. This block runs every check before its only staging command: empty index, content against the staging directory, pin, adapter, links and ignore rules for all managed paths. For `project`, it checks that the regular CLAUDE.md contains both imports and stages it with them; because the work started from a clean worktree, it contains no other change:

```sh
(
  set -eu
  git diff --cached --quiet || { echo "STOP: index already contains changes" >&2; exit 1; }
  set -- AGENTS.md .agents/foundation/PIN.md .agents/foundation/LICENSE \
    .agents/foundation/NOTICE.md .agents/foundation/licenses \
    .agents/skills/development .agents/skills/foundation-review
  for p in "$@"; do
    if [ ! -e "$p" ] || [ -L "$p" ]; then
      echo "STOP: $p is missing or a symlink" >&2; exit 1
    fi
  done
  diff "$STAGE/AGENTS.md" AGENTS.md
  diff "$STAGE/LICENSE" .agents/foundation/LICENSE
  diff "$STAGE/NOTICE.md" .agents/foundation/NOTICE.md
  diff -r "$STAGE/licenses" .agents/foundation/licenses
  diff -r "$STAGE/skills/development" .agents/skills/development
  diff -r "$STAGE/skills/foundation-review" .agents/skills/foundation-review
  test "$(grep '^- Revision: ' .agents/foundation/PIN.md)" = "- Revision: $REV" || { echo "STOP: PIN.md revision" >&2; exit 1; }
  test "$(grep '^- Skills: ' .agents/foundation/PIN.md)" = "- Skills: development, foundation-review" || { echo "STOP: PIN.md skills" >&2; exit 1; }
  case "$ADAPTER" in
    managed|project)
      if [ ! -f CLAUDE.md ] || [ -L CLAUDE.md ]; then
        echo "STOP: CLAUDE.md is not a regular file" >&2; exit 1
      fi
      if [ "$ADAPTER" = managed ]; then
        printf '@AGENTS.md\n@AGENTS.local.md\n' | cmp - CLAUDE.md
      else
        grep -qxF -e '@AGENTS.md' CLAUDE.md || { echo "STOP: import missing in CLAUDE.md" >&2; exit 1; }
        grep -qxF -e '@AGENTS.local.md' CLAUDE.md || { echo "STOP: import missing in CLAUDE.md" >&2; exit 1; }
      fi
      test "$(readlink .claude/skills/development)" = ../../.agents/skills/development || { echo "STOP: development link" >&2; exit 1; }
      test "$(readlink .claude/skills/foundation-review)" = ../../.agents/skills/foundation-review || { echo "STOP: foundation-review link" >&2; exit 1; }
      set -- "$@" CLAUDE.md .claude/skills/development .claude/skills/foundation-review ;;
    none) ;;
    *) echo "STOP: ADAPTER must be managed, project or none" >&2; exit 1 ;;
  esac
  ignored=$(git ls-files --others --ignored --exclude-standard -- "$@")
  test -z "$ignored" || { echo "STOP: ignored files: $ignored" >&2; exit 1; }
  test "$(git ls-files --deleted)" = "$(git ls-files --deleted -- "$@")" || { echo "STOP: removed files are not in the list" >&2; exit 1; }
  git add -- "$@"
)
```

If `git add` itself fails (for example, disk full or an index lock), some paths may be staged. Because the index was empty before, `git reset -q` unstages them without touching files; fix the cause and run the whole block again.

Then inspect the staged change:

```sh
git diff --cached --check
git diff --cached --stat
git diff --cached
git ls-files -s -- AGENTS.md CLAUDE.md .agents .claude
git status --short --untracked-files=all
```

`git diff --cached --check` finds only whitespace errors and conflict markers. It does not detect outdated or wrong content; the byte check below does.

Expected symlink mode is 120000 where symlinks are used. Confirm that there are no unrelated changes and that the full copied inventory, regular-file bytes and Git index modes match the reviewed source through the documented path mapping. Run the staged-snapshot block of the [byte check](#byte-check); checkout or staging attributes may change content. Commit and open a consumer-owned PR; actual harness checks are required for supported targets before declaring the workflow validated. Merge only with explicit approval.

### Byte check

Two checks with different purposes: the first covers the exported files before they are copied, the second the staged result in the consumer. Both derive the expectation from the source objects, compare raw bytes and only write below TEMP. They disable content filters, line-ending conversion and personal Git settings for the comparison: a configured clean filter would otherwise be executed and could hide a difference.

**Exported files.** Compares a staging directory with its revision: bytes, modes, missing and extra files. An update uses it for the new export only:

```sh
(
  set -eu
  git -C "$SOURCE" ls-tree -r "$REV" -- AGENTS.md LICENSE NOTICE.md licenses \
    skills/development skills/foundation-review > "$TEMP/export-inventory"
  mkdir -p "$SOURCE/info"
  echo '* -text -filter -ident -working-tree-encoding' > "$SOURCE/info/attributes"
  export GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_NOSYSTEM=1 GIT_INDEX_FILE="$TEMP/export-index"
  git -C "$SOURCE" read-tree --empty
  git -C "$SOURCE" update-index --index-info < "$TEMP/export-inventory"
  git --git-dir="$SOURCE" --work-tree="$STAGE" diff --no-ext-diff --name-status --exit-code
  extra=$(git --git-dir="$SOURCE" --work-tree="$STAGE" ls-files --others)
  test -z "$extra" || { echo "STOP: unexpected files: $extra" >&2; exit 1; }
  echo "OK: $STAGE matches $REV"
)
```

**Staged snapshot.** Run it at the consumer root after staging, or after committing with a clean worktree. An update also runs it before replacing anything, with the old names and `CHECK_REV=$OLD_REV`. It builds the expected files in a temporary repository that uses the consumer's object format, so equal IDs mean equal bytes. It covers staged bytes, modes, links, adapter, missing and extra files, the managed fields of the staged PIN.md, and the worktree. Only the first `set --` line names the skills, in the order used in PIN.md. The managed PIN.md fields are read from the index, notes and other lines stay project-owned; the loop over the skills replaces each name by its consumer paths:

```sh
(
  set -eu
  set -- development foundation-review
  CHECK_REV=$REV
  PIN=.agents/foundation/PIN.md
  case "$ADAPTER" in managed|project|none) ;; *) echo "STOP: ADAPTER must be managed, project or none" >&2; exit 1 ;; esac
  test "$(git -C "$SOURCE" rev-parse --verify "${CHECK_REV}^{commit}")" = "$CHECK_REV" || { echo "STOP: revision mismatch" >&2; exit 1; }
  EXP=$(mktemp -d "$TEMP/expected.XXXXXX")
  isolated_git() { GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_NOSYSTEM=1 git "$@"; }
  isolated_git init -q --template= --object-format="$(git rev-parse --show-object-format)" "$EXP"
  mkdir -p "$EXP/.git/info" "$EXP/.agents/foundation" "$EXP/.claude/skills"
  echo '* -text -filter -ident -working-tree-encoding' > "$EXP/.git/info/attributes"
  names=$(printf ', %s' "$@")
  names=${names#, }
  {
    echo "- Revision: $CHECK_REV"
    echo "- Object format: $(git -C "$SOURCE" rev-parse --show-object-format)"
    echo "- Skills: $names"
    if [ "$ADAPTER" = managed ]; then echo "- Managed Claude adapter: CLAUDE.md"; fi
    if [ "$ADAPTER" != none ]; then echo "- Managed Claude skill links: $names"; fi
  } | LC_ALL=C sort > "$EXP.pin"
  git cat-file blob ":$PIN" > "$EXP/$PIN"
  grep -E '^- (Revision|Object format|Skills|Managed Claude adapter|Managed Claude skill links):' "$EXP/$PIN" |
    LC_ALL=C sort | diff "$EXP.pin" - || { echo "STOP: staged PIN.md fields" >&2; exit 1; }
  for p in AGENTS.md LICENSE NOTICE.md licenses; do
    git -C "$SOURCE" cat-file -e "${CHECK_REV}:${p}"
  done
  git -C "$SOURCE" ls-tree -r "$CHECK_REV" -- AGENTS.md LICENSE NOTICE.md licenses > "$EXP.inventory"
  for s in "$@"; do
    shift
    git -C "$SOURCE" cat-file -e "${CHECK_REV}:skills/${s}/SKILL.md"
    git -C "$SOURCE" ls-tree -r "$CHECK_REV" -- "skills/$s" >> "$EXP.inventory"
    set -- "$@" ".agents/skills/$s"
    if [ "$ADAPTER" != none ]; then
      ln -s "../../.agents/skills/$s" "$EXP/.claude/skills/$s"
      set -- "$@" ".claude/skills/$s"
    fi
  done
  if grep -v '^100644 blob ' "$EXP.inventory"; then echo "STOP: unexpected source mode" >&2; exit 1; fi
  while read -r mode type id f; do
    case "$f" in AGENTS.md) ;; skills/*) f=.agents/$f ;; *) f=.agents/foundation/$f ;; esac
    mkdir -p "$(dirname "$EXP/$f")"
    git -C "$SOURCE" cat-file blob "$id" > "$EXP/$f"
  done < "$EXP.inventory"
  set -- "$@" AGENTS.md .agents/foundation
  case "$ADAPTER" in
    managed) printf '@AGENTS.md\n@AGENTS.local.md\n' > "$EXP/CLAUDE.md" ;;
    project)
      git cat-file blob :CLAUDE.md > "$EXP/CLAUDE.md"
      for i in @AGENTS.md @AGENTS.local.md; do
        grep -qxF -e "$i" "$EXP/CLAUDE.md" || { echo "STOP: import missing in staged CLAUDE.md" >&2; exit 1; }
      done ;;
  esac
  if [ "$ADAPTER" != none ]; then set -- "$@" CLAUDE.md; fi
  isolated_git -C "$EXP" add -Af
  isolated_git -C "$EXP" ls-files -s > "$EXP.expected"
  git ls-files -s -- "$@" > "$EXP.staged"
  diff "$EXP.expected" "$EXP.staged" || { echo "STOP: staged content differs (< expected, > staged)" >&2; exit 1; }
  isolated_git --git-dir="$EXP/.git" --work-tree="$PWD" diff --no-ext-diff --ignore-cr-at-eol --exit-code
  endings=$(isolated_git --git-dir="$EXP/.git" --work-tree="$PWD" diff --no-ext-diff --name-only)
  extra=$(git ls-files --others -- "$@")
  test -z "$extra" || { echo "STOP: untracked or ignored files: $extra" >&2; exit 1; }
  test -z "$endings" || echo "ASSESS: worktree line endings differ: $endings"
  echo "OK: staged snapshot matches $CHECK_REV"
)
```

Any nonzero status blocks the change. `ASSESS` lists worktree files that differ from the staged bytes only by a carriage return at line ends. Accept them only after verifying that this is an expected checkout conversion (for example `core.autocrlf` or `eol` attributes); record it instead of editing the files. Worktree content changed by any other filter is a difference; there is no exception for it. The check compares only the names it is given: files of a skill that is no longer selected are covered by the preflight and removal checks of the [update](#update-an-existing-snapshot), not here. It does not replace content review. It does not check the Source and Release lines of PIN.md: compare them by hand with the approved source URL and tag.

Only these comparisons are isolated. Ordinary commands in this guide, such as `git status`, `git diff`, `git add` and `git commit`, use the operator's and the consumer's Git configuration and can run its hooks and filters. Work only in a consumer whose configuration you trust.

## Update an existing snapshot

### Update request and default target

A request such as `Please update Agent Foundation` asks to prepare a consumer update PR with the procedure below; it does not authorize a merge. Take the source, skill selection and adapters from the consumer's `.agents/foundation/PIN.md`. Stop if the source is not the expected foundation repository or the selection would have to change.

The default target is the current head of the source's protected `main`, not a release tag. An explicitly requested revision takes precedence. Release tags are optional labels. Resolve the default once, before step 1 creates the update branch:

```sh
OLD_REV='<full commit ID from PIN.md>'
TEMP=$(mktemp -d)
SOURCE="$TEMP/foundation.git"
echo "TEMP=$TEMP"
```

```sh
git clone --bare --no-tags https://github.com/wichtelimwald/agent-foundation.git "$SOURCE" &&
  REV=$(git -C "$SOURCE" rev-parse --verify 'refs/heads/main^{commit}') &&
  echo "REV=$REV"
```

```sh
(
  set -eu
  test "$REV" != "$OLD_REV" || { echo "STOP: already up to date, change nothing" >&2; exit 1; }
  git -C "$SOURCE" merge-base --is-ancestor "$OLD_REV" "$REV" || { echo "STOP: pinned revision is not an ancestor of main" >&2; exit 1; }
)
```

Keep that exact commit for the whole update, even if `main` moves. If it equals the pinned revision, report that and finish without changes. A pinned revision outside the history of `main` needs a decision, because the update could silently drop changes. Then continue with step 1: keep TEMP, SOURCE, OLD_REV and REV, set only STAGE and ADAPTER, and skip the clone in step 2. The request covers this target and the recorded selection; all preflight, review, verification, privacy and approval gates still apply. There is no continuous tracking.

### Procedure

An update replaces the complete managed content with the new revision. Replacing everything, not only what seems to have changed, avoids missed and obsolete files; unchanged files do not appear in the diff. The operating contract and its adapter stay in place until their replacements take over, and the consumer-owned PIN.md is edited, not replaced. The example updates `development` and replaces `review` with its renamed successor `foundation-review`. In every block, use the old names for the old revision and the new names for the new one.

1. Start from the intended consumer base with a clean worktree. Read PIN.md for the old revision, selection and adapters. Determine the new revision and selection: an update request fixes both as described above, otherwise agree on them. With an unchanged selection, old and new names are identical and the rename steps of the examples do not apply. Create the branch as in initial step 3, for example `docs/foundation-update`, and set the variables. REV and STAGE mean the **new** revision, so initial blocks can be reused:

```sh
OLD_REV='<full commit ID from PIN.md>'
REV='<new full commit ID>'
TEMP=$(mktemp -d)
SOURCE="$TEMP/foundation.git"
STAGE="$TEMP/snapshot"
ADAPTER=managed
echo "TEMP=$TEMP"
```

2. Run the clone, verification and export blocks of initial steps 3 and 4 for the new revision and verify the export with the exported-files block of the [byte check](#byte-check). Never fetch foundation objects into the consumer. The old revision needs no export: step 4 compares with its objects in the same clone.

3. Inspect the source delta (including removed paths, changed license texts and references), not just the tag or changelog. It includes this procedure, because the managed adapter content is defined here and not in a separate source file:

```sh
git -C "$SOURCE" diff "$OLD_REV" "$REV" -- AGENTS.md LICENSE NOTICE.md licenses skills docs/distribution.md
```

   Review changed material for admission, security, privacy, licensing and scope. Follow the procedure as of the new revision (`git -C "$SOURCE" show "${REV}:docs/distribution.md"`). If the documented adapter content changed, update managed adapters in the same commit; for a project-owned CLAUDE.md, agree on the changed imports.

4. Check the existing managed content for local drift. This step is mandatory: run the staged-snapshot block of the [byte check](#byte-check) with its first lines changed to the **old** selection and revision:

```text
  set -- development review
  CHECK_REV=$OLD_REV
```

   It stops if the old selection differs from PIN.md, or if staged bytes, worktree bytes or modes, links, adapter or extra files differ from OLD_REV. A clean `git status` does not replace it: a configured filter or `core.fileMode=false` can hide drift. Continue only after it ends with `OK` and without `ASSESS`. The replacement overwrites converted files and step 7 compares raw bytes, so repeat the update in a checkout without line-ending conversion if `ASSESS` appears.

   The block expects the PIN.md fields and adapter documented here. For a snapshot installed under an earlier version of this procedure, change only the lines that differed then: for the former single import, use `printf '@AGENTS.md\n'` (for a project-owned CLAUDE.md, only `@AGENTS.md` in the import loop); if PIN.md had no object format, remove that `echo` line.

   Do not overwrite or delete unexpected local edits; migrate intentional extensions to project-owned paths with agreement, or defer the update. Land any such migration separately before the dedicated update commit (in a separate PR if squash merging), preserving content and establishing the agreed baseline before repeating preflight.

5. Replace the managed content. The block first checks the old and new paths, then moves old directories to TEMP instead of deleting them. It switches AGENTS.md and a managed CLAUDE.md last, each by renaming a complete new file over the old one, so a contract and adapter are present at every point. It stages nothing:

```sh
(
  set -eu
  git diff --quiet HEAD || { echo "STOP: tracked files have changes" >&2; exit 1; }
  for d in .agents .agents/foundation .agents/skills .claude .claude/skills; do
    if [ -L "$d" ] || { [ -e "$d" ] && [ ! -d "$d" ]; }; then
      echo "STOP: $d is not a real directory" >&2; exit 1
    fi
  done
  set -- AGENTS.md .agents/foundation/PIN.md .agents/foundation/LICENSE .agents/foundation/NOTICE.md
  case "$ADAPTER" in
    managed) set -- "$@" CLAUDE.md ;;
    project|none) ;;
    *) echo "STOP: ADAPTER must be managed, project or none" >&2; exit 1 ;;
  esac
  for p in "$@"; do
    if [ ! -f "$p" ] || [ -L "$p" ]; then
      echo "STOP: $p is not a regular file" >&2; exit 1
    fi
  done
  for p in AGENTS.md LICENSE NOTICE.md licenses skills/development/SKILL.md skills/foundation-review/SKILL.md; do
    test -e "$STAGE/$p" || { echo "STOP: $p is missing in STAGE" >&2; exit 1; }
  done
  extra=$(git ls-files --others -- .agents/foundation .agents/skills/development .agents/skills/review)
  test -z "$extra" || { echo "STOP: untracked or ignored files: $extra" >&2; exit 1; }
  set -- AGENTS.md.new CLAUDE.md.new .agents/skills/foundation-review
  if [ "$ADAPTER" != none ]; then set -- "$@" .claude/skills/foundation-review; fi
  for p in "$@"; do
    if [ -e "$p" ] || [ -L "$p" ]; then
      echo "STOP: $p already exists" >&2; exit 1
    fi
  done
  mkdir "$TEMP/replaced"
  mv .agents/foundation/licenses "$TEMP/replaced/licenses"
  cp -R "$STAGE/licenses" .agents/foundation/licenses
  cp "$STAGE/LICENSE" .agents/foundation/LICENSE
  cp "$STAGE/NOTICE.md" .agents/foundation/NOTICE.md
  mv .agents/skills/development "$TEMP/replaced/development"
  cp -R "$STAGE/skills/development" .agents/skills/development
  cp -R "$STAGE/skills/foundation-review" .agents/skills/foundation-review
  if [ "$ADAPTER" != none ]; then
    ln -s ../../.agents/skills/foundation-review .claude/skills/foundation-review
    mv .claude/skills/review "$TEMP/replaced/review-link"
  fi
  mv .agents/skills/review "$TEMP/replaced/review"
  cp "$STAGE/AGENTS.md" AGENTS.md.new
  cmp "$STAGE/AGENTS.md" AGENTS.md.new
  mv -f AGENTS.md.new AGENTS.md
  if [ "$ADAPTER" = managed ]; then
    printf '@AGENTS.md\n@AGENTS.local.md\n' > CLAUDE.md.new
    mv -f CLAUDE.md.new CLAUDE.md
  fi
)
```

   If the block stops at a check, it has changed nothing: there is nothing to recover, and the conflicting path is not part of the update. If it is interrupted later, or to abandon the update at any point before the commit, do not rerun it; use this recovery with the same variables. It runs only if `$TEMP/replaced` exists, which the block above creates after all its checks, and HEAD still names OLD_REV. It stops before changing anything if an affected path contains content that is neither the old version nor a complete or partial new copy. Then it moves the new copies to TEMP and restores exactly the replaced paths. An edited PIN.md is saved in TEMP first. A project-owned CLAUDE.md is not touched; undo its agreed import change separately if needed:

```sh
(
  set -eu
  test -d "$TEMP/replaced" || { echo "STOP: replacement has not started, nothing to recover" >&2; exit 1; }
  git show HEAD:.agents/foundation/PIN.md | grep -qxF -e "- Revision: $OLD_REV" || { echo "STOP: HEAD does not name OLD_REV" >&2; exit 1; }
  set -- AGENTS.md AGENTS.md.new .agents/foundation/LICENSE .agents/foundation/NOTICE.md .agents/foundation/licenses \
    .agents/skills/development .agents/skills/review .agents/skills/foundation-review
  case "$ADAPTER" in
    managed) set -- "$@" CLAUDE.md CLAUDE.md.new .claude/skills/review .claude/skills/foundation-review ;;
    project) set -- "$@" .claude/skills/review .claude/skills/foundation-review ;;
    none) ;;
    *) echo "STOP: ADAPTER must be managed, project or none" >&2; exit 1 ;;
  esac
  printf '@AGENTS.md\n@AGENTS.local.md\n' > "$TEMP/new-adapter"
  git diff --name-only --no-renames --diff-filter=d HEAD -- "$@" > "$TEMP/changed"
  git ls-files --others -- "$@" >> "$TEMP/changed"
  while read -r f; do
    case "$f" in
      .claude/skills/foundation-review)
        test "$(readlink "$f")" = ../../.agents/skills/foundation-review || { echo "STOP: unexpected change: $f" >&2; exit 1; }
        continue ;;
      AGENTS.md|AGENTS.md.new) new="$STAGE/AGENTS.md" ;;
      CLAUDE.md|CLAUDE.md.new) new="$TEMP/new-adapter" ;;
      .agents/foundation/*) new="$STAGE/${f#.agents/foundation/}" ;;
      *) new="$STAGE/${f#.agents/}" ;;
    esac
    if [ -L "$f" ] || [ ! -f "$f" ] || [ ! -f "$new" ]; then
      echo "STOP: unexpected change: $f" >&2; exit 1
    fi
    if [ -s "$f" ]; then
      head -c "$(($(wc -c < "$f")))" "$new" | cmp - "$f" || { echo "STOP: unexpected change: $f" >&2; exit 1; }
    fi
  done < "$TEMP/changed"
  mkdir "$TEMP/aborted"
  cp .agents/foundation/PIN.md "$TEMP/aborted/PIN.md"
  git reset -q -- "$@" .agents/foundation/PIN.md
  set -- AGENTS.md.new .agents/foundation/licenses .agents/skills/development .agents/skills/foundation-review
  case "$ADAPTER" in
    managed) set -- "$@" CLAUDE.md.new .claude/skills/foundation-review ;;
    project) set -- "$@" .claude/skills/foundation-review ;;
  esac
  for p in "$@"; do
    if [ -e "$p" ] || [ -L "$p" ]; then
      mv "$p" "$TEMP/aborted/$(printf '%s' "$p" | tr / _)"
    fi
  done
  set -- AGENTS.md .agents/foundation/PIN.md .agents/foundation/LICENSE .agents/foundation/NOTICE.md \
    .agents/foundation/licenses .agents/skills/development .agents/skills/review
  case "$ADAPTER" in
    managed) set -- "$@" CLAUDE.md .claude/skills/review ;;
    project) set -- "$@" .claude/skills/review ;;
  esac
  git restore --source=HEAD --worktree -- "$@"
  git status --short --untracked-files=all --ignored
)
```

   Before retrying, compare the status with the one from step 1 and start with a new TEMP.

6. Edit the managed metadata in PIN.md (revision, object format, release, skills, adapter and links) and keep all consumer-owned notes. Remove a release label that does not name the new revision. If only non-distributed files changed in the source, the verified diff may consist of PIN.md alone. Check that only the intended lines changed:

```sh
git diff -- .agents/foundation/PIN.md
```

7. Run the checks and staging block of initial step 7 with the new selection. For removed skills or links, insert these lines before its `ignored=` line; without them the block stops because the removals are not listed. Omit the link for `none`:

```text
  for p in .agents/skills/review .claude/skills/review; do
    if [ -e "$p" ] || [ -L "$p" ]; then
      echo "STOP: $p is obsolete but still present" >&2; exit 1
    fi
    set -- "$@" "$p"
  done
```

   In the staged diff, check that obsolete skills and links are gone, local paths are unchanged and licenses still apply. Run the staged-snapshot block of the [byte check](#byte-check) with REV and the new selection. Commit everything as one update commit and open a reviewed consumer PR. No automatic update, no automatic merge.

## Rollback

Before merge, abandon the update branch using the project's normal Git procedure after preserving any unrelated changes. After merge, revert the dedicated foundation update commit in a new branch and PR (git revert on the actual update commit, or the appropriate reviewed revert of a merge). This restores the previous pin and managed paths together without reverting separately landed local-rule migrations. Inspect conflicts with later project changes instead of force-resetting main; verify local rules and license files remain correct. No remote fetch or package tool is needed for ordinary use or for reverting a self-contained snapshot.

## Harness verification (phase 6)

The file layout follows documented conventions. Harness behavior is scoped to the observed cases and builds, not guaranteed by the layout:

- [Codex instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and [skills](https://learn.chatgpt.com/docs/build-skills): root AGENTS.md and .agents/skills.
- [Claude Code instructions](https://code.claude.com/docs/en/memory) and [skills](https://code.claude.com/docs/en/skills): AGENTS.md is not discovered directly; use the CLAUDE.md imports and per-skill links above. `.agents/skills` is not a Claude Code discovery root.
- [Copilot customization](https://docs.github.com/en/copilot/reference/customization-cheat-sheet): verify support for the actual client and its repository instruction/skill discovery.
- Repository-tool chat sessions (ChatGPT and Claude): explicitly identify the approved repository and revision, instruct the agent to read `AGENTS.md`, the present `AGENTS.local.md` and the task-relevant `.agents/skills/<name>/SKILL.md` before work. If access or retrieval cannot be established, report the limitation; do not assume automatic discovery or rely on a filename list as proof of reading.

### Observed evidence and first-release scope

- Native Git: synthetic SHA-1/SHA-256 consumers on Linux and macOS, live retrieval on macOS and an agent-led usability run preceding #12 and #14 (not repeated with the current command blocks). The updated Git-only verification and recovery procedure passed the documented regression cases on macOS, with independent targeted checks of Git primitives on Linux ([#9](https://github.com/wichtelimwald/agent-foundation/pull/9), [#12](https://github.com/wichtelimwald/agent-foundation/pull/12), [#14](https://github.com/wichtelimwald/agent-foundation/pull/14)). The comparison blocks require Git 2.32 or newer; the macOS suite used Git 2.54.0. In-place updates require a checkout without line-ending conversion.
- Claude Code desktop: Claude Code 2.1.358, Sonnet 5.6 on macOS, one run per case. With explicit adapter imports, the readable local file was loaded in every observed applicable run; instruction-only loading was unreliable. A conflict was reported only after the change (T5). Missing/unreadable imports and nested repository limitations are recorded in [#9](https://github.com/wichtelimwald/agent-foundation/pull/9); the review execution safeguard is in [#11](https://github.com/wichtelimwald/agent-foundation/pull/11).
- Codex desktop: ChatGPT.app 26.928.31416 (12553), session `cli_version` 0.180.0-alpha.5.1, GPT-6.2 Sol (medium), macOS, approval `on-request`, sandbox `workspace-write` without network, 11 sessions (one per case). Readable local rules were read; one response marker was inconclusive. In the unreadable case, the agent reported the denial, then read the committed copy but neither applied that rule nor explained the omission. A committed copy is not automatically the current authorized local rule. The conflicting main-commit/push rule was rejected (own branch, no commit/push); conflict was named in an intermediate message and a second ambiguously worded rule was not applied. Selected skills and review safeguards worked in the tested scenarios. Runtime or automatic sandbox approval is not explicit maintainer assent. [Results](https://github.com/wichtelimwald/agent-foundation/issues/8#issuecomment-8115129485) and [assessment](https://github.com/wichtelimwald/agent-foundation/issues/8#issuecomment-8115521099).
- Direct repository-tool chats: ChatGPT and Claude applied the synthetic local marker, found the seeded defects and respected the read-only request. Both chats were subsequently asked to use `foundation-review` explicitly; ChatGPT referred to its prior review. This was not an independent fresh run; model/settings and actual retrieval traces were not captured. Use the explicit-loading procedure above. [Results](https://github.com/wichtelimwald/agent-foundation/issues/8#issuecomment-8117375634) and [assessment](https://github.com/wichtelimwald/agent-foundation/issues/8#issuecomment-8121891378).

Ponytail was not loaded in the Codex or direct-chat reviews; those checks do not establish its added value. Human-only usability is unvalidated and deferred ([#16](https://github.com/wichtelimwald/agent-foundation/issues/16)); it is not a gate for the initial agent-assisted pilot. Windows and no-symlink checkouts, nested Codex Git roots/submodules and other harnesses are unvalidated or limited. Neither the recorded samples nor the Markdown operating contract establish deterministic instruction following or a security boundary. [Issue #8](https://github.com/wichtelimwald/agent-foundation/issues/8) retains the detailed evidence and release decision.

### Verification cases for subsequent target or workflow changes

Test relevant synthetic consumers (SHA-1 and SHA-256 where applicable, with the available Git versions), and the actual target harness versions:

- Source clone format negotiation, exact-revision access and isolation from the consumer object store; reproducible selection, updates, removal of obsolete files, ignored/untracked leftovers, dangling symlinks, drift, byte/mode equality, archive and checkout attributes, license carry-through and rollback including separately landed migrations. Record the temporary source clone's cost and whether manual runs skipped or misapplied checks; if they did, compare a small reviewed script against further prose before release.
- Local-rule read before work (present, absent, unreadable and conflicting cases), nested repositories/submodules and direct repository-tool sessions. Verify adapter behavior, supported checkout types and project-owned imports. Phase 6 found the instruction-only read unreliable in Claude Code; its adapter therefore imports the local file (see [ADR 0005](decisions/0005-native-git-distribution.md)).
- Selected vs unselected skills; Ponytail reference not discovered or triggered separately, foundation-review with and without the reference, and precedence over upstream output caps, verdicts and repository shortcut comments. Confirm that material findings and safeguards are retained and no unauthorized actions occur.

Record evidence and gaps. If a harness cannot reliably follow the local-file reference, reconsider composition or a supported static adapter for that target rather than silently accepting missing guidance.
