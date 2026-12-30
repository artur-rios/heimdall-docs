---
title: Applications
linkTitle: Applications
weight: 70
description: >
  Browse, create, update and delete the applications of a scope, issue and revoke their credentials, and let an application send registration invitations.
---

An application is a non-human identity, usually another system, that uses a scope
for its identity. It lives in one scope and has an owner. The applications screens
work inside one scope. Open a scope (see
[Scopes]({{< relref "/docs/user-guide/scopes" >}})) and press **Applications**.

**Who can reach it:** System Admin, and Scope Admin for the scopes they own. A User
does not see these screens.

## UI-20: Browse applications in a scope

Screen: `/scopes/:scopeId/applications`.

1. Open **Applications** from the scope's detail.
2. The UI asks the API for a page of the scope's applications, using the page, page
   size, filters and the **Include deleted** switch.
3. The page shows each application's name, its owner and whether it is active or
   deleted.
4. Page through the list, search with **Search by name**, or switch **Include
   deleted**.

Other things that can happen:

- **Empty list.** "No applications yet" offers **New application**. "No
  applications matched" offers **Clear filters**.
- **The request fails.** An error panel shows the API's messages and offers a retry.
- **You may not see this scope.** The "Not available for your role" panel is shown.
- **An owner cannot be resolved to a person.** The row shows the owner's identifier
  instead of a name, so the row never goes blank.

## UI-21: Create an application

Screen: `/scopes/:scopeId/applications/new`. A Scope Admin can only create within a
scope they own.

1. Press **New application**.
2. Enter a name and choose an owner. The owner must be one of the scope's owners.
   A Scope Admin is offered only themselves, because that is the only owner the API
   accepts from them.
3. Press **Create application**.
4. The API creates the application. The UI confirms and opens its detail.

Other things that can happen:

- **Empty name, or no owner.** Submission is blocked and the form says which. If
  the scope has nobody who could own an application, the form says so.
- **The name already exists in the scope.** The API's messages are shown against the
  name.
- **The owner is refused.** The API's messages are shown against the owner
  selector. The selector lists only people who can own an application in the scope,
  which avoids most refusals.
- **You cancel a modified form.** The UI asks for confirmation first.

## UI-22: View and update an application

Screen: `/scopes/:scopeId/applications/:applicationId`.

1. Open an application from the list, or by its URL.
2. The UI shows its name, its owner, its identifier, its scope and its state.
3. Press **Edit**, change the name or the owner, and press **Save changes**.
4. The UI sends the change to the API and shows the updated record.

Other things that can happen:

- **The application does not exist.** An "Application not found" panel offers a way
  back.
- **The API answers that you may not.** The "Not available for your role" panel is
  shown.
- **The update is rejected.** The API's messages are shown against the field.
- **The application is deleted.** It is shown read-only, marked as deleted.
- **Nothing changed.** **Save changes** stays disabled until a field differs.

## UI-23: Delete an application, logically and permanently

Screen: `/scopes/:scopeId/applications/:applicationId`, in the "Delete this
application" section at the bottom. A System Admin can do both kinds of deletion.
A Scope Admin can do the logical one only.

Logical deletion:

1. Press **Delete application** and confirm in a dialog that names it.
2. The UI deletes it and returns to the list.

Permanent deletion (System Admin):

1. Press **Delete permanently**. The dialog asks you to type the application's name.
2. Confirm. The UI deletes it and returns to the list.

Other things that can happen:

- **You cancel.** Nothing is sent.
- **The API refuses.** Its messages are shown and the application stays open.
- **The typed name does not match.** The confirm button stays disabled.
- **You are a Scope Admin.** You never see the permanent deletion control.

## UI-37: Manage an application's credentials

Screen: `/scopes/:scopeId/applications/:applicationId`, in the **Credentials**
card, below **Registration invitations** and above the deletion section. Actor:
a System Admin, and a Scope Admin who owns the application and still owns its
scope. The card is not shown for a deleted application.

