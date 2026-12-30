---
title: Scopes
linkTitle: Scopes
weight: 50
description: >
  Browse, create, update and delete scopes, manage their owners, switch Google Sign-In on or off, set a scope's email links, discard pending registrations, and answer an invitation to co-own a scope.
---

A scope is the tenant boundary of one client system. It holds that system's
owners, users, applications, permissions and Google users. Everything else in the
administration screens (persons, applications, permissions, Google users) lives
inside a scope, and you reach it from the scope's detail screen.

**Who can reach it:** System Admin and Scope Admin. A System Admin sees and manages
every scope. A Scope Admin sees and manages only the scopes they own, cannot create
or delete a scope, and sees a scope's name and description read-only. A Scope
Admin who holds a customer account is the exception: see
[A customer's scopes]({{< relref "/docs/user-guide/customers-and-billing#a-customers-scopes" >}}).
A User does not see these screens.

## UI-10: Browse and search scopes

Screen: `/scopes`, the **Scopes** destination in the navigation.

1. Open **Scopes**.
2. The UI asks the API for a page of scopes, using the current page, page size,
   search text and the **Include deleted** switch.
3. The page is shown as cards on a narrow window and as a table on a wide one. Each
   scope shows its name and description, its Google Sign-In state (On or Off), its
   owner count and whether it is active or deleted. Press a scope to open it.
4. Page through the list, search by name with **Search by name**, or switch
   **Include deleted** to see deleted scopes.

Other things that can happen:

- **Empty list.** "No scopes yet" explains what a scope is and, for a System
  Admin, offers **New scope**. "No scopes matched" offers **Clear filters**.
- **The request fails.** An error panel shows the API's messages and a retry
  button. Your filters are kept.
- **You are a Scope Admin.** The list contains only the scopes you own and there
  is no **New scope** button.
- **Changing the search or the switch** returns to the first page.
- **Loading.** A placeholder holds the place of the list so the layout does not
  jump.

## UI-11: Create a scope

Screen: `/scopes/new`. Actor: System Admin, or a customer, whose new scope is
billed to their own account
([A customer's scopes]({{< relref "/docs/user-guide/customers-and-billing#a-customers-scopes" >}})).

1. From the scopes list, press **New scope**.
2. Enter a name and a description, and add at least one owner. Press **Add owner**
   to pick a Scope Admin or a System Admin, or press **Add me** to add yourself.
   **Add me** is what makes a first scope possible before any Scope Admin exists.
3. Press **Create scope**.
4. The API creates the scope. The UI confirms and opens the new scope's detail.

Other things that can happen:

- **Empty name, or no owner.** Submission is blocked. Each refused field shows its
  message and the first one is scrolled into view. With no owner the form says to
  add at least one.
- **The name already exists.** The API's messages are shown against the name and
  the rest of the form is kept.
- **An owner is rejected.** The API only accepts a Scope Admin or a System Admin
  as an owner. Its messages are shown against the owner selector.
- **You cancel a modified form.** The UI asks for confirmation first.
- **The request fails for transport reasons.** The form stays filled in and offers
  a retry.

## UI-12: View and update a scope

Screen: `/scopes/:scopeId`. A Scope Admin can only open a scope they own.

1. Open a scope from the list, or by its URL.
2. The UI shows the scope: its name and description, its scope ID with a copy
   button, how many owners it has, and links to its Owners, **Sign-in & sign-up**
   settings, Persons, Applications, Permissions and Google users, and, while
   the scope is not deleted, its **Pending registrations** and **Invitations**.
   A client system needs the scope ID to create and authenticate its users.
3. A System Admin presses **Edit**, changes the name or the description and presses
   **Save changes**.
4. The UI sends the change to the API and shows the updated record.

Other things that can happen:

- **The scope does not exist.** A "Scope not found" panel offers a way back to the
  list.
- **The API answers that you may not.** The "Not available for your role" panel
  is shown.
- **The update is rejected.** For example, the name is a duplicate. The API's
  messages are shown against the field.
- **The scope is deleted.** It is shown read-only and marked as deleted.
- **Nothing changed.** **Save changes** stays disabled until a field differs.
- **You are a Scope Admin.** The name and description are shown read-only and
  there is no **Edit** button, because only a System Admin may update them. The
  owners, and the Google Sign-In switch on **Sign-in & sign-up**, remain yours
  to change.

## UI-13: Delete a scope, logically and permanently

Screen: `/scopes/:scopeId`, in the "Delete this scope" section at the bottom.
Actor: System Admin. A customer can delete logically a scope their own account
pays for; permanent deletion is the System Admin's alone.

Logical deletion:

1. Press **Delete scope**.
2. A confirmation dialog names the scope and explains that the record is kept and
   can be restored by the API.
3. Confirm. The UI deletes the scope and returns to the list with a confirmation.

Permanent deletion:

1. Press **Delete permanently**.
2. A confirmation dialog names the scope and says the scope and everything in it,
   its persons, applications, permissions and Google users, are erased. It asks you
   to type the scope's name before the confirm button works.
3. Confirm. The UI deletes the scope and returns to the list with a confirmation.

Other things that can happen:

- **You cancel.** The dialog closes and nothing is sent.
- **The API refuses.** Its messages are shown and the scope stays open.
- **The typed name does not match.** The confirm button stays disabled.
- **The scope is already deleted.** The UI treats it as done and returns to a
  refreshed list.
- **You are a Scope Admin.** Neither button is shown.

## UI-14: Manage scope owners

Screen: `/scopes/:scopeId/owners`, from the **Owners** link on the scope's detail.
A Scope Admin can only manage the scopes they own.

1. Open **Owners**. The UI lists the scope's current owners.
2. To add an existing Scope Admin as a co-owner (or, as a System Admin, an existing
   System Admin), press **Add existing** and pick the person.
3. To create a brand-new Scope Admin as a co-owner, press **Create owner**, fill
   in a name, an email and a password, and press **Create**.
4. To promote an existing user of the scope, find them under **Promote a user** and
   press **Promote**. A confirmation explains that the person stops being a user of
   the scope and becomes a Scope Admin and co-owner.
5. To remove an owner, press the remove icon beside them and confirm.

Other things that can happen:

- **It is the last owner.** The API refuses to remove the only owner. The remove
  button is disabled when the list has a single owner.
- **The person is not a Scope Admin.** The API refuses and its messages are shown.
- **The person is already an owner.** The API refuses a duplicate, and people who
  already own the scope are left out of the picker.
- **Creating a co-owner fails validation.** An empty name, a malformed email or a
  rejected password shows the API's messages against the field. The dialog stays
  open with what you typed.
- **You are a Scope Admin adding an existing administrator.** The API invites
  the person instead of making them an owner at once. The screen says
  "Invitation sent" and lists them under **Pending invitations**, where they
  stay until they accept or decline (UI-39, below). **Withdraw** beside a
  pending invitation ends it after a confirmation; you can invite the person
  again later.
- **You cancel a promotion.** The dialog closes and nothing is sent.
- **You remove yourself.** A Scope Admin removing their own ownership is warned
  that they lose access to the scope, and the screen refreshes accordingly.

## UI-15: Toggle Google Sign-In for a scope

Screen: `/scopes/:scopeId/sign-in-settings`, the **Google Sign-In** switch on the
scope's **Sign-in & sign-up** screen. A Scope Admin can change it for a scope they
own.

1. The screen shows a switch that reflects whether Google Sign-In is on. When
   it is off the text reads "Google sign-in is off for this scope."
2. Flip the switch.
3. The UI sends the new value to the API.
4. The switch settles on the state the API confirms.

Other things that can happen:

- **The API refuses.** The switch returns to its previous state and the API's
  messages are shown.
- **You turn it off while Google users exist.** Before anything is sent, a dialog
  titled "Turn Google Sign-In off?" says how many Google accounts in the scope will
  no longer be able to sign in.
- **A request is in flight.** The switch is disabled until it finishes, so it cannot
  be flipped twice.
- **The scope is Closed.** The switch is disabled and reads "Open the scope's
  registration before enabling Google sign-in." Google Sign-In can be on only in
  a scope whose registration mode is not Closed, and the scope cannot be closed
  while it is on. See
  [Sign-up and invitations]({{< relref "/docs/user-guide/sign-up-and-invitations" >}}).

Google Sign-In is off by default. The people who sign in with it appear under
[Google users]({{< relref "/docs/user-guide/google-users" >}}).

## UI-31: Configure a scope's sign-in and sign-up

Screen: `/scopes/:scopeId/sign-in-settings`, titled **Sign-in & sign-up**, from
the **Sign-in & sign-up** entry in the scope's **In this scope** list, after
**Owners**. Actor: System Admin, or a Scope Admin who owns the scope.

The entry's summary says where the scope stands, for example
`Google on · Invite only · Custom email links`. It reads `Default email links`
while the scope has no verification, password-reset or invitation link of its
own.

The screen has two cards:

- **Ways in** holds the **Google Sign-In** switch (UI-15, above) and, under
  **Registration**, the scope's registration mode (UI-41, on
  [Sign-up and invitations]({{< relref "/docs/user-guide/sign-up-and-invitations" >}})).
  The mode replaces the API's older self-registration switch, which has no
  control here.
- **Email links** holds the addresses the scope's emails link to. This section
  covers the **Verification link** and the **Password-reset link**. The
  **Invitation link** and the sender, on the same card, are described under
  UI-41.

To point a scope's emails at the client system's own screens:

1. Press **Edit** on the **Email links** card.
2. Enter the **Verification link**, whose help text reads "Sign-up confirmation
   and email verification. Leave empty to use Heimdall's default.", and the
   **Password-reset link**, "Password recovery. Leave empty to use Heimdall's
   default."
3. Press **Save changes**. The links on the card are saved together and the card
   says "Saved." **Cancel** puts back the saved values and sends nothing.

A link must be a full address starting with `https://` or `http://`, with a
host, of at most 2048 characters. A link you empty is cleared, and the scope's
emails use Heimdall's default for it again.

Other things that can happen:

- **A link is not a full address.** The field says "Enter a full link starting
  with https:// or http://." A link that is too long says "Use at most 2048
  characters." Nothing is sent.
- **The API refuses the links.** Its messages are shown against the field they
  name, or in a banner, and what you typed is kept.
- **The API cannot be reached.** A banner offers a retry and what you typed is
  kept.
- **Nothing changed.** **Save changes** stays disabled until a field differs.
- **The scope is deleted, missing, or not yours.** As for the registration mode:
  see
  [When a scope's settings go differently]({{< relref "/docs/user-guide/sign-up-and-invitations#when-a-scopes-settings-go-differently" >}}).

## UI-35: Manage a scope's pending registrations

Screen: `/scopes/:scopeId/pending-registrations`, titled **Pending
registrations**, from the entry of that name in the scope's **In this scope**
list. Actor: System Admin, or a Scope Admin who owns the scope. The entry is not
shown on a deleted scope.

A pending registration is a sign-up that has not been confirmed yet: the person
signed up to the scope and has not followed the link in their email. The screen
says so above the list: "These people signed up but have not confirmed yet.
Discarding a registration makes its emailed link stop working; the person may
sign up again."

1. Open **Pending registrations**. The subtitle shows the scope's name.
2. The list shows each registration's name and email, **Signed up** and
   **Expires**, **Attempts left**, and an **Expired** chip once it has expired.
   No link, code or password is shown.
3. To discard one, press **Discard** on its row. In the table it is a delete
   icon whose tooltip is "Discard the registration for &lt;email&gt;".
4. A confirmation asks "Discard the registration for &lt;email&gt;?" and says "Its
   confirmation link will stop working." Press **Discard**.
5. The list reloads on the same page and the screen says "Registration
   discarded."

Other things that can happen:

- **None pending.** "No pending registrations. Nobody is waiting to confirm a
  sign-up for this scope."
- **The registration is already gone.** It was confirmed, expired or discarded
  meanwhile. The list reloads and the screen says "That registration no longer
  exists."
- **You cancel the confirmation.** Nothing is sent.
- **The API refuses the discard.** Its messages are shown in a banner and the
  list stays.
- **The scope is not one you administer.** The "Not available for your role"
  panel is shown, with **Back to scopes**.
- **The scope does not exist.** "Scope not found." with **Back to scopes**.
- **The list cannot be read.** An error panel offers a retry.

## UI-39: Answer scope owner invitations

Screen: Home (`/`), in the **Scope invitations** card above the overview. Actor:
Scope Admin or System Admin.

When a Scope Admin adds an existing administrator as a co-owner of a scope, the
API invites that person instead of making them an owner at once (see UI-14).
The invited person answers here. The card says "You were invited to co-own
these scopes. Nothing changes until you accept." It is shown only when there is
something to show: an open invitation, or the outcome of your last answer.

1. Open Home. Each invitation shows the scope's name, "Invited by &lt;name&gt;" and
   when it expires, with **Decline** and **Accept**.
2. To accept, press **Accept**. A confirmation, "Accept the invitation to
   &lt;scope&gt;?", says "You become a co-owner of &lt;scope&gt; and can manage it straight
   away." Press **Accept**.
3. The card says "Invitation accepted. You now co-own &lt;scope&gt;.", and the scope
   appears in your scopes and in Home's overview.
4. To decline, press **Decline**. A confirmation, "Decline the invitation to
   &lt;scope&gt;?", says "The invitation ends. An owner of &lt;scope&gt; can invite you
   again." Press **Decline**. The card says "Invitation declined."

Other things that can happen:

- **No invitations.** The card is not shown.
- **The inviter's name is missing.** The API withholds it when the inviter was
  removed, restricted or anonymised, and the row leaves "Invited by" out.
- **You cancel a confirmation.** Nothing is sent.
- **The invitation is no longer open.** It was withdrawn, has expired or was
  answered elsewhere. The API's message is shown and the list is read again.
- **Another failure.** The card keeps the list and shows the API's messages.
- **The invitations cannot be read.** The card is not shown and the rest of
  Home is unaffected.
