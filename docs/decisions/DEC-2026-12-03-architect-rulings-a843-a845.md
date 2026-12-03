# DEC-2026-12-03 · Architect rulings A843 to A845 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 3 Dec 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). |
| **Date** | 3 December 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge) |
| **Decides** | Rulings A843 to A845 (§1), every one Interim. |
| **Supersedes** | **A843 supersedes** the relayed form of A838 on two points: the decision basis (the Founder's approval of noema#1153) and the place of the values ("pack data" in noema#1153). Otherwise nothing; per ruling in §1. |
| **Amends** | Nothing in `AGENTS.md`, the SoT, the PERD or the plan. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 3 December 2026
- Owner: Principal Architect; Founders
- Decides: A843 to A845
- Decision: §1
- Rationale and evidence: the Architect's message of 3 Dec 2026, relayed to the Steward; SR's conditions 1 to 3 on docs#270, section 3 of that record
- Affected requirement IDs / SoT sections: AGENT-16; REQ-AUD-007; REQ-TST-006
- Migration notes: none
- Supersedes: see the Supersedes row above

## 1. The rulings

The Architect confirms SR's three conditions on docs#270 as SR worded them. Nothing needs amending, and §3 of `DEC-2026-12-03-architect-rulings-a835-a842` (docs#270) stands.

### A843. REC-07 defaults (A838, SR's condition 1)

- The decision basis is the Founder's approval of docs#270, not of noema#1153.
- The values are not in force until docs#270 merges.
- The file that holds them is a pack-data file. C2 adds it in noema#1153 at the path PERD §64.2 gives for runtime config, and names the path in the PR body. It needs no further decision.
- OD-P-155 stays as the Steward updated it in docs#270.

### A844. Expectations (A836, SR's condition 2)

A build PR never patches a BEN-33 expectation. A wrong expectation gets its own BO PR with a change record in the generator README.

### A845. Brake helper request list (A837, SR's condition 3)

The request list is engage-only and closed. The helper's build PR owes a debt entry for that limit. IL carries it.

A841 stays as the Steward recorded it for EL.

## 2. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **Order of merge** | This record cites `DEC-2026-12-03-architect-rulings-a835-a842` by name, not by link, because docs#270 has not merged. A843 takes effect only when docs#270 merges (A843, second bullet). |
| **Shared files** | `docs/open-decisions.md` is not edited here (docs#270 carries OD-P-155). The decisions README row may need a merge of main after docs#270 merges. |
| **The pack-data path** | Not stated here: the Architect points to PERD §64.2 and C2 names the path in the noema#1153 PR body. |
| **Review request** | The Steward asked Codex and SR on docs#270 to re-read it at `9d752f2d`. |
| **Next free ruling** | **A846** |
