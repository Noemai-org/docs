# DEC-2026-12-02 · Ruling A825: dates, owners and Needs for the sixteen tasks of N1 to N14 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 2 Dec 2026, who commits it. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). This pull request is stacked on docs#264 (plan v1.32, A769) and merges after it. |
| **Date** | 2 December 2026 |
| **Owner** | Principal Architect (the ruling); the Founders (the merge) |
| **Decides** | A825: the dates, the owner changes and the Needs of the sixteen tasks added by plan v1.32 (§1). |
| **Supersedes** | **A825 confirms or replaces** the Steward's proposals in [`CR-2026-12-02-n1-n14-task-ids`](../poc/execution/change-requests/CR-2026-12-02-n1-n14-task-ids.md) and plan v1.32 (owners, Needs, "done when"); v1.32 itself stays unchanged. It also answers SR's calendar condition on docs#262. Otherwise nothing. |
| **Amends** | New plan version `NOEMA_POC_4WEEK_PLAN_v1.33.md` (v1.32 stays unchanged); `tasks.csv` and the plan appendices regenerated. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim (A825); counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 2 December 2026
- Owner: Principal Architect; Founders
- Decides: A825
- Decision: §1
- Rationale and evidence: the Architect's message of 2 Dec 2026, relayed to the Steward; the gates and "when" are the Founders' (A819)
- Affected requirement IDs / SoT sections: plan §11 (code freeze), §3; AGENT-16; BD-08 (unchanged); the REQ IDs of the sixteen rows are as in plan v1.32
- Migration notes: documents only. Roll back by deleting v1.33 and regenerating `tasks.csv` from v1.32.
- Supersedes: see the Supersedes row above

## 1. The ruling

### A825. Dates, owners and Needs for the sixteen tasks

| Task | What | Owner | Needs | No later than |
|---|---|---|---|---|
| GOV-31 | N1 doctrine: SoT v1.12 (done), PERD v1.31 (docs#265), tasks (docs#264) | FND | none | Thu 3 Dec |
| SEC-16 | N8 anchoring confirmed running (one green anchor check) | SR | SEC-14; a Founder restores the six `ANCHOR_*` secrets | Fri 4 Dec |
| CON-09 | N3 delegation fields, additive contracts (both Founders) | C1, C2 | none | Fri 4 Dec |
| PCK-06 | N9 `control_refs` on rules | C2 | PCK-01 | Sat 5 Dec |
| EXE-11 | N4 action-bound dispatch plus attack test | C1 | EXE-02 | Sat 5 Dec |
| TRU-15 | N2 approval evidence | C1 | TRU-07, **CON-09 (added)** | Mon 7 Dec |
| EXE-12 | N5 scoped emergency brake | EL, C1 | EXE-06 | Mon 7 Dec |
| REC-11 | N7 replay (single and what-if) | **C2 (moved from C1)**, C1 reviews | REC-01 | Mon 7 Dec |
| EXE-13 | N6 tripwires | EL, C1 | EXE-12 | Tue 8 Dec |
| REC-12 | N8 offline verifiable Record | C1 | REC-01, SEC-14 | Tue 8 Dec |
| REC-14 | N10 causal record completeness | **C2 (moved from C1)** | REC-01 | Tue 8 Dec |
| REL-03 | N11 version pinning and release attestation | IL, C2 | REL-01 | Tue 8 Dec |
| REC-15 | N12 incident disclosure bundle | **EL (moved from C1)** | REC-12 | Wed 9 Dec 09:00 |
| BEN-33 | N13 seven Tier 0 adversarial cases pass | B | BEN-04, **TRU-15, EXE-11, EXE-12 (added)** | Wed 9 Dec 10:00 |
| BEN-34 | N14 scorecard headline (generator change) | B | BEN-16 | Wed 9 Dec 10:00 |
| BIZ-04 | N14 pitch wording, neutrality, only what the benchmark showed | FND | BIZ-01 | Fri 11 Dec |

- After the freeze (Wed 9 Dec 12:00) only fixes and non-code items merge (plan §11), so every code task above lands before it. BIZ-04 is wording, not code, so it can land on 11 Dec. **A code task that misses the freeze is excluded from the release candidate.** If REC-15 or BEN-34 misses it, it is reported so action can be taken.
- Three owners moved (REC-11 and REC-14 to C2; REC-15 to EL) so that C1 is not a single bottleneck. The dates sit behind G1's critical path, but A613 already allows this work to run in parallel with G1.

## 2. What the Steward did, and where the ruling is silent

| Item | What was done |
|---|---|
| **Plan v1.33** | The sixteen rows moved from v1.32's undated section into day sections: new headings for Thu 3, Fri 4, Sat 5, Tue 8 and Fri 11 Dec, and rows added to the existing Mon 7 and Wed 9 Dec sections. The Wed 9 Dec times (09:00, 10:00) are in the task text: the plan dates a row by its day. The REL-03 Need on REL-01 passes the plan checker: REL-01 is in the Mon 7 Dec section, before REL-03. `tasks.csv` and Appendices A and B are regenerated (297 rows, unchanged in number). |
| **Status of the new rows** | `Unassessed`, the generator's default. The Steward wrote "Backlog" about them on docs#264 (its body and READY comment); that was wrong, and the status is as here. |
| **GOV-31** | Its "done when" now names the three documents as the ruling gives them; it needs docs#264 and docs#265 merged, which are not yet. |
| **SEC-16** | Its Need on a Founder restoring the six `ANCHOR_*` secrets is not a task, so the plan cannot carry it in the Needs column; it is in the task text. Until a Founder restores them SEC-16 cannot pass. |
| **SR's conditions on docs#266 (Steward-applied for the Architect to confirm)** | **1 (SEC-16):** its "done when" now says what "confirmed" means: a green weekly run at a named run id, a least-privilege credential, the Environment's required reviewers kept, the restoring Founder named, and IL (who built SEC-14) checking the same run, since SR confirming its own recommendation is not an independent read. The owner stays SR, as A825 says. **2 (BEN-33):** its "done when" states what the delegation cases assert while no delegation is issued (Mode 2 is not built): a session that is not a verified human principal is refused, and a delegation reference is never accepted from a request; neither may pass by doing nothing. **3:** a miss of BEN-33 is reported to the Founders at once, as REC-15 and BEN-34 are (the plan's freeze note says so). **4:** the governing-documents line names SoT v1.12. |
| **Work-in-progress limit (SR, not blocking)** | The dates put five code tasks on Mon 7 Dec and five on Tue 8 Dec, and plan §5 limits each driving founder to 4 open PRs and 2 of them P0. The ruling does not say whether the limit is relaxed for these days. **For the Architect.** The safer reading until then: the limit holds and the owners queue their PRs. |
| **The next steps** | After docs#264 merges, this pull request retargets to `main`, and `main` is merged into docs#265 (the three README pointer lines are adjacent). |
| **Next free ruling** | **A826** |
