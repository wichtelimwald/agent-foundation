# Model-specific prompting

Reviewed 2027-01-02 against the linked vendor sources. Bullets are vendor guidance reworded for task prompts; **(inference)** marks our own conclusion. Nothing here has been measured by this project, and no variant is claimed to perform better.

## Apply

1. Write the common core first: outcome, observable finish line, decisions the agent must not make, permissions and stopping conditions.
2. Resolve model, version and harness from the available context. Set effort before adding text; levels are not comparable across versions.
3. From the matching section, take only the bullets that fit this task. Remove first, then add. Zero to three changed lines is normal. Phrase them for the task instead of pasting them.
4. Keep permissions, success criteria and stopping conditions identical across models. No bullet here grants permission or overrides the operating contract.

Reuse these entries for the listed versions without new research. Consult the primary source only if the version is missing or unknown, or there is a concrete sign that an entry is outdated. If that is not possible, use the common core alone and say so; do not transfer another version's bullets by guesswork.

## Claude

All versions below, in Claude Code ([best practices, 2026-12-16](https://claude.dev/blog/rethinking-claude-code-best-practices/), [effort defaults](https://code.claude.com/docs/en/model-config#adjust-effort-level)):

- Remove "think hard", "be thorough", step lists for work the model can plan, and capitalized emphasis, which newer models apply too widely. Keep a real rule as a plain sentence with its reason. The source names models such as Opus 5.5; for Opus 5 this is an inference.
- Vendor samples are mostly system-prompt text for API applications. Claude Code builds its own prompts, so add only the task-specific line (stated for Opus 5.6; inference for the others).
- Ultracode starts multi-agent workflows; use it only within an agreed delegation scope.

### Opus 5.6

Effort: `medium` (default); `low` for work that is quick to check. Retest a level carried over from 5.5. Sources: [Claude Code article](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), [guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6).

- **Add** for routine changes with a slow test suite: test what changed, run the full suite once at the end, do not repeat passing tests. It checks more than 5.5. Omit this for migrations, risky changes and bugs that are hard to reproduce.
- **Add** when scope matters: list other work noticed, but leave it alone.
- **Add** for large open problems: a score, failing test or target it can check itself against. Leave the method open.
- **Add** for written work that serves as the full record: points must not be dropped for brevity. It writes more tersely than 5.5; expect longer output.
- **Avoid** the vendor's text for fewer check-ins. In vendor testing it also made the model follow some system and tool instructions less.

### Opus 5.5

Effort: `medium` (default), at least matching Opus 5 at `high` in vendor coding tests; do not carry the Opus 5 level over. Opus 5 prompts otherwise carry over. Source: [guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5).

- **Remove** requests to think carefully or to write out reasoning; the latter can be refused. Lower the effort to reduce thinking.
- **Add** for long unattended runs: do not end with a progress report or an announced next step while a criterion is open and nothing blocks it. Also name the stops you do want.
- **Add** for loosely specified work across several sources: inspect the relevant ones before acting.

### Opus 5

Effort: `high` (default); `medium` and `low` are worth trying. Source: [guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5).

- **Remove** "double-check", a final verification step, or a subagent that verifies. It checks unprompted, and these cause over-verification. Keep the test command that defines "done" (inference).
- **Add** for narrow tasks: deliver at the requested scope; mention a better approach briefly instead of switching to it.
- **Add** a length expectation for reports and documents; its output runs long, and lower effort does not reliably shorten it.
- **Avoid** "only serious findings" in review prompts; it may under-report. Ask for all findings with severity and filter afterwards.

### Sonnet 5.6

Effort: `medium` (default); `low` costs less but checks less. Source: [guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6).

- **Add** when unrequested edits would hurt: make the smallest change that fully solves the task and suggest the rest. Vendor testing found less effect on coding, and wanted small fixes may be skipped.
- **Add** for reports: name every change, assumption, failure and anything unread or untested. It can omit these.
- **Avoid** "finish everything and choose the sensible option" when a material decision is open. It asks less, but guesses more.
- **Add** for research: stop once each part has a good source. It can search too long.
- **Remove** old formatting rules you no longer need; it follows them very closely.

### Sonnet 5.5

Effort: `medium` in Claude Code, `high` on the API (defaults). Source: [guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5).

- **Add** at `low` or `medium` for multi-part work: carry all criteria through before stopping. It may check in early; try higher effort first.
- **Add** when the diff must stay small: no extra tests, files, docs or refactors beyond the task. It adds these at every level, more at higher ones.
- **Add** at `low`: run a check that exercises the change before reporting it done; a syntax check does not count.
- **Avoid** "think less"; it is unreliable. Lower the effort instead. Avoid `xhigh` and `max` for routine work, where it may start its own review rounds.

## GPT in Codex

All versions below ([prompting](https://learn.chatgpt.com/docs/prompting), [models and effort](https://learn.chatgpt.com/docs/models)):

- Name the behavior, the relevant code or reproduction, the constraints and how to verify the change.
- Ultra delegates to subagents on its own, and vendor samples may suggest subagents or autonomous draft PRs. Use either only within agreed delegation and publishing permissions.

### GPT-6.3 Astra

Effort: `low` for a quick first pass, higher for planning, analysis or checking. The vendor suggests it for bugs across services and GPT-6.2 Sol for everyday coding. Source: [guide](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra.md).

- **Remove** broad formatting, coding-style and frontend instructions, one at a time. Keep required conventions and output formats.
- **Add** for unattended work: how to verify the result, and that the approach is open.
- **Add** when parts may be blocked: finish the rest and say what is missing and why.
- **Add** when a substitute would be unacceptable: ask before delivering a different result.
- **Add** for text others will read: audience and purpose.

### GPT-6.2 Sol and GPT-6.2 Astra

Effort: for Sol, start with the client's default. `medium` suits a quick survey, `high` tracing a cause across systems, `xhigh` interacting causes. Sources: [Codex guide](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra), [API guide](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.2-astra.md); both cover the two models, though the API headings name Astra.

- **Remove** "be concise"; it already is by default.
- **Add** what the reviewer will look for, what counts as finished and where to be exhaustive.
- **Add** which decisions need the user, and that reversible details can be assumed and stated. When intent is unclear it may propose a next step and wait.
- **Add** for code: what to reuse, how narrow the change is and when new tests are wanted.
- **Add** after long work: a final answer that stands alone, without shorthand from the process.

### GPT-6 Astra and GPT-6.1 Sol

Effort: `low` for GPT-6 Astra in Codex. For 6.1 Sol, keep the current level as the baseline. Source: [guide](https://developers.openai.com/api/docs/guides/latest-model/gpt-6-astra.md). The behavior was observed on GPT-6 Astra; for 6.1 Sol it is only a starting point.

- **Add** that routine details need no question. It asks more often than earlier models.
- **Add** for small changes: once the required tests pass, test further only after a new change, failure or open concern.
- **Add** the wanted answer style, for example short paragraphs. It tends towards detailed, formatted answers. Drop this line first when moving to 6.2 (inference).
- **Remove** conflicts between prompt, skills and `AGENTS.md`; unclear guidance can make it pause early.

### GPT-5.6 Sol

Mainly relevant to API use; Codex removed it from the picker for most users on 2026-12-02. Effort: keep the current level as the baseline and also try one lower. Source: [guide](https://developers.openai.com/api/docs/guides/prompt-guidance-gpt-5p6.md).

- **Remove** repeated rules, style instructions and examples that change nothing. Reconsider "be concise"; it is terser than 5.5.
- **Add** once, in one place: what may be done without asking and what needs confirmation. Repeated "ask first" causes needless approval stops.
- **Add** the relevant validation commands, and what to report if they cannot run.
