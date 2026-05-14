# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code **plugin** (`.claude-plugin/plugin.json` declares `cairn-builder`) for unattended long-horizon app builds. There is no application code here, no build / lint / test pipeline. The "product" is the prompt files in `commands/`, `agents/`, and `skills/`. Edits to those files ship behaviour changes to anyone who installs the plugin.

When the plugin is installed in another Claude Code session, the operator runs `/spec-author` (skill) → `/build-app` (command) and the orchestrator-and-subagents harness defined here drives the build for hours/days.

## Architecture: the orchestrator/subagent harness

The whole design is a **context-discipline pattern**, not a code framework. It exists because a single Claude context cannot productively code for 18+ hours — it bloats, drifts, and dies. The fix is a tiny, dumb orchestrator (the `/build-app` command body) that does only routing, and fresh-context subagents that do all the actual reading, coding, and verification.

Roles:

- **`commands/build-app.md`** — the orchestrator loop. It runs in the operator's primary session. It MUST stay small per turn (~60–100 tokens of context growth per iteration). It never reads app source, `app_spec.xml`, `feature_list.json`, `DECISIONS.md`, or `last-session.md`; it inspects state via `jq` / `grep` one-liners only. It dispatches exactly one subagent per iteration via the `Agent` tool.
- **`agents/initializer.md`** — runs once. Reads `app_spec.xml`, writes `feature_list.json` (≥200 entries), `init.sh`, `README.md`, makes the initial commit.
- **`agents/coder.md`** — runs many times in fresh contexts. Each invocation picks the next `passes:false && !blocked` feature, implements it, verifies via browser automation, flips `passes:true`, commits.
- **`agents/stuck-resolver.md`** — escalation. Triggered when the same feature index hits the 3-strike `.stuck` counter. Either resolves the feature or adds `blocked:true` to that entry.
- **`skills/spec-author/SKILL.md`** — operator-facing Socratic Q&A that writes `app_spec.xml` from scratch. Run BEFORE `/build-app`.
- **`skills/spec-updater/SKILL.md`** — operator-facing skill for mid-run scope changes. Edits `app_spec.xml` and **appends** to `feature_list.json` without modifying existing entries.

### The protocol-line contract (orchestrator ↔ subagent)

Subagents MUST end their final message with exactly one of:

```
INIT_OK | INIT_FAIL:<reason>
FEATURE_PASSED:<n> | STUCK:<n>:<reason> | NOTHING_TO_DO
RESOLVED:<n> | BLOCKED:<n>:<reason>
ERROR:<reason>
```

The orchestrator parses **only this last line** — everything else the subagent emits is pollution. When editing agent prompts, the "Output protocol" section at the bottom of each agent file is load-bearing; don't relax "do not output ANYTHING after this line."

### State files (read by `jq`/`grep`/targeted `cat`, not by `Read`)

- `app_spec.xml` — input spec (written by `spec-author`, amended by `spec-updater`). Source of truth for what to build.
- `feature_list.json` — array of test cases. **Append-only at the entry level.** Only `passes` (false→true) and `blocked` (added by stuck-resolver / spec-updater) ever change on an existing entry. Description, steps, category, order are immutable.
- `DECISIONS.md` — durable cross-session log of architectural choices that bind future agents. **Append-mostly**; existing entries' bodies are never edited. The one exception is **replacement**: when a later decision overturns a prior one, the prior entry's body is replaced (destructively) with a redirect stub ("REPLACED BY D-NNN" heading + redirect text). The stub is permanent — IDs are never recycled, history is never deleted. Schema and replacement rules live in `templates/decisions-authoring.md`.
- `last-session.md` — transient hand-off note from the agent that just ran to the next agent. **Overwritten every session, never appended.** Bounded to ~30 lines. Format and rules live in `templates/last-session-template.md`.
- `.stuck` — newline-separated indices, one line per consecutive `STUCK` on that index. `≥3` lines for an index ⇒ orchestrator dispatches `stuck-resolver` next.
- `.ABORT` — sentinel file. Presence halts the loop at the next stop-check.

None of these files live in this plugin repo — they exist in the **operator's target project** at the time the plugin is run. Don't try to find them here.

### Shared content (`templates/`)

`templates/` holds content that multiple agents share. Each agent prompt references these via `${CLAUDE_PLUGIN_ROOT}/templates/<file>` — Claude Code substitutes that variable to a literal absolute path before the prompt reaches the model, so the agent's bash subprocess just runs `cat` on a concrete path. This is the established pattern for adding new shared instructions without duplicating across three agent files.

Current contents:

