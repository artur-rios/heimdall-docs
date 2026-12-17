---
title: 'Missed payments'
linkTitle: 'Missed payments'
weight: 51
description: 'FR-BI-20 to FR-BI-24 — what happens when a customer stops paying: Moneta''s retries and suspension, the grace period of an ended plan, who a suspended scope refuses, the emails, the deletion, and how paying restores everything.'
---

When a customer stops paying, Heimdall does not cut them off at once (**FR-BI-20** to **FR-BI-24**). A **failed
payment** is Moneta's to handle: it retries the card and emails the customer, and after 14 days unpaid it suspends
the subscription, which suspends the account. An **ended subscription or free plan** gets Heimdall's own **grace
period**, in which the scopes keep working, and then the account is **suspended**. When it stays suspended long
enough its scopes are **deleted**. Paying, or a free plan granted by a System Admin, restores everything at any
point before the deletion.

Time moves the account in one place: the **customer billing pass** (`customer-billing`), which runs every hour and
never calls Moneta. The [billing](../billing/) webhook moves it too, on Moneta's events.

## The timeline

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> PastDue: payment failed (Moneta retries, no grace)
    Active --> PastDue: subscription ended, free grant ended (grace)
    PastDue --> Suspended: Moneta suspends, 14 days unpaid
    PastDue --> Suspended: grace ends
    PastDue --> NoPlan: grace ends, nothing billed
    Suspended --> NoPlan: deletion, scopes deleted
    PastDue --> Active: paid or granted
    Suspended --> Active: paid or granted
