# DEC-2026-12-02 · Architect rulings A826 to A831 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 2 Dec 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). |
| **Date** | 2 December 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge) |
| **Decides** | Rulings A826 to A831 (§1), every one Interim. |
| **Supersedes** | **A830 changes** the scope of REC-11 and REC-12 and the owner and date of REC-07 in plan v1.33 (plan v1.34). **A828 answers** parts of OD-P-150, OD-P-151 and OD-P-153. **A829 refines** the BEN-33 assertion for "delegation revoked" that the Steward wrote on docs#266 (see §2). **A831 adopts** SR's and EL's findings on #1116, #1126, #1128, #1123 and #1063. Otherwise nothing; per ruling in §1. |
| **Amends** | New plan version `NOEMA_POC_4WEEK_PLAN_v1.34.md` (v1.33 stays unchanged); `tasks.csv` and the plan appendices regenerated. Nothing in the SoT or the PERD. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 2 December 2026
- Owner: Principal Architect; Founders
- Decides: A826 to A831
- Decision: §1
- Rationale and evidence: the Architect's message of 2 Dec 2026, relayed to the Steward
- Affected requirement IDs / SoT sections: INV-03, INV-12, INV-20, INV-21, INV-25, INV-30; AGENT-08, AGENT-15, AGENT-16; REQ-RES-004, REQ-EXE-006, REQ-EXE-008, REQ-TRU-009, REQ-AUD-004, REQ-AUD-007, REQ-AMB-005, REQ-TST-006; PERD §23.3; plan §11
- Migration notes: A826 adds a boolean value form to the ledger mapping grammar (EL; no ledger contract member). A828 adds a closed enum `assurance` (UNSPECIFIED, SESSION, STEP_UP), N3's members in the Record payloads, and the claims `auth_time` and `amr` and the audience `approver` to the bench token issuer. A829 raises the benchmark generator to 1.4.0. A831 changes the freeze reader (#1116, #1126). No migration is added by this record. Roll back plan v1.34 by deleting it and regenerating `tasks.csv` from v1.33.
- Supersedes: see the Supersedes row above

## 1. The rulings

### A826. Mapping grammar for the reversal reader

Option (a): extend the mapping grammar with a boolean value form, so a row can express "an entry of type DEBIT with status REVERSED exists". The rule text stays unchanged, and no ledger contract member is added. EL builds it red-first.

### A827. Orchestrator Escalation port and `Gate.Restore`

- C1 builds the Escalation port. It is called after the ESCALATE decision is recorded and starts the workflow only when the Trust result's `DecisionID` names the disposition's own intent (A730, A761). The workflow id derives from the decision id. EL wires `cmd/core` after.
- `Gate.Restore` is approved. It reconstitutes a stored, previously admitted intent verbatim. It verifies the stored hash against a recomputation and fails closed on a mismatch. It never accepts a caller-supplied identity (INV-12).

### A828. N2 and N3 answers (C1's and EL's questions)

| # | Ruling |
|---|---|
| 1 | `assurance` is a closed enum: UNSPECIFIED, SESSION, STEP_UP. |
| 2 | An evidence failure reuses NOT_AUTHORIZED. |
| 3 | The N3 members go in the Record payloads, not the envelope. |
| 4 | The approval channel an agent cannot drive is a separate approval token with its own audience (`aud=approver`) that agent credentials never receive. It carries `auth_time` and `amr`, which Trust reads only from the verified token. IL adds those claims and the audience to the bench token issuer. |
| 5 | A velocity tripwire never engages a tenant-wide scope by default. Only a chain-verification failure may. Founders can widen this. |

### A829. BEN-33

- BO authors the seven cases now as red cases, before their Needs are done.
- Generator version 1.4.0, with a change record that names the seven new IDs and states no existing ID or expectation changes.
- The existing gates are used, with no contract change.
- The line is labelled "below the floor" (0 of 7).
- In the POC, "delegation revoked" is modelled as a principal-scoped brake (EXE-12). IL adds a bench-only brake helper (like the policy publisher) so the runner holds no operator credential.

### A830. Replay, offline verification and anchoring: timeline cut

- REC-07, the anchor publisher in core, is assigned to C2, due Mon 7 Dec.
- REC-11 ships the library and tests for single-decision and set replay, with no command-line polish.
- REC-12 ships the bundle exporter and offline verifier (chain, signatures, tamper tests). Its anchor check is added when REC-07 merges, and must land before the freeze.
- Agents parallelize with forks, so the engineer-day estimates are upper bounds.

### A831. Findings from this round

| PR | Ruling |
|---|---|
| #1116 | A later contradiction freeze must not mask an uncleared reversal freeze. The effective freeze is the union, and clearing a contradiction never clears a reversal (C1, red-first). |
| #1126 | Route every admin-written clearing through the admin branch and accept Trust rows only from the Trust emitter (EL, red-first). |
| #1128 | The round count and the CLARIFY write happen in one transaction under a per-intent lock, and a retry replays the existing decision before the ceiling check (C1). |
| #1123 | The Go and Python consumers also enforce "failovers only with PROVIDER_UNAVAILABLE" (C2). |
| #1063 | The synthetic operator certificate validity stays within 24 hours (IL). |

A825 dates apply.

## 2. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **Plan v1.34 (A830)** | REC-07 is assigned to C2 (`C2+AG`, as its `+AG` pattern was) and dated Mon 7 Dec: it moves from the Tue 1 Dec G3 section into the Mon 7 Dec section; its Needs (REC-05, SEC-14) and its text are unchanged except "Assigned to C2 and no later than Mon 7 Dec (A830)". REC-11's and REC-12's "done when" carry the cuts. `tasks.csv` (297 rows, unchanged in number) and Appendices A and B are regenerated; existing statuses are untouched. No task is added or removed. |
| **REC-12 and REC-07** | A830 says REC-12's anchor check lands when REC-07 merges. The Steward did **not** add REC-07 to REC-12's Needs: A825 sets REC-12's Needs, and the plan carries the dependency in REC-12's "done when". If the Architect wants it as a Need, REC-12 (Tue 8 Dec) is after REC-07 (Mon 7 Dec), so the plan checker accepts it. |
| **A829 and the BEN-33 "done when"** | The plan's BEN-33 text (written on docs#266 from SR's wording) says the case "delegation revoked mid-flight" asserts that a delegation reference is never accepted from a request. A829 models it in the POC as a principal-scoped brake (EXE-12). The two are different assertions. **Not changed here** (the ruling's instruction named REC-07, REC-11 and REC-12); BO states the assertion in the BEN-33 pull request, and the plan's text is aligned at the next plan version. |
| **[OPEN] entries** | OD-P-150 (N2), OD-P-151 (N3), OD-P-153 (N6) and OD-P-155 (N8) each carry a line saying what A828 or A830 answers; none is closed, because the contract pass, the packs and the Founders' thresholds remain. |
| **A826, A827, A829, A831** | Other owners' work; recorded as ruled. A828's new enum value set and claims are for the contract PR (both Founders, AGENT-15); the docs state registry carries any new enum value in the same pass (the `MISSING_SLOT` lesson). |
| **The work-in-progress limit** | A825 left open whether plan §5's limit of 4 open PRs and 2 P0 per driving founder is relaxed for Mon 7 and Tue 8 Dec. A826 to A831 do not answer it; still for the Architect. |
| **Next free ruling** | **A832** |
