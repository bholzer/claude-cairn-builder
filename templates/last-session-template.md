# last-session.md — format and rules

`last-session.md` is the transient hand-off file between cairn-builder
sessions. The next agent's orient step reads it as its only source of
"what was happening when the last session ended" — so it must stay small
and high-signal.

## Rules

- **Overwrite, never append.** Each session rewrites the entire file from
  scratch with the `Write` tool. The previous session's note is gone —
  that is the point. Unbounded growth is what we are eliminating.
- **≤ 30 lines.** This is a hand-off, not a journal. If you'd write more,
  ask whether it belongs in `DECISIONS.md` (durable choices) or `git log`
  (per-feature narrative). It probably does.
- **Empty sections are information.** Writing "(none)" under *Sticky
  pointers* tells the next agent "nothing weird is happening" — that's
  useful. Better than padding.
- **Write in the imperative or past tense, addressing the next agent.**
  ("Implemented feature 47", "Next failing feature is 48", "Skip the
  npm cache rebuild — already done this session.")

## Template

Fill in the placeholders, then `Write` the result to `./last-session.md`
in the operator's project root. Do not include this rules file's content.

````markdown
# Last session — <agent type>, <YYYY-MM-DD>

## What I did
<1–3 sentences. Most sessions: one sentence.
Examples:
- "Implemented and verified feature 47 (streaming response renderer)."
- "Resolved stuck feature 42 — switched ORM; D-019 replaced by D-031."
- "Marked feature 88 BLOCKED — requires external API key not in scope.">

## Where to start next
<1–2 sentences. Default: "Next failing feature is N. Standard STEP 1 orient."
Use specifics only when the next agent should NOT just pick the next failing
feature:
- "Feature 51 is half-done in commit abc123 — finish the chunk parser
  before picking up new work."
- "After D-019 was replaced by D-031, the auth middleware needs to be
  retrofitted across all routes — that should be the next agent's
  priority over new features.">

## Sticky pointers
<Bullets — things the next agent would otherwise rediscover painfully.
Examples:
- Dev server already running on port 5173 (PID 12345).
- Puppeteer click on `.modal-close` is flaky; use `waitForSelector` first.
- The browser tests need `--no-sandbox` in this container.
- npm install takes ~90s on this host — don't kill it early.

If nothing applies: write "(none)" on its own line. Don't pad.>
````

## What does NOT belong here

- **Architectural decisions or replacements.** Write a `DECISIONS.md`
  entry instead. The next agent's `grep '^## D-'` scan will pick it up.
- **Per-feature work narrative.** That's the commit message. "I changed
  the renderer's prop signature from X to Y because Z" goes in the diff
  and commit body.
- **Current pass count or feature lists.** Both are derivable:
  - `jq '[.[] | select(.passes==true)] | length' feature_list.json`
  - `jq '[.[] | select(.passes==false and (.blocked//false)==false)] | length' feature_list.json`
- **Diary entries from prior sessions.** By design, you overwrote them.
  If something was important enough to carry forward, it belonged in
  `DECISIONS.md` or a commit message — not in a chained narrative.
- **A summary of `app_spec.xml`.** The next agent reads the spec directly
  at orient time.
