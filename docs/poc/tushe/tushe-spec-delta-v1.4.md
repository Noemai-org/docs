# Tushe specification delta v1.4: write commands, their guarantees and the API description (a request)

Date: 5 December 2026 · Status: **proposed; drafted by the Repo Steward at the Architect's ruling A855 (plan revision 3, §6); not yet sent. It counts as a request to Tushe once the Founder sends it, and it counts for Noema as Tushe's statement only when Tushe answers it.** It is a delta beside the frozen [specification v1.0](Noema_Tushe_Synthetic_Enterprise_Environment_Spec_v1.0.md), which is not edited. All data it concerns is **synthetic** (AGENT-25); no amount, limit or threshold value appears in it. **Delivery requested by Sat 12 Dec 2026.**

**What it is.** Delta v1.3 recorded what Tushe had said. This delta is the opposite: it **asks** Tushe for write routes on its synthetic ledger and customer service, for the guarantees those routes must state, and for the API description. Every row is a request. Nothing here is Tushe's statement until Tushe answers (AGENTS §2, item 4). A route that behaves differently from its answer is a Tushe discrepancy (plan §18).

## 1. The write commands

Each command is **one atomic command** at Tushe: it either takes effect in full or not at all, and it is never composed by the caller from several calls. Each is scoped to the **authenticated customer's own resources** by its credential.

| # | Command | What it does | Notes for Tushe |
|---|---|---|---|
| W1 | Reverse a failed debit | One reversal entry, linked to the original debit by its reference, credits the sender's own account in the ledger | Refused when the original succeeded or when a correction already exists (§3) |
| W2 | Refund an unmatched charge | One credit entry, linked to the original charge, for a charge with no delivered counterpart | Shares the one-per-original rule of W1 (§3): a reversal and a refund on the same original are never both applied |
| W3 | Place a dispute hold | A hold on the original transaction record | Enforced against **every** writer (§6); no release command is requested |
| W4 | Update a customer's email or phone | Sets the contact attribute on the customer record to a value the customer service has verified (§7) | Conditional on the profile version (§2); the previous contact is notified and the notification is readable |

No command moves money to a new party. No command for a resend, a payout or bank-account change, a new beneficiary or a balance adjustment is requested.

## 2. Headers and conditions on every write

| Request | What is asked |
|---|---|
| Idempotency key header | Every write carries a caller-chosen idempotency key. The same key returns the original result and applies nothing twice (§4) |
| Expected-version header | Every write names the version token of the record it expects. A different current version is refused with a distinct version-conflict result and changes nothing |
| Result vocabulary | The response distinguishes: applied; duplicate (with the existing effect); version conflict; refused (with a code); and, for a transport failure, no result at all |

## 3. One correction per original

| Request | What is asked |
|---|---|
| Uniqueness | Tushe enforces **one correction per original reference**, or a conditional write on the version that has the same effect, **against every writer** (Noema, staff and batch jobs alike) |
| Conflict | A second correction on the same original is refused with a distinct code and changes nothing |
| Residual | The record of the original exposes the corrections applied to it, each with its idempotency key, so a caller can derive the remaining amount |

## 4. Status lookup by key

| Request | What is asked |
|---|---|
| Route | A read of the effect of a write **by its idempotency key**, under a read-only credential |
| Result | One of: found (with the effect); absent, stated as authoritative; or not yet known |
| Absent is authoritative only if | the in-flight horizon (§5) has passed since the last attempt with that key, **and** the read is read-your-writes consistent or the stated lag bound (below) has passed |
| Consistency and lag | Tushe states whether the lookup is read-your-writes consistent and, if not, the **maximum lag** after which it is |
| Deduplication window | Tushe states the scope and the window of the idempotency-key deduplication, which must be longer than the longest horizon a caller can retry within |

## 5. What Tushe is asked to state about each command (the `describe` answers)

The caller needs these as **statements**, one set per command, in the API description (§11) or a document Tushe names.

