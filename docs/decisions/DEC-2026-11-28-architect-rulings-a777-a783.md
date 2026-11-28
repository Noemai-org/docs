# DEC-2026-11-28 · Architect rulings A777 to A783 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 28 Nov 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). |
| **Date** | 28 November 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge) |
| **Decides** | Rulings A777 to A783 (§1), every one Interim. |
| **Supersedes** | **A777 amends** A605 and A772's run 9 and run 10 wording: the run-count cap is removed. **A780 settles** SR's rename condition on #1021 and counts Voice's read as the independent role read (A463). **A781 confirms** A769: the guard stays red on a stacked PR. Otherwise nothing; per ruling in §1. |
| **Amends** | Nothing in `AGENTS.md`, the SoT, the PERD or the plan. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 28 November 2026
- Owner: Principal Architect; Founders
- Decides: A777 to A783
- Decision: §1
- Rationale and evidence: the Architect's message of 28 Nov 2026, relayed to the Steward
- Affected requirement IDs / SoT sections: INV-03, INV-14, INV-29, AGENT-15, AGENT-16, AGENT-28; REQ-RES-005, REQ-OPS-003, REQ-TST-006; BD-08; SoT §51
- Supersedes: see the Supersedes row above
- Migration notes: A778 D2 adds an optional expected-direction member to the Candidates request (additive, v1, AGENT-15; both Founders). A779 adds an index on the Decision Record and a clarification lookup by id (a migration; the independent migration read is Voice's, A780). No migration is added by this record.

## 1. The rulings

### A777. A605's run-count cap is removed

The USD 5 ceiling (`hard_stop_usd` 5) stays. No run without a fix and a clean probe. This replaces the run-count wording of A605 and of A772 (run 9 allowed after the fixes and the labelled probe; run 10 needs the Founder).

### A778. EL's four decisions

| Item | Ruling |
|---|---|
| D1 | The Labeller shows the recipient by ordinal ("recipient 2"). A pack PR changes the template once. A core-side masked display name comes after G1. |
| D2 | An optional expected direction on the Candidates request, read from the node's pack data. It is additive in v1 and needs both Founders. |
| D3 | The recovery pass takes PLANNED, EXECUTING and AWAITING_VERIFICATION. `NOEMA_RECOVERY_READ_TIMEOUT_MS` is 1000 in the bench compose. |
| D4 | `NOEMA_CONFIRMATION_TIMEOUT_MS` is required, with no default, and is 1000 in the bench. |
| Explainer settings | EL picks interim bench values equal to the nearest existing setting of the same kind (reads 1000 ms, calls 5000 ms, size bounds from the A658 pattern) and flags them OPEN. The explainer holds no signing identity. If the design needs a key, EL stops and lists it. |

### A779. C1's SLOT answer route

Approved: a clarification lookup by id, an index on the Decision Record (a migration, with an independent migration read by Voice), and the route from the clarification-answer contract.

### A780. #1021

The file name stays. SR's rename condition is met by a note in the migrations README. Voice's read counts as the independent role read (A463).

### A781. The guard stays red on stacked PRs

Do not exempt "STACKED ON" PRs from `pr-base-guard` (rejecting C2's suggestion). The red guard is what stops a stacked PR merging before its base.

### A782. Ops limits

Approved: switch 5000, header 5000, read 5000, idle 30000 (ms) and max header 8192 bytes. The admin login's secret staying in the shared `emitter_logins/` folder is a debt entry for after G1.

### A783. Remaining answers

| Item | Ruling |
|---|---|
| `max_body_bytes` | 32768. |
| Drafts | Voice flips no drafts. Owners flip their own. |
| #1036 | A slice. The Codex finding is scope text, so SR decides under A751 and SR's READY stands. **Steward correction of fact (SR's finding 1 on docs#254; the Architect confirms):** Codex's P2 on #1036 was a real finding against the red head `c2bcbf68` (the 4096-byte bound was not enforced); it was fixed at `cb07ce19` (`planTextBytes` refuses a larger value), and SR's READY is at `cb07ce19`. It is not a finding outside the diff, so A751 is not the reason, and "scope text" is not a ground for deferring a real finding. |
| #1044 follow-ups | Max certificate validity and a write timeout go to EL. |
| #1051 | C2 adds the test with the real FreezeRow that the target strings match. |
| EPOCH | C1 ensures the pack's subject binding yields a `<vertical>.<kind>:<id>` ref, so the request is not refused. |
| INP-01's `cmd/core` composition | The resolver, denial writer, Resumed and contradiction flag go in EL's list. |
| FE | Builds UI-02's card flow now. A588's "after G1" is lifted for UI-only work under A613. |

## 2. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **A777** | Recorded as ruled. The Steward reads it as replacing the run-count part of A605 and A772 only; the ceiling and the clean-probe condition are kept as stated. |
| **[OPEN] entries (provisional, NON-CANONICAL)** | **OD-P-141** the core-side masked display name (A778 D1); **OD-P-142** the expected direction on the Candidates request (A778 D2); **OD-P-143** the explainer's interim bench settings (A778). |
| **DEBT-62** | Added: the admin login's secret stays in the shared `emitter_logins/` folder (A782). Owner IL (the Steward's default); after G1. |
| **A780 and AGENTS §11** | **Scope (SR's finding 2 on docs#254): Voice's read counts as the independent role read for the migration read of #1021 and of A779's migration only, and no other.** It is not a general amendment of `AGENTS.md` §11, which names EL, C1 and C2 (A685, A463). The Architect confirms or amends §11 by a later ruling. Voice's read must be a read of the SQL (the CHECK, the transaction, the index), not of the status file (SR). |
| **SR's conditions 4 to 10 on docs#254** | **Applied as conditions on the owners' PRs, as SR worded them (safer reading, AGENT-20); the Architect confirms or replaces them.** **A777:** each `bench-live` dispatch still needs the Founder's approval of the `run` job, and `prior_spent_micros` is the last printed cumulative total, never the previous run's own prior (the earlier accounting understated spend by 31,679 micro-dollars, #1061). **A778 D2:** the expected direction comes from the admitted node's pack data only, never from the model or the customer's text (INV-02); an absent member changes nothing. **A778 D3:** the recovery pass only reads, marks an unresolved execution `OUTCOME_UNKNOWN` and hands it to verification; it never re-dispatches, a retry needs a new grant (INV-07, AGENT-07, AGENT-08), and the recovery PR carries that as a test. **A779:** the clarification lookup by id is scoped by tenant and by the authenticated principal; another tenant's or principal's id answers "not found" exactly as an unknown id does (INV-12); the index is a forward-only migration. **A780:** the migrations README note says plainly that the file allows ESCALATE and REJECT. **DEBT-62:** its guarding test is netcheck pinning the mounts of `emitter_logins/` to postgres and the provisioning one-shot only, and to `ops` once A775's separate folder exists. **A783 (UI-02):** the card flow keeps all business logic in the backend and shows only verified state. SR also accepts A781 and `max_body_bytes` 32768 as written. |
| **A781** | Recorded; it confirms A769. No change to `pr-base-guard`. |
| **#1021's README note** | A780 requires a note in the migrations README in `noema`; it is #1021's owner's change (C1), not this record's. |
| **BEN-06 to BEN-09** | Already Done in `tasks.csv` on `main`; no change. |
| **A778 to A783, other items** | Other owners' work; recorded as ruled. |
| **Next free ruling** | **A784** |
