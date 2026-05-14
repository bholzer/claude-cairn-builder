# DECISIONS.md — authoring reference

`DECISIONS.md` is the durable cross-session log of choices that bind future
agents in the cairn-builder harness. Capture **choices, not actions** — a
choice has alternatives; an action is implementation.

This file is the single source of truth for the entry format, qualification
rules, and replacement rules. All cairn-builder agents (`initializer`,
`coder`, `stuck-resolver`) read it at orient time via
`${CLAUDE_PLUGIN_ROOT}/templates/decisions-authoring.md`. Do not duplicate
this content into agent prompts.

## Entry format

````markdown
## D-NNN — Short title (≤ 70 chars)
**Date:** YYYY-MM-DD
**Scope:** backend, db        <!-- comma-separated tags -->
**Replaces:** —               <!-- or "D-MMM" if this entry overturns a prior one -->

**Decision.** One or two sentences stating the choice.

**Why.** Concrete rationale — spec requirement, measured constraint,
discovered limitation. Not preference. If `Replaces:` names a prior ID,
this section MUST cite what about the prior decision no longer holds
(error message, spec diff, measured failure).

**Implications.**
- Bullets describing what future agents must (or must not) do.
````

## ID numbering — use this exact one-liner

```bash
n=$(grep -c '^## D-' DECISIONS.md 2>/dev/null || echo 0); printf 'D-%03d\n' $((n + 1))
```

The count includes replaced-stub entries (see below) — IDs are never
recycled. This keeps git-log references like "fix per D-019" stable
even after that decision is replaced.

## What qualifies

An entry is warranted when a future agent — given only the spec and the
code — could reasonably make the *opposite* choice:

- Library / tooling picks with viable alternatives
- Cross-cutting patterns (return shapes, error handling, file layout)
- Spec ambiguities you resolved one way
- Environmental constraints you discovered
- Non-choices ("no caching in v1") that prevent future "helpful" additions

## What does NOT qualify

- Anything visible by reading the code
- Anything already dictated by `app_spec.xml`
- Per-feature implementation steps (those belong in `git log`)
- Style / naming preferences without a cross-cutting impact

## Replacing a prior decision

Override only when the prior decision is **empirically broken**,
**invalidated by a spec change**, or **contradicted by a constraint
discovered later**. The `Why.` of the replacing entry MUST cite the
concrete trigger — error message, spec diff, measured failure. Stylistic
disagreement ("I'd have picked X") is never grounds.

Replacement is **destructive on purpose**: the old entry's body is
removed, not just status-flagged. The reason is that grep-scans of
headings will surface old titles ("D-019 — Use Drizzle ORM"), and a
fresh-context agent reading the body could absorb the obsolete
`Implications.` bullets and act on stale rules before noticing any small
status-line flag. The stub eliminates that failure mode entirely.

### When replacing, do exactly this:

**1. Add the new entry** with the next monotonic ID. Its `Replaces:`
field names the prior ID. Its `Why.` cites the concrete trigger.

**2. Stub out the prior entry.** Replace its entire body — heading
included — with this exact form:

````markdown
## D-MMM — REPLACED BY D-NNN
**Replaced:** YYYY-MM-DD
**Replaced by:** D-NNN

Body removed. See D-NNN for the active rule.
````

The original ID (`D-MMM`) is preserved in the heading, but the title is
overwritten to `REPLACED BY D-NNN`. This is the most visible signal
possible at grep-scan time. The prior entry's `Decision.`, `Why.`, and
`Implications.` sections are gone — do not leave them, do not paraphrase
them. The reason they existed is now contained in the new entry's
`Why.` (which cites what about D-MMM no longer holds).

**3. Both entries remain in the file forever.** The stub is a fossil —
its only job is to redirect anyone who lands on D-MMM (via git log,
older commit messages, or chained `Replaces:` references). Never delete
a stub.

### Replacement chains

If D-031 itself later gets replaced by D-049, D-031's body is stubbed
the same way ("REPLACED BY D-049"). The chain D-019 → D-031 → D-049 is
reconstructible by following the `Replaced by:` lines forward, or by
grepping for `Replaces:` lines backward. Each step is explicit.

### What is NOT a replacement

If a new decision narrows the scope of an old one, extends it, or
operates in a parallel domain — but the old rule is still in force for
its original scope — that is **not** a replacement. Just write a new
entry as normal. Its body can mention the relationship in prose. The
`Replaces:` field is reserved for full overturning.

## Read efficiency

At orient time, scan headings only:

```bash
grep '^## D-' DECISIONS.md 2>/dev/null
```

Headings that begin "D-NNN — REPLACED BY" are stubs — skip them.
Headings with normal titles are active rules. To read the body of an
active rule:

```bash
grep -A 20 '^## D-042' DECISIONS.md
```

## Who writes when

- **`initializer`**: seeds the file at scaffolding time with foundational
  choices (5–15 entries). Tech-stack picks, file layout, test runner,
  spec ambiguities resolved one way, explicit non-choices. No
  replacements at init time.
- **`coder`**: adds an entry when implementing a feature surfaces a
  non-obvious cross-cutting choice. Most sessions add zero; some add one.
  Do not manufacture entries — the test is "would a future agent
  reasonably make the opposite choice without this?". Replacements by a
  coder are unusual but allowed when a feature implementation reveals a
  prior decision is empirically broken.
- **`stuck-resolver`**: most common author of replacements (your
  diagnoses often reveal that a prior choice is broken). Also adds new
  entries for environmental constraints discovered during resolution.
- **`spec-updater`** (skill, not agent): doesn't normally write here;
  spec changes go in `app_spec.xml`. Exception: when a spec change
  invalidates a prior decision, add the replacement entry (and stub the
  prior) as part of the same commit.
- **orchestrator**: never reads, never writes. Stays dumb.
