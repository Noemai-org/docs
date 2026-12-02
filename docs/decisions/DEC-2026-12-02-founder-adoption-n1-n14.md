# DEC-2026-12-02 · The Founders' adoption list N1 to N14 (A819 to A822)

| | |
|---|---|
| **Status** | **Founder decision, relayed to the Repo Steward on 2 Dec 2026, who commits it.** Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). **It does not change the SoT:** N1's SoT text is a draft for the Founders to publish as a new version ([`DEC-2026-12-02-sot-v1.12-n1-draft`](DEC-2026-12-02-sot-v1.12-n1-draft.md)). |
| **Date** | 2 December 2026 |
| **Owner** | Founder and Technical Co-Founder |
| **Decides** | A819: the consolidated adoption list N1 to N14 (§1), all contract fields additive. A820: BD-08 is unchanged. A821: dual-provider agreement is a benchmark experiment only. A822: three wordings from the reviewers' drafts are not used. |
| **Supersedes** | Nothing. N1 to N14 add to the SoT, PERD and plan; each lands by the route in its row. |
| **Amends** | Nothing in force. The SoT edit (N1), the PERD change and the plan rows are each a new version file made by their owners (AGENTS §11). |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Founder decision, relayed to the Repo Steward on 2 Dec 2026; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 2 December 2026
- Owner: Founder and Technical Co-Founder
- Decides: A819 to A822
- Decision: §1
- Rationale and evidence: the Founders' consolidated list of 2 Dec 2026, relayed to the Steward; the Source column names who raised each item. The Steward added no rationale of its own; wording that is the Steward's is marked in §3.
- Affected requirement IDs / SoT sections: SoT §25.5, §13 (separation of powers), §43.2a (confirmation), §43.8, §47, Appendix D; INV-02, INV-03, INV-07, INV-12, INV-20, INV-25, INV-30; BD-08; AGENT-15, AGENT-16, AGENT-29; REQ-TRU-009, REQ-EXE-008, REQ-OPS-002, REQ-AUD-001 to REQ-AUD-007, REQ-BEN-001
- Migration notes: every contract field is additive (A819) and needs both Founders in the contract pass (AGENT-15). No migration, contract or frozen record is edited by this record.
- Supersedes: None

## 1. The rulings

### A819. The consolidated adoption list, N1 to N14

The Founders approved the list below. All contract fields are additive. Task IDs come from the Steward's change request ([`CR-2026-12-02-n1-n14-task-ids`](../poc/execution/change-requests/CR-2026-12-02-n1-n14-task-ids.md), AGENTS §4); the last column is the Steward's cross-reference to it, not part of the Founders' list.

