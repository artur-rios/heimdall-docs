---
title: 'Customer accounts'
linkTitle: 'Customer accounts'
weight: 48
description: 'UC-74, UC-75, UC-80 to UC-82 and UC-84 — inviting a customer, the account and its plan, the scopes it pays for and their limits, what deleting a customer takes, free plans, and forgetting a stranded checkout.'
---

A **customer** is a Scope Admin who holds a **customer account**. The account pays for the scopes the customer
creates, and its plan sets how many scopes and users they may have. It is on no plan, on a plan a System Admin granted free, or on a plan
it pays for through a payment provider (see [Billing](../billing/)).

## Plans

The migration seeds three plans (**FR-BI-01**):

| Plan | Code | Scopes | Users |
| --- | --- | --- | --- |
| Starter | `starter` | 1 | 1,000 |
| Growth | `growth` | 5 | 10,000 |
| Scale | `scale` | 20 | 50,000 |

**Scopes** are the account's billed scopes that are not logically deleted. **Users** are the live `User`
persons who belong to one of those scopes, plus their non-deleted Google users, pooled across the scopes. The
customer, their co-owners and applications do not count.

## Inviting a customer — UC-64, UC-74

Every Heimdall invitation now has a **kind** (**FR-RI-25**). `POST /api/system/registration-invitations` takes
`{ kind, emails, lifetimeInSeconds?, complimentaryPlan?, complimentaryUntil? }`, where `kind` is `systemAdmin` or
`customer`. A missing or unknown kind answers `400` "Choose the invitation's kind: systemAdmin or customer." A
scope's invitations are always `ScopeUser` and take no kind.

A customer invitation may carry a free plan (`complimentaryPlan`, a plan code) and its last moment
(`complimentaryUntil`, in the future). Sending one marks the address's waiting-list entry as invited.

The email links to `HEIMDALL_CUSTOMER_INVITATION_URL?code=…`, heimdall-ui's `/customer-sign-up`. Without that
setting the email carries the code alone.

```mermaid
sequenceDiagram
    autonumber
    actor C as Visitor
    participant UI as heimdall-ui /customer-sign-up
    participant API as heimdall-api
    participant DB as PostgreSQL

    UI->>API: POST /api/auth/invitations/check {code, kind: customer}
    API-->>UI: 200 {valid}
    C->>UI: Name, email, password, Create account
    UI->>API: POST /api/auth/customer-registration {name, email, password, invitationCode}
    API->>DB: BEGIN — check Heimdall's mode and the code (Customer only)
    API->>DB: Insert a verified ScopeAdmin with no scope, and their account
    API->>DB: Spend the code; delete the address's waiting-list entry — COMMIT
    API-->>UI: 201
```

- The account starts `NoPlan`, or `Active` on the invitation's free plan.
- Only a `Customer` code registers a customer. A code of another kind is answered as an invalid one, and
  `POST /api/auth/invitations/check` with `kind: customer` answers `valid: false` for it, never `400`.
- A customer signs in with no scope yet (AF-11e). Their token carries `customerAccount: "true"`, which tells
  heimdall-ui to offer the customer screens.

## The account — UC-75, UC-81

An account belongs to at most one Scope Admin, its **holder**, and has a status: `NoPlan`, `Active`, `PastDue` or
`Suspended`. `PastDue` is set by Moneta's events or an ended free plan ([Billing](../billing/)); `Suspended` is set by Moneta's suspension or by the billing pass when a grace period ends ([Missed payments](../missed-payments/)). An account is **in
force** when it is `Active` on a plan, has a holder, and is not on a free plan that has ended (**FR-BI-02**).

| Request | Who | Answer |
| --- | --- | --- |
| `GET /api/customer-account` | The holder | Their account: status, plan, free plan end, scopes and users against the limits, and its subscription's cycle, period end and whether it ends then (`cancelsAtPeriodEnd`) |
| `GET /api/customer-accounts?status=&pageNumber=&pageSize=` | System Admins | Every account, oldest first, by **effective** status, with `pendingCheckout` and `pendingCheckoutAt` (below) |

The effective status is what the rules act on: an `Active` account whose free plan has ended reads as `pastDue`
(until the billing pass starts its grace period), and one whose holder is gone reads as `noPlan`.

## A customer's scopes and limits — FR-BI-04 to FR-BI-06

A customer creates scopes with `POST /api/scopes`, naming no other owners. Each is billed to their account
and owned by them alone; co-owners are invited afterwards. A customer can update and logically delete only
the scopes their account pays for.