An application authenticates with the secret of a credential. The card explains:
"An application exchanges a secret for a token at POST /api/applications/token.
At most two secrets may be live, so a new one can be deployed before the old one
is revoked." What the application does with the secret is described in
[Application authentication]({{< relref "/docs/api/flows/application-authentication" >}}).

The list:

1. Open an application. The card lists its credentials, newest first.
2. Each row shows a chip, **Live**, **Revoked** or **Expired**, the
   credential's identifier with a copy button, and "Issued … · Expires … · Last
   used …". **Expires** and **Last used** read "Never" when there is no date. A
   revoked credential adds "· Revoked …" with its date. No secret is ever
   listed.

Issue a credential:

1. Press **Issue credential**. The dialog is titled "Issue a credential".
2. Optionally choose a day the credential expires on. The button reads "Never
   expires" until you choose one, then "Expires on" with the date; **No expiry**
   clears it. The day can be from today to five years ahead, and the credential
   expires at the end of that day.
3. Press **Issue**. The dialog cannot be closed while the request runs.
4. A second dialog, "Store this secret now", shows the secret with a **Copy**
   button and warns: "This is the only time the secret is shown. Store it in the
   application's secret store now."
5. Press **I've stored it**. That button is the only way to close the dialog.
   The list then shows the new credential.

Revoke a credential:

1. Press **Revoke** beside a credential that is not revoked.
2. A confirmation asks "Revoke this credential?" and says "Tokens issued from it
   stop working at the next check." Press **Revoke**.
3. The card says "Credential revoked." and the list reloads, with the
   credential marked **Revoked**.

Other things that can happen:

- **No credentials.** "This application has no credentials yet."
- **Two credentials are live.** **Issue credential** is disabled and the card
  says "Revoke a credential before issuing another."
- **You try to leave while a secret is pending.** While the issue request runs
  or the secret is on screen, leaving the application asks "Leave without the
  secret?": "The secret is shown only once. If you leave now, it cannot be shown
  again; revoke this credential and issue another." **Leave** goes on;
  **Cancel** keeps you on the page with the secret.
- **The API refuses.** Its message is shown in the card, and in the issue dialog
  for a refused issue. A `409` means the limit was reached or the credential was
  already revoked meanwhile, and the list reloads.
- **The API cannot be reached while issuing.** The dialog adds "A credential may
  have been issued without its secret being shown. Check the list, and revoke
  any credential you don't recognise." The list reloads, so a credential issued
  without its secret can be revoked.
- **The list cannot be read.** A banner offers **Retry**, and **Issue
  credential** stays disabled until the list has loaded.
- **You cancel.** Nothing is sent.

## UI-51: Let an application send registration invitations

Screen: `/scopes/:scopeId/applications/:applicationId`, in the **Registration
invitations** card, above **Credentials**. It is not shown for a deleted
application.

An application can invite people to its scope itself, with its own token, for
example to let a product invite its own customers. It is off until you turn it on.

1. Turn on **Can send registration invitations**.
2. The UI sends the change to the API and the switch shows the saved value.
3. From then on the application may send invitations to this scope, and list and
   revoke the ones it sent. This works only while the scope's registration mode
   accepts invitations (see
   [Sign-up and invitations]({{< relref "/docs/user-guide/sign-up-and-invitations" >}})).
4. Turn it off to stop the application. The invitations it already sent keep
   working, and you can still see and revoke them in the scope's invitations list,
   where they show the application's name with an application icon.

Other things that can happen:

- **The API refuses.** Its message is shown in the card, and the switch stays
  where it was.
- **The scope is suspended.** The switch is disabled.
- **You renamed the application.** The switch keeps its value.
- **You own the scope but not the application.** The API lets any owner of the
  scope set this, but the app opens only your own applications. Set it through the
  API instead (`PUT /api/scopes/{scopeId}/applications/{id}/registration-invitations`).
