---
title: 'Billing'
linkTitle: 'Billing'
weight: 49
description: 'UC-76 to UC-79 — a customer pays for a plan through a payment provider: the checkout, a plan change, the portal, the signed events that move the account, and how the provider is replaced.'
---

A customer pays for a plan through a **payment provider** that acts as merchant of record: it takes the
payment, collects the tax and tells Heimdall of the result with signed events (**FR-BI-13** to **FR-BI-19**).
**Paddle** is the current provider. Heimdall holds only the account's plan, billing cycle, period end and the
provider's identifiers; prices live only at the provider. Billing is off until `HEIMDALL_BILLING_PROVIDER` names
a provider. Off, the customer routes and the webhook answer `503`, and `GET /api/plans` answers the limits with
no prices.

The account changes in one place only: the webhook. A checkout and a plan change write nothing in Heimdall.

| Request | Who | Answer |
| --- | --- | --- |
| `GET /api/plans` | Anyone, not rate limited | The public plans with their limits and the provider's monthly and yearly prices (`null` when there is none to show) |
| `POST /api/customer-account/checkout` `{ plan, cycle }` | The holder | `200` `{ checkoutUrl }` |
| `PUT /api/customer-account/plan` `{ plan, cycle }` | The holder | `202` — "Your plan change was sent; it shows on your account once the payment is confirmed." |
| `POST /api/customer-account/portal` | The holder | `200` `{ url }` |
| `POST /api/billing/{provider}/webhook` | The payment provider | `200` — "Event received." |

`cycle` is `monthly` or `yearly`. The price comes from configuration for that plan and cycle, never from the
caller: any other field of the body is ignored. A missing or unknown plan or cycle answers `400`, and a caller
with no account `404`.

## Starting a checkout — UC-76

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant UI as heimdall-ui
    participant API as heimdall-api
    participant PP as Payment provider

    C->>UI: Subscribe (plan, cycle)
    UI->>API: POST /api/customer-account/checkout {plan, cycle}
    API->>API: Validate; read the account (no subscription, no endless free plan)
    API->>PP: Create a transaction for the plan's price, tagged with the account's id and its proof
    PP-->>API: The checkout's address
    API-->>UI: 200 {checkoutUrl}
    UI->>PP: Open /checkout (the provider's checkout over the page)
    C->>PP: Pays
    PP-->>UI: Return to /billing?checkout=completed
    PP--)API: Subscription event (webhook)
```

- The transaction carries the account's public identifier and, with it, a proof of it that only Heimdall can
  compute, and the provider's customer when the account already has one. The checkout's address points to
  heimdall-ui's `/checkout` page, which hosts the provider's checkout.
- The request is refused with `409` while the account has a subscription at the configured provider, whatever its
  status ("Your account already has a subscription: change its plan, or update its payment method."), or is on a
  free plan with no end ("Your free plan has no end date, so there's nothing to pay for.").
- `503` "Billing isn't available right now. Try again later." answers billing being off, and the provider being
  unreachable, slow or rejecting the request. Nothing is changed; the provider's error code is logged, never
  sent.
- Heimdall's data is unchanged until the event arrives. heimdall-ui's `/billing?checkout=completed` says so,
  keeps **Subscribe** disabled so the customer cannot pay twice, and reads the account every 3 seconds, up to 10
  times, until it shows the subscription.

## Changing the plan — UC-77

`PUT /api/customer-account/plan` asks the provider to change the subscription's price, **prorated and billed at
once**, and answers `202`. It changes no plan, status or limit: the account takes the new plan when the
provider's event reaches the webhook.

- Moving to a plan smaller than the account's usage is allowed. Nothing is deleted, and the account is over its
  limit until it is brought back under it.
- `409` "Your account has no subscription. Choose a plan to subscribe." when there is no subscription at the
  configured provider; "Your subscription is already on this plan and cycle."; and "The payment provider refused
  the change. Check your payment method and try again." when the provider refuses it. `503` as above.

## The portal — UC-78

`POST /api/customer-account/portal` takes no body. It asks the provider for a portal session for the account's
customer, scoped to its subscription when it has one, and answers `200` `{ url }`. There the customer updates
the payment method, cancels and reads invoices. heimdall-ui opens it in the same window.

An account that has never paid has no customer at the provider, and answers `409` "Your account has no payments
yet." Nothing is written in Heimdall.

## Receiving an event — UC-79

```mermaid
sequenceDiagram
    autonumber
    participant PP as Payment provider
    participant API as heimdall-api
    participant DB as PostgreSQL

    PP->>API: POST /api/billing/{provider}/webhook (raw body, signature header)
    API->>API: Billing on? {provider} the configured one? (503, 404)
    API->>API: The provider authenticates and reads the event (401 invalid, 400 unreadable)
    API->>DB: BEGIN — record the event once per (provider, event id)
    API->>DB: Resolve the account; lock its row
    API->>API: Newer than the last applied? Its own subscription? A known plan?
    API->>DB: Apply status, plan, cycle, period end; audit the change — COMMIT
    API-->>PP: 200 "Event received."
