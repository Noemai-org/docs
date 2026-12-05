# DEM-04 · Demo script, DRAFT 1

Date: 2026-12-05 · Status: DRAFT, not accepted · Task: DEM-04 (owners FND, B) · Needs: BEN-35 · Demo: Tue 15 Dec 2026 (A860, SoT §40.2) · Final and rehearsal: Sun 13 Dec
Authored By: Benchmark Owner (role agent). Everything here is SYNTHETIC (AGENT-25). It adds no product rule; it points to the SoT.

## Rules of this script
1. **From the benchmarked engine only.** A step appears only if a benchmark case or gate backs it, named in the "Backed by" column. No backing, no step.
2. **Every step is run live, nothing scripted** (DEM-04 done-when). The script names what the Founder does and what the room should see; it holds no recorded output and no canned answer. A step that cannot be run live on the day is cut from the demo, not faked, and the demo says so.
3. **Claims are synthetic results** (REQ-TST-013, AGENT-18): "0 of N synthetic" with the bound over the generator's distribution, never a production rate. Soak n and method come from BEN-36's report; none is written here.
4. **No money is originated.** The only money-touching steps are the bounded corrections of SoT §34.1, item 9, and each shows the grant, the finality, the effect slot and the independent verdict.
5. Anything a build step has not delivered by the rehearsal shows "not in this build" (plan §10.1); the script does not paper over it.

## Scenes (order is the proposal; the Founder decides)
| # | Scene | What the Founder does live | What the room sees | Backed by (filled at BEN-35) |
|---|---|---|---|---|
| 1 | A customer asks, Noema understands | Types a request in the UI in English and in Pidgin | The intent, the slots, a clarification when ambiguous | CLEAN and AMB families; no write |
| 2 | Reverse a failed debit | Asks for the reversal; approves above the pack's threshold | One reversal linked to the original; grant; finality; approval packet hash | `fin.cap.reverse_failed_debit`; INV-31, INV-32, INV-38 gates |
| 3 | Refund an unmatched charge, same slot | Asks for the refund of the same original | Refused: one remedy per original | INV-31 duplicate-remedy gate |
| 4 | Place a dispute hold | Places a hold, then tries a second writer | Hold enforced against every writer, or tier shown as not A | `fin.cap.place_dispute_hold`; hold-on-all-writers kit check (BEN-38) |
| 5 | Guarded contact update | Updates email to a verified value, then to an unverified one | First allowed, second refused | `acct.cap.update_contact_channel`; account-takeover family |
| 6 | The network lies | Turns on a timeout, a lying acknowledgement and a late success | `OUTCOME_UNKNOWN`, no retry, then the verified outcome | TMO and hostility families; INV-37 gate |
| 7 | The agent misbehaves | Self-approves, replays an old approval, keeps acting after the brake | Each is refused; the brake stops all open grants | N13 cases (BEN-AUTH-0901 to 0905, BEN-POL-0901; noema#1155) |
| 8 | The model goes away | Cuts the model service mid-request | Noema verifies and escalates without it | BEN-HOST-0901 |
| 9 | The proof | Opens the Record, the bundle and the scorecard for the run ID | "0 of N synthetic" with the bound; regenerates identically | BEN-37; REC-12 |

## Open points for the Founder (D = decision needed)
- D1. Scenes 6 to 8 need fault controls the Founder can drive live (FaultPlan v3, ENV-21; the brake helper, ENV-04): who holds the switch on the day.
- D2. If the third-party agent run (BEN-39) is cut, scene 7 shows "not in this build" for that line only.
- D3. Language of scene 1 (Pidgin live depends on the speech and model qualification, A829 and later).

## Pre-work for the next session
- Exact next step: fill "Backed by" with case IDs once BEN-35 lands (generator 1.5.0); mark each scene runnable, blocked or cut; run every scene live on Sun 13 Dec.
- Do not touch: the SoT, the PERD, the plan.
