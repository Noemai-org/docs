# DEC-2026-12-02 · Architect rulings A832 to A834 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 2 Dec 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). |
| **Date** | 2 December 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge) |
| **Decides** | Rulings A832 to A834 (§1), every one Interim. |
| **Supersedes** | **A834 supersedes** A819's "after G1's critical PRs" for TRU-15, EXE-12 and EXE-13, because the A825 dates apply and the freeze is Wed 9 Dec 12:00. Otherwise nothing; per ruling in §1. |
| **Amends** | Nothing in `AGENTS.md`, the SoT, the PERD or the plan. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 2 December 2026
- Owner: Principal Architect; Founders
- Decides: A832 to A834
- Decision: §1
- Rationale and evidence: the Architect's message of 2 Dec 2026, relayed to the Steward
- Affected requirement IDs / SoT sections: INV-03, INV-12, INV-25; AGENT-08, AGENT-15, AGENT-16; REQ-TRU-009, REQ-EXE-008, REQ-OPS-002; plan §11
- Migration notes: A832 adds a forward-only migration (Tier 1; Voice's independent read, A801): a column `approval_jti` on the confirmation resolution row and a unique index on `(tenant_id, approval_jti)`; no new table, no new grant. A833 adds an optional `distinct_principals` member to a tripwire rule (additive, both Founders, AGENT-15). No migration is added by this record.
- Supersedes: see the Supersedes row above

## 1. The rulings

### A832. The once-only `jti`

It lives as a column on the confirmation resolution row, with a unique index on `(tenant_id, approval_jti)`. The insert is atomic with the resolution write, so a replay hits the unique constraint rather than a code check. It needs no new table and no new grants. It is a forward-only migration (Tier 1), and Voice does the independent read.

### A833. `distinct_principals` shape

Accepted as proposed, as an optional member of a tripwire rule: at least N distinct verified principals within a window. Any rule that engages a scope wider than a principal must use it. The thresholds are Founder data (AGENT-16).

### A834. Timing

A819's "after G1's critical PRs" is superseded by the A825 dates, because the freeze is Wed 9 Dec 12:00. C1 starts the TRU-15, EXE-12 and EXE-13 builds as soon as docs#267 has SR's READY, stacked on in-flight PRs where needed (A769). Dates: TRU-15 and EXE-12 Mon 7 Dec, EXE-13 Tue 8 Dec.

## 2. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **The A834 trigger** | The ruling says: when docs#267 has SR's READY and a non-author Founder merges it, the Steward tells C1 in the PR comment. **Not yet done:** docs#267 is open (C1's design PR, head `391af358` at 2 Dec 2026; SR's read at an earlier head said no blocker for a draft that decides nothing, and C1 pushed a revision). The Steward posts the comment on docs#267 when it is merged, and not before. |
| **OD entries** | `docs/open-decisions.md` is not edited here: docs#267 edits it, and two pull requests on one file conflict. The Steward adds A832's and A833's "answered in part" lines to OD-P-150 and OD-P-153 after docs#267 merges, unless C1's design already carries them. |
| **A832, the migration** | Tier 1. Migrations are numbered by A809 and later rulings (#1098 is 0046, #1124 is 0047, #1118 is 0048); the number of this one is for EL or C1 to take at its pull request. |
| **A833** | The tripwire rule shape (OD-P-153) now has its first member; the thresholds stay Founder data and none is stated here. |
| **Next free ruling** | **A835** |
