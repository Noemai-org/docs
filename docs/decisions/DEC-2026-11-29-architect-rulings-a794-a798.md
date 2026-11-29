# DEC-2026-11-29 · Architect rulings A794 to A798 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 29 Nov 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). |
| **Date** | 29 November 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge) |
| **Decides** | Rulings A794 to A798 (§1), every one Interim. |
| **Supersedes** | **A794 closes** SOT-C-37 and replaces the Steward's applied reading of it in `DEC-2026-11-29-architect-rulings-a784-a793` (§2: both freeze, a freeze row for a contradiction only). **A796 corrects** A791 (revalidation goes to mock-case, not the proxy) and settles its items 1 to 4. Otherwise nothing; per ruling in §1. |
| **Amends** | `AGENTS.md` §15 (one lesson, on the Steward's own addition as ruled). Nothing in the SoT, the PERD or the plan. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 29 November 2026
- Owner: Principal Architect; Founders
- Decides: A794 to A798
- Decision: §1
- Rationale and evidence: the Architect's message of 29 Nov 2026, relayed to the Steward
- Affected requirement IDs / SoT sections: INV-02, INV-03, INV-14, INV-20, INV-21, INV-30; AGENT-08, AGENT-11, AGENT-15; REQ-RES-002, REQ-RES-004, REQ-TST-006; PERD §23.3, §32; SoT §51
- Supersedes: see the Supersedes row above
- Migration notes: A795 item 1 widens the early-key CHECK to ESCALATE, REJECT and CLARIFY (a small forward-only migration, Tier 1, with Voice's independent read); item 2 adds the reason code MISSING_SLOT (additive contract change, both Founders); item 3 changes `intentstore.Save`. A798 adds a forward-only migration for `core-explainer` (migration 0013 pins the identities; Tier 1, Voice's read). A794 adds a cause (CONTRADICTION or REVERSAL) to the freeze row, which is a change to the freeze row's shape for C1 to state. No migration is added by this record.

## 1. The rulings

### A794. Reversal and contradiction freezes (SOT-C-37 closed)

A789 and A793 agree once the cause is named:

- A freeze row has a cause: CONTRADICTION or REVERSAL.
- A793 applies to contradiction freezes. An ALLOW clears one only if the sealed snapshot is no longer CONTRADICTORY_STATE.
- A reversal freeze is never cleared automatically. Only an operator-resolved decision clears it.
- The write allow-list is the same for both: the escalation case and the evidence record.

### A795. C1's four open items (SLOT path)

| # | Ruling |
|---|---|
| 1 | An early CLARIFY is allowed. The early-key CHECK widens to ESCALATE, REJECT and CLARIFY (a small migration, Tier 1, with Voice's independent read). |
| 2 | A new reason code MISSING_SLOT is added (additive contract change, both Founders). |
| 3 | CLARIFICATION_ANSWERED is appended inside the intent-save transaction. C1 changes `intentstore.Save` to take the event append in its own transaction. |
| 4 | `MaxClarificationRounds` = 2 is confirmed. |

### A796. A791 settled

| Item | Ruling |
|---|---|
| The delay on the revalidation read | A mock-case FaultPlan LATENCY on `get_case` or `find_cases`. **This corrects A791: revalidation goes to mock-case, not the proxy.** |
| Policy 3.2 | 3.1 with only the version changed and a changelog note. The cases prove "void and revalidate", not a behaviour change, so the explanation says nothing about an "old" or "stricter" policy. C1 authors it, bench-only, under `benchmark/policies/`. |
| The evil provider | Gets the two modes `decide_confident_wrong:intent` and `decide_confident_wrong:binding`. BO builds them, test profile only. |
| Policy-publisher helper | A bench-only compose service, not the runner. The runner POSTs `{document_id, run_id, case_id}`. The helper checks `document_id` against a fixed allowlist of exactly `fin.pol@3.2`, runs the existing `cmd/policypublish` with its own credentials (the same ones the policy-publish one-shot already uses), and answers `published` or `already_published`. No operator certificate or ops-listener route is needed. IL builds it, and BO's client already matches this body. |
| Compose and CI | IL adds a compose service per evil-provider mode and a workflow matrix. |

### A797. Candidate scoring and recipient gap

The temporal gap is rounded up to whole seconds, so a score is never overstated (A560). EL fixes it red-first in #1059 and adds a parity test against `candidaterank`.

### A798. Other answers

| Item | Ruling |
|---|---|
| `core-explainer` | Needs a forward-only migration (migration 0013 pins the identities). EL writes it now. It is Tier 1, and Voice does the independent read. |
| #1070 | The route is constructed in the healthy path too, not only in the unbuilt branch. EL fixes it red-first. |
| PROVIDER_FAILOVER | The all-providers-down envelope carries the optional `failovers` member too (additive). |
| #1091 | Zero options issued must not error. C2 fixes it so dormancy can evaluate `LastActivity`. |
| #1073 | Binds verification to the stored epoch (the one recorded in the grant or receipt), not a live read, so it replays deterministically (INV-21). C2 follows up. |
| #1064, #1085 | #1064: two bindings for one capability are refused, and HASHED stays the default (C1). #1085: a grant with no policy version is refused at spend (C1). |
| #1056, #1066 | #1056: use `--no-renames` and restrict `status/` to `*.md` (IL). #1066: add a test that `bench-suites.yml` stays dispatch-only (IL). |
| RCV-02 | The escalation packet is not part of its done-when. It arrives with EXP-05. |
| Reversal reader | EL adds it (over `portread`'s ledger read, state REVERSED) after #1052. |
| #1106 | A rapid `.fail` file was committed again. IL adds a CI check that refuses committed `testdata/rapid` files, and the Steward adds the AGENTS §15 lesson. |

## 2. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **A794 and SOT-C-37** | SOT-C-37 is closed with A794 in the conflicts register, in this pull request. The reading the Steward applied meanwhile in `DEC-2026-11-29-architect-rulings-a784-a793` §2 (SR's wording: T10 sets `Frozen` for a reversal; a freeze row for a contradiction only) is replaced: under A794 a reversal freeze is a freeze row with cause REVERSAL, cleared only by an operator-resolved decision. The test names proposed there (`TestAFreezeRowIsWrittenForAContradictionOnly`, `TestAReversalFreezeStaysUntilATrustDecisionClearsIt`) no longer fit and are for C1 to rename. |
| **`AGENTS.md` §15** | One lesson added, dated 29 Nov 2026: a rapid `.fail` file was committed again (noema#1106), the third time. The lesson is as ruled; "approved by" is pending EL review, as §15 requires. `AGENTS.md` changes, so the noema copy is re-pointed after this merges. |
| **SR's finding 1 on docs#256 (A796, the policy-publisher helper)** | **Applied as conditions on IL's pull request (a `deploy/` path SR reads), as SR worded them; the Architect confirms or replaces them (AGENT-20).** The helper holds the operator DSN and the core-trust key for the run's length, behind an HTTP route, so: bench profile only (netcheck `ONLY_IN`), no published port, on the bench network only, never mounted or reached by the core, the model or the UI; the runner authenticates with the bench credential; the allowlist is hash-pinned (the SHA-256 of the exact document bytes for `fin.pol@3.2`), not only the id, with one publish per run id and an idempotent `already_published`; read-only root, no capabilities, the DSN and key as read-only file mounts through the checked reader, and nothing in argv, the environment or a log; the DSN is the narrowest login that can insert a policy publication, not the superuser's. **DEBT-63** is filed for the case that no such login exists yet. |
| **SR's finding 2 on docs#256 (A794, the operator-resolved decision)** | **Applied as the safer reading, SR's wording; the Architect confirms or replaces it.** The operator-resolved decision is made through the operator mTLS listener; the identity is the verified operator certificate's name (INV-12); the Decision Record or event names the target and the reversal freeze row it clears; Trust appends it as `core-trust` or the admin emitter, with the Record first. EL owns the route and C1 the Trust side. **A task id needs a plan version (a change request), so none is created here: it is carried to the next plan version, with AMB-06.** Until it exists a reversal freeze stays set, which is the fail-closed outcome. Whether the freeze events are renamed (`CONTRADICTION_FREEZE_SET` and `_CLEARED` should not carry a reversal) or the payload's `cause` is read on every consumer is a contract choice for both Founders: **OD-P-149**. |
| **SR's conditions 3 to 8 on docs#256** | **Applied as conditions on the owners' PRs, as SR worded them; the Architect confirms or replaces them.** **3 (A795 item 1):** #1021 has merged, so the widened early-key CHECK is a new forward-only migration; the independent read is Voice's for #1021's, A779's, A795 item 1's and A798's `core-explainer` migration only, an exception to §11's "EL, C1 or C2" for those reads, and not a general amendment. **4 (A796):** a mock-case FaultPlan LATENCY on `get_case` is a real fault from a real service (AGENT-12, REQ-TST-006: no hook in the core), and the evil provider's two modes exist in the test profile only. **5 (A795 item 3):** `CLARIFICATION_ANSWERED` goes inside the intent-save transaction, so a failed save leaves no event and a failed append leaves no saved version (Record first); a test for each order. **6 (A797):** rounding the gap up is the safe direction; the parity test against `candidaterank` is the one SR asked for on #1059. **7 (A798):** #1073's stored epoch is the one Trust recorded at the decision, never looked up at verification time; the reversal reader is a fresh read at E7, as the grant's tenant. **8 (A798, #1106):** IL's CI check refuses any added file matching `**/testdata/rapid/**` or `*.fail` in `git diff --name-status`, renames included (the trap of #1056), and `.gitignore` lists the pattern as well. |
| **EXE-04** | Already Done in `tasks.csv` on `main`; no change. |
| **A795 to A798, other items** | Other owners' work; recorded as ruled. The `question_key`, `failovers` and policy 3.2 entries (OD-P-138, OD-P-146, OD-P-147) stay open. |
| **Next free ruling** | **A799** |