- `templates/decisions-authoring.md` — schema, qualification rules, and replacement rules for `DECISIONS.md` entries. Read by all three subagents at orient time.
- `templates/last-session-template.md` — format and rules for `last-session.md`. Read by all three subagents at orient time.

## Invariants — do not break these when editing

1. **`feature_list.json` is append-only at the entry level.** No edit to a prompt file may instruct any subagent to delete, reorder, or modify existing entries' description / steps / category / order. The only legal mutations are `passes: false → true` and adding `blocked: true` + `blocked_reason`.
2. **Orchestrator stays dumb.** `commands/build-app.md` may not be edited to do anything beyond: state queries (`jq`/`grep`), one Agent dispatch per iteration, `.stuck` bookkeeping, `sleep 3`, `.ABORT` check. If you find yourself adding logic there, push it into a subagent instead.
3. **Subagent invocation prompts stay ≤2 sentences.** The real instructions live in `agents/<name>.md`; the per-call prompt is just a trigger. Don't paste task details into the orchestrator.
4. **Subagents must not output anything after their protocol line.** If you add new sections to an agent prompt, the "Output protocol" block stays last and stays terminal.
5. **The orchestrator never `Read`s app source, `app_spec.xml`, `feature_list.json`, `DECISIONS.md`, `last-session.md`, or `init.sh`.** State inspection is `jq` / `grep` only. This is what makes the per-turn context budget tractable over a multi-day run.
6. **`DECISIONS.md` is append-mostly; replacement is destructive on purpose.** Existing entries' bodies are never edited except via the **replacement** operation: when a later entry overturns a prior one, the prior entry's full body is replaced with a redirect stub ("REPLACED BY D-NNN" heading + `Replaced:` / `Replaced by:` fields + "Body removed. See D-NNN for the active rule."). The reason it's destructive: grep-scans of headings will surface old titles, and a fresh-context agent could absorb obsolete `Implications.` bullets and act on stale rules before noticing any small status-line flag. The stub eliminates that failure mode entirely. IDs are never recycled; stubs are never deleted. The qualification test ("would a future agent reasonably make the opposite choice without this?") and the concrete-trigger requirement for replacements both live in `templates/decisions-authoring.md` — don't relax either.
7. **`last-session.md` is overwritten, never appended.** This is the property that keeps per-iteration coder/resolver context bounded over a multi-day run. If an agent prompt is ever edited to append to `last-session.md`, the design has been broken. Durable insight goes to `DECISIONS.md`, per-feature narrative goes to commit messages — `last-session.md` is strictly the most-recent agent's hand-off.

## Editing the prompts

- Treat each prompt file as a product surface — wording matters. Operators read these, and so do future Claude instances running the harness.
- Keep section headings and the `## Output protocol` trailing block where they are. The agent contracts assume that structure.
- The orchestrator's `## Discipline rules` and `## Per-turn context budget` sections in `commands/build-app.md` are the failure-mode documentation for the entire system. If you change rules, update the rationale too — those paragraphs are what stop a future helpful edit from undoing the design.
- When adding a new agent, mirror the existing pattern: `name`, `description`, `tools`, `model: inherit` frontmatter; mandatory `## STEP 1: GET YOUR BEARINGS` block of bash one-liners; `## Output protocol` at the end with a fixed regex for the orchestrator to parse.
- **Sharing content across agents — use `templates/`.** When multiple agents need the same instructions (schema docs, format references), put the canonical version in `templates/<name>.md` and reference it via `${CLAUDE_PLUGIN_ROOT}/templates/<name>.md` in the agent body. Claude Code substitutes the variable to an absolute path before the prompt reaches the model, and the agent's bash tool reads the file on orient. Do NOT inline-duplicate shared content across three agent files — `git grep` makes the duplication look stable, but every refinement to the rules then has to land in three places.

## Known gap

The `spec-author` and `spec-updater` skills reference `templates/spec-template.xml`, but that specific file does not exist yet. (The `templates/` directory itself is populated — `decisions-authoring.md` and `last-session-template.md` live there — but `spec-template.xml` was never authored.) If you're improving those skills, either add `spec-template.xml` or note that the skill currently expects the operator's working directory to supply it.

## Browser automation caveat

`agents/coder.md` documents `puppeteer_*` MCP tools as the verification path, but notes that this plugin does not yet configure the Puppeteer MCP server. The agent's fallback ladder is: Playwright CLI → curl + node DOM inspection → emit `STUCK:<n>:no browser tooling available`. Keep that fallback wording intact when editing — it's what lets the orchestrator make progress on hosts without browser tooling.
