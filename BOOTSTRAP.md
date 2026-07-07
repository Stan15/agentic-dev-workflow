# BOOTSTRAP — instantiate the method in a project

You are a Claude Code session that has been pointed at this repo to set up the
method in another project (fresh or already underway). Follow these steps in
order. Read `METHOD.md` first if you haven't — you need the *why* behind each
step to fill the templates in well instead of mechanically.

## 0. Figure out what you're bootstrapping into

Ask (or infer, then confirm with the human): is this a brand-new project with no
code yet, or an existing project that's been running without this method? Is it
single-repo or multi-repo? Who is the human directing it, and what should
`CLAUDE_START.md` call them? This shapes how much of steps 2–5 is "write from
scratch" vs. "extract from what already exists."

## 1. Copy the templates in

From this repo, copy into the target project:

```
templates/CLAUDE_START.template.md   → <project>/CLAUDE_START.md
templates/STATE.template.md          → <project>/docs/STATE.md   (or wherever
                                        the project keeps process docs)
templates/INSIGHTS.template.md       → <project>/docs/INSIGHTS.md
templates/OPEN-PROBLEMS.template.md  → <project>/docs/OPEN-PROBLEMS.md
templates/QUESTIONS.template.md      → <project>/QUESTIONS.md    (root, so it's
                                        easy to find and easy to grep across repos)
templates/CLAUDE.repo.template.md    → <each-repo>/CLAUDE.md     (multi-repo only,
                                        one per repo — see step 4)
```

Adjust paths to fit the project's existing doc layout; the names matter less than
the pattern (one entry point, one living state doc, three ledgers).

## 2. Wire the root CLAUDE.md pointer

The project's root `CLAUDE.md` (the file Claude Code loads automatically) must be
**thin** — a pointer, not a duplicate of `CLAUDE_START.md`. If the project has no
root `CLAUDE.md`, create one; if it has one, fold its content into `CLAUDE_START.md`
and reduce the root file to a pointer. It should look like:

```markdown
# <PROJECT NAME>

**Read `CLAUDE_START.md` first — always.** It is the session entry point and
tells you exactly what to read in what order (progressive disclosure; don't
free-roam the workspace).

Quick facts:
- Current state & phase: `<STATE.md path>` (keep it updated as you work).
- <fill: any one-line repo-topology fact, e.g. "this root is docs-only; X and Y
  are separate repos — commit in whichever repo you touched">.
- <fill: any other single fact worth surfacing before CLAUDE_START.md loads>.
```

Why thin: `CLAUDE.md` is auto-loaded into every session's context regardless of
task, so it should cost almost nothing to read. `CLAUDE_START.md` carries the real
weight and is read deliberately, in full, as step 1 of the method.

## 3. Fill CLAUDE_START.md by exploring the actual project

Don't fill the template from imagination. Actually look:
- What phase is the project really in? (No code yet → understanding. Design docs
  exist but nothing's built → design. Code exists and is being extended →
  implementation, possibly with earlier phases to backfill.)
- What are the 2–4 docs a session actually needs to orient — design docs,
  architecture notes, an existing README? List them in reading order.
- What repo-topology or housekeeping quirks does this project have (multi-repo?
  a frozen legacy directory? a generated-artifacts folder)? Encode them in the
  "Housekeeping invariants" section — delete that section if there are none.
- What are this project's actual priorities and non-negotiables? Don't invent
  generic ones — ask the human, or infer from what already exists and confirm.

## 4. Set up STATE.md and, for multi-repo projects, per-repo CLAUDE.md

Write the first real STATE entry: current phase, an honest "where things stand"
(even if that's "nothing built yet"), and NEXT ACTIONS in the exact order work
should happen. If the project is new, this can be short — the value is in the
*shape* being right from entry 1, not in it being long.

If the project spans multiple repos, put a `CLAUDE.repo.template.md` instance at
each repo's root, filled with that repo's actual gate command, its own critical
facts, and a real layout map — not a copy-paste of the root doc.

## 5. Set up the ledgers

Create empty (or lightly seeded) `INSIGHTS.md`, `OPEN-PROBLEMS.md`, and
`QUESTIONS.md` from their templates. If the project already has known gaps or
assumptions worth tracking, seed `OPEN-PROBLEMS.md` with them now rather than
waiting to rediscover them later.

## 6. Confirm the gates with the human

Before starting real work, explicitly state back to the human:
- what phase you believe the project is in and why,
- what "done" looks like for that phase (what artifact ends it — e.g. a design
  doc with a recorded correctness rationale, for the design phase),
- that you understand phase transitions are gated on their review, not your
  self-assessment.

Get an explicit go-ahead before treating the gate as open. This is the one step
in bootstrapping that must not be assumed — everything else in this file you can
do on your own judgment and show the human the result, but phase-gate agreement
needs to be a real confirmation, not an inference.

## 7. You're done bootstrapping when

`CLAUDE.md` is thin and points to `CLAUDE_START.md`; `CLAUDE_START.md` reflects
this project's actual docs, priorities, and topology; `STATE.md` has a real first
entry; the three ledgers exist; and the human has confirmed the current phase.
From here on, follow `METHOD.md` and let `CLAUDE_START.md` + `STATE.md` drive each
session — you no longer need this file until the method needs re-bootstrapping
elsewhere.
