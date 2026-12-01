# DEC-2026-12-01 · Architect rulings A808 to A813 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 1 Dec 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). |
| **Date** | 1 December 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge) |
| **Decides** | Rulings A808 to A813 (§1), every one Interim. |
| **Supersedes** | **A811 adopts** SR's findings on #1116 and #1126 and so fixes the reading of A794 and A802 for the operator clearing (the reader's conditions). Otherwise nothing; per ruling in §1. |
| **Amends** | Nothing in `AGENTS.md`, the SoT, the PERD or the plan. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 1 December 2026
- Owner: Principal Architect; Founders
- Decides: A808 to A813
- Decision: §1
- Rationale and evidence: the Architect's message of 1 Dec 2026, relayed to the Steward
- Affected requirement IDs / SoT sections: INV-03, INV-12, INV-14, INV-20, INV-29; AGENT-11, AGENT-15, AGENT-16, AGENT-27; REQ-RES-004, REQ-EXE-006, REQ-TST-006, REQ-OPS-003; PERD AMB-05; SoT §51
- Supersedes: see the Supersedes row above
- Migration notes: A808 adds `trust-limits.v3` (a new major; v2 stays unedited, A596; both Founders). A809 fixes the migration numbers: #1084 is 0044, #1114 is 0045, #1098 renumbers to 0046, #1124 to 0047, #1118 stays 0048. A810 adds an `--identity` argument to `cmd/tenantinit`. No migration is added by this record.

## 1. The rulings

### A808. Pack limits (#1127)

- A new major is correct: `trust-limits.v3`, with v2 left unedited (A596).
- The three times must satisfy options < dormancy < expiry, and packcheck refuses any other order.
- Expiry may not exceed 259200000 ms (the 72 hours of the PERD).
- #1099 and #1128 read the three accessors once #1127 merges.

### A809. Migration numbers

Fixed now so nothing collides:

| PR | Migration |
|---|---|
| #1084 | 0044 |
| #1114 | 0045 |
| #1098 | renumbers to 0046 (EL) |
| #1124 | renumbers to 0047 (EL) |
| #1118 | stays 0048 |

### A810. `tenantinit --identity`

- EL adds an allowlisted `--identity` argument to `cmd/tenantinit` so it registers the public key of each identity in `chain/actors.json`: `admin`, `evidence`, `execution`, `outcome`, `edge`, `workflows` and `explainer`.
- It is Tier 1, red-first, and SR reads it.
- Without it a fresh bench database refuses events signed by `admin` or `core-explainer`.

### A811. Operator freeze clearing

SR's findings on #1116 and #1126 are adopted:

- Admin writes the clearing, with actor `admin:<certificate name>`.
- The reader clears only when the event names the latest SET row of the target, that SET carries `cause: REVERSAL`, and the writer is admin.
- It uses the payload name `cause`.
- C1 removes `clearByOperator` from #1116 and adapts it to EL's `freeze_event_id`.

### A812. Evil provider over HTTP (#1094)

The harness config accepts `http://` for the evil provider only when `NOEMA_PROFILE` is `bench` or `test`. It is refused in `demo`, `dev` and `ci`. A synthetic credential file is required. C2 builds it red-first, and IL sets `NOEMA_MODEL_HARNESS_CONFIG` and `NOEMA_PROFILE` in the bench compose.

### A813. Smaller answers

| Item | Ruling |
|---|---|
| #1095 | Closed (unused). |
| #1121 | Cap the runs map and add a shared SYNTHETIC header check. The helper stays out of the production image. |
| #1109 | The test compares only the policy fields (not the whole pack). The hash pin in #1122 follows. |
| #1128 | Two questions: take the safer reading and proceed. A803 settles the five intake values. |
| #1124 | The body is corrected (contract and migration). |
| `max_body_bytes` | 32768. |
| Governance issues #982 and #1000 (`main-merge-audit`) | The Founder comments that the merges were by the Founder's approval and closes them. This clears the AGENTS §11 gate. |

## 2. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **#982 and #1000** | Not closed. The ruling says to close them only on the Founder's comment; neither issue has one yet (checked 1 Dec 2026). The Steward closes them after the Founder comments. |
| **A809** | Recorded as a table. The Steward has not renumbered anything: #1098 and #1124 are EL's, and #1084, #1114 and #1118 keep their numbers. #1114's migration is already 0045 on its branch. |
| **A811 and A794** | Recorded as ruled: it adds the reader's conditions (event names the latest SET row, that SET carries `cause: REVERSAL`, writer is admin) to the operator route of A794 and A802. |
| **A808 and AMB-05** | The 259200000 ms bound is the PERD's 72 hours (A803); no new value is set here. |
| **A810 to A813, other items** | Other owners' work; recorded as ruled. |
| **EXE-04, BEN-06 to BEN-09** | Already Done in `tasks.csv` on `main`; no change. |
| **Next free ruling** | **A814** |
