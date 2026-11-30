# DEC-2026-11-30 · Architect rulings A802 to A807 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 30 Nov 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). |
| **Date** | 30 November 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge) |
| **Decides** | Rulings A802 to A807 (§1), every one Interim. |
| **Supersedes** | **A804 changes** A799's narrow-login ruling for the bench: the helper's login may be a member of `trust_rw` as a bench-only interim, with SR's conditions, and DEBT-63 stays open until the migration for a narrower login exists. **A807 carries** A769's retarget rule (the same hour). Otherwise nothing; per ruling in §1. |
| **Amends** | Nothing in `AGENTS.md`, the SoT, the PERD or the plan. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 30 November 2026
- Owner: Principal Architect; Founders
- Decides: A802 to A807
- Decision: §1
- Rationale and evidence: the Architect's message of 30 Nov 2026, relayed to the Steward
- Affected requirement IDs / SoT sections: INV-02, INV-03, INV-07, INV-12, INV-20, INV-21, INV-29; AGENT-08, AGENT-15, AGENT-16; REQ-RES-004, REQ-EXE-006, REQ-TST-006; PERD AMB-05; SoT §51
- Supersedes: see the Supersedes row above
- Migration notes: A802 item 2 adds a forward-only migration with one SECURITY DEFINER function for the admin login (Tier 1; the independent read is Voice's for that migration only, A801). A802 item 3 adds an optional `freeze_event_id` to the decision contract (additive, both Founders, AGENT-15). A803 item 1 adds required members to the pack's trust-limits (additive, both Founders; no code default). No migration is added by this record.

## 1. The rulings

### A802. Operator route for a reversal freeze (EL's decisions 1 to 3)

All three approved.

| # | Ruling |
|---|---|
| 1 | The clearing event is written as `admin` with actor `admin:<certificate name>`. The reader accepts `core-trust` or `admin` as the writer of freeze-cleared events. |
| 2 | A forward-only migration adds one SECURITY DEFINER function for the admin login that returns only the decision's outcome and correlation. |
| 3 | An additive optional `freeze_event_id` goes on the decision contract (both Founders). The route refuses a decision that does not name the freeze row. |

Order: EL builds the contract PR first, then the migration, then the route under EXE-06. C1's #1116 adapts to the contract.

### A803. C1's five missing intake values

| # | Ruling |
|---|---|
| 1 | Question expiry: the pack's trust-limits gains required members, no code default, additive and both Founders. They are options expiry 600000 ms, dormancy 1800000 ms and expiry 259200000 ms (10 minutes, 30 minutes, 72 hours; the PERD and plan AMB-05 values). AMB-05 reads the same values. |
| 2 | Candidate set id and version: for a candidate-set CLARIFY, the set id is the `CANDIDATES_RESOLVED` event's own id, and the version is 1 plus the earlier sets for the same intent. A SLOT CLARIFY carries neither. |
| 3 | Round: derived from the Record, the count of earlier `CLARIFICATION_REQUESTED` events for the same intent and slot, capped at 2 (A795). |
| 4 | Slot name: the first missing required slot, in the pack's declaration order, as the Interpreter result lists it. |
| 5 | Role: the composition supplies it from the verified session identity (INV-12). Customer sessions get the customer role. No new field is added. |

### A804. IL's confirmations

- The helper's limits are confirmed: run 120000 ms, header 5000, read 5000, body 1024 bytes.
- `NOEMA_OPS_WRITE_TIMEOUT_MS` is 5000 and `NOEMA_OPS_MAX_CERT_VALIDITY_HOURS` is 24 in the bench compose.
- The helper's login being a member of `trust_rw` is accepted as the bench-only interim, with SR's conditions. DEBT-63 stays open until the migration for a narrower login exists.

### A805. Pack file for `fin.pol@3.2`

C1's #1109 authors it. IL reads the exact file name and pinned hash from #1109's branch and uses them. The helper's allowlist is exactly `fin.pol@3.2`.

### A806. Two findings

| Item | Ruling |
|---|---|
| #1105 | The SLOT handler is idempotent. If the intent is already at version N+1 created from this clarification id, a retry skips the save and re-runs the Trust evaluation, returning its outcome. C1 fixes it red-first. |
| #1099 | C1 merges #1091's branch after C2's fix. The NextDue rule must not reject zero OptionsIssued. |

### A807. Hygiene (no more waiting on these)

- Owners flip their PRs from draft to ready as soon as every check except the expected `pr-base-guard` is green.
- Stacked PRs are retargeted to `main` in the same hour their parent merges.
- #1100 retargets now (#1064 merged).

## 2. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **docs#256** | Already merged (59b29f2, 29 Nov 2026), with docs#257 after it (fc1499b). The relayed note that docs#256 still needs a re-read is out of date; nothing is pending there. |
| **#1100** | Retargeted to `main` by the Steward on 30 Nov 2026 (A807; #1064 merged). |
| **DEBT-63** | Reworded per A804: the helper's login may be a member of `trust_rw` as the bench-only interim, with SR's conditions; the entry stays open until the migration for a narrower login exists. |
| **A803 item 1** | The members are required with no code default, so they are the pack's data; the exact member names are C1's to state in the contract PR. Not added to `open-decisions.md`: the values are ruled. |
| **A802 and A801** | The migration in item 2 is a Tier 1 migration; Voice's independent read is the A801 exception for "those migrations only" (the ones listed in the records of 28 and 29 Nov and this one's A802 item 2). |
| **A805 to A807** | Other owners' work; recorded as ruled. |
| **EXE-04, BEN-06 to BEN-09** | Already Done in `tasks.csv` on `main`; no change. |
| **Next free ruling** | **A808** |
