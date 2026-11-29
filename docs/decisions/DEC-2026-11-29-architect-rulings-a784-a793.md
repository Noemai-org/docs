# DEC-2026-11-29 · Architect rulings A784 to A793 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 29 Nov 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). |
| **Date** | 29 November 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge) |
| **Decides** | Rulings A784 to A793 (§1), every one Interim. |
| **Supersedes** | **A784 closes** A604 and the UND-16 compile acceptance. **A793 confirms** that #1051 retargets to `main`, as A769 provides. Otherwise nothing; per ruling in §1. |
| **Amends** | Nothing in `AGENTS.md`, the SoT, the PERD or the plan. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 29 November 2026
- Owner: Principal Architect; Founders
- Decides: A784 to A793
- Decision: §1
- Rationale and evidence: the Architect's message of 29 Nov 2026, relayed to the Steward
- Affected requirement IDs / SoT sections: INV-01, INV-02, INV-03, INV-14, INV-22, INV-29, INV-30; AGENT-04, AGENT-09, AGENT-15, AGENT-16, AGENT-25; REQ-TST-006, REQ-INT-001, REQ-INT-002, REQ-RES-002, REQ-RES-004, REQ-INP-004; BD-08; SoT §51
- Supersedes: see the Supersedes row above
- Migration notes: A790 adds an optional `failovers` member to the compile response (additive, both Founders) and an optional advice map to the pack (additive). A792 adds an optional `question_text` to `clarification.v1` SLOT mode (additive, both Founders). A787 adds an emitter, `core-explainer`, to `chain/actors.json`. No migration is added by this record.

## 1. The rulings

### A784. Compile pass and next steps

- A604 and the UND-16 compile acceptance are closed.
- UND-15's G1 fixtures are reduced from run 10's recordings. Agents cannot download the artifact, because the storage host is refused to them.
- IL builds a dispatch-only `reduce-compile-recordings.yml` that runs from `main` only. It downloads the artifact by run id and runs C2's reducer command. It pushes the result to a branch (`fixtures/compile-run-10`) with `contents: write` scoped to that job, and creates no PR. C2 opens the PR from the branch, and SR reads the workflow. The Founder dispatches it once.

### A785. The verifier's lookup

Option 1. The request keeps the whole `<vertical>.<kind>:<id>` reference for the epoch read and uses the id part for the case lookup and predicate. The id part comes from the contract's reference parser, so the core holds no vertical or kind word. The verifier and case list stay unchanged.

### A786. SLOT answer route (C1's four questions)

| # | Ruling |
|---|---|
| 1 | The route is `POST /v1/conversations/{conversation_ref}/messages` (`message-request.v1` with `text` or `option_id`, plus `clarification_id`). It is the existing contract route. EL's gateway implements it, and C1 supplies the SLOT handler behind it. |
| 2 | A SLOT answer is untrusted text (A591) carried as `text` with `clarification_id`. `clarification-answer.v1`'s typed map is for candidate-set options. |
| 3 | C1 makes the Recorder write the CLARIFY decision (A563), as part of this work. |
| 4 | The `clarification_id` index stays non-unique. A duplicate id is `ErrClarificationAmbiguous`. |

### A787. Explainer Record identity

A new emitter `core-explainer`, provisioned like `core-evidence` (A536 two-holder design, MAX_ACTIVE 2). EL adds it to `chain/actors.json`. IL provisions the key and login from EL's names. Both Founders approve in one pass. The explainer does not render without recording first.

### A788. Write-path ownership, to unblock EL

