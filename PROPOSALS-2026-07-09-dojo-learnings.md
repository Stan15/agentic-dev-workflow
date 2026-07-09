# Proposals from the dojo build (2026-07-07 → 07-09)

Distilled from a three-day, ~60-commit collaboration that took a prototype to a
shipped v1 (255 tests, live-verified, real-model eval baselines). Every proposal
below carries the incident that earned it — none is theorized. Each is written
as merge-ready text for `agentic-dev.md`, with its target section. The human
merges what they endorse; nothing here edits the method itself.

---

## P1 — Programmatic edits must assert their anchors (§7, epistemic discipline)

**Incident.** A scripted full-file replace (python heredoc, `str.replace` with
no match check) silently no-op'd. The call site got a new keyword argument; the
function definition never got the parameter. Nothing failed locally — the
broken path had no CI coverage — and the owner's real install crashed on it.

**Merge-ready text:**

> **Scripted edits are guilty until proven applied.** Every programmatic
> find-replace asserts its anchor matched (`assert old in text`) and its result
> changed; a silent no-op is how a call site and its definition drift apart in
> the same commit. Prefer surgical editor operations that fail loudly on a
> missing anchor. And treat "which code paths does CI actually drive?" as part
> of the edit: a path no test executes is a path your edit can break invisibly.

## P2 — Gates run bare: nothing between the suite and its exit code (§4)

