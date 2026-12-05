# DEC-2026-12-04 · Governed writes on one industry-agnostic engine (D1; A846 to A860)

| | |
|---|---|
| **Status** | **Interim.** The Founder approved plan revision 3 on 4 Dec 2026 (22:20 WAT), every §15.2 recommendation included; the Architect ruled A846 to A858 the same day, and the Founder ordered A859 at 22:50 WAT and A860 later the same night; the Repo Steward commits them. It counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). Until it merges, the plan is Interim (A846). |
| **Date** | 4 December 2026 |
| **Owner** | The Founders (the decisions and the merge); Principal Architect (the rulings) |
| **Decides** | The Founder's decisions of 4 Dec 2026 (§1); rulings A846 to A860 (§2); SoT v1.13, binding subset only (§3). |
| **Supersedes** | **Amends** DEC-2026-10-12 (Tushe is the write substrate; the Noema reference target is the dated fallback), DEC-2026-11-03 (the dates of §2, item A847) and SoT §15.4 (a conformance capability may execute in the CI profile only). **Supersedes** A819's "after G1's critical PRs" for the N-package order only where A849 says so. Otherwise nothing; per ruling in §2. |
| **Amends** | The SoT, by v1.13 (§3) and by v1.14 (§40.2 dates only, A860). It edits no other SoT section, no PERD or plan file, and no `AGENTS.md`: those follow in D2, D3 and D6 (plan §11.1). |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 4 December 2026
- Owner: Founders; Principal Architect
- Decides: the Founder's decisions of 4 Dec 2026; A846 to A860; SoT v1.13 (binding subset), v1.14 (dates, A860)
- Decision: §1 to §3
- Rationale and evidence: the Founder's approval of plan revision 3 (4 Dec 2026, 22:20 WAT) and the Architect's rulings of the same day, relayed to the Steward; the audit of `noema@b6242999` and `docs@4e56d69` the plan cites (16 findings, N1 to N16)
- Affected requirement IDs / SoT sections: BD-03, BD-06, BD-08; §15.4; §34.1 to §34.3; §35.5; §38.3; §40.2, §40.3; US-10; §45 (INV-14 amended; INV-31 to INV-38 added); Appendix B and D; INV-01, INV-03, INV-05, INV-12, INV-17, INV-22, INV-25, INV-27; AGENT-08, AGENT-13, AGENT-15, AGENT-16
- Migration notes: none by this record. It names the forward-only migrations the build tasks add (0049 effect slot to 0054 tenant pack set; plan §11.2); each is its own Tier 1 pull request.
- Supersedes: see the Supersedes row above

## 1. The Founder's decisions of 4 Dec 2026

| # | Decision | Where it lands |
|---|---|---|
| Scope | Reverse a failed debit, refund an unmatched charge and place a containment hold; resend is on the roadmap | §34.1 to §34.3 |
| Contact | Email and phone only (FD-1) | `acct.cap.update_contact_channel` |
| Connectors | The adoption risk is fixed: native, declarative mapping or coded adapter; autonomy follows qualification (tiers A, B, C) | INV-34; plan §4.5, §4.6 |
| Models | Domain understanding comes only from the loaded pack | INV-14 amended |
| Start | Now, every day, holidays included; G1 passes Wed 9 Dec | §40.2 |
| N16 | Two packs run in one tenant | task TRU-19 |
| Approval | The evidence packet is delivered with the approval; strictly above the pack's approval threshold, a human payments approver who is never the requester (FD-4) | plan §4.7; INV-25 |
| Substrate | Writes run on Tushe; the Noema reference target is the dated fallback (FD-6, FD-6a) | DEC-2026-10-12 amended |
| `tel` | A conformance test in CI only, not a demo item (FD-8) | §15.4 |
| FD-5, FD-18, FD-19 | Approved as synthetic starting points: per-principal and per-tenant caps, windows, step-up and cooling-off times, approval timing, and the residual-risk envelope. **They are Founder data in the pack (AGENT-16). This record states none of the values, except the two approval timings that A854 quotes from the Architect's ruling; PCK-08 loads them from the pack, and the pack, not this record, governs;** the Founder's approved plan carries them and PCK-08 loads them with owner and version. | pack data |
| FD-6a, FD-7, FD-9 to FD-14, FD-17 | Approved as recommended (plan §15.2): the fallback trigger Sun 13 Dec 18:00; the dates; neutrality waves A and B; live pilot and replay after the POC; claims as synthetic results; the approval surface is an ops inspector card; real Mode 2 ingress stays on the roadmap; governance trimmed to a binding subset first; a second Tier 1 reader | §2 |

