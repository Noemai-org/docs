# DEC-2026-11-29 · Architect rulings A784 to A793 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 29 Nov 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). |
| **Date** | 29 November 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge) |
| **Decides** | Rulings A784 to A793 (§1), every one Interim. |
| **Supersedes** | **A784 closes** A604 and the UND-16 compile acceptance (the Steward's safer reading, AGENT-20: accepted as the compile evidence, pending UND-15's reduction and the probe result; see §2). **A793 confirms** that #1051 retargets to `main`, as A769 provides. Otherwise nothing; per ruling in §1. |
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
| **Compile acceptance pass (UND-16 evidence)** | **Accepted as the compile evidence, pending UND-15's reduction and the probe result (SR's finding 1 on docs#255; the Architect confirms "closed").** From the run's own log (the Steward could read it on 29 Nov 2026): `bench-live-compile` run **46196532115**, `workflow_dispatch` on `main` at **20f82dc1**, provider `openai`, **suite `goldens`**, exit code 0, 79 provider calls, not stopped by the hard stop; prior spent 2,650,706 micro-dollars at dispatch, `spent_micros_total=2660369` printed, so remaining against the USD 5 ceiling (5,000,000) is 2,339,631; leak scan OK (82 files scanned); artifact `bench-live-compile-46196532115`, zip SHA-256 `1889bf11a5d164e478e70d0af1eb1a00220717208734922c7bd284e715c1af2b`. The manifest is printed in the run's summary. **The labelled probe's result is not in this run: its suite was `goldens`, not `probe`, so there is no count on the 14 non-explicit phrasings here.** A777 asks for a fix and a clean probe before a run; the record carries no probe result, and the Steward does not claim one. **It is not a G1 result.** `tasks.csv` is not moved: UND-16's "done when" also asks for the recorded provider, model id, pinned version and per-recording request hashes, which come with UND-15's reduction (A784), so UND-16 stays In review and blocked until that evidence is merged. A604 stays open for the probe result until the Architect says otherwise. |
| **EXE-04, BEN-06 to BEN-09** | Already Done in `tasks.csv` on `main`; no change. |
| **[OPEN] entries (provisional, NON-CANONICAL)** | **OD-P-144** the `core-explainer` emitter (A787); **OD-P-145** `question_text` on SLOT clarifications (A792); **OD-P-146** the `failovers` member of the compile response (A790, UND-08); **OD-P-147** the policy 3.2 document (A791); **OD-P-148** the advice map (A790, RES-03). |
| **#1051** | Already retargeted to `main` by the Steward on 29 Nov 2026 (A769, A793). |
| **A784** | The workflow is IL's `.github` PR (Tier 1 by path; SR reads it). The `contents: write` scope is limited to that job; no PR is created by it. |
| **A789 against A793 (Codex's P2 and SR's finding 2 on docs#255)** | **Applied as the fail-closed reading, SR's wording (AGENT-20); the Architect confirms or replaces it (SOT-C-37).** Both freeze: T10 sets `Frozen` for `REVERSED_CONFIRMED` as well as for a contradiction; the allow-list default is empty and the allow-list is pack data (A789); **a freeze row is written for a contradiction (CONTRADICTORY_STATE) only (A793)**; a reversal's freeze is the derived one (`EffectiveFrozen`'s boolean) until a Trust decision clears it. Test names proposed for C1 and C2, one for each rule: `TestAConfirmedReversalSetsFrozenInT10`, `TestTheAllowListDefaultIsEmptyAndRefusesEveryOtherWrite`, `TestAFreezeRowIsWrittenForAContradictionOnly`, `TestAReversalFreezeStaysUntilATrustDecisionClearsIt`. |
| **SR's conditions 3 to 8 on docs#255** | **Applied as conditions on the owners' PRs, as SR worded them (safer reading, AGENT-20); the Architect confirms or replaces them; SR reads each PR.** **3 (A784, IL's `.github` PR):** before downloading, the workflow checks through the API that the run is `bench-live-compile`, on `main`, at the named commit, and concluded `success`; the reduced files go through the leak scan and gitleaks before the push, and the push stops on a finding; the branch name is fixed (`fixtures/compile-run-10`), not an input, with no force-push and no PR created; the job sits in an Environment with the Founder as required reviewer, and the actions are pinned by SHA. **4 (A791 item 3, IL's `deploy/` PR):** the policy-publisher helper is bench profile only (netcheck `ONLY_IN`), is mounted by neither the core nor the model, authenticates the runner with the bench credential, publishes only a hash-pinned list of document ids (policy 3.1 and 3.2 only), and has no other network reach than postgres; the runner holds no credential. **5 (A787):** `core-explainer` may append EXPLANATION_RENDERED and EXPLANATION_BLOCKED only; the reconstruction projection and its golden are updated in the same change, because those events were written as `core-edge` before; the explainer renders nothing without the append succeeding first. **6 (A786):** the clarification belongs to the `{conversation_ref}` in the path and to the session's tenant and principal; any other id answers "not found" exactly as an unknown id does (INV-12); a SLOT answer stays untrusted text and never sets a typed value without the gate (A591, INV-02); a duplicate id is `ErrClarificationAmbiguous` and the answer is refused. **7 (A785):** the case lookup by the id part is scoped by tenant, and the whole reference is kept for the epoch read. **8 (A790, A793):** `failovers` is data for logging only and the core never uses it to decide (INV-02); the derived `frz_` object reference is injective in (tenant, target), with the payload's `target_ref` verified on read. SR accepts A785's option, A786's route, A788, A791 items 1, 2 and 4, A792, the no-wording rule for RES-03's advice map, and OD-P-144 to OD-P-148 as OPEN and NON-CANONICAL. |
| **A786 to A789, A791** | Other owners' work; recorded as ruled. |
| **Next free ruling** | **A794** |
