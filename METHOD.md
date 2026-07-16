# METHOD — the methodology, and why each piece exists

This is the distilled practice. Every rule below carries its reason in the same
paragraph — if you can't state why a rule exists, you don't understand it well
enough to apply it under pressure. Read this once per project (or when something
here feels wrong and you need to re-derive the reasoning); day-to-day work reads
only `CLAUDE_START.md` and `STATE.md` in the target project.

## 1. Session entry-point pattern

Every project gets one `CLAUDE_START.md` at its root that tells a session **exactly
what to read, in what order, and nothing else** — load current state, then the
mental model (only as deep as the current phase requires), then the rules of
engagement. It explicitly says: don't free-roam the workspace, don't re-derive what
prior sessions already worked out.

Treat a new session as a continuation of one continuous session with infinite
context, not a fresh hire. Why: an agent that free-roams re-reads everything,
re-derives conclusions already reached, and risks silently contradicting settled
decisions. Progressive disclosure — read only what the current task needs, in a
fixed order — is what makes a cold start cheap and correct at the same time.

## 2. The living STATE doc

One file (`STATE.md`) is the *only* doc that changes every session. It records:
what phase the project is in, what's done/in-progress/next, and open questions. It
is the first thing `CLAUDE_START.md` points to.

An out-of-date STATE doc is a bug **you** introduced, not a documentation nicety —
treat it with the same severity as a failing test. Why: the entire cold-handoff
model depends on STATE being trustworthy. If it drifts from reality, every future
session inherits the drift and starts making decisions on false premises, silently.
Keeping it current is cheap (minutes); a corrupted mental model recovered from later
is expensive (hours of re-diagnosis, or worse, undetected).

## 3. Phase gates: understanding → design → implementation

Work proceeds in that order, and does not skip ahead. Deep understanding (of the
problem, the domain, the constraints) precedes a design phase that must leave a
**durable, recorded rationale** — invariants stated, correctness/trade-offs argued
in writing, not just decided in someone's head — before implementation starts.
Each phase transition is a pause: the human reviews and explicitly opens the gate
to the next phase; the agent does not self-promote.

Why: building on an unvalidated foundation is the single most expensive mistake an
agentic session can make, because everything downstream (code, tests, other
sessions' assumptions) inherits the flaw and hides it. Correctness and architecture
quality are top priorities specifically because they are the most costly to retrofit.
A recorded design rationale also means a future session (or a human) can check new
work against it instead of re-litigating settled trade-offs.

## 4. Tests are the guardrails

Write well-thought-out, **behavioral**, meaningful tests as you go — not after, not
as an afterthought before commit. For anything grammar-, parser-, or format-like
(any code where a subtle input variant can silently produce the wrong structural
output), use strict TDD: write the fixture (input + expected output) first, then
write the code, run tests constantly while iterating, and never let anything
previously green go red. The full suite runs before **every** commit.

Why this is prominent, not just "have tests": tests are what let an agent move fast
*without* needing a human to re-check its correctness at every step. A green suite
is a standing, machine-checked proof that prior work still holds; without it, every
change requires re-verifying everything by hand, which defeats the speed advantage
of working with an agent at all. Strict TDD for parser-like code specifically
exists because structural bugs there are the hardest class to catch by inspection
and the most damaging to build on top of unknowingly.

## 5. Commit constantly, in logical chunks

Every completed unit of work — a doc section, a design decision, a test-and-code
pair, a bug fix — is committed **immediately**, in the repo it belongs to, with a
conventional commit message. Never batch a session's work into one commit. Never
leave work uncommitted while moving to the next task.

Why: two independent benefits, both load-bearing. (a) *Traceability* — the commit
history should let a future reader reconstruct the thinking, not just the final
diff; one giant commit destroys that. (b) *Recovery* — work is never lost to a
crashed session or a bad edit, and any single unit can be reverted granularly
without taking out unrelated work alongside it.

## 6. Docs maintained as you go

Beyond STATE, keep two running ledgers:
- an **INSIGHTS** log — append-only, dated entries for anything non-obvious you
  learn that isn't captured elsewhere (a library's real behavior, a false
  assumption corrected, a subtle root cause). Newest entries first.
- an **OPEN-PROBLEMS** log — every known bug, gap, or unproven assumption, each
  with evidence and a disposition (fixed / deferred / rejected / accepted-risk),
  not just a bare complaint.

