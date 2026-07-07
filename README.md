# agentic-dev-method

A reusable development methodology for working with Claude Code (or any agentic
coding session) across long-lived projects. It was distilled from a real project's
working practice — not theorized in the abstract — because the patterns here earned
their place by solving real cold-start, correctness, and traceability problems.

It is for **Claude Code sessions in any project**, and for the humans directing them.
The method covers: how a session orients itself in seconds instead of re-deriving
context; how state is handed off cleanly between sessions; how work is gated so it
never builds on unvalidated foundations; why tests and commits are non-negotiable
guardrails; and how humans and agents divide judgment calls.

## Start here — ONE file

Point any AI session at **[agentic-dev.md](agentic-dev.md)**. That single,
self-contained file IS the method: identity and stance, the order of work and its
gates, tests-as-guardrails, commit discipline, the continuity system, epistemic
rules, delegation economics, honest-degradation and observability principles, the
human-collaboration contract — every rule with its reason — plus inline adoption
instructions for a project that doesn't have the scaffolding yet.

From a project, reference it like:

```markdown
# CLAUDE.md (project root)
Adopt the method in /path/to/agentic-dev-method/agentic-dev.md — fully, before
doing anything else. Session entry point: CLAUDE_START.md (created per the method).
```

## Supporting material (optional depth)

- **[METHOD.md](METHOD.md)** — the extended per-rule rationale (longer-form whys).
- **[BOOTSTRAP.md](BOOTSTRAP.md)** — expanded step-by-step instantiation walkthrough
  (agentic-dev.md's ADOPTION section is the short form).
- **[templates/](templates/)** — fill-in-the-blanks skeletons for the entry point,
  state doc, per-repo docs, and the three running ledgers (insights, open problems,
  questions).

## Philosophy in one line

Treat every continuation as one continuous session with infinite context: the docs
carry the memory, the gates carry the discipline, and the commits carry the history.
