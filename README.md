# cairn-builder

A Claude Code plugin for **unattended, long-horizon app builds**. The operator writes a spec, runs one slash command, and walks away. A small orchestrator dispatches fresh-context subagents one feature at a time, for hours or days, until every feature in `feature_list.json` is verified passing.

A cairn is a pile of stones left to mark a trail for whoever comes next. That is the design metaphor: each session leaves durable markers — passing tests, commit messages, decisions — so the *next* fresh-context agent can pick up the trail without ever having seen the prior session's reasoning.

## Lineage and inspiration

This project is a direct descendant of Anthropic's **[autonomous-coding quickstart](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding)** — the original two-agent reference harness (Python + Claude Agent SDK) that demonstrated long-running autonomous coding via an initializer-then-coder loop driven by a 200-entry `feature_list.json`. That quickstart is the thing that drove direction here. The core ideas survive intact:

- **One source of truth** — a 200+ entry `feature_list.json` of end-to-end tests.
- **Hard invariant** — features only ever flip `passes: false → true`. They are never edited, reordered, or removed.
- **Fresh context every session** — each coding pass starts blank and re-orients from the spec, the feature list, the git log, and a small hand-off note.
- **Two starting roles** — an `initializer` that runs once to scaffold, then a `coder` that runs many times.
- **Verification before new work** — every coding session re-checks already-passing features before implementing new ones.

cairn-builder keeps all of that and pushes further on three axes:

1. **Plugin-native, no Python harness.** The orchestrator is itself a Claude Code prompt (`commands/build-app.md`), not an external script. There is no `agent.py`, no Agent SDK loop, no `requirements.txt`. Install the plugin, run `/build-app`, and the operator's Claude Code session *is* the orchestrator.
2. **Context discipline as the load-bearing idea.** A single Claude context cannot productively code for 18+ hours — it bloats and drifts. cairn-builder formalizes that with a strict orchestrator/subagent split: the orchestrator routes (~60–100 tokens per iteration), and all reading, coding, and verification happens in disposable subagent contexts. A 200-feature build fits in ~25K orchestrator tokens over the whole run.
3. **Durable state across sessions.** The original quickstart used `claude-progress.txt` as a single rolling log. cairn-builder splits that into `DECISIONS.md` (durable architectural choices with replacement semantics) and `last-session.md` (a bounded, overwrite-only hand-off note). `claude-progress.txt` is deprecated here.

## Architecture

The whole design is a **context-discipline pattern**, not a code framework.

```
                      operator
                          |
                  /spec-author skill          (Socratic Q&A -> app_spec.xml)
                          |
                  /build-app command          <-- the orchestrator (YOU)
                          |
        +----------------+-----------------+
        |                |                 |
   initializer        coder            stuck-resolver
    (runs once)    (runs many)       (3-strike escalation)
        |                |                 |
        +----------------+-----------------+
                          |
                feature_list.json
                DECISIONS.md
                last-session.md
                git log
```

### The orchestrator/subagent split

| Role | File | Lifetime | What it does |
|---|---|---|---|
| Orchestrator | `commands/build-app.md` | Persists across whole run | Routes only. Inspects state via `jq` / `grep`. Dispatches exactly one subagent per iteration. Never reads app source, the spec, the feature list, or any project doc. |
| Initializer | `agents/initializer.md` | Runs once | Reads `app_spec.xml`, writes `feature_list.json` (≥200 entries), `init.sh`, `README.md`, seeds `DECISIONS.md`, makes the initial commit. |
| Coder | `agents/coder.md` | Fresh context, runs many times | Picks the next failing feature, implements it, verifies through the UI, flips `passes:true`, commits. |
| Stuck-resolver | `agents/stuck-resolver.md` | Fresh context, escalation | Triggered when the same feature hits the 3-strike `.stuck` counter. Either gets it working or marks `blocked:true`. |
| Spec author | `skills/spec-author/SKILL.md` | Operator-facing | Walks the operator through writing `app_spec.xml` section by section. Run **before** `/build-app`. |
| Spec updater | `skills/spec-updater/SKILL.md` | Operator-facing | Amends `app_spec.xml` mid-run for scope changes. Appends to `feature_list.json` without editing existing entries. |

### The protocol-line contract

Subagents end their final message with **exactly one line**, on a line by itself, matching one of:

```
INIT_OK | INIT_FAIL:<reason>
FEATURE_PASSED:<n> | STUCK:<n>:<reason> | NOTHING_TO_DO
RESOLVED:<n> | BLOCKED:<n>:<reason>
ERROR:<reason>
```

The orchestrator parses only that last line. Everything else the subagent emits is discarded as context pollution. This is what keeps the orchestrator's per-turn growth bounded.

### State files

These files live in the **operator's target project** (not in this plugin repo):

| File | Owner | Mutation rule |
|---|---|---|
| `app_spec.xml` | operator (via spec skills) | Edited only via `/spec-author` (create) or `/spec-updater` (amend). |
| `feature_list.json` | subagents | **Append-only at the entry level.** Only `passes` (false→true) and `blocked` (added by stuck-resolver) ever change. Description, steps, category, order are immutable. |
| `DECISIONS.md` | subagents | Append-mostly. Existing entries' bodies are replaced *only* via the destructive **replacement** procedure (heading becomes `REPLACED BY D-NNN`, body becomes a redirect stub). IDs are never recycled. See `templates/decisions-authoring.md`. |
| `last-session.md` | subagents | **Overwrite, never append.** Bounded to ~30 lines. Hand-off only — no diary. See `templates/last-session-template.md`. |
| `.stuck` | orchestrator | Newline-separated indices. 3+ lines for an index triggers `stuck-resolver`. |
| `.ABORT` | operator | Sentinel. Presence halts the loop at the next stop-check. |

