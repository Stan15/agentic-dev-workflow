# STATE — Living Session State

<!-- This file changes every session. It is read second (after CLAUDE_START.md
     tells the session to read it first). Keep the newest information at the top
     of each section where the pattern below says "newest first". An out-of-date
     entry here is a bug the session introduced — treat it like a failing test. -->

> **Update this file every session, before you stop.**

**Last updated:** <DATE> session <N> (<agent/model>) — <fill: one-line summary of
what changed this session; this line is what a skimming session reads first>.

**Phase:** <fill: e.g. "understanding" | "design" | "implementation">
<!-- Make it impossible to misread: use a checklist style if there are multiple
     phases/tracks, e.g.: -->
<!-- ✅ understanding → ✅ design → 🔨 implementation: <what's in flight> -->

## Where everything stands

<!-- One paragraph or short list per repo/subsystem. This is the "verify with"
     anchor — give the actual command a session should run to confirm this
     section is still true. -->

- **<repo/area 1>** (verify with: `<command>`): <fill: current state, tersely>.
- **<repo/area 2>**: <fill>.

## NEXT ACTIONS — in this exact order

<!-- Numbered, ordered, unambiguous. A session should be able to start working
     from item 1 without needing to ask "what should I do first?" -->

1. <fill: next concrete action>.
2. <fill: action after that>.
3. <fill: ...>

## Standing directives (all still in force)

<!-- Durable rules from the human that apply across all sessions until revoked.
     Keep this list short and load-bearing; one clause per rule is enough — the
     reasoning lives in METHOD.md / CLAUDE_START.md. -->

<fill: e.g. "correctness+architecture first" · "tests FIRST, run the full suite
before every commit, never break green" · "commit constantly in logical chunks" ·
"docs updated as you go" · "repos are islands: no cross-repo path imports">

## Critical facts

<!-- Non-obvious, load-bearing facts a session must know before touching related
     code — the kind of thing that would otherwise be silently re-broken. Short,
     dense, dated if useful. Point to INSIGHTS.md for the full story. -->

- <fill: critical fact 1>
- <fill: critical fact 2>

## Questions queue

<!-- Pointer only — the actual queue lives in its own file so it can be answered
     async without touching this doc. -->

All open questions live in `<QUESTIONS doc path>` — check it every session, fold
decided items back into the owning doc, then delete them from the queue.
Currently queued: <fill: short list of question IDs/topics, or "none">.

## Session log (newest first)

<!-- One entry per session: date, agent, and a terse account of what shipped.
     This is the audit trail — keep it factual, not aspirational. -->

- **<DATE> (session <N>)**: <fill: what happened, what shipped, what's queued next>.
- **<DATE> (session <N-1>)**: <fill>.
