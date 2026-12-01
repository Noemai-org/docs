# DEC-2026-12-01 · Architect rulings A814 to A818 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 1 Dec 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). |
| **Date** | 1 December 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge) |
| **Decides** | Rulings A814 to A818 (§1), every one Interim. |
| **Supersedes** | **A814 refines** A803 item 1 (which question uses which expiry). **A815 approves** EL's reading of the reversal reader and fixes C1's and EL's order. **A818 adds** the `pr-base-guard` live-base rule to the stacking practice of A769 and A781. Otherwise nothing; per ruling in §1. |
| **Amends** | Nothing in `AGENTS.md`, the SoT, the PERD or the plan. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 1 December 2026
- Owner: Principal Architect; Founders
- Decides: A814 to A818
- Decision: §1
- Rationale and evidence: the Architect's message of 1 Dec 2026, relayed to the Steward
- Affected requirement IDs / SoT sections: INV-02, INV-03, INV-12, INV-19, INV-20, INV-21; AGENT-15, AGENT-16; REQ-RES-004, REQ-EXE-006, REQ-AMB-005, REQ-TST-006; PERD AMB-05; SoT §51
- Supersedes: see the Supersedes row above
- Migration notes: A814 may add a reason code `ROUNDS_EXHAUSTED` (additive, both Founders) and gives `SlotName` a `maxLength` of 64. A815 adds no contract member. A816 changes the `failovers` schema (`null` rejected, `PROVIDER_UNAVAILABLE` only). A817 adds eight harness config files and one SYNTHETIC credential file under `benchmark/provider_modes/`. No migration is added by this record.

## 1. The rulings

### A814. C1's four decisions

| # | Ruling |
|---|---|
| 1 | Question expiry: every question's `expires_at` uses `clarification_expiry_ms` (72 hours). The 10-minute options expiry belongs to the lapse rule (AMB-05) for candidate-set and attribute questions only. The intake port needs no mode. |
| 2 | Third round: the intake reaches ESCALATE before the round check. It uses the PERD's reason for exhausted rounds if one is named. Otherwise C1 adds `ROUNDS_EXHAUSTED` as an additive reason in the next contracts PR (both Founders). |
| 3 | A retry after the question expired runs Trust again (confirmed). The intents adapter that fills `Prior.AnsweredBy` is C1's, and C1 builds it now. |
| 4 | `SlotName` gets a `maxLength` of 64. |

### A815. Reversal reader and #1126

- EL's reading is approved: the reader reads the ledger entry's reversal indication from the existing read, with no contract member, and the rule set classifies REVERSED_CONFIRMED. If the read exposes no reversal indication at all, EL stops and lists it.
- `cause` is already in the freeze payload (C1's #1096, merged). C1's #1116 calls `NewReversalFreeze` from T10 once EL's reader exists.
- #1125 uses the decision's correlation, `cleared_by` says OPERATOR, and the PR that makes Trust write `freeze_event_id` is C1's #1116 adaptation.

### A816. Findings on stacked work

| Item | Ruling |
|---|---|
| #1076 | The INVESTIGATION_RESUMED event is appended inside the save transaction, like CLARIFICATION_ANSWERED (A795). C2 builds it red-first. |
| #1123 | A present `failovers: null` is rejected by Pydantic too, and "PROVIDER_UNAVAILABLE only" is enforced in the schema. C2 fixes it red-first. |

### A817. Bench providers

- C2 writes the eight per-mode evil-provider harness config files, one provider each, under `benchmark/provider_modes/`, plus one SYNTHETIC credential file. The live configs stay for live runs only.
- IL mounts them and adds a service per mode and the workflow matrix.

### A818. Small confirmations

| Item | Ruling |
|---|---|
| Header | `X-Noema-Synthetic: true`, and BO's `HttpPolicyPublisher` sends and checks it. |
| `NOEMA_POLICY_PUBLISHER_MAX_RUNS` | 256. |
| Production image | May keep the existing `policypublish` one-shot. Only the new publisher is bench-only. |
| `max_body_bytes` | 32768, as in A653 and A783. |
| `pr-base-guard` | Reads the live base: IL adds the `edited` trigger type and checks the base through the API, so a retarget re-evaluates. |
| #1063 | Merges as is. Admin key registration comes with EL's `tenantinit --identity` (#1132). |

## 2. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **A814 item 2** | The Steward checked the PERD (v1.30) and the SoT for a named reason code for exhausted rounds and found none, so by the ruling C1 adds `ROUNDS_EXHAUSTED`. **Ordering, from the `MISSING_SLOT` incident of 1 Dec 2026:** the code must reach the docs state registry (`docs/engineering/state-registry.md`, [REC] on the terms of the ruling) in the same pass as the contract schema, or noema's `contracts` and `docs-drift` checks pull in opposite directions. The Steward adds it to the registry when C1's contracts PR names the code. |
| **A814 item 1 and A803** | A814 refines which question uses which expiry; the values in A803 item 1 are unchanged. |
| **A818, `pr-base-guard`** | A `.github` change by IL (Tier 1; SR reads). It makes a retarget re-evaluate the guard, so a stacked PR's red clears without a new push. |
| **A815 to A818, other items** | Other owners' work; recorded as ruled. |
| **EXE-04, BEN-06 to BEN-09** | Already Done in `tasks.csv` on `main`; no change. |
| **Next free ruling** | **A819** |