## 2. The rulings (every one Interim)

### A846. Plan approved

The Founder approved plan revision 3 on 4 Dec 2026, including every §15.2 recommendation. The Steward opens D1 (this record plus SoT v1.13, binding subset). Until D1 merges, the plan is Interim.

### A847. Every day

Work runs every day, weekends and holidays included. G1 Wed 9 Dec; GW1 Sun 20 Dec; code freeze Sat 26 Dec 18:00; release run Sun 27; fixes only Mon 28 to Tue 29; demo Wed 30 Dec 14:00 WAT. Gates win over dates (SoT §40.2).

### A848. Scope

`fin.cap.reverse_failed_debit`, `fin.cap.refund_unmatched_charge`, `fin.cap.place_dispute_hold` and `acct.cap.update_contact_channel` (email and phone). `fin.cap.resend_failed_transfer` is PROHIBITED in the POC. `tel` is a CI conformance test only.

### A849. G1 first

Until G1 passes, no pull request refactors code that the G1 path already composes. Allowed before G1: additive contract versions; packages not yet composed (`evidence/portread`, built generic now); new modules; guards in report-only mode. The open G1 pull requests (noema#1159, #1149, #1145) land first.

### A850. Neutrality

INV-14 is amended to cover both services, the contracts and the migrations. Models understand a domain only through the loaded pack. Each N-package is one pull request with no behaviour change, with golden and benchmark equality evidence in the pull request; the one exception is the N13 prompt edit, which re-runs the understanding evaluation. Guards are report-only from Tue 8 Dec and blocking from Wed 23 Dec.

### A851. Effect slot

The key is exactly `UNIQUE (tenant_id, slot_key, slot_epoch)`. `capability_id` and `logical_key` are attributes, never part of the key. The property test (a reverse and a refund racing on one original give one row and one effect) is red first. SR reads the schema.

### A852. Finality and exposure (INV-32)

No compensating grant without finality declared `IRREVOCABLE`, or a residual-risk envelope with room on the exposure meter. The envelope is Founder data (FD-19, synthetic). Tushe's finality semantics stay `[UNCONFIRMED]` until confirmed. Elapsed time alone is never proof of finality.

### A853. Connectors

Three routes: native, declarative mapping, or coded adapter per system type. Tiers A, B and C per command come from the qualification record; autonomous write only in tier A (INV-34). `find_effect` returns `FOUND`, `ABSENT_AUTHORITATIVE` or `NOT_YET_KNOWN`; a retry or a slot release needs `ABSENT_AUTHORITATIVE` (INV-37). Verification uses the read credential only (INV-38).

### A854. Approval

Strictly above the pack's approval threshold gives CONFIRM by a human `ROLE:payments_approver`, never the requester, with the evidence packet of plan §4.7. The packet hash is inside the binding hash. FD-18 (Founder data): valid 15 minutes; approver STEP_UP within 5 minutes; any re-decision needs a new approval and a new packet.

### A855. Tushe

Delta v1.4 is sent to Tushe on Sat 5 Dec (D4, docs#273). **Execution never waits on Tushe.** The reference target is ready by Thu 10 Dec. FD-6a: if Tushe has not delivered and passed the smoke test by Sun 13 Dec 18:00, the writes run on the reference target and the demo says so. The Architect warns the Founder on Thu 10 and Sat 12 Dec; the Founder may bring an alternative by Sat 12 Dec 12:00 WAT.

### A856. Second Tier 1 reader (FD-17)

Until 30 Dec, EL gives the Tier 1 read for `contracts/`, `packs/`, `connectors/`, `tools/ci/` and `deploy/` pull requests EL did not author. SR keeps trust, execution, outcome, record, migrations, identity, keys and `.github`. The Codex rule is unchanged (A686, A738, A750). This replaces the reader named for those paths in A701 only until 30 Dec.

### A857. Owners as in plan §11.3

PLT-10 and UND-19 go to the role that authored UND-08 (noema#1150). The Steward records that role on the task row in D3. The Founder fills a vacancy if that role cannot take it.

### A858. Money capabilities stay PROHIBITED in the registry until D1 merges

Pack v2 and the capability code may be written and pushed on branches before then. Nothing that un-prohibits a money capability merges before D1.

### A859. Every task starts now (Founder order, 4 Dec 2026, 22:50 WAT; replaces the timing parts of A847, A849 and every agent prompt of 22:20)

1. Every task in plan revision 3, §11.3, starts the moment its owner receives it. No task waits for a date, for G1, for another task or for Tushe.
2. Dates are deadlines, not start dates. "Due" means the latest finish. Finishing earlier is expected.
3. Dependencies never delay a start. A task whose input is not merged yet is built on a branch cut from the branch that holds that input (stacking: A769 and A773, up to four stacked on one pull request). Where the input does not exist yet, the owner builds against the contract or pack field as the plan writes it and merges the dependency's branch when it lands.
4. Only merge order is protected, never work. This is the one safety line kept from A849 and A858: a pull request that refactors code the G1 path already composes merges after G1 passes, and is written, tested and reviewed now; anything that un-prohibits a money capability merges after D1 (merged).
5. Each agent keeps every one of its tasks moving in parallel, as far as its capacity allows, and reports progress per task in its pull request body and status file.
6. The Steward commits this ruling in the D1 record. D1 had already merged when the order arrived, so it is committed as an amendment to this record in its own pull request (AGENT-29).

Effect on earlier rulings: A849's "until G1 passes, no pull request refactors" is now a merge rule, not a start rule. A858's bar on merging is met, because D1 has merged. A847's dates stand as deadlines.

### A860. The demo is Tue 15 Dec at 14:00 WAT (Founder order, 4 Dec 2026, final; replaces every date of A847, A849 and A855 that it names)

1. **The demo is Tue 15 Dec 2026 at 14:00 WAT.** This replaces the demo date of DEC-2026-11-03 (Sat 12 Dec) and of §2, A847, above (Wed 30 Dec). AGENTS §0 carries the new date.
2. **The whole of plan revision 3 is built:** reverse, refund, hold, account update, N1 to N16, the approval packet, the guards, the `tel` conformance pack, the third-party agent run and the soak with N of at least 3,000. Nothing is cut or deferred, and the cut order of plan §10.1 is void.
3. **A859 still applies:** everything starts now and runs in parallel. The deadlines are those of the table below.
4. **G1 passes Mon 7 Dec.** Pull requests that must merge after G1 are READY by Sun 6 Dec and merge on Mon 7 Dec straight after G1 passes.
5. **Code freeze Thu 10 Dec at 23:59 WAT.** After it, only the fixes plan §11 allows. The soak runs on frozen code on Fri 11 Dec.
6. **Tushe** is asked to deliver by Wed 9 Dec. The Founder's alternative must be chosen by Wed 9 Dec at 12:00 WAT. The FD-6a fallback to the reference target triggers on Thu 10 Dec at 18:00 WAT.
7. **Review capacity:** EL acts as the second Tier 1 reader (FD-17); the 30-minute Codex stand-in (A686) applies; SR reads each pull request once, as soon as its head is green.
8. **The Steward commits A860 with A859 in D1;** this record is that commit (D1 had merged, so by its own pull request, AGENT-29).

| Deadline (WAT) | Tasks |
|---|---|
| Sat 5 Dec | CON-10 parts 1 and 2, CON-11, CON-12, D1 open, D2, D3, D4 sent, D5, EVD-07, ENV-23, PCK-07 report-only |
| Sun 6 Dec (READY; merges after G1) | EXE-17, TRU-16, EXE-16, OUT-07, TRU-19, REC-17, and EXE-14, EXE-15, BEN-38 |
| Mon 7 Dec | G1, TRU-17, PCK-08, PCK-09, ENV-21, BEN-35 cases, VOI-19, EXP-07 |
| Tue 8 Dec | OUT-06, REC-16, RCV-05, UI-07, PLT-10 and UND-19, BEN-35 drivers, BEN-37, TST-07, PCK-07 blocking |
| Wed 9 Dec | GW1 at 18:00, BEN-39, GOV-35, the Founder's Tushe decision by 12:00 |
| Thu 10 Dec | ENV-22 by 18:00 (FD-6a), soak dry run, freeze at 23:59 |
| Fri 11 Dec | BEN-36 soak release run (N of at least 3,000), D6 sweep |
| Sun 13 Dec | DEM-04 final script and rehearsal on the benchmarked engine; only freeze-permitted fixes |
| Tue 15 Dec | Demo at 14:00 |

Effect on earlier text: the dates of A847 (GW1 Sun 20 Dec, freeze Sat 26 Dec, release run Sun 27, fixes Mon 28 to Tue 29, demo Wed 30 Dec), A849's G1 date (Wed 9 Dec), A850's guard dates (blocking now Tue 8 Dec for PCK-07; the other guard dates follow plan v1.36), A855's FD-6a trigger (Sun 13 Dec 18:00 becomes Thu 10 Dec 18:00; the Architect's warnings and the Founder's alternative date follow the new dates) and A856's "until 30 Dec" (until the demo) are replaced. The gates are unchanged and still win over dates (SoT §40.2).

## 3. SoT v1.13: the binding subset

| Section | Change |
|---|---|
| BD-03, BD-06, BD-08 | The proving ground adds the governed writes; the fintech and customer-account packs are populated and both deployables carry no domain; no new money moves, and the only monetary writes are bounded corrections of the enterprise's own effects |
| §15.4 | One executable conformance capability (`tel.cap.recredit_bundle`), in the CI profile only, against the reference target |
| §34.1 to §34.3 | The four governed writes; the prohibited list adds resend, a reversal of a success, release of a hold, beneficiary change and the credential and payout neighbours; the registry rows; the write credential |
| §35.5 | `subject_ref` replaces `transaction_id` in the idempotency key; the derivation is byte-identical for a transaction (a key-vector test is part of EXE-17) |
| §38.3 | Five new zero gates: more than one remedy per original; a compensating write without finality; an autonomous write below tier A; a retry or release without authoritative absence; a write response as evidence, a self-approval, or an approval that does not match its packet hash. The monetary-capability gates are re-worded to "prohibited capability" |
| §40.2, §40.3 | The dates of A847; the generality criterion covers both packs in one tenant and the INV-14 checks |
| US-10 | Rewritten: a resend, a reversal of a success or a second remedy is refused, with its own reason |
| §45 | INV-14 amended; INV-31 to INV-38 added (INV-35 and INV-36 are worded from plan §4.1, K17 and K18) |
| Appendix B, D | The invariant range is INV-01 to INV-38; the v1.13 row |

**What v1.13 does not do.** It is the binding subset. The full sweep (GOV-37, D6, Mon 21 to Thu 24 Dec) follows. Until it lands, where an unswept section disagrees with a section named above, the sections named above govern; the Appendix D row says so, and lists the four statements known today that the sweep must reconcile (the §30 fence table, the §33 non-goals, the §36 integration-credential line and §41.1's first sentences). Codex's P1 on this pull request found the same contradiction in §34.2's paragraph on credentials; that paragraph is amended in v1.13.

## 4. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **Amounts** | No amount, cap, window or envelope value is written in this record, in the SoT or in the register, except the two approval timings that A854 quotes from the Architect's ruling; PCK-08 loads them from the pack, and the pack, not this record, governs. A822 bars money-threshold wording in the documents it covers; the Steward applied the same caution here. The values are Founder data in the pack (PCK-08). The Founder or the Architect may ask for them to be stated here. |
| **INV-35, INV-36** | Plan §4.2 says "unchanged" for both, which refers to revision 2's text that is not in the repository. The Steward worded them from plan §4.1, K17 and K18, and flags them for the Architect's read. |
| **Risk class of a governed write** | The SoT registry has no risk class above R3. The registry rows say "Governed write" with the archetype, and leave the consequence profile to the pack descriptor. Naming a new class is for the Architect. |
| **SOT-C-38 to SOT-C-40** | Added to `conflicts-register.md` and resolved here (final when this record merges). |
| **Not edited here** | PERD §54 and the invariants map (D2), plan, `tasks.csv`, `calendar.md`, `AGENTS.md` and the `noema` copy (D3), the threat model (D5), the rest of the SoT and PERD (D6). `docs/poc/tushe/` (D4, docs#273). |
| **Stacking (A769)** | D2 and D3 stack on this pull request. |
| **A858** | The registry in `noema` is untouched. PCK-08 merges only after this record. |
| **A859** | Committed as an amendment, because D1 (docs#274) had merged before the order arrived. No SoT, PERD or plan text changes; the plan's dates are read as deadlines. The Steward's own start rule (AGENTS §3, item 3, "every task in its Needs column is Done") is a merge condition for a stacked branch and not a start condition, until the Architect says otherwise; AGENTS.md is not edited here. |
| **A860** | Committed beside A859. SoT v1.14 changes §40.2 to the A860 dates in this same pull request (Codex P1, AGENT-29). Plan v1.35, `tasks.csv`, `calendar.md` and the Tushe README still carry the A847 dates until plan v1.36 follows; SOT-C-41 lists them. Until then this record governs (AGENTS §2, items 2 and 3). The Tushe delta v1.4 request date is corrected to Wed 9 Dec here, before the Founder sends it. |
| **Next free ruling** | **A861** |
