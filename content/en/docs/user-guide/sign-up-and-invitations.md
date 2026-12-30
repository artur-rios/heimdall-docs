---
title: Sign-up and invitations
linkTitle: Sign-up and invitations
weight: 55
description: >
  Choose how people join a scope or Heimdall, send and revoke registration invitations, and create an account with an invitation code.
---

Every scope has a registration mode, which says how people join it, and Heimdall
has one of its own, which says how administrators join it. Two of the modes
accept invitations: an owner or a System Admin has Heimdall email a code to an
address, and the person at that address creates their account with it. The API
side of all this, with every answer it gives, is the
[Registration invitations]({{< relref "/docs/api/flows/registration-invitations" >}})
flow.

**Who can reach it:** a scope's registration settings and invitations are for a
System Admin, and for a Scope Admin on the scopes they own. Heimdall's own
settings and invitations are for a System Admin only. The two sign-up pages are
for anyone who is not signed in; a signed-in visitor is sent to Home, and a
restricted session to the restricted-session screen.

The modes, with the description each one shows:

| Mode | Description in the UI | Accepts invitations | Lets anyone sign up |
| --- | --- | --- | --- |
| Closed | "Only the scope's owners add people." | No | No |
| Invite only | "People join with an invitation code." | Yes | No |
| Open with invites | "Anyone can sign up, and invitation codes also work." | Yes | Yes |
| Open without invites | "Anyone can sign up; invitations are off." | No | Yes |

Heimdall offers only Closed ("Only System Admins add administrators.") and
Invite only ("Administrators join with an invitation code."). Signing up without
a code happens on the client system's own sign-up screen; Heimdall UI's sign-up
pages always ask for a code.

## UI-41: Registration settings

### A scope's registration mode

Screen: `/scopes/:scopeId/sign-in-settings`, titled **Sign-in & sign-up**, from
the **Sign-in & sign-up** entry in the scope's **In this scope** list. Actor:
System Admin, or a Scope Admin who owns the scope.

1. Open **Sign-in & sign-up**. The **Ways in** card holds the **Google Sign-In**
   switch and, under **Registration**, the four modes as one choice, each with
   its description and the scope's current mode selected. A wide window shows
   them side by side, a narrow one as a list of options.
2. Choose a mode. If the change takes something away, a confirmation says what
   first (see below). Confirm it.
3. The UI sends the mode to the API, and the choice settles on the mode the API
   confirms. The scope's **Sign-in & sign-up** entry shows the mode's label in
   its summary, for example `Google off · Invite only · Default email links`.

What the confirmation says:

- **The new mode is Closed.** It is titled "Close registration?", its button is
  **Close**, and it opens with "New sign-ups will be refused."
- **Any other change that takes something away** is titled "Change
  registration?", with **Change**. Going from Open with invites or Open without
  invites to Invite only opens with "Self-registration will close: only people
  with an invitation code can sign up."
- **Leaving a mode that lets anyone sign up for one that does not** adds "People
  who have signed up but have not yet followed the link in their email will not
  be able to finish, and will need to sign up again once it reopens."
- **Leaving a mode that accepts invitations for one that does not** adds
  "Pending invitations stop working until invitations are accepted again." The
  invitations are kept: they work again if the scope accepts invitations again
  before they expire.
- **Opening self-registration with no verification link.** Choosing Open with
  invites or Open without invites from Closed or Invite only, while the scope has
  no **Verification link**, asks "Open self-registration?", with **Open**, and
  ends "Sign-up confirmation emails will link to Heimdall's default page, not
  your application's. Open self-registration anyway?" Anything the change takes
  away is said first, in the same dialog. Moving between the two open modes does
  not ask this.

Any other choice is sent at once, for example from Closed to Invite only.

### Google Sign-In and Closed

The **Google Sign-In** switch and Closed exclude each other:

- **While the scope is Closed**, the switch is disabled and reads "Open the
  scope's registration before enabling Google sign-in."