## Install

cairn-builder is a Claude Code plugin (`.claude-plugin/plugin.json` declares `cairn-builder`). Install it into your Claude Code config the same way as any other plugin, then it surfaces a slash command (`/build-app`) and two skills (`spec-author`, `spec-updater`) inside any Claude Code session.

There is no application code in this repo, no build, no lint, no test pipeline — the "product" is the prompt files in `commands/`, `agents/`, `skills/`, and `templates/`. Edits to those files ship behavior changes to anyone with the plugin installed.

## Use

From the operator's target project directory:

```
# 1. Author the spec (Socratic Q&A, writes app_spec.xml)
/spec-author

# 2. Start the autonomous run
/build-app
```

`/build-app` is the orchestrator loop. It runs in the operator's primary session and stays running for as long as the build takes (hours to days). The operator can speak to it at any time — it bounds responses to ≤3 sentences and resumes the loop:

| Operator says | Orchestrator does |
|---|---|
| "How many features remain?" | One `jq`, reports the number, resumes. |
| "Pause" / "stop" | `touch .ABORT`, exits cleanly on next stop-check. |
| "Resume" | `rm -f .ABORT`, resumes on next turn. |
| "Show me feature 42" | `jq '.[42]'`, pastes the entry, resumes. |
| "Add dark mode" / "drop feature X" | Tells the operator to run `/spec-updater`. The orchestrator never edits the spec or the feature list itself. |

Mid-run scope changes use `/spec-updater`. The skill preserves the append-only feature-list invariant by appending new entries rather than rewriting.

## The discipline rules

These are documented inside `commands/build-app.md` and `CLAUDE.md`. The short version:

1. **The orchestrator never `Read`s** app source, `app_spec.xml`, `feature_list.json`, `DECISIONS.md`, `last-session.md`, or `init.sh`. State inspection is `jq` / `grep` only.
2. **Each subagent invocation is one shot.** No follow-up conversation — `ERROR` means dispatch a fresh agent next turn.
3. **Invocation prompts are ≤2 sentences.** The real instructions live in the subagent's system prompt.
4. **Trust agent outcomes.** Do not pre-verify a `FEATURE_PASSED:n` claim — the next iteration's `jq` is the verification.
5. **Subagents never output anything after their protocol line.** The contract assumes that line is terminal.
6. **`feature_list.json` is append-only at the entry level.** No edit to any prompt file may instruct a subagent to delete, reorder, or modify existing entries' description/steps/category/order.
7. **`last-session.md` is overwritten, never appended.** This is what keeps per-iteration coder/resolver context bounded over a multi-day run.
8. **`DECISIONS.md` is append-mostly; replacement is destructive on purpose.** Stale `Implications.` bullets cause more harm than a missing audit trail — replacement stubs the old body out so a grep-scanning agent can't act on it.

## Per-turn context budget

A healthy orchestrator turn:

- 2–4 Bash one-liners (~20 tokens each)
- 1 Agent dispatch (~15–30 tokens for the protocol-line return)
- **Total: ~60–100 tokens of context growth per iteration**

For a 200-feature project with ~50 retries and stuck-resolutions, that's roughly 25K tokens over the whole run — comfortably inside a single 200K context, no compaction needed.

## Repository layout

```
cairn-builder/
├── .claude-plugin/
│   └── plugin.json                          # declares the plugin
├── commands/
│   └── build-app.md                         # the orchestrator loop
├── agents/
│   ├── initializer.md                       # runs once
│   ├── coder.md                             # runs many times
│   └── stuck-resolver.md                    # 3-strike escalation
├── skills/
│   ├── spec-author/SKILL.md                 # write app_spec.xml
│   └── spec-updater/SKILL.md                # amend app_spec.xml mid-run
├── templates/
│   ├── spec-template.xml                    # scaffold for app_spec.xml
│   ├── decisions-authoring.md               # DECISIONS.md schema + replacement rules
│   └── last-session-template.md             # last-session.md format
├── settings.json
├── CLAUDE.md                                # design rationale + invariants
└── README.md
```

Shared instructions live in `templates/` and are referenced from agent prompts via `${CLAUDE_PLUGIN_ROOT}/templates/<file>`. Claude Code substitutes that variable to a literal absolute path before the prompt reaches the model, so the agent's bash subprocess just `cat`s a concrete path. This is the established pattern for adding new shared content without duplicating across three agent files.

## What this is not

- **Not a code framework.** There is no Python harness, no SDK loop, no executable. It is a set of prompt files shipped as a Claude Code plugin.
- **Not a replacement for code review.** The orchestrator trusts subagent outcomes by design. A passing `feature_list.json` means the subagents claim every feature works; humans still need to review what was built.
- **Not appropriate for short tasks.** The context-discipline overhead only earns its keep when you intend to run unattended for many hours. For a one-shot feature, just have a conversation.

## Known gaps

- **Puppeteer MCP server is not yet configured by the plugin.** The `coder` agent's verification path documents `puppeteer_*` tools but falls back to: Playwright CLI → `curl` + node DOM inspection → `STUCK:<n>:no browser tooling available`. Configuring the Puppeteer MCP server is the recommended fix; the fallback ladder is documented in `agents/coder.md`.

## Credits

The two-agent pattern, the `feature_list.json` source-of-truth design, the false→true-only invariant, the "fresh context every session" model, and a significant amount of the literal prompt wording inside `agents/initializer.md` and `agents/coder.md` come from Anthropic's [autonomous-coding quickstart](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding). cairn-builder is what that pattern looks like when you re-host it as a Claude Code plugin, formalize the context-discipline rules, add an escalation path, and split rolling progress notes into durable decisions and bounded hand-offs.