```

The route is anonymous: an event is trusted only because the provider signs it.

### Authentication

The provider reads the **raw body** and the request headers, and answers one of three things: invalid, unreadable
or an event. An invalid one is refused with `401` "The event's signature is invalid.", an unreadable one with
`400` "The event couldn't be read.", and neither records anything. Heimdall's commands never see a signature or a
payload. A `{provider}` other than the configured one answers `404` "Unknown payment provider."

For Paddle the signature is an HMAC-SHA256 of the timestamp and the raw body under the notification destination's
secret, in the `Paddle-Signature` header. A timestamp more than 5 minutes old or ahead is refused, and a second
signature, which a rotated secret brings, is accepted.

### Idempotency

An authenticated event is recorded once per provider and provider event identifier, with its type, its time, the
time it was received, its account and whether it was applied. A repeat, which providers send, is answered `200`
and does nothing.

### The account an event belongs to

An event is resolved by the account identifier its checkout carried, **only when the provider proves that Heimdall's
own checkout carried it**, and otherwise by the subscription's identifier as the configured provider gave it.
The account's public identifier is not a secret, and anyone holding a provider's public client token can open a
checkout naming any account, so the identifier alone is never trusted. For Paddle, the checkout's custom data
carries `customerAccountProof` beside `customerAccountId`: an HMAC of the identifier under a key derived from the
webhook secret, checked in constant time. A missing, malformed or wrong proof reads as no identifier. An event for
an unknown account is recorded with no account and logged at Warning; it applies nothing.

### Ordering

Providers promise no order. The account holds the time of the newest event applied, and events for one account are
applied one at a time, under a lock on its row. An event is **recorded and not applied**, with a Warning in the
log, when it is:

- older than the newest one applied, so an old past-due event never undoes a newer activation;
- for a subscription other than the account's current one, or one another account holds, so a customer cannot
  stack a second subscription or move another's;
- for an account taking its first subscription, on a price the configuration does not know;
- not a subscription event, or one that names no subscription.

An event for the account's **own** subscription whose price is no longer configured is applied on the plan and
cycle the account already has: its status, period end and grace period still move, and an ending still releases
the subscription.

### The status table

A subscription event is applied by the subscription's **state**, not by the event's type:

| Subscription state | The account |
| --- | --- |
| Active | `Active` on the event's plan and cycle, with the period's end and the provider's identifiers; its grace period is cleared and any free plan ends |
| Past due | `PastDue`, with a grace period of `HEIMDALL_BILLING_GRACE_DAYS` days (default 14) unless one is running |
| Ended (canceled or paused) | The subscription is forgotten, so paying again is a new checkout. An `Active` account that is not on a free plan becomes `PastDue` with a grace period; a `PastDue` account keeps its running grace period; a `Suspended` account is unchanged |

A `PastDue` account is not in force: its owners are refused new scopes and users as
[Customer accounts](../customer-accounts/) says. What happens when a customer never pays again (suspension,
deletion) comes in a later stage; until then the grace period only records the date.

Each change of status is an audited side effect named `CustomerAccountStatusChanged:<old>-><new>`, with the
account as target. The webhook's own audit entry targets the account, or nothing when it is unknown.

### Deleting a customer who pays

A person whose account has a subscription at the configured provider is not deleted, erased or anonymised from
under it: those requests answer `409` "The customer account's subscription must be canceled first." The customer
cancels in the portal, and the provider's cancellation event lifts the refusal (**FR-BI-18**). The deletion
impact reads `subscriptionBlocks`.

## The variables

| Variable | Meaning |
| --- | --- |
| `HEIMDALL_BILLING_PROVIDER` | Empty turns billing off; `paddle` selects Paddle; any other value fails startup |
| `HEIMDALL_BILLING_GRACE_DAYS` | Days a `PastDue` account's grace period lasts. Default 14. Provider-neutral |
| `HEIMDALL_PADDLE_ENVIRONMENT` | `sandbox` or `production` |
| `HEIMDALL_PADDLE_API_KEY` | Paddle's server-side API key; a secret whose prefix must agree with the environment |
| `HEIMDALL_PADDLE_WEBHOOK_SECRET` | The notification destination's secret, which verifies each signature; a secret |
| `HEIMDALL_PADDLE_PRICE_IDS` | `code:monthlyPriceId:yearlyPriceId` entries separated by commas. Every plan code appears exactly once and no price twice |
| `HEIMDALL_PADDLE_CHECKOUT_URL` | The address of heimdall-ui's `/checkout` in this environment |

With `paddle`, startup fails naming each missing Paddle variable, and an API key whose prefix contradicts the
environment. The key and the secret are never logged, returned or written to the database. heimdall-ui has its
own build arguments for the checkout page: `HEIMDALL_BILLING_PROVIDER`, `HEIMDALL_PADDLE_CLIENT_TOKEN` (public
by Paddle's design) and `HEIMDALL_PADDLE_ENVIRONMENT`. The setup in Paddle's dashboard and the operator's
warnings are in the repository's Operations & Infrastructure Document.

## How the provider is replaced — FR-BI-19

Heimdall reaches a provider only through a **provider-neutral port**. A provider:

- names itself (`Name`, the `{provider}` segment of its webhook);
- creates a checkout for a plan code, a cycle and an account's public identifier, and returns its address;
- changes a subscription to a plan code and cycle;
- creates a portal session for a customer and subscription;
- reads the prices of every plan and cycle;
- authenticates and reads a webhook from the raw body and headers into a **neutral event**: the provider's event
  identifier, type and time, the account identifier it carried, the customer and subscription identifiers, the
  subscription's state (active, past due or ended), the plan code, the cycle and the period's end;
- answers every call with a neutral outcome: success, refused by the provider, or unavailable.

The rest of the system never names a provider, not in its domain, database, commands, queries, controllers,
messages, audit actions or response fields. The webhook's `{provider}` segment is the only route that does, and a
test fails if code outside a provider's own project names it. Paddle's code lives in one project, and the
provider is chosen by configuration.

Replacing it means:

1. **A new provider project** that implements the port and reads its own webhook, with a short lowercase name,
   its own settings and a registration method. It must prove the account identifier its checkout carries, as
   Paddle's does, or read none and resolve every event by its subscription.
2. **Its registration**, a branch that adds it when `HEIMDALL_BILLING_PROVIDER` names it, and its build
   references.
3. **Its variables**, in the deployment files and in yggdrasil for each environment.
4. **Identifiers that fit** the columns that hold the provider's identifiers; a longer one needs a migration.
5. **heimdall-ui**: a new implementation of its `HostedCheckout` port for the provider's checkout page (the only
   provider-specific code in the client, chosen by build), its build arguments, and the provider's sources in
   the content-security policy of `/checkout`, the only page that allows them. Billing and the public page
   change nothing.
6. **The existing subscriptions.** A subscription lives at the provider that took it, and Heimdall can neither
   move nor read it from another. Every account stores which provider gave its identifiers, so once the setting
   names the new provider the old one's are ignored with no data step: the customer checks out again, the portal
   says "Your account has no payments yet." until they do, and the old subscription no longer blocks the
   holder's deletion. But the old provider keeps charging and its webhook answers `404`, so **the operator
   cancels every live subscription at the old provider**, listed before the setting changes.
7. **The legal texts** that name the provider as processor are revised.

No use case changes: they describe "the payment provider".

See also [Customer accounts](../customer-accounts/) for the account, its plans and its limits.