| # | Adopt | Where it lands | When | Source | Task ID (CR-2026-12-02-n1-n14-task-ids) |
|---|---|---|---|---|---|
| N1 | Doctrine: "No consequential action on the authority of a model, an agent's account access, or an unverified success. Where authority, state or outcome cannot be established, refuse, contain or escalate." Plus the line "Noema never builds an agent and is never owned by a model vendor", and the independence statement (a model company cannot verify its own agents). | SoT §25.5 (new version by the Founders), PERD invariants map | Now (docs) | ChatGPT, Ex-Arch, me | GOV-31 |
| N2 | Approval evidence: above a threshold the pack's policy sets, approval comes through a channel an agent cannot drive, after a fresh login, showing the exact action. The confirmation records the method, freshness and channel, and is signed over `binding_hash`. | Confirmation event and pack rule (extends TRU-07, MAKER_CHECKER) | Design now, build G2 | me, Ex-Arch, GrayPass | TRU-15 |
| N3 | Delegation fields now: nullable `actor_kind`, `delegation_ref` and `assurance` on Session, Decision, Grant and the Record events, so Mode 2 (D29) fills them later. | Contracts (both Founders) | After G1, G2 | ChatGPT, me | CON-09 |
| N4 | Action-bound dispatch: Execution recomputes the canonical hash of the outbound mutation and compares it to the grant-bound params. Add an explicit attack test (payload changed after the grant is refused). | Execution, benchmark | G2 | Gemini | EXE-11 |
| N5 | Emergency brake: extend the tenant kill switch to scoped (per capability or agent), void open grants on engage, cancel queued work, fence in-flight work and reconcile it, and document that it stops future work, not a committed external change. | EXE-06 (extension), Record | G2 | me, ChatGPT, Gemini, Ex-Arch | EXE-12 |
| N6 | Tripwires: pack-data rules that auto-engage the kill switch on a chain-verification failure, a spike in UNKNOWN verdicts, an injection surge, repeated stale-version rejections, or tenant-wide velocity. An operator clears it. Thresholds are Founder data (AGENT-16). | Pack limits, ops route | G2 | me, Gemini | EXE-13 |
| N7 | Replay: replay one past decision against its pinned policy version, and replay a set of recorded decisions against a candidate policy ("what if the cap changed"). Sealed snapshots and decision input hashes already exist, so this is cheap. | Tool over the Record | G2, demo | Gemini, Ex-Arch, ChatGPT, me | REC-11 |
| N8 | Offline verifiable Record: an exported bundle plus public keys that an auditor verifies without trusting our servers, including the anchor check. Confirm the anchoring (D18 to D19) is built and running. | Record export, SEC-14 | Verify now, build G2 | me, Satya | REC-12; SEC-16 |
| N9 | Policy-to-source link: optional `control_refs` on each rule, shown in reconstruction and export. A tag, never a compliance claim (AGENTS §10). | Policy schema, Record | G2 | me, Ex-Arch, Chamath | PCK-06 |
| N10 | Causal record completeness: pre and post state shown together, the delegation, the policy rule, the evidence snapshot. One mapping table from outcome verdicts to ChatGPT's lifecycle (no new state machine). Tests that UNKNOWN and CONTRADICTORY never become success. | Record, architecture doc | G2 | ChatGPT, Gemini | REC-14 |
| N11 | Version pinning and release attestation: every decision records provider, model, prompt and pack versions. A change cannot promote until the scorecard and replay pass, producing a signed attestation. | Model service, benchmark | G3 | me, Satya | REL-03 |
| N12 | Incident disclosure bundle: one export of the affected Record range, the controls that failed, and the versions in force. | Record export | After G2 | me, Satya | REC-15 |
| N13 | Adversarial cases (Tier 0, zero tolerance): account access without delegation is refused; an agent self-approves through an open session; an old approval is replayed; the agent keeps acting after the brake; the payload changes after the grant; delegation is revoked mid-flight; the model is unavailable after submitting an intent and Noema still verifies and recovers. | Benchmark | G2 | ChatGPT, Ex-Arch, Gemini | BEN-33 |
| N14 | Moat evidence: make the reconciliation and verified-outcome depth the headline of the benchmark scorecard, and keep neutrality across providers in the pitch. | Benchmark, positioning | G3 | Nirman, Gemini, ChatGPT | BEN-34; BIZ-04 |

### A820. BD-08 is unchanged

No money movement. Prohibited capabilities have no adapter and no callable path (BD-08, INV-05, REQ-CAP-002). Nothing in N1 to N14 widens that: N2's approval evidence, N4's dispatch check and N5's brake only narrow what can be written.

### A821. Dual-provider agreement

Dual-provider agreement is a benchmark experiment only. It is not a product behaviour, a gate or a default, and no decision in the core depends on it (INV-01). No task is created for it.

### A822. Wordings that are not used

Three wordings that came with the reviewers' drafts are not used: the administrator-class label, a date for a private switch, and any wording that sets a money threshold. They are not in our documents, so this record does not repeat them. This record, the change request, the open entries and the SoT draft use none of them; an approval threshold is whatever the pack's policy sets (AGENT-16), and no amount is stated anywhere.

