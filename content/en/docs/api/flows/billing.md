---
title: 'Billing'
linkTitle: 'Billing'
weight: 49
description: 'UC-76 to UC-79 — a customer pays for a plan through Moneta: the checkout, a plan change, the customer area, the signed events that move the account, and how the provider is replaced.'
---

A customer pays for a plan through **Moneta**, our own billing system: we sell the subscription, Moneta bills it,
and Stripe processes the card payment. Moneta tells Heimdall of the result with signed events (**FR-BI-13** to
**FR-BI-19**). Heimdall reaches it through the `ArturRios.Billing.Moneta` package and holds only the account's plan,
billing cycle, period end and Moneta's identifiers; prices live only in Moneta. Billing is off until
`HEIMDALL_BILLING_PROVIDER` is `moneta`. Off, the customer routes and the webhook answer `503`, and
`GET /api/plans` answers the limits with empty price lists.

The account changes in one place only: the webhook. A checkout and a plan change write nothing in Heimdall.

| Request | Who | Answer |
| --- | --- | --- |
| `GET /api/plans` | Anyone, not rate limited | The public plans with their limits and their `monthlyPrices` and `yearlyPrices`: one `{ amount, currencyCode }` per currency Moneta sells the price in (BRL, USD or both), empty when there is none to show |
| `POST /api/customer-account/checkout` `{ plan, cycle }` | The holder | `200` `{ checkoutUrl }` |
| `PUT /api/customer-account/plan` `{ plan, cycle }` | The holder | `202` — "Your plan change was sent: a change that costs more shows on your account once its payment is confirmed, and one that costs less from your next renewal." |
| `POST /api/customer-account/portal` | The holder | `200` `{ url }` |
| `POST /api/billing/moneta/webhook` | Moneta | `200` — "Event received." |

`cycle` is `monthly` or `yearly`. The price comes from configuration for that plan and cycle, never from the
caller: any other field of the body is ignored. A missing or unknown plan or cycle answers `400`, and a caller
with no account `404`. Prices are read from Moneta and cached for an hour (a failure for a minute).

## Starting a checkout — UC-76

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant UI as heimdall-ui
    participant API as heimdall-api
    participant M as Moneta

    C->>UI: Subscribe (plan, cycle)
    UI->>API: POST /api/customer-account/checkout {plan, cycle}
    API->>API: Validate; read the account (no subscription, no endless free plan, no paid checkout pending)
    API->>M: Create a hosted checkout for the plan's price, with the account's signed reference
    M-->>API: The checkout page's address
    API-->>UI: 200 {checkoutUrl}
    UI->>M: Open Moneta's checkout page
    C->>M: Pays (Stripe takes the card)
    M-->>UI: Return to /billing?checkout=completed
    M--)API: subscription.activated (webhook)
    API->>API: The account becomes Active on the plan
