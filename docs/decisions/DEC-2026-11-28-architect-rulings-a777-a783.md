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
| #1036 | A slice. The Codex finding is scope text, so SR decides under A751 and SR's READY stands. |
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
| **A780 and AGENTS §11** | Voice's read counts as the independent role read for #1021 (A463); and A779's migration read is Voice's. `AGENTS.md` §11 names EL, C1 and C2 as the independent readers and is not changed by this record, so the two rulings are exceptions on record, not an amendment. The Architect says whether §11 is amended. |
| **A781** | Recorded; it confirms A769. No change to `pr-base-guard`. |
| **#1021's README note** | A780 requires a note in the migrations README in `noema`; it is #1021's owner's change (C1), not this record's. |
| **BEN-06 to BEN-09** | Already Done in `tasks.csv` on `main`; no change. |
| **A778 to A783, other items** | Other owners' work; recorded as ruled. |
| **Next free ruling** | **A784** |
