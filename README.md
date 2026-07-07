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

## Start here

Point your session at **[BOOTSTRAP.md](BOOTSTRAP.md)**.

That file walks a session through instantiating the method in a fresh or existing
project: copying templates, filling them in by exploring the actual project, wiring
the root pointer file, writing the first state entry, and confirming the phase gates
with the human before real work begins.

## What's in this repo

- **[METHOD.md](METHOD.md)** — the core document. Every directive, with the reason
  it exists. Read this once to understand the *why*; sessions in flight only need
  `CLAUDE_START.md` and `STATE.md` in the target project.
- **[BOOTSTRAP.md](BOOTSTRAP.md)** — step-by-step instantiation instructions.
- **[templates/](templates/)** — fill-in-the-blanks skeletons for the entry point,
  state doc, per-repo docs, and the three running ledgers (insights, open problems,
  questions).

## Philosophy in one line

Treat every continuation as one continuous session with infinite context: the docs
carry the memory, the gates carry the discipline, and the commits carry the history.
