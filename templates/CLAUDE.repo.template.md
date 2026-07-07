# @<ORG>/<REPO-NAME> — CLAUDE.md

<!-- One of these lives at the root of EACH repo in a multi-repo project. It is
     the per-repo landing doc: what this repo is, the gate command, the facts
     that would otherwise get silently re-broken, the non-negotiable rules, and
     a map of the layout. Keep it current — it's read every session a session
     touches this repo. -->

Session entry point for the whole effort: `<path to root CLAUDE_START.md>`
(ALWAYS start there; current position lives in `<path to STATE.md>`). This repo is
<fill: one sentence — what this repo is, what it depends on / feeds into>.

## Commands

```bash
<fill: the one gate command that must pass before every commit, e.g.>
<fill: npm run type-check && npm test>   # the gate — run before EVERY commit
<fill: any refresh/install step needed after a dependency repo changes>
<fill: any scoped/dev-loop command worth calling out>
```

## Architecture map

<!-- Short directory tree with a one-clause purpose per top-level folder. Point
     to design docs by §-reference if this project keeps a canon; don't restate
     the design here, just map to it. -->

```
<dir 1>/   <fill: what lives here>
<dir 2>/   <fill: what lives here>
tests/     <fill: test layout — unit/ fuzz/ perf/ etc as applicable>
```

## Critical facts (do not re-derive)

<!-- The facts that, if forgotten, get silently re-broken by a session that
     didn't know better. Each one should be something a session actually
     measured or discovered — not a restatement of design intent. -->

- <fill: critical fact 1, with enough detail to act on it directly>
- <fill: critical fact 2>

## Rules

<!-- The per-repo instantiation of METHOD.md's non-negotiables. Keep it to the
     ones that matter here specifically; the general form lives in METHOD.md. -->

Tests FIRST (behavioral, meaningful names); full gate before every commit;
conventional commits, one logical change per commit; docs updated AS YOU GO
(`<STATE.md path>` every session); <fill: any repo-specific invariant, e.g.
"no cross-repo path imports — consume sibling repos only via built packages">.
