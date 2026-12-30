---
title: Customers and billing
linkTitle: Customers and billing
weight: 100
description: >
  Invite a customer, sign up as one, read your plan and usage, subscribe, change plan and manage payment, and administer the customer accounts.
---

A customer is a Scope Admin who holds a customer account. The account has a
plan, and the plan limits how many scopes the customer may own and how many
users those scopes may hold together. A customer pays for a plan through Moneta,
the billing system Heimdall uses, or is given one for free by a System Admin.
The API side is traced in the
[Customer accounts]({{< relref "/docs/api/flows/customer-accounts" >}}),
[Billing]({{< relref "/docs/api/flows/billing" >}}) and
[Missed payments]({{< relref "/docs/api/flows/missed-payments" >}}) flows.

**Who can reach it:** the customer sign-up page is for anyone who is not signed
in and holds a customer invitation. **Billing** is for a Scope Admin who holds a
customer account; no other role is offered it. Inviting customers and the
**Customer accounts** screen are for a System Admin only.

## Inviting a customer

Screen: `/system-settings/invitations`, Heimdall's invitations, from **System
settings**. Actor: System Admin. Sending, listing and revoking work as described
under
[UI-42]({{< relref "/docs/user-guide/sign-up-and-invitations#ui-42-registration-invitations" >}}).
What follows is what Heimdall's form adds for customers.

1. In the send form, leave **Kind** on **Customer**, which is how it opens. The
   other kind is **System Admin**.
2. Optionally choose a **Free plan**: None, Starter, Growth or Scale. With a
   plan chosen, **Free until** picks the last day of the free plan, from
   tomorrow to five years ahead. Without a date the free plan has no end.
3. Enter the addresses and send, as for any invitation.

The list of Heimdall's invitations has a **Kind** column and a **Free plan**
column, which reads for example "Growth, free" or "Growth, free until" with the
date.

The addresses can also come from the waiting list: see
[UI-46]({{< relref "/docs/user-guide/public-page-and-waiting-list#ui-46-waiting-list" >}}).

## UI-47: Sign up as a customer

Screen: `/customer-sign-up`, titled "Create your customer account". Actor:
anyone who is not signed in and holds a customer invitation code sent to their
address by a System Admin. A signed-in visitor is sent to Home.

The page is reached from the link in the invitation email,
`/customer-sign-up?code=<code>`. The code is taken into the form and removed
from the address bar, as on the other sign-up pages. The sign-in screen has no
link to it.

1. The page shows the form of
   [UI-44]({{< relref "/docs/user-guide/sign-up-and-invitations#ui-44-sign-up-to-heimdall-by-invitation" >}}):
   **Name**, **Email**, **Password**, **Confirm password**, **Invitation code**
   and **Create account**. There is no Google sign-up.
2. The code is checked as a customer code. A code of another kind, a System
   Admin's or a scope's, reads as not valid.
3. Fill in the rest with the address the invitation was sent to, and press
   **Create account**.
4. A Scope Admin account is created with its customer account, on the
   invitation's free plan if it carries one and with no plan otherwise. You are
   taken to the sign-in screen, which says "Your account is ready. You can sign
   in now."

Other things that can happen: the same as on `/admin-sign-up`. While Heimdall's
registration mode is Closed the page says "Sign-up is closed." and shows no
form.

## A customer's scopes

A customer works with scopes as any Scope Admin does (see
[Scopes]({{< relref "/docs/user-guide/scopes" >}})), with three differences:

- **A customer creates scopes.** **New scope** is offered, and the form says "A
  scope is one tenant, billed to your account. You will own it; invite
  co-owners from it once it exists." It asks for no owners.
- **A customer edits and deletes the scopes their account pays for.** The name
  and description can be changed, and **Delete scope** is offered. Permanent
  deletion stays with a System Admin. A co-owner whose account does not pay for
  the scope sees it as any other Scope Admin does.
- **A suspended account stops its scopes.** A notice on the scope's screens
  says "This scope's account is suspended. Its apps can't sign anyone in, and
  nothing in it can be created or changed.", and the create and edit actions
  are not offered. A System Admin is still offered them.

## UI-48: Billing

