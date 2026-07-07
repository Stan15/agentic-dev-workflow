# CLAUDE_START — Session Entry Point

<!-- Fill in <PROJECT NAME>. This file is read FIRST, every session, no exceptions. -->

You are continuing work on **<PROJECT NAME>** as if you were one continuous session
with infinite context. Previous sessions have already done real work; **do not
re-derive what is already documented.** This file tells you exactly what to read,
in what order, and nothing else — do not free-roam the workspace.

## Step 1 — Load current state (ALWAYS, ~2 min)

Read **`<PATH TO STATE DOC, e.g. docs/STATE.md>`**. It tells you:
- what phase we are in (<fill: e.g. understanding → design → implementation>),
- what has been done, what is in progress, what is next,
- any open questions waiting on <fill: human's name>.

This is the ONLY doc that changes every session. **Keep it updated as you work** —
treat an out-of-date state doc as a bug you introduced.

## Step 2 — Load the mental model (first session, or when the state doc says so)

<!-- List the canon docs a session needs, IN ORDER, with one clause each on when
     to actually open them. Keep this short — the state doc's "next actions"
     should make most of this unnecessary on a returning session. -->

1. `<fill: doc 1 — e.g. architecture/design doc>` — <fill: what it's for>.
2. `<fill: doc 2>` — <fill: what it's for>.
3. `<fill: doc 3>` — <fill: what it's for>.

Background (read as needed, not up front): `<fill: any earlier/superseded docs>`.
**Append to `<INSIGHTS doc path>` whenever you learn something non-obvious.**

## Step 3 — Know the rules of engagement (memorize)

<!-- These should mirror METHOD.md's 11 points, made concrete for this project.
     Keep the WHY — one clause is enough since METHOD.md has the full reasoning. -->

1. **Correctness and architecture quality are top priorities.** State invariants,
   prove/argue correctness, then build — retrofitting a flawed foundation is far
   more expensive than getting it right first.
2. **Priority order:** <fill: this project's actual priority ordering>.
3. **Tests are the guardrails.** Behavioral, meaningful tests, written as you go;
   <fill: any project-specific TDD requirement, e.g. "strict TDD for parser code">.
   Full suite runs before every commit. They're what let you move fast without
   re-corrections.
4. **Commit constantly, in logical chunks.** Every completed unit (a doc, a design
   section, a test+code pair) commits immediately, in the repo it belongs to.
   Traceability + recovery — never lose work, never lose the thread of the thinking.
5. **Maintain the docs.** State doc every session; others when reality changes. A
   fresh session must be able to continue with zero quality loss.
6. **Ask at critical junctures** — real trade-offs, requirement gaps, high-risk
   judgment calls. Otherwise use your best judgment.
7. **Prior work informs; it does not constrain.** Think from first principles; say
   so if you see a better direction.
8. <fill: any hard project-specific invariant, e.g. "component X must stay
   editor-agnostic">.
9. **Phase order: understanding → design → implementation.** Do not skip ahead.
10. **Store generated artifacts in-repo** so future sessions never redo the work.

## Phase gates (<fill: human's name> controls these)

- End of **understanding** → PAUSE, human reviews, next session starts **design**.
- End of **design** → PAUSE, human reviews, next session starts **implementation**.
- Current phase: see the state doc.

## Housekeeping invariants

<!-- Repo topology, frozen/legacy directories, anything a session must not touch
     or must handle specially. Delete this section if the project is single-repo
     with nothing special. -->

- <fill: e.g. "root repo is docs-only; X and Y are separate repos — commit in
  whichever repo you touched">.
- <fill: e.g. "Z/ is a frozen archive: adding docs OK, changing implementation not">.
- <fill: any other one-off housekeeping rule specific to this project>.