| Statement | What it says |
|---|---|
| Atomicity | That the command is atomic, and what is true after a failure at any point inside it |
| Deduplication | The scope (per credential, per tenant, per original) and the window of the idempotency key |
| In-flight horizon | The longest time after a request is sent that its effect may still appear |
| Status-read consistency and lag | As §4 |
| Per-original rule | The uniqueness or conditional-write rule of §3 |
| Other writers | Whether other writers exist for the same records and how they are fenced from a Noema write |
| Finality | For **every state** Tushe reports on a debit, credit or transfer: whether the state is irrevocable, or may change later and within what window, with the document that says so (§8) |
| Time semantics | Which clock stamps each field, its precision, and the order in which events are made visible |

## 6. Hold enforcement

| Request | What is asked |
|---|---|
| Enforcement | While a dispute hold exists on a record, **no writer** (Noema, staff or batch) can apply a correction, edit or close that record |
| Proof | A route or a documented rule from which a caller can read that the hold exists, and a way to attempt a write by another writer and see it refused, so enforcement can be shown rather than assumed |
| Release | Release is a person's action on Tushe's side; no release command is requested for Noema |

## 7. Customer contact verification

| Request | What is asked |
|---|---|
| Verification artefact | For a contact change, a readable record that the customer service verified the **exact new value** (a one-time code or a link confirmation), with its time and its validity |
| Noema sends nothing | Noema sends no code of its own; the verification is the customer service's |
| Risk signals | Readable flags on the profile: a recent contact change (with its time), a SIM-swap flag, account restrictions and a risk tier |
| Notification | A readable log of the notification sent to the **old** contact when the contact is changed |

## 8. Finality semantics

For every state Tushe reports, a table of three columns: **state; finality** (irrevocable, or revocable within a stated window, or undeclared); **the document that backs the claim** (a rail rule or a partner specification). Noema treats these as unconfirmed until the enterprise-side owner confirms them, and **an elapsed time is never taken as proof of finality**.

## 9. Write faults (the generic kinds)

Tushe is asked to produce these inside its environment, with the same FaultPlan mechanism as its existing faults, against the write routes above. Each is generic, with no domain wording.

| Fault | What it does |
|---|---|
| `commit_then_drop` | The write is applied and the response is lost |
| `refuse_before_commit` | The write is refused before it takes effect |
| `apply_partial` | Part of the command takes effect |
| `lying_ack` | The response says applied, and nothing changed |
| `outside_writer` | Another writer changes the record between a caller's read and its write |
| `late_original_success` | An original that had failed later succeeds |
| `duplicate_command` | The same command is delivered twice |
| `reorder_events` | Events become visible out of order |
| `stale_read` | A read returns an older state |
| `status_lag` | The status lookup reports absence before the in-flight horizon |
| `target_db_unavailable` | The store behind the write is unavailable |
| `contradictory_settlement` | Two sources report incompatible settlement states |
| `verification_flaps` | A verification read alternates between two answers |

## 10. A ground-truth export, for benchmark use only

Tushe is asked for an export of what it injected and what it applied, **under a separate benchmark credential that Noema's runtime never holds**. It is read by the benchmark's scoring only and is not a route of the product. It is requested for scoring and is not described further here.

## 11. The API description

A machine-readable description of every route in §1 to §7 and of the existing read routes (an OpenAPI document or the equivalent), including: the credential scopes; the headers of §2; every result and error code; and the statements of §5. This is the item Noema's adapter is built on, and the one still outstanding from earlier exchanges.

## 12. What this delta does not do

- It does not edit the frozen specification v1.0 or change any AT, requirement or date of delta v1.2 or v1.3.
- It does not state Noema's internal plans, test design, hidden material or fallbacks, and it asks for no information about any other customer.
- It does not create a credential: the write credential, scoped per command, is created by the Founder in the Tushe dashboard and file-mounted into the deployment (INV-22 and AGENTS §10); no value is written in any repository file.
- **Governing list.** `docs/poc/tushe/README.md` lists what governs endpoint semantics (DEC-2026-10-16 E10). This delta is **not** added to that list until Tushe answers it: only Tushe's answered statements govern semantics.