**Incident.** `pytest -m eval … | tail -5` made a 3-failure run look like exit
0 (the pipe reports tail's status). The "all green" belief survived until the
scorecard was inspected. A background eval was also launched through the same
pipe, discarding the failure detail needed for triage.

**Merge-ready text:**

> **Never pipe a gate.** The command whose exit code you will act on runs bare;
> capture output to a file if you need it later. Anything between the suite and
> its exit code (`| tail`, `| grep`, `&& echo done`) is a machine for laundering
> failures into successes.

## P3 — The human's live environment is your highest-signal test suite (§8, §11)

**Incident(s).** The owner used their real install mid-development and reported,
over one day: the agent skill missing from installed packages (it lived at repo
root, not package data); `uninstall --self` misdetecting a venv (resolving
`sys.executable`'s symlink jumps to the base interpreter); a benchmark tier
crashing (P1's drift); a headline score of 1.00 while 24 of 28 scenarios had
errored. None of these was reachable by the 200+ green tests — all were found in
minutes of real use.

**Merge-ready text:**

> **Field reports outrank the suite.** When the human hits a bug in their real
> environment, that report is the most valuable fixture you will get all week:
> reproduce it, fix it at the root, and pin it with a regression test in the
> same commit — then re-verify on their actual machine, not just in CI. Before
> any ship: exercise the install/first-run path from a genuinely clean
> environment (fresh venv, fake HOME); packaged software fails at its edges
> (data files, symlinks, PATH), exactly where repo-relative development never
> looks.

## P4 — Know your working tree's blast radius (§5)

**Incident.** The project's installer used the checkout as its pip source. The
owner ran it while a broken mid-edit tree sat uncommitted — my in-progress state
shipped to their machine and crashed in production, even though `main` was clean.

**Merge-ready text:**

> **Ask what consumes your working tree.** If the human installs from the
> checkout, your uncommitted tree IS production; pause points (rate limits,
> handoffs, waiting on input) must leave it coherent. This sharpens the commit
> rule: commits are not only recovery points, they are the boundary between
> "mine" and "deployable".

## P5 — When the deliverable includes prompts, build the eval harness first —
and let it audit both sides (new subsection; fits after §8)

**Incidents.** The dojo eval system's first real run scored 0.52 and the
triage split three ways: model weaknesses (kept as baseline), **prompt defects**
(an escape-hatch rule buried under an imperative TASK line — models obeyed the
imperative), and **defects in the evals themselves** (a scenario seeded 0.83
accuracy while the prompt it judged said "act above 0.85" — the model obeyed
the prompt and the rubric punished it; a judge couldn't verify grounding
because the source facts weren't in its context; unicode escaping made honest
verbatim quotes fail their mechanical check for three consecutive runs). Score
after fixing all three classes: 0.73 with 100% contract compliance.

**Merge-ready text:**

> **Prompts are product surface; evaluate them like one.** Three tiers, each
> catching what the previous can't: (1) byte-pinned golden payloads in CI — a
> prompt edit is a reviewed diff, never drift; (2) real-model contract
> compliance, scored by the SAME validators production uses; (3) judged quality
> against hand-written binary rubrics, guarded by a calibration gate (the judge
> must rank a planted good reference above a planted bad one, blind, or the run
> is refused — noise is rejected, not averaged) and evidence-anchored verdicts
> (every "pass" quotes the judged output verbatim; unproven passes are
> discarded). Key discipline: **triage every low score three ways — model,
> prompt, or eval — and expect the eval itself to be guilty regularly.** A
> rubric must be coherence-checked against the prompt it judges; a judge can
> only verify what its context contains. Baselines key on the (driver, judge)
> pair and only ratchet upward.

## P6 — Ratchet every quantifiable property, two-sided (§8 extension)

**Incident.** Token footprint per compiled prompt became a committed baseline
with a ±5% CI gate — growth must be a deliberate reviewed diff. The two-sided
part mattered immediately: an unintended *shrink* is a lost section, not a win.
Corpus breadth got the same treatment (floors per category, minimum distinct
domains) after the owner asked for "a serious, varied corpus" — breadth became
a tested invariant instead of an aspiration.

**Merge-ready text:**

> **If it matters and it's a number, commit a baseline and gate the delta —
> in both directions.** Costs (tokens, bytes, latency), coverage (scenarios per
> category, domains), and quality scores all ratchet: drift fails CI with a
> message telling the author to update the baseline deliberately in the same
> commit. An unexplained improvement is a bug wearing a medal.

## P7 — A dependency's defaults are hypotheses; a flake is a finding (§7)

**Incident.** py-fsrs enables interval fuzzing by default — via *global*
`random`. It violated the project's determinism invariant and surfaced as a
single flaky packet test. Chasing the flake (instead of rerunning it green)
found the invariant breach; the fix pinned "global seed must be irrelevant"
as a permanent test.

**Merge-ready text:**

> **Probe dependency defaults empirically the moment one touches an invariant**
> (determinism, ordering, precision, locale). And a flaky test is never
> rerun-and-forgotten: a flake is your only warning that something believes
> your system is nondeterministic. One of them is right.

## P8 — Two-audience surfaces: structural guarantees, not conventions (§10)

**Incident.** The CLI serves AI agents (JSON envelopes, never block) and humans
(interactive flows). The guarantee that an agent can never hang on an input
prompt is enforced structurally — one mode-detection function guards every
entry, plus a tripwire in the single `input()` wrapper that fails loudly
without a TTY — and pinned by tests, not by "agents should pass --json".

**Merge-ready text:**

> **When one surface serves machines and humans, the machine-safety property is
> enforced in code with a tripwire, and tested.** Corollary for docs that
> machines consume (skills, tool manifests): give them anti-staleness tests —
> "every command this document names must exist" caught a promised-but-never-
> built verb the day the test was written.

## P9 — STATE is a snapshot, not a journal (§6 amendment)

**Incident.** After six working sessions, STATE.md had five stacked "since last
update" sections, a stale phase header, and a NEXT-ACTIONS list that was a
corrupted merge of three generations of plans (duplicate numbering, finished
items still listed). The owner's cold-start audit — "would a fresh session know
what to do?" — caught it; the fix was a rewrite-as-snapshot.

**Merge-ready text:**

> **STATE is rewritten, never appended.** Each session ends by re-stating:
> phase, what the system IS now (one paragraph), ordered next actions, standing
> directives, and a compressed changelog (git carries the detail). Session-log
> accretion is the failure mode: five stacked updates equal zero updates.
> Periodically run the **stranger test** — read your own entry chain cold and
> fix whatever makes you reconstruct chronology.

## P10 — The use-case lifecycle audit (new technique; fits §11)

**Incident.** Before shipping, every user journey was traced end-to-end on
paper against the code — capture→file→practice, cold-start→calibrate→advance,
answer→grade→reflect→adapt. The audit found 10 real defects the unit suite
couldn't see, all *between* features: phases that never advanced, reflection
that nothing triggered, tasks that went stale invisibly, a command that
requested calibration questions its own scheduler then refused to serve.

**Merge-ready text:**

> **Audit lifecycles, not features.** Pick each user intention and trace it
> end-to-end through the real code — every state it creates, every hand-off,
> who triggers the next step, and what happens if nothing does. The bug class
> this catches is orchestration: each feature correct, the loop between them
> broken. Write the audit down (it doubles as behavior documentation) and
> ledger every finding with a disposition.

## P11 — Be your product's user, literally (§11 extension)

**Incident.** The product's primary user is an AI harness — which the building
session also is. Driving the shipped binary end-to-end (planning a real
campaign, fulfilling the tasks as the model, answering, reflecting, capturing)
found two bugs the same hour: a fresh plan emitting five simultaneous
generation tasks (bombardment) and the calibration dead-loop above. Reading
the resulting store files and git log as artifacts ("does this read as a
narrative?") was part of the verification.

**Merge-ready text (addendum to §11):**

> When the product's user is an agent, you can BE the end-to-end user
> authentically: drive the real installed artifact through a real journey,
> perform the AI work yourself, and read what it leaves behind as a user
> would. Nothing else exercises orchestration, tone, and artifacts at once.

## P12 — Questions files are living documents; rewrite them as understanding improves (§12)

**Incident.** The owner answered queued questions inline, then asked "can you
elaborate?" on one. Rewriting that question with the analysis embedded — the
trade-off quantified, the recommendation stated, the decision narrowed to one
line — got an immediate, confident decision. Append-only question lists rot the
same way STATE does.

**Merge-ready text:**

> **A question the human hesitated on is a question you wrote badly.** Rewrite
> it: fold in what you've since learned, quantify the trade-off, state your
> recommendation and the default, and narrow the ask to one decision. Questions
> files are rewritten like STATE, not appended like INSIGHTS.

## P13 — Mid-flight directives: ledger instantly, weave deliberately (§3 value-ordering, practice note)

**Incident.** Directives arrived *while work was executing* — sometimes three in
one tool-result gap, occasionally contradicting the current plan's order
("focus first on X", "pause and tell me Y"). What worked: ledger each ask into
the todo/STATE the moment it arrives, answer blocking questions immediately,
and re-derive the value order out loud rather than silently reshuffling.

**Merge-ready text (append to the value-ordering rule):**

> Directives that arrive mid-execution are ledgered the moment they land and
> woven into the value order explicitly — say what moved and why. A blocking
> question ("tell me X and pause") preempts everything; silence while you
> finish your current thought is a choice the human didn't get to veto.

## P14 — Honest aggregate reporting (§8 extension to displays)

**Incident.** A benchmark printed "Overall 1.00" while 24 of 28 scenarios had
*errored* — the mean covered only the 4 that ran. Honest degradation existed in
the data model but not in the headline.

**Merge-ready text:**

> **Aggregates inherit honesty obligations.** A mean must say what it covers;
> errors are excluded from the average AND surfaced beside it, never silently
> dropped into it (a zero) or out of it (a blank). If most of the data failed
> to score, the headline is the failure count, not the mean.

---

## Meta-observation (no rule proposed)

The single highest-leverage pattern of the project was **turning every owner
directive into a tested invariant** rather than an implementation: "no context
bloat" became byte budgets with CI gates; "serious varied corpus" became
coverage floors; "agents never block" became a tripwire test; "README tracks
reality" became an anti-staleness test. The method already gestures at this
(§4, §8); these proposals mostly instantiate it. If one sentence were added to
the method's preamble, it would be: *when the human states a value, find the
test that makes violating it impossible, not the behavior that satisfies it
today.*
