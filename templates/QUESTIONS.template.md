# QUESTIONS + PROGRESS BOARD — the human's async window into the work

<!-- Usage notes:
     ONE file, two halves, one contract: decisions flow DOWN (questions get
     answered → items enter the board), progress flows UP (the human glances
     at the board instead of asking "how's it going?").

     THE BOARD — every DECIDED work item, tracked until shipped:
     - Statuses:  [ ] queued · [~] IN PROGRESS (mark when you START, not
       after) · [x] shipped (append commit refs) · [?] blocked on a question
       below (name it).
     - Update the board EVERY time an item lands or changes state — staleness
       here costs the human's trust in the whole channel.
     - Each item carries a NOTES: line. The human writes comments there at any
       time (course-corrections, concerns, scope changes). The agent treats a
       new note like a message: fold it into the owning doc/plan, act or
       queue, reply inline if an answer is needed, then clear the note once
       acknowledged. Check for new notes at session start and at every land.
     - State evidence honestly on items ("local corpus only — web research
       owed" beats "verified").

     THE QUESTIONS — the async escalation channel (METHOD point 7):
     - Every question states the DEFAULT the session proceeds on if
       unanswered — that's what makes it non-blocking. Questions with no
       sane default go in SECTION 1 (blocking high-value work).
     - The human answers inline under "ANSWER:", any order, any time.
     - Fold decided answers into whichever doc OWNS the decision, add a line
       to the decided-ledger, delete the entry — a queue, not an archive.
     - EXCEPTION (learned the hard way): if an answer contains a
       clarification request back at you, the question STAYS OPEN until the
       clarification is answered IN WRITING (a durable doc, not chat — chat
       scrolls away). Only then fold and delete.
     - An answer that only PARTIALLY decides: fold the decided part, keep the
       rest as a narrowed question. -->

## PROGRESS BOARD

> Detail lives in <fill: design doc / STATE.md>; this is the glanceable truth.

- [~] **<item>** — <one-line scope>. <evidence/status notes.>
  **NOTES:**
- [ ] **<item>** — <one-line scope>.
  **NOTES:**
- [?] **<item>** — blocked on Q<N> below.
  **NOTES:**
- [x] **<item>** — SHIPPED: <commit refs, date>.
  **NOTES:**

> Decided so far (folded into their owning docs and removed from the queue):
> <fill: short ledger, or "none yet">.

## SECTION 1 — blocking meaningful progress on high-value work

### Q<N>. <short question>

**Context:** <fill: where this came from — a doc section, a design decision in
flight, a trade-off you hit.>

**Default if unanswered:** <fill: what the session will do / has done in the
meantime — or "none: this waits for you" for genuinely gating decisions.>

**ANSWER:**

## SECTION 2 — good to have, not blocking

*(empty until something non-urgent comes up)*
