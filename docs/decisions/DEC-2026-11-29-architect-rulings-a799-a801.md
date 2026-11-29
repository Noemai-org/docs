# DEC-2026-11-29 · Architect rulings A799 to A801 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 29 Nov 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). This pull request is stacked on docs#256 (A769) and merges after it. |
| **Date** | 29 November 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge) |
| **Decides** | Rulings A799 to A801 (§1), every one Interim. |
| **Supersedes** | **A799 confirms** the readings the Steward applied on SR's findings 1 and 2 on docs#256 (`DEC-2026-11-29-architect-rulings-a794-a798` §2), and **replaces** the part of A796 that gave the policy-publisher helper the one-shot's credentials. **A800 closes** OD-P-149. **A801 confirms** the Voice exception for migration reads. Otherwise nothing; per ruling in §1. |
| **Amends** | Nothing in `AGENTS.md`, the SoT, the PERD or the plan. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 29 November 2026
- Owner: Principal Architect; Founders
- Decides: A799 to A801
- Decision: §1
- Rationale and evidence: the Architect's message of 29 Nov 2026, relayed to the Steward
- Affected requirement IDs / SoT sections: INV-12, INV-20, INV-29; AGENT-15, AGENT-16; REQ-RES-004, REQ-EXE-006, REQ-TST-006; SoT §51
- Supersedes: see the Supersedes row above
- Migration notes: A800 adds an additive `cause` member (CONTRADICTION or REVERSAL) to the freeze events' payload; both Founders approve it in the contract pass (AGENT-15). A799 gives IL a narrow database login limited to the publish function. No migration is added by this record.

## 1. The rulings

### A799. SR's blocking findings on docs#256

| Item | Ruling |
|---|---|
| Policy-publisher helper | SR's limits become conditions on IL's `deploy/` PR: bench profile only; no published port; hash-pinned allowlist; one publish per run id; read-only mounts; the narrowest login. |
| Narrow login | If no narrow login exists, IL creates one now, limited to the publish function. DEBT-63 stays open only as a record of that gap. |
| Operator-resolved decision for a reversal freeze | It goes through the operator mTLS listener. The identity comes from the verified certificate's name (INV-12). The decision names the freeze row it clears, and Trust appends it with the Record first. EL builds the route. C1 builds the Trust side. |
| Task id | No new task id is needed. The work runs under RES-04 (Trust side) and EXE-06 (route). |
| Meanwhile | Until the route exists, a reversal freeze stays set, which is the safe outcome. |

### A800. OD-P-149

Freeze events keep their names. A `cause` field (CONTRADICTION or REVERSAL) goes in the payload. No new event types and no rename. It is an additive payload member, and both Founders approve it in the contract pass.

### A801. Voice's migration reads

They count as the independent role read (A463) for those migrations only. §11 is not amended.

## 2. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **docs#256** | Stands as pushed; no further edit (A799). This record is a separate pull request, stacked on docs#256 because OD-P-149 and DEBT-63 exist only there; its first body line says so (A769). |
| **OD-P-149** | Closed with A800: the status line and the answer are recorded; the contract member awaits both Founders' approval in the contract pass. |
| **DEBT-63** | Reworded per A799: IL creates the narrow login now, limited to the publish function; the entry stays open only as a record of that gap. |
| **Task id** | The Steward's note on docs#256 that a task id would be carried to the next plan version is withdrawn: A799 says none is needed, and the work runs under RES-04 and EXE-06. |
| **A801 and the Voice exception** | Recorded: for those migrations only, as listed in `DEC-2026-11-28-architect-rulings-a777-a783`, `DEC-2026-11-29-architect-rulings-a794-a798` and this record; §11 is unchanged. |
| **After the merge** | `AGENTS.md` is unchanged by this record, but docs#256 changes it: the noema copy is re-pointed after docs#256 merges. |
| **Next free ruling** | **A802** |