Scope names are unique without regard to case **within each paying account**, and separately among unbilled
scopes, so one customer cannot learn another's scope names by colliding with them. A logically deleted scope's
name still counts.

The plan's limits are checked on every way in:

| What | Refused while | Answer |
| --- | --- | --- |
| A customer's new scope | The account is not in force, or is at its scope limit | `403` "Your account has no active plan." or "Your plan's scope limit is reached." |
| A new user in a billed scope — created by an owner (UC-06), confirmed after self-registration (UC-47), registered by invitation (UC-68), or a Google sign-up (UC-25) | The account is not in force, or is at its user limit | `403` "This app isn't accepting new accounts right now." to an anonymous caller; "Your account has no active plan." or "Your plan's user limit is reached." to an owner or a System Admin |

Existing users keep signing in, and Google users keep signing in again. An invitation refused this way is not
spent. Unbilled scopes have no limit. Requests that arrive at the same moment may pass a limit by one: the
limit bounds billing, not safety.

## Deleting a customer — FR-BI-07

Deleting or erasing a person takes with them the billed scopes nobody else owns, whichever account pays for
them. Any other owner who isn't deleted keeps a billed scope, even one whose processing is restricted or whose
erasure is pending:

- A **logical deletion** (UC-09) or an **erasure request** (UC-42) logically deletes those scopes, with
  everything in them, and leaves the person's account with no plan.
- A **hard deletion** (UC-10), or the anonymisation that completes an erasure, hard-deletes them.
- A scope the person's own account pays for, with another owner, **stays, frozen**. Its users keep signing in,
  but it takes no new users, because the account has no plan in force. The account is **frozen** from the
  person's logical deletion or erasure request on: it takes no free plan, and its scopes can be moved to an
  owner's account. Once the person is hard-deleted the account is kept, without a holder, while a frozen scope
  remains, and deleted otherwise.
- A scope another account pays for, with another owner, is left as it is.
- An **unbilled** scope the person alone owns still refuses a deletion, as before (NFR-12). An erasure request
  is recorded all the same, and waits until each such scope has another owner.

The person, or a System Admin, reads what a deletion would take first:

| Request | Who |
| --- | --- |
| `GET /api/persons/me/deletion-impact` | The person, also from a restricted session |
| `GET /api/persons/{id}/deletion-impact` | System Admins |
| `GET /api/persons/{id}/deletion-impact?permanent=true` | System Admins, before a hard deletion |

The answer lists the scopes that would be **deleted**, each with its user and application counts; those of the
person's own account that would stay **frozen**, each with its other owners; and those that **block** the
deletion. It uses the same rule the deletions use. With `permanent=true` it answers for a hard deletion, whose
purge also takes the logically deleted billed scopes the person alone owns, and counts every member of each,
deleted or not. heimdall-ui shows it in every deletion's confirmation. It
keeps a System Admin's deletion from being confirmed while a scope blocks it, and lets an erasure request
through, saying that it waits for another owner.

The holder of the account that pays for a scope can't be removed from its owners: `409` "The account paying
for this scope can't be removed." (**FR-BI-08**).

## Moving a frozen scope — UC-82

A System Admin bills a frozen scope — one whose paying account's holder is gone, logically deleted or suspended
for erasure — to the account of one of its remaining owners: `PUT /api/scopes/{scopeId}/customer-account`
`{ accountId }`.

```mermaid
sequenceDiagram
    autonumber
    actor A as System Admin
    participant API as heimdall-api
    participant DB as PostgreSQL

    A->>API: PUT /api/scopes/{scopeId}/customer-account {accountId}
    API->>DB: BEGIN — lock the scope, then the old and target accounts (ascending id)
    API->>API: Account frozen? (409)
    API->>API: Target's holder a live owner? (409) Suspended? (402) In force, below its scope limit? (403) Name free there? (409)
    API->>DB: Bill the scope to the target; delete the old account if holderless and empty — COMMIT
    API-->>A: 200 {id, name, customerAccountId}
```

A scope's view and listing carry `customerAccountId` and `customerAccountFrozen`. That is how a client tells a
frozen scope apart, and heimdall-ui offers **Move to account** on it. An unbilled scope answers `409` "This scope
isn't billed to a customer account.", and one whose account still has its holder `409` "This scope's account
still has its holder." A target account that is suspended answers `402` "This account is suspended."; the checks run
under the accounts' locks, so a move never lands on an account the billing pass is suspending at that moment.

## Free plans — UC-80

