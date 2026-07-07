# OPEN PROBLEMS — Every Known Bug, Gap, and Unproven Assumption

<!-- Usage notes:
     - This is a ledger, not a wishlist: every entry needs evidence (how you know
       it's real) and a disposition once it's been triaged — fixed / deferred /
       rejected / accepted-risk. A problem without a disposition is not "closed"
       by being forgotten; it stays open until someone explicitly decides.
     - Status values are a convention, not a fixed enum — pick a small set that
       fits this project's severity model and keep it consistent.
     - Number entries so other docs (STATE, commit messages) can reference them
       by ID, e.g. "see OPEN-PROBLEMS #7". -->

> Status legend: 🔴 blocker · 🟠 correctness gap · 🟡 design debt · 🔵 backlog/deferred.

## 🔴 1. <short problem title>

<fill: what's wrong, in one or two sentences.>

**Evidence:** <fill: how you know — a failing test, a measured divergence, a
reproduction case. Be concrete; "seems off" is not evidence.>

**Impact:** <fill: what breaks or degrades if this stays unresolved.>

**Disposition:** <fill: fixed (link commit) / deferred (why, and until when) /
rejected (why it's not actually a problem) / accepted-risk (why the risk is
acceptable as-is).>

## 🟠 2. <short problem title>

<fill>