| Owner | Builds |
|---|---|
| C1 | The A707 port, the Controller wiring to the executor, and the input gateway write path. |
| EL | The worker start site, the Recorder wiring (after #1067), the explainer wiring, and the INP-01 composition. |

### A789. RES-04, reversal precedence

A confirmed reversal freezes the target the same way a contradiction does (RES-02). Writes outside the allow-list (escalation case and evidence record) are refused. C1 adds this to Trust's T10, using FreezeGate. C2's `controller.Precedence` at E7 is the second layer. The allow-list is pack data, and the default is empty.

### A790. Smaller G2 answers

| Item | Ruling |
|---|---|
| UND-08 | The compile response gains an optional `failovers` member (additive, both Founders). |
| AMB-05 | The 72 hours start at last activity. |
| RES-03 | The advice map is an additive optional pack member. The wording of `advice_do_not` is the Founder's or a native speaker's. |
| TRU-08 | The lazy void at E4 is correct (the plan row governs). |
| EXE-04 | Already on `main`. The Steward marks it Done. |

### A791. BO's four decisions

| # | Ruling |
|---|---|
| 1 | Policy 3.2: C1 authors it as a SYNTHETIC bench-only document under `benchmark/policies/`, not in `packs/`. It differs from 3.1 by exactly the rule version the cases use. BO lists which. |
| 2 | "After the grant": no hook in the core (REQ-TST-006). The runner triggers a publish during a FaultPlan delay on the E4 revalidation read, through the hostility proxy. BO confirms revalidation reads go through the proxy and stops and lists if not. |
| 3 | Who runs policypublish: IL builds a bench-only policy-publisher helper that holds the operator credentials and publishes only pre-approved document ids on the runner's request. The runner holds no credential. |
| 4 | `provider_mode`: one evil-provider instance per mode, selected per suite run. |

### A792. FE and SLOT

`clarification.v1` SLOT mode gains an optional `question_text`, core-rendered and customer-safe, added in EL's #1069 (additive, both Founders). FE regenerates parsers and answers through the A786 route.

### A793. #1051 and the freeze row

- The freeze row's `object_ref` stays the derived `frz_` form, with `target_ref` in the payload verified on read.
- Only CONTRADICTORY_STATE holds a freeze.
- #1035 merged, so #1051 retargets to `main`.

## 2. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **Compile acceptance pass (UND-16 evidence)** | Recorded as the Architect gave it: run **46196532115** of `bench-live-compile`, on `main` at **20f82dc1**, exit 0, leak scan clean. The Steward checked the run id, workflow and commit on GitHub (a `workflow_dispatch` run, completed, success, at that commit); the exit code and the leak scan are the Architect's statement, as the Steward cannot read the run's logs. **It is not a G1 result.** `tasks.csv` is not moved for it: UND-16's "done when" also asks for the recorded provider, model id, pinned version and per-recording request hashes, which come with UND-15's reduction (A784), so UND-16 stays In review and blocked until that evidence is merged. |
| **EXE-04, BEN-06 to BEN-09** | Already Done in `tasks.csv` on `main`; no change. |
| **[OPEN] entries (provisional, NON-CANONICAL)** | **OD-P-144** the `core-explainer` emitter (A787); **OD-P-145** `question_text` on SLOT clarifications (A792); **OD-P-146** the `failovers` member of the compile response (A790, UND-08); **OD-P-147** the policy 3.2 document (A791); **OD-P-148** the advice map (A790, RES-03). |
| **#1051** | Already retargeted to `main` by the Steward on 29 Nov 2026 (A769, A793). |
| **A784** | The workflow is IL's `.github` PR (Tier 1 by path; SR reads it). The `contents: write` scope is limited to that job; no PR is created by it. |
| **A789 against A793 (Codex's P2 on docs#255)** | **Open, for the Architect.** A789 says a confirmed reversal freezes the target like a contradiction; A793 says only CONTRADICTORY_STATE holds a freeze; REVERSED_CONFIRMED is a distinct classification. Filed as SOT-C-37 in the conflicts register, with three alternatives (no freeze row, a second freeze-eligible classification, or a mapping to CONTRADICTORY_STATE). The safer reading applies meanwhile (AGENT-20): no write on the target outside the allow-list after a confirmed reversal, and no freeze row created or cleared on the reversal's strength. The record states both rulings as given and does not choose. |
| **A786 to A789, A791** | Other owners' work; recorded as ruled. |
| **Next free ruling** | **A794** |