| Request | Effect |
| --- | --- |
| `POST /api/customer-accounts` `{ personId, plan?, until? }` | Opens an account for an existing Scope Admin; with a plan, on that plan free |
| `PUT /api/customer-accounts/{accountId}/complimentary` `{ plan, until? }` | Puts the account `Active` on the plan, free, until `until` or with no end |
| `DELETE /api/customer-accounts/{accountId}/complimentary` | Ends the free plan; the account becomes `PastDue` with the cause `grantEnded`, which starts its grace period ([Missed payments](../missed-payments/)) |

Opening an account for someone who is not a Scope Admin answers `400` "A customer account is for a Scope
Admin."; one who already holds an account answers `409` "This person already has a customer account." A grant to
an account without a holder answers `409` "This account has no holder.", and to a frozen one `409` "This
account's holder is deleted; move its scopes instead." A grant to an account that still has a subscription with
the configured payment provider (a past-due one, say, whose card the provider keeps retrying) answers `409` "This
account has a subscription. The customer cancels it first, at Billing.", so the customer is never charged on a free
plan; a subscription left at a provider Heimdall no longer uses, or any while billing is off, doesn't block the grant, and the API logs a warning
naming it, for the operator to cancel there. A grant and its ending lock the account, so they never overwrite the
billing pass or a provider event working on it at the same moment. An end date without an offset is taken as UTC. When a free plan's end passes, the account reads as `pastDue` until the billing pass starts its grace period
([Missed payments](../missed-payments/)). Every one of these writes, and the move, is audited.

## Forgetting a pending checkout — UC-84

An account remembers the last checkout its holder started until a Moneta event settles it, and a new checkout first
asks Moneta where that one stands: while it is paid, **Subscribe** answers `409` "Your payment is being confirmed.
Check Billing again in a few minutes." ([Billing](../billing/)). A checkout opened before the webhook secret was
rotated never settles: its event carries a reference proof the new secret can't verify, so it is recorded with no
account, and so would its cancellation be. A System Admin frees the customer:

1. Refund the payment and cancel its subscription **in Moneta**. Heimdall can't reach that subscription; skip this
   and the customer pays for it beside the plan they check out next.
2. Forget the checkout: `DELETE /api/customer-accounts/{accountId}/pending-checkout`, or **Forget pending checkout**
   on the account's row in heimdall-ui (**System settings → Customer accounts**).
3. The customer subscribes again from **Billing**.

```mermaid
sequenceDiagram
    autonumber
    actor A as System Admin
    participant API as heimdall-api
    participant M as Moneta
    participant DB as PostgreSQL

    A->>API: DELETE /api/customer-accounts/{accountId}/pending-checkout
    API->>DB: Read the account (a pending checkout at Moneta, no subscription)
    API->>M: Where does the checkout stand?
    M-->>API: Paid, failed, expired or canceled
    API->>DB: Clear it, if it is still the one asked about and no subscription arrived
    API-->>A: 200 {account}
```

`GET /api/customer-accounts` and the holder's own `GET /api/customer-account` carry `pendingCheckout` (whether
there is one, `false` while billing is off) and `pendingCheckoutAt` (when it was started, `null` when unknown); the
checkout's id is never sent.

| Answer | When |
| --- | --- |
| `200` "The pending checkout was forgotten. The customer can check out again." | Moneta says nothing more can be paid through it |
| `409` "The checkout is still open. The customer can check out again, which cancels it." | It is open: the customer isn't stuck, and forgetting it would let them pay it and a new one too |
| `409` "The checkout's payment is being processed. Try again later." | Its payment is under way |
| `409` "This account has no pending checkout." | None, or only one a provider no longer configured gave |
| `409` "This account has a subscription, so it has no pending checkout." | The subscription's event already forgot it |
| `409` "The account changed meanwhile. Reload and try again." | Its subscription arrived, or the customer started another checkout, while Moneta was asked |
| `404` "Customer account not found." | No such account |
| `503` "Billing isn't available right now. Try again later." | Billing is off, or Moneta couldn't say where the checkout stands; a state Heimdall doesn't know is never guessed |

The write clears the checkout's columns alone, and only while the account is as Moneta was asked about, so an event
or a checkout landing at the same moment is never undone. The request is audited with the account as target, and
the checkout it forgot as `PendingCheckoutForgotten:<checkoutId>`. If Moneta no longer knows the checkout (it keeps
answering `503`), the operations guide's last resort is the database, by hand.

## Inviting from the waiting list

In heimdall-ui, **System settings → Waiting list** selects entries and **Invite selected** opens Heimdall's
invitation form with their addresses, the kind Customer. The list shows each entry's `invitedAt`, and
`GET /api/waiting-list?invited=false` keeps only the entries not invited yet. See
[Waiting list](../waiting-list/).