```

- The checkout carries the account's public identifier as its **reference**, signed by the package with the
  integration's webhook secret, and Moneta's customer when the account already has one (else the holder's email).
  Quantity is always 1.
- Moneta sends the customer back to `HEIMDALL_MONETA_SUCCESS_URL` (heimdall-ui's `/billing?checkout=completed`)
  after paying, or to `HEIMDALL_MONETA_CANCEL_URL` (`/billing`) when they leave. Both are required with `moneta`:
  Moneta refuses a hosted checkout without them, so the API fails at startup naming the missing one.
- The request is refused with `409` while the account has a subscription at Moneta, whatever its status ("Your
  account already has a subscription: change its plan, or update its payment method."), is on a free plan with
  no end ("Your free plan has no end date, so there's nothing to pay for."), or its previous checkout is paid and
  its subscription has not arrived yet ("Your payment is being confirmed. Check Billing again in a few minutes.").
  When that subscription can never reach the account — the checkout was opened before the webhook secret was
  rotated, so its event names no account Heimdall can verify — the refusal would last for good. The operator
  refunds and cancels the subscription in Moneta, then a System Admin forgets the pending checkout
  ([Customer accounts](../customer-accounts/#forgetting-a-pending-checkout--uc-84)), and the customer checks out
  again.
- It is refused with `409` too while the holder's email is not verified: never verified, or changed since ("Verify
  your email address before subscribing: open the link we sent you, or send a new one from your profile."). Moneta
  joins a customer it already knows by the email Heimdall sends, so only an address the holder proved may be sent.
- `503` "Billing isn't available right now. Try again later." answers billing being off, and Moneta being
  unreachable, slow or rejecting the request. Nothing is changed; Moneta's error code is logged, never sent.
- Heimdall's data is unchanged until the event arrives. heimdall-ui's `/billing?checkout=completed` says so,
  keeps **Subscribe** disabled so the customer cannot pay twice, and reads the account every 3 seconds, up to 10
  times, until it shows the subscription.

## Changing the plan — UC-77

`PUT /api/customer-account/plan` asks Moneta to move the subscription to the new plan's price and answers `202`.
Moneta applies a change that **costs more at once** (a bigger plan, or yearly in place of monthly), charging the
prorated difference, and one that **costs less at the next renewal**. Heimdall changes no plan, status or limit: the account takes the new plan when Moneta's event reaches
the webhook, now or at the renewal.

- Moving to a plan smaller than the account's usage is allowed. Nothing is deleted, and the account is over its
  limit until it is brought back under it.
- The account's **own plan and cycle** go to Moneta too, answered `202` "Your plan stays as it is: a change waiting
  for your next renewal, if any, is canceled.": asking Moneta for the current terms again drops a cheaper plan
  chosen for the renewal, which is how the customer takes it back.
- `409` "Your account has no subscription. Choose a plan to subscribe." when there is no subscription at Moneta;
  "Your account is suspended: pay the open bill in Manage payment before changing your plan." while the account is
  `Suspended`, since a dearer plan would be charged while it stays suspended; and "The payment provider refused the
  change. Check your payment method and try again." when Moneta refuses it. `503` as above.

## The customer area — UC-78

`POST /api/customer-account/portal` takes no body. It asks Moneta for a customer-area session for the account's
Moneta customer and answers `200` `{ url }`, which returns to `HEIMDALL_MONETA_RETURN_URL` (heimdall-ui's
`/billing`). There the customer changes the card, pays an overdue bill, reads bills and cancels. heimdall-ui opens
it in the same window. Moneta has one customer per email across the apps it bills, so a customer who also pays for
another of our apps sees both there.

An account that has never paid has no Moneta customer, and answers `409` "Your account has no payments yet."
Nothing is written in Heimdall.

## Receiving an event — UC-79

```mermaid
sequenceDiagram
    autonumber
    participant M as Moneta
    participant API as heimdall-api
    participant DB as PostgreSQL

    M->>API: POST /api/billing/moneta/webhook (raw body, signature headers)
    API->>API: Billing on? {provider} the configured one? (503, 404)
    API->>API: The package authenticates and reads the event (401 invalid, 400 unreadable)
    API->>DB: BEGIN — record the event once per (provider, event id)
    API->>DB: Resolve the account; lock its row
    API->>API: Newer than the last applied? Its own subscription? A known plan?
    API->>DB: Apply status, plan, cycle, period end; audit the change — COMMIT
    API-->>M: 200 "Event received."