```

The grace period of an ended subscription or free plan:

| Moment | What happens | Email to the holder |
| --- | --- | --- |
| Day 0 | The grace period starts, on an ended subscription or an ended free grant. The account is `PastDue` | "Your subscription has ended" or "Your free plan has ended", by the cause |
| 7 days before the grace ends | Nothing changes | "7 days left to keep your scopes working" (the days actually left) |
| 2 days before the grace ends | Nothing changes | "2 days left to keep your scopes working" (the days actually left) |
| Grace ends (`HEIMDALL_BILLING_GRACE_DAYS`, default 14) | The account is `Suspended`, with its deletion date | "Your account is suspended" |
| 30 and 7 days before the deletion | Nothing changes | "30 days until your scopes are deleted" and "7 days until your scopes are deleted" (the days actually left) |
| Deletion (`HEIMDALL_BILLING_DELETION_DAYS` after the deletion date was set, default 90) | The scopes billed to the account and everything in them are deleted; the account survives with no plan | "Your scopes have been deleted" |

- **What starts the grace period.** An ended subscription (the customer canceled at Moneta) or an ended free
  grant. A System Admin's ending starts the grace period at once. When the end date passes, the pass starts it,
  counting from when the pass runs, so a grant that lapsed long ago still gets a whole one. During grace the
  account keeps its plan, its scopes keep working, but they take no new users and the customer can't create
  scopes ([Customer accounts](../customer-accounts/)).
- **A failed payment has no grace period.** The account is `PastDue` from Moneta's *past due* event, with the same
  limits, and no email from Heimdall: Moneta retries on days 1, 3 and 7 and emails the customer itself. At 14
  days unpaid, or on a lost dispute, Moneta suspends the subscription and the account is `Suspended` at once,
  **with no deletion date**, still holding its subscription. Moneta cancels the subscription at the end of its
  suspension period (30 days by default); only then is the deletion date set, and "Your account is suspended" sent
  with it. At Moneta's defaults: day 0 `PastDue`, day 14 `Suspended`, day 44 canceled, day 134 deleted.
- **Suspending calls no one.** When grace ends, the subscription has already ended at Moneta (or there was only a
  free grant), so the pass locks the account, reads it again and suspends it, with no call to Moneta.
- **Nothing billed, nothing to suspend.** An account whose grace ends while it pays for no scope goes back to no
  plan, with no email: a suspension would protect nothing, and "your data will be deleted" would be untrue. For the
  same reason, a suspended account whose scopes were all hard-deleted during the countdown gets no deletion
  reminders, and at its deletion date simply goes back to no plan, with no "Your scopes have been deleted" email.
- **Billing off holds everything.** With no provider configured (`HEIMDALL_BILLING_PROVIDER` empty) the pass does
  nothing: no grant ends, no grace starts or ends, no email, no suspension, no deletion, because the customer
  couldn't pay. Dates are not moved. Turning billing on later acts at once on every date that passed meanwhile,
  ended free grants first. Meanwhile the webhook answers `503`, and Moneta stops retrying an event after three
  days: right after turning billing back on, resend the failed events from Moneta's event list, so a payment made
  meanwhile restores its account before the pass acts.

### The emails

All are plain text, addressed to the account holder by name, with dates in UTC. They go **only to a live holder**:
an account with no holder, or whose holder is logically deleted or suspended for erasure, still moves between states
and gets none.

- Every email that counts days states **the whole days actually left** when it is sent, rounded up ("1 day" at the
  least), next to the date: "You have 14 days to choose a plan.", "Your account has 4 days left before it is
  suspended, on …", "Your data will be deleted in 90 days, on …". A pass that was down, or an account that met the
  pass partway through its grace, gets the true number, not the reminder's nominal one.

- Each is sent **once per cycle**: a second lapse gets its own.
- A pass that was down sends **only the most urgent one that is due** in its stage, not a burst. The earlier ones
  are never sent.
- A reminder is never due when its offset is at least the stage's length: with a grace period of 7 days or less
  there is no "7 days left".
- **"Your plan is full"** is separate: the pass sends it to an active account whose users have reached its plan's
  limit, once a month on a free grant and once per billing period on a paid plan.

## What a suspended scope refuses

While an account is suspended, every scope billed to it, live or logically deleted, is suspended. Scopes of other
accounts, and scopes billed to no account, are untouched. A suspended scope stays in its listings, flagged
`customerAccountSuspended`.

| Caller | Read | Delete | Change |
| --- | --- | --- | --- |
| System Admin | Yes | Yes | Yes |
| The account's holder | Yes | Yes | `402` "This account is suspended." |
| Any other owner of the scope | `402` "This account is suspended." | `402` | `402` |
| Not an owner | As without a suspension | As without | As without |

A System Admin is never refused: they are the operator, not the tenant. A *change* is any create or update in the
scope, including accepting an invitation to own it; a *delete* is the logical or hard deletion of a person, Google
user, application, permission, pending registration or invitation, the revocation of a credential, and the logical
deletion of the scope.

- **End users, Google users and applications** are not told about billing. Password sign-in, Google sign-in and an
  application's token request in a suspended scope answer `402` "This app isn't available right now.", and only
  after their credentials check out, so a wrong password is answered as always. The token check answers such an
  application's token as inactive. Registration keeps its own refusal, "This app isn't accepting new accounts
  right now."
- **Tokens already issued are not revoked.** Apps validate them offline, so a token works until it expires.
- **A Scope Admin's token** leaves out the suspended scopes the person doesn't hold the account of. A co-owner left
  with no scope can't sign in; the holder always can.
- **The holder keeps their own account's screens**, their profile and their data rights, and can pay at any time.
- **heimdall-ui** shows the account holder a banner and, in a suspended scope, shows a read-only notice and hides the create and
  edit actions the API would refuse (FR-CA-17); a System Admin keeps them.

## Paying or a grant restores

Paying, or a System Admin granting a free plan, restores the account **at once and completely**, at any point
before the deletion:

- An *active* subscription event from Moneta makes the account `Active` on the event's plan and clears the
  grace period or the suspension, with its deletion date. A customer suspended by Moneta for an unpaid bill pays
  that bill in Moneta's customer area, and its *active* event restores the account.
- A free-plan grant (UC-80) does the same, under the same lock. It is refused (`409`) while the account still has
  a subscription at Moneta, a suspended one included: the customer pays or cancels it first, so they aren't
  charged on a free plan. While a grant is in force, a *past due* or *ended* event from Moneta is recorded and not
  applied, so a subscription left behind (one granted over while billing was off) can't put the account back into
  grace; the API logs a warning for the operator to cancel it in Moneta.
- The pass re-reads the account under a lock before every step, so a suspension or a deletion never runs on an
  account restored meanwhile.
- A checkout started in the last three days holds a due deletion back until it is three days old: its payment's
  event may still be on its way, since Moneta retries a delivery for up to three days.

Once Moneta has canceled the subscription, or after a grace period, the subscription is gone, so a suspended
customer pays by a **new checkout** ([Billing](../billing/)).

## The deletion

`HEIMDALL_BILLING_DELETION_DAYS` after the deletion date was set (the pass's suspension, or Moneta's cancellation
of a subscription it suspended), the pass deletes **every scope billed to the account**, live
or logically deleted, with everything in it, exactly as a System Admin's scope hard delete does. That includes
scopes co-owners still own. The deleted scopes' public identifiers are logged at Information.

The account itself survives with no plan, its Moneta customer is kept so the customer area still shows its bills,
and the holder's own person remains, so they can choose a plan and start again. A co-owner left with no scope can't
sign in unless they hold a customer account themselves.

## The variables

| Variable | Meaning |
| --- | --- |
| `HEIMDALL_BILLING_GRACE_DAYS` | Days of the grace period. A whole number of 1 or more; default 14 |
| `HEIMDALL_BILLING_DELETION_DAYS` | Days from the suspension to the deletion. Optional. A whole number from 1 to 365; default 90 |

An invalid value for either variable stops the API at startup.

## Moneta's retries and suspension period

Moneta's retries (days 1, 3 and 7), its 14 days before suspending, and the suspension period before it cancels
(30 days by default, 1 to 90) are the seller's settings in Moneta, not Heimdall's. Heimdall's deletion counts
from Moneta's cancellation, so a longer suspension period delays the deletion by as much.

See also [Billing](../billing/) for the events that start and end a lapse, and
[Customer accounts](../customer-accounts/) for the account and its limits.