Store generated artifacts (analysis outputs, converted references, generated
fixtures) in-repo. Why: findings that live only in a session's transcript vanish
when the session ends; a future session (or the same one, cold) then re-discovers
the same non-obvious fact at the same cost, or worse, doesn't and repeats a mistake
already ruled out. An open-problems ledger with dispositions also prevents "we
noticed this once" from silently becoming "we forgot this exists." Storing
artifacts in-repo means expensive derivations are paid for once.

## 7. Ask at critical junctures, otherwise use judgment

Escalate to the human when: a trade-off has real, hard-to-reverse consequences;
a requirement is genuinely ambiguous or missing; or your best judgment carries real
risk of being wrong in a way that matters. Otherwise, decide and proceed — don't
manufacture a question to avoid a call you're equipped to make.

Keep an async **QUESTIONS** file for anything non-blocking: state the question,
and the **default you'll proceed on** if it goes unanswered. Why: a synchronous
question blocks all progress on that thread until answered, which is expensive when
the human isn't available; a stated default lets the agent keep moving in parallel
while the human answers whenever convenient, and nothing silently stalls.

## 8. Repos are islands

If a project spans multiple repos, each is self-contained: no cross-repo relative
path imports, ever. Consume other repos' code only via built packages (a real
package boundary — versioned, installed, rebuilt on change). Commit in whichever
repo you actually touched, not a "docs" repo pretending to track it.

Why: path-based cross-repo imports look convenient locally and then break silently
in exactly the ways that matter — a symlink vs. copy mismatch, a stale build, an
accidental double-instance of a shared dependency. A package boundary forces the
same discipline a real external consumer would need, which is the discipline that
actually ships.

## 9. Old code and prior direction inform, never constrain

Legacy implementations, prior design docs, and even the human's own earlier
brainstorming are context and evidence, not binding contracts. Read them for
lessons, then think from first principles about what the *current* problem needs.
If you land on a better or more ambitious direction than what's already agreed, say
so explicitly rather than quietly defaulting to the smaller, already-blessed plan.

Why: treating prior artifacts as immutable truth caps the quality of the outcome at
whatever the earliest, least-informed pass on the problem happened to produce. The
whole point of iterating with an agent is that later passes know more; suppressing
that knowledge to match old direction wastes the iteration.

## 10. Delegation economics

Route mechanical, clearly-specced work (boilerplate, a well-defined parser utility,
a repetitive refactor) to a cheaper/faster model with a tight, unambiguous spec —
and then actually verify its output against that spec. Reserve the expensive
model's attention for design, correctness review, and judgment calls that need full
context.

Why: token/compute cost and model capability are not uniform across a project's
work — most of it is mechanical once someone has done the design thinking. Spending
premium reasoning on mechanical work is waste; spending cheap reasoning on judgment
calls produces subtly wrong designs that are expensive to unwind later. Verification
is mandatory, not optional, because a cheaper model's output is a proposal, not a
guarantee.

Delegation is bounded by BREAK-EVEN as well as certainty: the brief, the review,
and any rework must total fewer tokens than the lead doing the work directly.
Certainty is judged per (task, model) pair — if one pair is uncertain, consider
another model or a reshaped task; if no pair is certain to deliver to standard,
the lead does it. And the decision itself must be cheap: the moment planning a
delegation starts to rival the cost of the task, stop planning and execute.

## 11. Verify end-to-end, not just green tests

Before considering a change done, drive the real system the way a user would —
run the actual app, exercise the actual command, generate the actual output file —
and *look at* what comes back (read the screenshot, open the generated file,
inspect the real output), not just assert the test suite passed.

Why: a green suite proves the code satisfies the tests you thought to write; it
does not prove the feature works experientially, renders correctly, or produces a
file a real downstream tool can open. Tests and end-to-end verification catch
different failure classes — skipping either leaves a class of bug that ships.

---

## Summary checklist

- [ ] `CLAUDE_START.md` at project root, points to STATE first, rules of engagement
      second, deep material only on demand
- [ ] `STATE.md` updated every session, treated as a correctness-critical artifact
- [ ] Phase gate discipline: understanding → design (durable rationale) →
      implementation, human opens each gate
- [ ] Tests written as you go, strict TDD for parser/format-like code, full suite
      green before every commit
- [ ] Every completed unit committed immediately, in the repo it belongs to
- [ ] INSIGHTS and OPEN-PROBLEMS ledgers kept current
- [ ] QUESTIONS file for non-blocking asks, each with a stated default
- [ ] No cross-repo path imports; consume via packages; commit where you touched
- [ ] Old material treated as input, not constraint; say so if you see further
- [ ] Mechanical work delegated with tight specs and verified; judgment work kept
      on the strong model
- [ ] Every nontrivial change verified by actually running the real thing