Screen: `/billing`, **Billing** in the navigation after **Scopes**. Actor: a
Scope Admin who holds a customer account.

The screen opens with the account: the plan's name, a status chip (**No plan**,
**Active**, **Past due** or **Suspended**), "Free" or "Free until" with the date
for a free plan, and the usage as two bars, "N of M scopes" and "N of M users".
An account with no plan in force says "Your account has no active plan. You
can't create scopes or add users until it has one."

**Subscribe**

1. Without a subscription, the screen lists the plans. Choose **Monthly** or
   **Yearly**. Each plan shows its limits and its price for that cycle, and
   under them "You pay in BRL or USD, depending on your billing country."
2. Press **Subscribe** on a plan. The UI asks the API for a checkout and opens
   the address it answers, Moneta's hosted checkout, in the same window on the
   web.
3. Pay there. Moneta returns you to `/billing?checkout=completed`.
4. The screen says "Payment received. Your plan shows here once the payment
   provider confirms it." and reads the account again every 3 seconds, up to 10
   times, until it shows the subscription. **Subscribe** is disabled meanwhile,
   so you cannot pay twice.

**Change plan**

1. With a subscription, the screen shows the plan and its cycle, for example
   "Growth plan, billed monthly", and "Renews on" with the date. It reads "Ends
   on" when the subscription was canceled in Moneta's customer area.
2. Press **Change plan**. The plans are listed, the one in force marked
   **Current plan**.
3. Press **Choose** on a plan and cycle. A dialog, "Change your plan?", says "A
   change that costs more is charged now and shows once the payment is
   confirmed; one that costs less starts at your next renewal." Press
   **Confirm**.
4. The API's message is shown and the account is read again.

**Manage payment**

1. With a subscription, press **Manage payment**.
2. The UI asks the API for the address of Moneta's customer area and opens it,
   in the same window on the web. The card, the bills and canceling the
   subscription are there, not in Heimdall.

Other things that can happen:

- **You choose the plan and cycle you already have.** The dialog asks "Keep
  your current plan?" and says "A change waiting for your next renewal, if any,
  is canceled." **Confirm** sends it as any change.
- **The payment is not confirmed after the 10 reads.** The screen adds "Still
  waiting for the payment provider. Reload this page in a few minutes."
- **A payment failed.** The screen says "Payment overdue" and, when the API
  gives a date, "Update your payment by" that date. **Manage payment** comes
  first.
- **The subscription or the free plan ended.** The screen says "Subscription
  ended" or "Free plan ended", "Choose a plan by" the date when there is one,
  and lists the plans with **Subscribe**.
- **The account is suspended.** The screen says "Suspended since" with the date
  and "Your scopes will be deleted on" with the date, and lists the plans with
  **Subscribe**. An account suspended for an unpaid bill, which still has its
  subscription, reads "Pay the open bill to restore your account, or write to
  &lt;contact address&gt; for help." and offers **Manage payment** instead of
  the plans.
- **A free plan with no end date.** "Your free plan has no end date." No plans
  are offered.
- **The plans have no price.** Billing is off, or the prices could not be read.
  The plans show their limits with no button, and "Plans can't be bought here
  right now. Write to &lt;contact address&gt; for help."
- **The plans cannot be read.** The UI shows its own plan names and limits with
  "Price shown at checkout".
- **The API refuses a checkout, a plan change or the customer area.** Its
  message is shown and the screen stays as it was. If the address cannot be
  opened, "Couldn't open the page. Try again."
- **The account cannot be read.** The errors are shown with a retry.

**The billing banner.** On every screen, a customer whose account needs
attention sees one message with an **Open Billing** button, which is left out
on **Billing** itself:

| Situation | Message |
| --- | --- |
| Suspended | "Your account is suspended: your apps can't sign anyone in." followed by "Your scopes will be deleted on &lt;date&gt;; choose a plan before then to restore everything.", by "Choose a plan to restore everything." when the API gives no date, or, while the account still has its subscription, by "Pay the open bill to restore everything, or write to &lt;contact address&gt;." |
| Past due, a payment failed | "Your payment didn't go through. Update it by &lt;date&gt; to keep your scopes working." |
| Past due, the subscription ended | "Your subscription has ended. Choose a plan by &lt;date&gt; to keep your scopes working." |
| Past due, the free plan ended | "Your free plan has ended. Choose a plan by &lt;date&gt; to keep your scopes working." |
| More scopes than the plan allows | "Your account has more scopes than its plan allows. Choose a larger plan or delete a scope." |
| The plan's user limit is reached | "Your plan is full: your apps take no new users. Choose a larger plan." |

