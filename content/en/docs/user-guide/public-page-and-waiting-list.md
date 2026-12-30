---
title: Public page and waiting list
linkTitle: Public page and waiting list
weight: 95
description: >
  The public home page with its plans and its access form, the two links of the waiting-list email, and the waiting list a System Admin reads, prunes and invites from.
---

Heimdall opens customer accounts by invitation. Someone who wants one leaves an
email address on the public page, which puts the address on a waiting list. A
System Admin reads the list and invites the people on it. The API side, with
every answer it gives, is the
[Waiting list]({{< relref "/docs/api/flows/waiting-list" >}}) flow.

**Who can reach it:** the public page, the two waiting-list link pages, the
terms of service and the refund policy are for anyone, signed in or not. A
restricted session may open the link pages and the two legal texts too. The
waiting list itself is for a System Admin only.

## UI-45: Public page and waiting list

Screen: the home page at `/` of the site the web build is served from. It is a
static page served beside the app, not one of the app's screens, so it exists on
the web only. The installed apps (Windows, Linux, Android) start at the sign-in
screen. On the web, the sign-in screen links to the page with **Plans and
pricing**, beside **About**.

The page says what Heimdall is, under the headline "Sign-in for your apps,
without building it yourself." and the badge "Accounts opened by invitation". Its
sections are **Everything sign-in needs**, **How it works**, **Simple plans**,
**Get started with Heimdall** and **Who sells Heimdall**. **Sign in** opens the
app's sign-in screen, and every **Request access** button jumps to the form.

The plans are Starter (1 scope, 1,000 users), Growth (5 scopes, 10,000 users,
marked "Most popular") and Scale (20 scopes, 50,000 users). The prices are read
from the API when the page opens. **Monthly** and **Yearly · 2 months free**
switch between the two prices of each plan. Under the plans, "Need more than 20
scopes or 50,000 users?" offers **Contact us**, an email link.

To ask for an account:

1. Under **Get started with Heimdall**, the page says "New accounts are opened by
   invitation. Leave your email and we'll be in touch to set yours up."
2. Enter your address in **Email** and press **Request access**.
3. The page shows the API's answer, which is the same for every valid address,
   and empties the field. If the address is new, a confirmation email is on its
   way.
4. Open the email and follow its confirm link. It opens `/waiting-list/confirm`,
   titled "Waiting list", which says "Confirm that you want a place on the
   waiting list. We will email you when there is one."
5. Press **Confirm my place**. Only the button confirms: opening the link alone
   changes nothing. The page then shows the API's answer.

To leave the waiting list:

1. Follow the leave link of the same email. It opens `/waiting-list/leave`,
   titled "Leave the waiting list", which says "Leaving removes your address
   from the waiting list, and you will not be invited."
2. Press **Leave the waiting list**. Only the button removes the address. The
   page then shows the API's answer.

On the web, both link pages offer **About Heimdall and its plans**, which opens
the public page.

The page's footer links the **Privacy notice**, the **Terms of service** and the
**Refund policy**. In the app they are the screens `/privacy`, `/terms` and
`/refunds`, each open to anyone.

Other things that can happen:

- **The address is not an email address.** "Enter a valid email address."
  Nothing is sent.
- **The waiting list is closed, or the API refuses.** The API's message is shown
  and the address stays in the field.
- **Too many requests.** "Too many requests." with how long to wait, or "Try
  again later." The address stays in the field.
- **Heimdall cannot be reached.** "Could not reach Heimdall. Check your
  connection and try again." The address stays in the field.
- **The prices cannot be read.** A plan shows its limits and no price. The page
  holds no price of its own. The form works as before.
- **JavaScript is off.** The form stays hidden, and a note says to turn
  JavaScript on or to write to the contact address.
- **A link page is opened without its token.** "This link isn't valid." Nothing
  is sent.
- **The link is no longer valid.** It is unknown, was replaced by a newer email
  or was already used. The API's message is shown. The page never says whether
  an address is on the list.
- **A link page cannot reach the API.** It offers a retry.

## UI-46: Waiting list

Screen: `/system-settings/waiting-list`, titled **Waiting list**, from the
**Waiting list** tile on **System settings**: "Addresses left on the public page
by people who want an account." Actor: System Admin. The tile is shown whatever
Heimdall's registration mode.

1. Open **System settings**, then **Waiting list**.
2. The list shows each entry's **Email**, when it **Joined**, when it was
   **Confirmed** and when it was **Invited**, with "—" for a step that has not
   happened. It is paged, oldest first.
3. **Confirmed** and **Unconfirmed** choose which entries are listed; the screen
   opens on the confirmed ones. **Not invited yet** keeps only the entries no
   invitation was sent to. Changing either returns to the first page.
4. Tick the entries you want to act on.

To invite the selection:

1. Press **Invite selected**, which shows how many are ticked.
2. Heimdall's invitations screen opens with those addresses in its form, one per
   line, and the kind **Customer**. Send them as described under
   [Inviting a customer]({{< relref "/docs/user-guide/customers-and-billing#inviting-a-customer" >}}).

To remove the selection:

1. Press **Remove selected**.
2. A confirmation, "Remove 1 entry?" or "Remove &lt;n&gt; entries?", says the
   address, or "These addresses", will leave the waiting list. Press **Remove**.
3. The entries are removed one after another, the page is read again, and the
   screen says how many entries were removed.

Other things that can happen:

- **You cancel the confirmation.** Nothing is removed.
- **A removal is refused.** Each refused entry is shown as its address followed
  by the API's message. The others are removed, and the count is of those only.
- **Nothing is listed.** "No confirmed entries." or "No unconfirmed entries.",
  the second with "Addresses not yet confirmed are kept seven days."
- **You are not a System Admin.** **System settings** is not offered and the
  address shows "Not available for your role". If the API refuses the list, a
  panel says "Only a System Admin may see the waiting list. Nothing is wrong
  with your session.", with **Back to Home**.
- **The list cannot be read.** The errors are shown with a retry.