```

The route is anonymous: an event is trusted only because Moneta signs it.

### Authentication

The provider reads the **raw body** and the request headers, and answers one of three things: invalid, unreadable
or an event. An invalid one is refused with `401` "The event's signature is invalid.", an unreadable one with
`400` "The event couldn't be read.", and neither records anything. Heimdall's commands never see a signature or a
payload. A `{provider}` other than the configured one answers `404` "Unknown payment provider."

Moneta signs as Standard Webhooks: the `webhook-id`, `webhook-timestamp` and `webhook-signature` headers carry a
`v1` HMAC-SHA256 of `{id}.{timestamp}.{body}` under the integration's webhook secret. A timestamp more than 5
minutes old or ahead is refused, and a second signature, which a rotated secret brings, is accepted.

### Idempotency

An authenticated event is recorded once per provider and provider event identifier, with its type, its time, the
time it was received, its account and whether it was applied. A repeat, which Moneta sends, is answered `200`
and does nothing.

### The account an event belongs to

An event is resolved by the account identifier its checkout carried, **only when the package proves that
Heimdall's own checkout carried it**, and otherwise by the subscription's identifier as Moneta gave it. The
account's public identifier is not a secret, so the identifier alone is never trusted: the checkout's reference
carries a proof of it signed with the integration's webhook secret, checked in constant time, and a missing or
wrong proof reads as no reference. An event for an unknown account is recorded with no account and logged at
Warning; it applies nothing.

Moneta sends every event of the seller to each of its integrations, so Heimdall also receives the events of our
other apps. One whose reference does not prove, whose subscription no account holds and whose price is not in
`HEIMDALL_MONETA_PRICE_IDS` is another app's: it is recorded with no account and logged at Debug.

### Ordering

Moneta promises no order. The account holds the time of the newest event applied, and events for one account are
applied one at a time, under a lock on its row. An event is **recorded and not applied**, with a Warning in the
log, when it is:

- older than the newest one applied, so an old past-due event never undoes a newer activation;
- for a subscription other than the account's current one, or one another account holds, so a customer cannot
  stack a second subscription or move another's;
- for an account taking its first subscription, on a price the configuration does not know;
- not a subscription event, or one that names no subscription: `checkout.*`, `bill.paid`, `payment.failed`,
  `refund.*`, `dispute.*`, `invoice.*` and `customer.deleted` are recorded and not applied.

An event for the account's **own** subscription whose price is no longer configured is applied on the plan and
cycle the account already has: its status, period end and grace period still move, and an ending still releases
the subscription.

### The status table

A subscription event is applied by the subscription's **state**, not by the event's type. Moneta retries a failed
renewal on days 1, 3 and 7 and emails the customer itself, suspends the subscription after 14 days unpaid or on a
lost dispute, and cancels it at the end of its suspension period (30 days by default). Heimdall follows it:

| Moneta's state | The account |
| --- | --- |
| Active | `Active` on the event's plan and cycle, with the period's end and Moneta's identifiers; a grace period, a suspension and its deletion date are cleared, and any free plan ends. When the customer canceled in Moneta's customer area, the subscription stays active until its period ends and the account shows `cancelsAtPeriodEnd: true` |
| Past due | `PastDue`, cause *payment failed*, with **no grace period and no grace emails**: Moneta retries and emails |
| Suspended (unpaid or a lost dispute) | `Suspended` since now, **with no deletion date**, the subscription kept. Paying the open bill in Moneta's customer area brings an *active* event that restores everything |
| Canceled, while the account is `Suspended` | Stays `Suspended`, forgets the subscription, and its scopes are due for deletion `HEIMDALL_BILLING_DELETION_DAYS` days later (default 90); the "Your account is suspended" email names the date. A new checkout restores it |
| Canceled, while the account is `Active` or `PastDue` (the customer canceled) | The subscription is forgotten, so paying again is a new checkout. An `Active` account that is not on a free plan becomes `PastDue`, cause *subscription ended*, with a grace period of `HEIMDALL_BILLING_GRACE_DAYS` days (default 14) and its emails; a running grace period is left alone |

An account billed for no scope, live or logically deleted, is suspended by Moneta like any other and keeps its
subscription, so a second checkout is refused rather than charged twice; when Moneta cancels it, the account
returns to `NoPlan` instead of counting down to a deletion, since there is nothing to delete. After an unpaid renewal at Moneta's defaults the account is `PastDue` on day 0,
`Suspended` on day 14, its subscription is canceled on day 44, and its scopes are deleted on day 134.

A `PastDue` account is not in force: its owners are refused new scopes and users as
[Customer accounts](../customer-accounts/) says. A suspended account's scopes refuse their owners and sign-ins as
[Missed payments](../missed-payments/) says.

Each change of status is an audited side effect named `CustomerAccountStatusChanged:<old>-><new>`, with the
account as target. The webhook's own audit entry targets the account, or nothing when it is unknown.

### Deleting a customer who pays

A person whose account has a subscription at Moneta is not deleted, erased or anonymised from under it: those
requests answer `409` "The customer account's subscription must be canceled first." The customer cancels in
Moneta's customer area, and Moneta's cancellation event lifts the refusal (**FR-BI-18**). The deletion
impact reads `subscriptionBlocks`.

## The variables

| Variable | Meaning |
| --- | --- |
| `HEIMDALL_BILLING_PROVIDER` | Empty turns billing off; `moneta` selects Moneta; any other value fails startup |
| `HEIMDALL_BILLING_GRACE_DAYS` | Days the grace period of an ended subscription or free plan lasts. Default 14 |
| `HEIMDALL_MONETA_BASE_URL` | Moneta's API address, for example `https://moneta-api-hml.techcraftsmen.net` |
| `HEIMDALL_MONETA_API_KEY` | The Heimdall integration's API key (`mk_…`). A secret |
| `HEIMDALL_MONETA_WEBHOOK_SECRET` | The integration's webhook signing secret (`whsec_…`), which verifies each event and keys the checkout's reference proof. A secret |
| `HEIMDALL_MONETA_PRICE_IDS` | `code:monthlyPriceId:yearlyPriceId` for each of `starter`, `growth` and `scale`, comma separated; no price identifier twice |
| `HEIMDALL_MONETA_SUCCESS_URL` | Where Moneta sends the customer once paid: heimdall-ui's `/billing?checkout=completed` |
| `HEIMDALL_MONETA_CANCEL_URL` | Where Moneta sends a customer who leaves the checkout: heimdall-ui's `/billing` |
| `HEIMDALL_MONETA_RETURN_URL` | Optional: where Moneta's customer area links back to, heimdall-ui's `/billing` |

