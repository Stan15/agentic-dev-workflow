# QUESTIONS — running queue (answer inline, in any order)

<!-- Usage notes:
     - This is the async escalation channel from METHOD.md point 7: for anything
       that isn't blocking and doesn't need a synchronous answer, ask here instead
       of stalling. Every question states the DEFAULT the session proceeds on if
       it goes unanswered — that's what makes it non-blocking.
     - Convention: the human answers inline under "ANSWER:", in any order, at
       their convenience. The next session propagates decided answers back into
       whichever doc actually owns that decision (a design doc, STATE, a repo's
       CLAUDE.md), then deletes the entry from this queue. Don't let answered
       questions pile up here — this file is a queue, not an archive.
     - Split into "blocking meaningful progress" vs. "good to have" if the queue
       gets long; keep both sections short by draining them promptly. -->

> Decided so far (folded into their owning docs and removed from this queue):
> <fill: short list, or "none yet">.

## SECTION 1 — blocking meaningful progress on high-value work

### Q<N>. <short question>

**Context:** <fill: where this came from — a doc section, a design decision in
flight, a trade-off you hit.>

**Default if unanswered:** <fill: what the session will do / has done in the
meantime, so work doesn't stall waiting on this.>

**ANSWER:**

## SECTION 2 — good to have, not blocking

*(empty until something non-urgent comes up)*