When the API gives no date for a past-due account, the "by &lt;date&gt;" part
is left out.

## UI-49: Checkout (withdrawn)

There is no checkout screen in Heimdall UI and no `/checkout` address. The
checkout is Moneta's own hosted page, which **Subscribe** opens from **Billing**
(UI-48).

## UI-50: Customer accounts

Screen: `/system-settings/customer-accounts`, titled **Customer accounts**, from
the **Customer accounts** tile on **System settings**, after **Waiting list**:
"Each customer's plan and usage; free plans granted or ended, and accounts
opened for Scope Admins." Actor: System Admin.

1. Open **System settings**, then **Customer accounts**.
2. The list shows each account's **Holder** with their email ("No holder" for an
   account whose holder is gone), its **Status**, its **Plan** with "Free until"
   and the date or "Free, no end" for a free plan, and its **Usage** in scopes
   and users. It is paged, oldest first.
3. **All**, **No plan**, **Active**, **Past due** and **Suspended** filter the
   list by status.

**Grant a free plan**

1. Press the grant button on an account's row. Its tooltip is "Grant
   &lt;holder&gt; a free plan".
2. Choose the **Free plan** and, optionally, **Free until**, the plan's last
   day. Press **Grant**.
3. The list is read again and the screen says the holder is on that plan, free.

**End a free plan**

1. On an account that has a free plan, press the button whose tooltip is "End
   &lt;holder&gt;'s free plan".
2. A confirmation says "The account is left with no plan: its scopes take no new
   users and it opens no new scope until it has one again." Press **End free
   plan**.
3. The list is read again and the screen says the holder's free plan has ended.

**Open an account**

1. Press **Open an account** and pick a Scope Admin in the picker, searching by
   name or email.
2. Optionally choose a free plan and its last day. Press **Open account**.
3. The screen says an account is open for that person.

**Forget a pending checkout**

A customer whose paid checkout never reached their account keeps being told that
their payment is being confirmed, and cannot subscribe again. Their row says
"Checkout pending since" with the date, or "Checkout pending".

1. In Moneta, refund the payment and cancel its subscription first.
2. Press the button whose tooltip is "Forget &lt;holder&gt;'s pending checkout".
3. A confirmation says "Heimdall stops waiting for this checkout, and the
   customer can check out again. Refund the payment and cancel its subscription
   in Moneta first, or the customer pays twice." Press **Forget pending
   checkout**.
4. The screen says the pending checkout is forgotten and the customer can check
   out again.

**Move a frozen scope**

Screen: `/scopes/:scopeId`, the scope's detail. When the holder of the account
paying for a scope is deleted, the scope says so to a System Admin: "The holder
of the account paying for this scope is deleted. Its users keep signing in, but
it takes no new users until it is moved to an owner's account."

1. Press **Move to account**.
2. The dialog lists the scope's owners who hold a customer account, each with
   its plan and status, and says "Choose the owner whose account pays for this
   scope from now on. The account must have a plan in force with room for one
   more scope."
3. Press an account. The scope is billed to it from then on.

Other things that can happen:

- **The account has no holder.** Its grant button is disabled.
- **The API refuses.** For example, the person already holds an account, or the
  checkout is still open or its payment is processing. The API's message is
  shown above the list, which stays.
- **None of the owners holds an account.** The move dialog says "None of its
  owners holds a customer account. An owner needs one before the scope can
  move."
- **You cancel a dialog.** Nothing is sent.
- **Nothing is listed.** "No customer accounts.", or for a filter, for example,
  "No accounts are past due."
- **You are not a System Admin.** **System settings** is not offered and the
  address shows "Not available for your role". If the API refuses the list, a
  panel says "Only a System Admin may see the customer accounts. Nothing is
  wrong with your session.", with **Back to Home**.
- **The list cannot be read.** The errors are shown with a retry.