- **While Google Sign-In is on**, Closed is disabled, with "Turn off Google
  sign-in before closing registration." below the choice.

The switch itself is described under
[UI-15]({{< relref "/docs/user-guide/scopes#ui-15-toggle-google-sign-in-for-a-scope" >}}).

### The invitation link

The **Email links** card on the same screen has an **Invitation link** beside the
**Verification link** and the **Password-reset link**, with the help text
"Invitation emails. Leave empty to use Heimdall's default."

1. Press **Edit**.
2. Enter the address of the client system's sign-up screen. Like the other two,
   it must be an absolute `http` or `https` address with a host, of at most 2048
   characters.
3. Press **Save changes**. The three links are saved together.

An invitation email then links to that address followed by
`?code=<code>&scope=<scopeId>`. Left empty, the email uses Heimdall's default:
the deployment's own invitation address, or the code alone when the deployment
has none.

### The sender

The same card has a **Sender address** and a **Sender name**, with the help text
"Who your users see as the sender of these emails. Empty: Heimdall's." With them
set, every email Heimdall sends the scope's users and invitees comes from that
address and name instead of Heimdall's. Only a System Admin can change them: a
scope's owners see them read-only, and while they edit the links each says
"Only a System Admin can change it."

1. As a System Admin, press **Edit**.
2. Enter the address, one Heimdall's email service lets it send from, and the
   name people should see, for example `Moneta`. The name has at most 64
   characters, no line breaks and none of `" < > @ \`.
3. Press **Save changes**. The sender is sent only when it changed.

An address the email service doesn't allow is refused, and "Heimdall may not
send from this address." shows under the **Sender address** field. Emptying both
fields puts Heimdall's own sender back.

### When a scope's settings go differently

- **The state changed under you.** The API answers `409` to a mode or Google
  change. Its message is shown, and the UI reads the scope again, so both
  controls show where the scope stands.
- **You cancel a confirmation.** Nothing is sent.
- **The API refuses a change.** A refusal of the mode or of the Google switch,
  a `403` included, shows the API's messages in a banner, and the control keeps
  the confirmed state.
- **The scope cannot be read.** A scope you do not administer shows "Not
  available for your role", and one that does not exist shows "Scope not
  found", each with **Back to scopes**.
- **A request is in flight.** The mode and the Google switch are disabled until
  it finishes, and while the email links are being saved.
- **The scope is deleted.** The screen is read-only: "This scope is deleted. Its
  settings are shown for reference and cannot be changed."

### Heimdall's registration mode

Screen: `/system-settings`, **System settings** in the navigation. Actor: System
Admin.

1. Open **System settings**. The **Heimdall sign-up** section shows Closed and
   Invite only, Heimdall's current mode selected.
2. Choose a mode. Choosing Closed asks first, in a dialog titled "Close Heimdall
   sign-up?": "Nobody can sign up to Heimdall until you reopen it. Pending
   invitations stop working." Press **Close** to go ahead. Choosing Invite only
   is sent at once.
3. The choice settles on the mode the API confirms. While Heimdall is Invite
   only, an **Invitations** tile, "Invite administrators to sign up to
   Heimdall.", opens Heimdall's invitations (UI-42).

Other things that can happen:

- **You cancel the confirmation.** Nothing is sent.
- **The API refuses.** Its messages are shown in a banner and the choice keeps
  the confirmed mode.
- **You are not a System Admin.** **System settings** is not offered, and
  `/system-settings` and `/system-settings/invitations` show "Not available for
  your role".
- **Heimdall's mode cannot be read.** The screen shows the errors with **Retry**.

## UI-42: Registration invitations

Screen: `/scopes/:scopeId/invitations`, the **Invitations** entry in the scope's
**In this scope** list, whose summary is the scope's mode. The entry is offered
to a System Admin and to the scope's owners while the scope is not deleted.
Heimdall's invitations are at `/system-settings/invitations`, from **System
settings**, for a System Admin only. Both screens work the same way. Heimdall's
says "Heimdall — each invitation creates a System Admin.", and its form also has
a **Kind**, Customer or System Admin: a Customer invitation creates a customer
instead, and is described under
[Inviting a customer]({{< relref "/docs/user-guide/customers-and-billing#inviting-a-customer" >}}).

Sending:

1. Open **Invitations**. The send form is above the list.
2. Enter the addresses in **Email addresses**, separated by commas, semicolons
   or new lines. The UI trims each one, drops blank entries and repeats (case
   does not matter) and keeps the order. Up to 50 go at a time.
3. Choose a **Validity**: "1 hour", "1 day", "7 days" (the default), "14 days",
   "30 days" or "Custom". Custom takes a whole number of **Hours**, from 1 to 720.
4. Press **Send invitations**. One request is sent, however often you press it.
5. The UI shows one row per address, in the order given, with its outcome:

   | Outcome | What it means |
   | --- | --- |
   | "Sent" | An email with a code went to the address. The row shows when the invitation expires. |
   | "Already registered" | The address already has an account there. Nothing is sent. |
   | "Sent recently — try again in a few minutes" | The address was invited here recently. Nothing is sent, and the earlier code keeps working. |
   | "Not a valid address" | The API does not take it as an email address. Nothing is sent. |

6. When at least one address was sent, the list below reloads.

Only "Sent" addresses get an email. The code is in that email and nowhere else:
the API never returns it to the UI, and it cannot be looked up later. Sending a
new invitation to an address revokes the one it already had, so an address that
lost its email is simply invited again. The **Email addresses** field keeps the
addresses that were not sent, one per line, so you can correct them and send
again; it is emptied when every address was sent.

Listing and revoking:

1. The list shows the invitations newest first, with **Email**, **Status**,
   **Expires** and **Invited by** ("—" when the API does not say who). An
   invitation the scope's application sent with its own token shows the
   application's name with an application icon (see
   [Applications]({{< relref "/docs/user-guide/applications" >}})).
2. Filter by status: All, Pending, Used, Revoked, Expired or Exhausted. Changing
   the filter returns to the first page.
3. A **Pending** invitation offers **Revoke**. A confirmation, "Revoke the
   invitation?", says "The code sent to &lt;email&gt; stops working." Press
   **Revoke**.
4. The screen says "Invitation revoked." and reads the list again.

An invitation is Used once someone has created their account with it, and
Exhausted when its code was tried with the wrong address too many times.

Other things that can happen:

- **No address.** "Enter at least one email address." Nothing is sent.
- **More than 50 addresses.** "Up to 50 addresses at a time." Nothing is sent.
- **A custom validity out of range.** "Between 1 and 720 hours." Nothing is
  sent.
- **The mode does not accept invitations.** The form is disabled and says "This
  scope isn't accepting invitations. Change its registration mode first." For
  Heimdall it says "Heimdall isn't accepting invitations. Set Heimdall sign-up
  to Invite only first." The list still shows the invitations already sent.
- **The mode changed while you were sending.** The API answers `409`
  "Registration here doesn't accept invitations." Its message is shown and
  nothing is listed as sent. The UI reads the mode again, so the form turns off
  and says the target isn't accepting invitations.
- **Too many requests.** A `429` shows the API's message and when to try again.
  Nothing is sent, and the whole send form stays disabled until that wait is
  over.
- **The invitation changed before you revoked it.** It was used, expired or
  revoked meanwhile, and the API answers `409`; or it is gone, and the API
  answers `404`. Either way the API's message is shown and the list reloads
  with the true status.
- **You cancel a revoke.** Nothing is sent.
- **Empty list.** "No invitations sent yet." A filter with no match, such as
  "No pending invitations.", offers **Show all**.
- **The list cannot be read.** The errors are shown with **Retry**, and the
  filter is kept.
- **The API refuses your role.** The "Not available for your role" panel is
  shown.
- **The scope no longer exists.** The list says "Scope not found." with **Back
  to scopes**.

## UI-43: Sign up to a scope by invitation

Screen: `/sign-up`, titled "Create your account". Actor: anyone who is not signed
in and holds an invitation code sent to their address.

The scope is the one the client system names, as for the sign-in screen (see
[The target scope]({{< relref "/docs/application#the-target-scope" >}})). There
are two ways to arrive:

- **From the invitation email.** Its link opens
  `/sign-up?code=<code>&scope=<scopeId>`. The UI takes the code into the form
  once and removes it from the address bar, and a later visit without the link
  opens an empty field.
- **From the sign-in screen.** **Have an invitation? Create an account** is
  offered there when the scope's mode accepts invitations. Type or paste the code
  from the email.

1. The page says "Use the invitation code you were sent." and asks for **Name**,
   **Email**, **Password**, **Confirm password** and **Invitation code**.
2. The code is checked as soon as it is complete: at once when the link brought
   it, or once 16 characters are typed, not counting spaces and hyphens. Case and
   hyphens do not matter. A good code shows "Valid invitation".
3. Fill in the rest. **Email** must be the address the invitation was sent to.
4. Press **Create account**. One request is sent, however often you press it.
5. The account is created with its address already verified, and you are taken
   to the sign-in screen, which says "Your account is ready. You can sign in
   now."

With Google: when the UI build offers Google Sign-In, the page shows the Google
control too. Enter the code first, then use the control. The code goes with
Google's ID token, so it must be the one sent to that Google account's address.
On success you are signed in. A person who already has a Google account in the
scope just signs in.

Other things that can happen:

- **The scope does not accept invitations, or no scope is named.** The page says
  "This scope isn't accepting sign-ups by invitation." and shows no form.
- **The mode cannot be read.** The page shows the API's errors, or "Could not
  reach the API. Check your connection and try again.", with **Retry** and
  **Back to sign in**, and no form.
- **The code is not valid.** The field says "This invitation code is not
  valid." You can still submit, and the API decides. A used, revoked, expired or
  mistyped code, or one sent to another address, gets the same answer.
- **The API refuses.** Its message is shown as it is, against the field it names
  or in a banner, for example "This scope accepts registrations by invitation
  only." A refusal of the code goes away once you change the code.
- **The address already has an account.** "This address already has an account.
  Sign in instead." The code is not spent. **Back to sign in** takes you to the
  sign-in screen.
- **Passwords differ.** "Passwords don't match." Nothing is sent.
- **Too many requests.** A `429` shows the API's message and when to try again.
- **The API cannot be reached.** "Could not reach the API. Check your connection
  and try again." What you typed is kept.

## UI-44: Sign up to Heimdall by invitation

Screen: `/admin-sign-up`, titled "Create your administrator account". Actor:
anyone who is not signed in and holds a Heimdall invitation code sent to their
address by a System Admin.

The page is reached from the link in the invitation email,
`/admin-sign-up?code=<code>`, whose code is taken and removed from the address
bar as on `/sign-up`. An invitee whose email holds only the code, because no
invitation link is configured, opens `/admin-sign-up` themselves and types the
code. The sign-in screen has no link to it.

1. The UI reads Heimdall's mode, then shows the form of UI-43: **Name**,
   **Email**, **Password**, **Confirm password**, **Invitation code** and
   **Create account**. There is no Google sign-up.
2. The code is checked as on `/sign-up`, against Heimdall rather than a scope.
3. Fill in the rest with the address the invitation was sent to, and press
   **Create account**.
4. A System Admin account is created, and you are taken to the sign-in screen,
   which says "Your account is ready. You can sign in now."

Other things that can happen:

- **Heimdall is Closed.** The page says "Sign-up is closed." and shows no form.
- **Heimdall's mode cannot be read.** As on `/sign-up`: the errors, **Retry**
  and **Back to sign in**.
- **The code is not valid.** "This invitation code is not valid." Nothing is
  created.
- **The API refuses, or the address already holds an administrator account.**
  The API's message is shown as it is.
- **Too many requests.** A `429` shows the API's message and when to try again.
- **The API cannot be reached.** As on `/sign-up`.
