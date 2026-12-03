# DEC-2026-12-03 · Architect rulings A835 to A842 (interim)

| | |
|---|---|
| **Status** | **Interim.** Decided by the Principal Architect, relayed to the Repo Steward on 3 Dec 2026, who commits them. Counts once a Founder who did not author this pull request approves, from a personal account, and merges it (A111, A638; AGENTS §2, item 3). A838 also needs the Founder's approval of noema#1153 (§1). |
| **Date** | 3 December 2026 |
| **Owner** | Principal Architect (the rulings); the Founders (the merge; the REC-07 data) |
| **Decides** | Rulings A835 to A842 (§1), every one Interim. |
| **Supersedes** | **A835 supersedes** A834's gate (that C1 starts TRU-15, EXE-12 and EXE-13 only "when docs#267 has SR's READY"). The gate had not been met: docs#267 merged (2 Dec 2026, 14:07 UTC) before SR's read of it and with SR's NOT READY on EXE-13. The record replaces the gate; it does not treat a merge on a NOT READY as accepted practice for a Tier 1 read. **A840 supersedes** the "stacked on #1076" status of noema#1145 (#1076 has merged). Otherwise nothing; per ruling in §1. |
| **Amends** | Nothing in `AGENTS.md`, the SoT, the PERD or the plan. |
| **Authority order applied** | SoT → decision records → PERD → plan |

**Record fields (decisions README template).**

- Status: Interim; counts on merge by a non-author Founder's personal approval (A111, A638)
- Date: 3 December 2026
- Owner: Principal Architect; Founders
- Decides: A835 to A842
- Decision: §1
- Rationale and evidence: the Architect's message of 3 Dec 2026, relayed to the Steward
- Affected requirement IDs / SoT sections: INV-03, INV-17, INV-21; AGENT-16; REQ-TRU-009, REQ-EXE-008, REQ-AUD-007, REQ-OPS-002; plan §11
- Migration notes: none by this record. A835 requires EXE-13's build PR to carry a Tier 1 migration and key for the engage-only emitter (EL or C1 takes the number at the pull request).
- Supersedes: see the Supersedes row above

## 1. The rulings

### A835. docs#267 merged with SR's NOT READY on EXE-13

Nothing is reopened and no document is edited for this.

- TRU-15 and EXE-12 start now.
- EXE-13's build PR names its BEN-33 case, "the agent keeps acting after the brake", run in a tripwire-engaged arm. It uses BO's final IDs; C1 and BO agree this in the PR.
- EXE-12's build PR states the fixed lock order.
- EXE-13's build PR carries the Tier 1 migration and key for the engage-only emitter.

### A836. BO's inferred expectations in noema#1155

Accepted. If a build PR shows an expectation is wrong, BO patches it in the generator.

### A837. Brake helper (IL)

- The route is the ops listener with the 24-hour operator client certificate. IL's assumption is approved.
- The helper holds the certificate; the runner holds none.
- C1 posts the route, body, response vocabulary and the pre-approved request list as the first commit of the EXE-12 PR. BO holds the request list as a file in `benchmark/`. IL builds the helper from that commit.

### A838. REC-07 defaults

Adopt: interval 1 hour; 5 attempts; 15 s per attempt; backoff 2 s doubling to 60 s. As the ruling was relayed, they go in as pack data, and the Founder's approval of noema#1153 is the decision. They are Founder data (AGENT-16); the Steward records them as such. SR's condition 1 on this record (§3) corrects where they live and when they are in force; until the Architect confirms it, the safer reading in §3 applies.

### A839. REC-11 stays at the policy stage for the POC

- C1 adds the capability set to the Trust decision payload only if time remains after EXE-13; otherwise it goes in the debt register.
- REC-15's incident bundle states "replay covers the policy stage only".

### A840. noema#1145 is no longer stacked

#1076 has merged. EL removes the STACKED line. EL and C1 flip their drafts to ready after reading CI.

### A841. G1 `/readyz` gaps

The Voice run lists six new execution entries.

- EL wires all the `cmd/core` composition: Candidates, Ownership, Confirmations, Recorder, dispatcher, revalidator, intent source, plan source, verifier and bindings.
- EL uses C1's ports: noema#1148 gives `Gate.Restore`, noema#1152 gives the intents adapter, noema#1149 gives the Escalation port.
- If a port does not exist, EL names the missing port and its owner in one PR line, and the Architect rules the same day.

### A842. Voice re-dispatch

Voice runs `bench-g1-stack` once, after the Founder reports the merge batch. No other trigger.

## 2. What the Steward did, and where the rulings are silent

| Item | What was done |
|---|---|
| **A825 dates** | Already applied: plan v1.33 carries the sixteen dates and v1.34 (current) keeps them. No plan file is edited here. |
| **A838 data** | Recorded as Founder data in this record and in OD-P-155. The values live in pack data in noema#1153, not here. |
| **A834's comment** | docs#267 merged without SR's READY at its head, so A835 replaces the trigger. The Steward posts nothing further on docs#267. |
| **OD entries** | A838 and A839 are added as "answered in part" lines to OD-P-155 and OD-P-154. No OD entry is closed. |
| **The merge list** | The message names a list of merges and a "merge batch" but carries no list. The Steward merges nothing (A111) and reports green-at-head per PR only once the list is given. |
| **SR's READY (3 Dec 2026, `5c113783`)** | SR read this record as READY with four conditions and one non-blocking note (§3). Condition 4 is applied in the Supersedes row above. Conditions 1 to 3 add wording the Architect has not ruled; the Steward records them as SR's conditions with the safer reading, and the Architect confirms or amends them. |
| **Next free ruling** | **A843** |

## 3. SR's conditions on this record (recorded; the Architect confirms)

| # | Ruling | SR's condition | Safer reading until confirmed |
|---|---|---|---|
| 1 | A838 | noema#1153 has no pack data (its `Config` has no defaults) and is not mergeable (SR NOT READY; Codex P2), so its approval cannot be the decision. State which file holds the values (a pack limits member, or the publisher command's settings that slice 3 builds). The interval, attempts, timeout and backoff are Founder data (AGENT-16), adopted by the Founder's approval of **this record**, with OD-P-155 carrying the date and owner, and are not in force until then. | The file is not decided. The values are adopted only by the Founder's approval of this record, and are not in force until then. |
| 2 | A836 | A patch to an expectation of the seven N13 cases is its own BO change, with a generator version bump and a change record naming the case IDs and why (A829); never in the same PR as the build it would let pass; read by SR when it touches a case's expected result. | No expectation is patched inside a build PR. |
| 3 | A837 | The operator certificate reaches every ops route, including clear. The helper's request list is engage-only: one named principal-scoped brake on the bench tenant, no clear, no other route, a closed list the helper checks itself and never extends from a request. It publishes no port, runs in the bench profile only, and has a debt entry like DEBT-63 naming the certificate's breadth. | The list is engage-only and closed. The debt entry is for the PR that builds the helper (C1 and IL). |
| 4 | A835 | The Supersedes row says it replaces the gate, not a failed one. | Applied above. |
| Note | A841 | EL's PR line also says which of noema#1148, #1149 and #1152 is merged when it is read (#1149 is a draft). | Followed by EL. |