## 2. N1's wording, tamper-evident

The exact text of N1 is the block below, and it is the same block, byte for byte, in the SoT draft. Its SHA-256 is **`f50743857a74d4486019ebb6824d394ac5c352bc41c6490036b5fe1b76594f3c`**. A later change to the wording is a new record, never an edit of this one. To check it:

```bash
awk '/^```n1-doctrine$/{f=1;next} /^```$/{f=0} f' docs/decisions/DEC-2026-12-02-founder-adoption-n1-n14.md | head -c -1 | sha256sum
awk '/^```n1-doctrine$/{f=1;next} /^```$/{f=0} f' docs/decisions/DEC-2026-12-02-sot-v1.12-n1-draft.md | head -c -1 | sha256sum
```

Both commands must print the hash above. The first two sentences are the Founders' words as relayed; the third sentence is the Steward's draft of the independence statement, from "a model company cannot verify its own agents", and the Founders edit it before they publish (§3).

```n1-doctrine
No consequential action on the authority of a model, an agent's account access, or an unverified success. Where authority, state or outcome cannot be established, refuse, contain or escalate.

Noema never builds an agent and is never owned by a model vendor.

A model company cannot verify its own agents; Noema's independence from every model vendor is what makes its verdict trustworthy.
```

## 3. What the Steward did, and where the list is silent

| Item | What was done |
|---|---|
| **The change request** | [`CR-2026-12-02-n1-n14-task-ids`](../poc/execution/change-requests/CR-2026-12-02-n1-n14-task-ids.md) proposes a task ID for each item, with a proposed owner, the Founders' gate and the REQ IDs it extends. Owners, Needs and "done when" are proposals for the Architect; no plan version is made here, because a plan version follows the decision on the CR (plan §19). |
| **[OPEN] entries (provisional, NON-CANONICAL)** | OD-P-150 to OD-P-159: N2, N3, N5, N6, N7, N8, N9, N10, N11, N12, one each. N1 is the SoT draft, N4 and N13 are fully specified by the list, and N14 has no design question. |
| **The SoT edit for N1** | Drafted, not applied: the exact §25.5 text, the header line and the Appendix D entry, for the Founders to publish as v1.12. The Steward's third sentence is marked as a draft. |
| **The PERD change** | N1 names the "PERD invariants map" (PERD §45.2). That is a new PERD version plus a decision record, after the SoT version is published; it is not drafted here. |
| **A finding for N8** | The anchoring is **not shown to be running**: the weekly `anchor-aws` check on the real AWS test bucket has failed on 23 and 30 Nov 2026 with every `ANCHOR_*` setting empty ("unknown, not pass"). N8's "confirm the anchoring (D18 to D19) is built and running" therefore starts with restoring those six values in the `anchor-store` Environment, which only a Founder can do. Recorded in OD-P-155. |
| **N6 and the thresholds** | Thresholds are Founder data (AGENT-16); none is stated here or in OD-P-153. |
| **SR's condition 1 on docs#262: the third sentence** | **Offered to the Founders; the hashed block is unchanged.** SR's point: "independence from every model vendor is what makes its verdict trustworthy" makes independence the cause, while the SoT's basis for the verdict is INV-01 (no model in Trust, Execution or the Outcome verdict), the Record and the benchmark. A variant for the Founders to choose: *"A model company cannot verify its own agents; Noema's independence from every model vendor is a condition of its verdict being trustworthy, and the verdict itself rests on deterministic checks and the Record (INV-01)."* Also: "agent" has no entry in the SoT glossary (Appendix A), and "Noema never builds an agent" uses it; the Founders decide whether Appendix A gains a definition in v1.12 (the model service compiles intents and the Planner builds plans, neither of which is an agent in the sense of §25.4). If they edit the sentence, the hash in both files changes in a new record. |
| **A821** | Recorded as a benchmark-only experiment; no task is created for it. |
| **Next free ruling** | **A823** |