With `moneta`, every `HEIMDALL_MONETA_*` variable but the return address is required, and startup fails naming any
that is missing. The key and the secret are never logged, returned or written to the database. heimdall-ui needs
no billing setting: it learns from the API whether billing is on and opens the address the checkout answers. The
setup in Moneta (the seller, the Heimdall integration, its prices and webhook) is in the repository's Operations &
Infrastructure Document.

## How the provider is replaced — FR-BI-19

Heimdall reaches a provider only through the **provider-neutral port** of the `ArturRios.Billing` packages. A
provider:

- names itself (the `{provider}` segment of its webhook);
- creates a checkout for a price, a reference and an idempotency key, and returns its address;
- changes a subscription to another price;
- creates a customer-area session for a customer;
- reads the prices of every plan and cycle, in every currency;
- authenticates and reads a webhook from the raw body and headers into a **neutral event**: the provider's event
  identifier, type and time, the reference it carried and whether it was proven, the customer and subscription
  identifiers, the subscription's state, the price, and the period's end;
- answers every call with a neutral outcome: success, refused by the provider, or unavailable.

The rest of the system never names a provider, not in its domain, database, commands, queries, controllers,
messages, audit actions or response fields. Only the API's billing registration does, and a test fails if any
other source names one. The provider is chosen by configuration.

Replacing it means:

1. **The provider's package** (`ArturRios.Billing.<Provider>`), which implements the port, reads its own webhook
   and proves the reference its checkout carries.
2. **Its registration**, a branch that adds it when `HEIMDALL_BILLING_PROVIDER` names it.
3. **Its variables**, in the deployment files and in yggdrasil for each environment.
4. **Identifiers that fit** the columns that hold the provider's identifiers; a longer one needs a migration.
5. **The existing subscriptions.** A subscription lives at the provider that took it, and Heimdall can neither
   move nor read it from another. Every account stores which provider gave its identifiers, so once the setting
   names the new provider the old one's are ignored with no data step: the customer checks out again, the
   customer area says "Your account has no payments yet." until they do, and the old subscription no longer
   blocks the holder's deletion. But the old provider keeps charging and its webhook answers `404`, so **the
   operator cancels every live subscription at the old provider**, listed before the setting changes.
6. **The legal texts** that name the provider are revised.

heimdall-ui changes nothing: it holds no provider code. No use case changes: they describe "the payment provider".

See also [Customer accounts](../customer-accounts/) for the account, its plans and its limits.
