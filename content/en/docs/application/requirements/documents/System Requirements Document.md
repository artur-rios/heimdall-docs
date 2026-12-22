---
title: "System Requirements Document"
linkTitle: "System Requirements Document"
slug: "system-requirements-document"
weight: 20
description: "Functional and non-functional requirements, the screen inventory, and the authorization matrix."
---

# System Requirements Document — Heimdall UI

## 1. Introduction

### 1.1 Purpose

This document states **what Heimdall UI must do**, as numbered requirements, and **what qualities it
must have** while doing it. The [Use Case Specification Document](Use%20Case%20Specification%20Document.md)
describes the flows that satisfy these requirements; the
[Technology Stack Document](Technology%20Stack%20Document.md) records what they are built with.

### 1.2 Requirement identifiers

| Prefix | Area |
| --- | --- |
| `FR-AU` | Authentication, session, and account recovery |
| `FR-SC` | Scope management |
| `FR-PE` | Person management |
| `FR-AP` | Application management |
| `FR-PM` | Scope permission management |
| `FR-GU` | Google user management |
| `FR-AL` | Audit trail |
| `FR-WL` | Public page and waiting list |
| `FR-CA` | Customer accounts |
| `FR-UX` | Shell, navigation, responsiveness, and theming |
| `NFR` | Non-functional |

---

## 2. Functional requirements

### 2.1 Authentication, session, and recovery (`FR-AU`)

| ID | Requirement | Use case |
| --- | --- | --- |
| FR-AU-01 | The client shall authenticate a person by email and password through `POST /api/auth/login`, sending the configured scope as Google sign-in does. | UI-01 |
| FR-AU-02 | The client shall detect a two-factor challenge in the login response and continue into the challenge flow instead of establishing a session. | UI-01, UI-02 |
| FR-AU-03 | The client shall send a challenge token to `POST /api/auth/2fa/verify` and to no other endpoint, and shall never persist it. | UI-02 |
| FR-AU-04 | The client shall accept a generated code or a recovery code as the second factor, and shall let the user choose among the methods the API reports as available. Every field that takes a recovery code (sign-in, disabling, regenerating, an own email change) accepts the sixteen-character `XXXX-XXXX-XXXX-XXXX` form and the older `XXXX-XXXX` one, in any case and with or without hyphens or spaces, sets no length limit, and sends the code as typed, trimmed; the keyboard neither corrects nor completes it. | UI-02, UI-08, UI-09 |
| FR-AU-05 | The client shall store the bearer token and its expiry in the platform's secure storage, and shall restore the session from it at start-up. On the web the session is restored only in the tab that signed in: across a reload of that tab, and wherever the browser restores that tab's session storage. | UI-01, UI-07 |
| FR-AU-06 | The client shall discard a stored token whose expiry has passed without contacting the API. | UI-07 |
| FR-AU-07 | The client shall attach the bearer token to every authenticated request as an `Authorization: Bearer` header. The token attached is the one held by the session the client is showing, never one read back from storage, so a request always acts as the identity on screen. | UI-07 |
| FR-AU-08 | The client shall clear the session and route to sign-in whenever the API answers `401` to a request made under the session, except a `401` refusing a password or code typed into that request, which the screen shows instead. Such a refusal is recognised by its message: "The password or code is incorrect." (every re-authentication under a token, including a paused one and `POST /api/auth/2fa/confirm`), and, from older APIs, "The current password is incorrect.", "The code or recovery code is missing, incorrect, or already used." and "The credential presented was not accepted.". A `401` to a request made under an earlier session, one that has since ended or been replaced, leaves the current session alone. | UI-07 |
| FR-AU-09 | The client shall offer Google sign-in when a Google client id is configured, exchange the resulting ID token at `POST /api/auth/google`, and sign out through `POST /api/auth/google/sign-out`. | UI-06 |
| FR-AU-10 | The client shall request a password reset through `POST /api/auth/password-recovery` and shall show the same confirmation whether or not the address is registered. | UI-03 |
| FR-AU-11 | The client shall accept a reset token from a link and complete the reset through `POST /api/auth/password-reset`. On the web it shall remove the token from the address once read. | UI-04 |
| FR-AU-12 | The client shall accept a verification token from a link and complete verification through `POST /api/auth/verify-email`. On the web it shall remove the token from the address once read. | UI-05 |
| FR-AU-13 | The client shall offer to resend a verification email through `POST /api/auth/resend-verification`. | UI-05 |
| FR-AU-14 | The client shall show an authenticated user with an unverified address a dismissible prompt offering to resend the verification email. | UI-05 |
| FR-AU-15 | The client shall show the signed-in person their own profile, read through `GET /api/persons/{id}` — or, for a Google User, through `GET /api/scopes/{scopeId}/google-users/{id}`, read-only. | UI-08 |
| FR-AU-16 | The client shall let the signed-in person update their own name and email through `PUT /api/persons/{id}`. A change of email address (the trimmed values compared exactly, so case counts) shall be confirmed with `currentPassword`, and with `twoFactorCode` — an authenticator code or a recovery code — when the person's two-factor authentication is on; a name-only change sends neither. | UI-08 |
| FR-AU-17 | The client shall enable two-factor authentication through `POST /api/auth/2fa/enable`, sending the person's `currentPassword`, and confirm it through `POST /api/auth/2fa/confirm`. | UI-09 |
| FR-AU-18 | The client shall render an `otpAuthUri` as a scannable code and shall also present the secret as selectable text. | UI-09 |
| FR-AU-19 | The client shall display recovery codes exactly once, offer to copy or download them, and require acknowledgement before navigating away — a browser Back, Forward or typed address included — and ask the browser to confirm closing or reloading the tab while they wait. | UI-09 |
| FR-AU-19a | A copied credential secret, setup key or set of recovery codes shall, where the platform allows, be removed from the clipboard after 60 seconds, unless the clipboard has since changed. Where the platform does not let the application read the clipboard at that moment (an application in the background), the check stays pending and runs again each time the application returns to the foreground past the 60 seconds, until the clipboard can be read; it is never attempted on the web, and not done if the application is closed first. On Android the window shall be excluded from screenshots and the recents thumbnail while one is on screen. | UI-09, UI-37 |
| FR-AU-20 | The client shall disable two-factor authentication through `POST /api/auth/2fa/disable` and regenerate recovery codes through `POST /api/auth/2fa/recovery-codes/regenerate`. | UI-09 |
| FR-AU-21 | The client shall recognise a subject-rights-only session — one whose processing is restricted — from `processingRestricted` in the answers of `POST /api/auth/login`, `POST /api/auth/2fa/verify` and `POST /api/auth/google`, and from the token's `subjectRightsOnly` claim when a session is restored. | UI-30 |
| FR-AU-22 | The client shall confine a subject-rights-only session, whatever its role, to the restricted session screen, the privacy notice, the About screen, and the public pages that need no account: `/terms`, `/refunds` and the waiting-list link pages. | UI-07, UI-30, UI-40 |
| FR-AU-23 | The client shall lift the caller's own restriction on processing through `POST /api/auth/processing-restriction/lift`, then end the session, since the token that lifted it stays confined to the rights endpoints. | UI-30 |
| FR-AU-24 | The client shall obtain the caller's own data through `POST /api/auth/data-export` and save it as a JSON file: a browser download on the web, the downloads folder on every other target. | UI-30 |
| FR-AU-25 | The client shall request erasure of the caller's own identity through `POST /api/auth/erasure-request`, confirmed with the password for a person and with a freshly issued Google ID token for a Google User. | UI-30 |
| FR-AU-26 | The client shall request a new second-factor email code through `POST /api/auth/2fa/challenge/resend` while a challenge answered by email is outstanding, waiting 30 seconds between sends and offering at most three per challenge, after which it offers to start the sign-in again. | UI-02 |
| FR-AU-27 | The client shall let a signed-in person restrict processing of their own identity through `POST /api/auth/processing-restriction`, sending one of the four GDPR Art. 18(1) grounds the person chose (none preselected) after a confirmation that says the account is suspended until the restriction is lifted, and shall then end the session and say on the sign-in screen that signing in again opens the restricted session. | UI-33 |
| FR-AU-28 | After the signed-in person changes their own email address, confirms or disables two-factor authentication, or regenerates their recovery codes, the client shall send nothing more under the session's token and shall end the session — after the recovery codes have been shown, when there are any — saying on the sign-in screen "Your sign-in details changed. Sign in again." | UI-08, UI-09 |

### 2.2 Scope management (`FR-SC`)

| ID | Requirement | Use case |
| --- | --- | --- |
| FR-SC-01 | The client shall list scopes through `GET /api/scopes`, paginated by the API. | UI-10 |
| FR-SC-02 | The client shall filter the scope listing by name and shall let the user include logically deleted scopes. | UI-10 |
| FR-SC-03 | The client shall create a scope through `POST /api/scopes`, with a name, a description, and at least one owner. | UI-11 |
| FR-SC-04 | The client shall show a scope through `GET /api/scopes/{id}`, including its owners, and a summary of its sign-in and sign-up settings. | UI-12 |
| FR-SC-05 | The client shall update a scope's name and description through `PUT /api/scopes/{id}`. | UI-12 |
| FR-SC-06 | The client shall logically delete a scope through `DELETE /api/scopes/{id}` after confirmation. | UI-13 |
| FR-SC-07 | The client shall permanently delete a scope through `DELETE /api/scopes/{id}/hard` after a confirmation requiring the scope's name to be typed. | UI-13 |
| FR-SC-08 | The client shall list a scope's owners through `GET /api/scopes/{scopeId}/owners`. | UI-14 |
| FR-SC-09 | The client shall add an existing Scope Admin as a co-owner through `POST /api/scopes/{scopeId}/owners/{personId}`, and shall say "Invitation sent" and list the person as pending when the answer says the API invited them. | UI-14 |
| FR-SC-10 | The client shall create a new Scope Admin as a co-owner through `POST /api/scopes/{scopeId}/owners`. | UI-14 |
| FR-SC-11 | The client shall promote a user of the scope to owner through `POST /api/scopes/{scopeId}/users/{personId}/promote`, and shall remove an owner through `DELETE /api/scopes/{scopeId}/owners/{personId}`, each after confirmation. The lists of owners and of promotable users shall be paged, and the users searched, so that every owner and user is reachable. | UI-14 |
| FR-SC-12 | The client shall toggle a scope's Google Sign-In through `PUT /api/scopes/{id}/google-signin`. | UI-15, UI-31 |
| FR-SC-13 | *Superseded by FR-RG-04.* The client showed and toggled a scope's self-registration through `PUT /api/scopes/{id}/self-registration`, asking before opening it while the scope has no verification link and before closing it; it now chooses a registration mode instead (UI-41), asking as FR-RG-04 says. | UI-31, UI-41 |
| FR-SC-14 | The client shall set or clear a scope's verification and password-reset links through `PUT /api/scopes/{id}/email-links`, sending the whole state of both on every save: each link trimmed, and an empty link left out of the body, which the API clears exactly as it clears one sent as `null`. | UI-31 |
| FR-SC-15 | A System Admin or an owning Scope Admin can list a scope's pending self-registrations, newest first and paginated, with name, address, sign-up and expiry instants, attempts left and whether each has expired. No secret is shown. | UI-35 |
| FR-SC-16 | They can discard one after confirming. A registration already gone is reported as such and the list refreshed. | UI-35 |
| FR-SC-17 | The client shall list a scope's pending owner invitations through `GET /api/scopes/{scopeId}/owner-invitations`, with each invitee's name, address and expiry, and shall withdraw one through `DELETE /api/scopes/{scopeId}/owner-invitations/{invitationId}` after confirmation, reading the lists again when the API answers `404`. | UI-14 |
| FR-SC-18 | The client shall tell an invitation from an added owner by the `invited` field of the answer to `POST /api/scopes/{scopeId}/owners/{personId}`, not by its status code. | UI-14 |
| FR-SC-19 | The client shall show the signed-in administrator's open invitations on Home through `GET /api/persons/me/scope-invitations`, and accept or decline one through `POST /api/scope-invitations/{invitationId}/accept` or `…/decline` after confirmation; after accepting it shall refresh the scopes it shows, and on a `404` it shall read the invitations again and show the API's message. | UI-39 |

### 2.3 Person management (`FR-PE`)

| ID | Requirement | Use case |
| --- | --- | --- |
| FR-PE-01 | The client shall list the persons of a scope through `GET /api/scopes/{scopeId}/persons`, paginated by the API. | UI-16 |
| FR-PE-02 | The client shall filter the person listing and shall let the user include logically deleted persons. | UI-16 |
| FR-PE-03 | The client shall create a person within a scope through `POST /api/scopes/{scopeId}/persons`. | UI-17 |
| FR-PE-04 | The client shall let a System Admin create a person belonging to no scope through `POST /api/persons`. | UI-17 |
| FR-PE-05 | The client shall show a person through `GET /api/persons/{id}`, including role, scope membership, owned scopes, verification state, and whether a second factor is configured. | UI-18 |
| FR-PE-06 | The client shall update a person's name and email through `PUT /api/persons/{id}`, asking for no password. On the signed-in person's own record the email address is read-only, since it is changed from the profile (FR-AU-16). | UI-18 |
| FR-PE-07 | The client shall logically delete a person through `DELETE /api/persons/{id}` after confirmation. | UI-19 |
| FR-PE-08 | The client shall permanently delete a person through `DELETE /api/persons/{id}/hard` after a confirmation requiring the person's email to be typed. | UI-19 |
| FR-PE-09 | The client shall offer the owners a scope may be given from `GET /api/persons/scope-admins`, leaving out the persons who already own the scope being managed. | UI-11, UI-14 |
| FR-PE-10 | A System Admin, or a Scope Admin viewing a User of a scope they own, can have a fresh verification link sent to a person whose address is unverified, after confirming. | UI-36 |
| FR-PE-11 | They can have a password reset link sent, after confirming. Neither action shows a link or code; the API's refusals — including its cooldown — are shown as returned. | UI-36 |
| FR-PE-12 | A System Admin can list the system's System Admins, filtered by name or email and paged, through `GET /api/persons/system-admins`, and open each one's person page. | UI-38 |

### 2.4 Application management (`FR-AP`)

| ID | Requirement | Use case |
| --- | --- | --- |
| FR-AP-01 | The client shall list a scope's applications through `GET /api/scopes/{scopeId}/applications`, paginated by the API. | UI-20 |
| FR-AP-02 | The client shall filter the application listing and shall let the user include logically deleted applications. | UI-20 |
| FR-AP-03 | The client shall create an application through `POST /api/scopes/{scopeId}/applications`, with a name and an owner drawn from the persons of that scope. | UI-21 |
| FR-AP-04 | The client shall show an application through `GET /api/scopes/{scopeId}/applications/{id}`. | UI-22 |
| FR-AP-05 | The client shall update an application's name and owner through `PUT /api/scopes/{scopeId}/applications/{id}`. | UI-22 |
| FR-AP-06 | The client shall logically delete an application through `DELETE /api/scopes/{scopeId}/applications/{id}` after confirmation. | UI-23 |
| FR-AP-07 | The client shall permanently delete an application through `DELETE /api/scopes/{scopeId}/applications/{id}/hard` after a confirmation requiring the application's name to be typed. | UI-23 |
| FR-AP-08 | The client shall resolve each application's owner to a person, and shall fall back to the identifier when it cannot. | UI-20, UI-22 |
| FR-AP-09 | A System Admin or the owning Scope Admin can list an application's credentials, newest first, with status, issue, expiry and last-use instants. No secret or hash is shown. | UI-37 |
| FR-AP-10 | They can issue a credential with an optional expiry date; its secret is shown once, in a dialog that only closes when the user says it is stored. Issuing is not offered while two credentials are live. | UI-37 |
| FR-AP-11 | They can revoke a credential after confirming. | UI-37 |
| FR-AP-12 | A System Admin or a Scope Admin who owns the scope can turn an application's permission to send its scope's registration invitations on or off through `PUT /api/scopes/{scopeId}/applications/{id}/registration-invitations`, from a switch on the application page; a refusal shows the API's message and leaves the switch where the API last confirmed it. | UI-51 |

### 2.5 Scope permission management (`FR-PM`)

| ID | Requirement | Use case |
| --- | --- | --- |
| FR-PM-01 | The client shall list a scope's permissions through `GET /api/scopes/{scopeId}/permissions`, paginated by the API. | UI-24 |
| FR-PM-02 | The client shall filter the permission listing and shall let the user include logically deleted permissions. | UI-24 |
| FR-PM-03 | The client shall create a permission through `POST /api/scopes/{scopeId}/permissions`. | UI-25 |
| FR-PM-04 | The client shall state, where the claim flag is set, that the permission is issued in the scope's tokens. | UI-25, UI-26 |
| FR-PM-05 | The client shall show a permission through `GET /api/scopes/{scopeId}/permissions/{id}`. | UI-26 |
| FR-PM-06 | The client shall update a permission's name, description, and claim flag through `PUT /api/scopes/{scopeId}/permissions/{id}`. | UI-26 |
| FR-PM-07 | The client shall logically delete a permission through `DELETE /api/scopes/{scopeId}/permissions/{id}` after confirmation. | UI-27 |
| FR-PM-08 | The client shall permanently delete a permission through `DELETE /api/scopes/{scopeId}/permissions/{id}/hard` after a confirmation requiring the permission's name to be typed. | UI-27 |

### 2.6 Google user management (`FR-GU`)

| ID | Requirement | Use case |
| --- | --- | --- |
| FR-GU-01 | The client shall list a scope's Google users through `GET /api/scopes/{scopeId}/google-users`, paginated by the API. | UI-28 |
| FR-GU-02 | The client shall show a Google user through `GET /api/scopes/{scopeId}/google-users/{id}`, read-only. | UI-28 |
| FR-GU-03 | The client shall fall back to an initials avatar when a profile picture is missing or unreachable. | UI-28 |
| FR-GU-04 | The client shall logically delete a Google user through `DELETE /api/scopes/{scopeId}/google-users/{id}` after confirmation. | UI-29 |
| FR-GU-05 | The client shall permanently delete a Google user through `DELETE /api/scopes/{scopeId}/google-users/{id}/hard` after a confirmation requiring the Google user's email to be typed. | UI-29 |

### 2.7 Shell, navigation, and presentation (`FR-UX`)

| ID | Requirement | Use case |
| --- | --- | --- |
| FR-UX-01 | The client shall present navigation appropriate to the window's breakpoint: a bottom bar when compact, a rail when medium, and an extended rail when expanded. A rail scrolls when the window, or what a soft keyboard leaves of it, is too short for its destinations, so every destination stays reachable. | UI-07 |
| FR-UX-02 | The client shall show only the destinations the signed-in role can use. | UI-07 |
| FR-UX-03 | The client shall support light, dark, and system theme modes, and shall remember the choice between launches. | — |
| FR-UX-04 | The client shall render collections as cards when compact and as a paginated table when expanded, from one declaration per collection. | UI-10, UI-16, UI-20, UI-24, UI-28, UI-32, UI-34, UI-35, UI-38, UI-42 |
| FR-UX-05 | The client shall render the API's `errors` array as returned, against the offending field where the error names one and in a banner otherwise. | All |
| FR-UX-06 | The client shall distinguish an empty collection from a filtered collection with no matches, and shall offer the appropriate next action for each. | UI-10, UI-16, UI-20, UI-24, UI-28, UI-32, UI-34, UI-35, UI-38, UI-42 |
| FR-UX-07 | The client shall show a retryable error state when a request fails for transport reasons, preserving the user's filters and input. Wherever a transport failure is shown, it reads "Could not reach the API. Check your connection and try again.", never the HTTP library's own text. An answer the client cannot read, such as a success response whose body is not the expected shape, shows "The API returned an unexpected response." with Retry, never an endless placeholder. That includes an answer carrying a field the API's specification does not declare: the generated client refuses it rather than ignoring it, so a change to the API's answers reaches the client through a new specification. | All |
| FR-UX-08 | The client shall address every screen by a URL, so that a link opens the screen directly on the web target. | UI-07 |
| FR-UX-09 | A `429` shows the API's message, and never ends the session. When the response carries `Retry-After`, it adds "Try again in N seconds.", in minutes from a minute and in hours from an hour, rounded up; a control that would send the same email again (the verification resend, the second-factor code resend, starting the email method) stays disabled for that long. `Retry-After` is read as whole non-negative seconds and held to a day (86400); zero, a sign, a fraction, an HTTP-date or anything else unreadable pauses nothing and adds no hint. | UI-01, UI-02, UI-03, UI-04, UI-05, UI-06, UI-09, UI-30, UI-36, UI-42, UI-43, UI-44 |
| FR-UX-10 | A record's screen sits on the list it is opened from, a scope's own screens on the scope, Security on the profile and the System Admins list on Home, so the system Back and the browser's Back return there, a link to a record arrives with its list beneath, and a list, a scope, the profile or Home returned to is read again; on Home and the main lists the system Back leaves the app. Leaving an unsaved edit of a record, a new record's form, the profile or a scope's sign-in settings — by the navigation, the back control, the system Back or the browser's Back — asks first, and so does signing out while any open screen holds one. | UI-07 |

### 2.8 Data subject administration (`FR-DA`)

| ID | Requirement | Use case |
| --- | --- | --- |
| FR-DA-01 | The client shall list outstanding erasure requests through `GET /api/auth/erasure-requests`, paginated by the API, soonest deadline first, with an overdue-only filter, showing no name or email address. | UI-32 |
| FR-DA-02 | The client shall re-apply erasures after a restore through `POST /api/auth/erasure-reconciliation`, sending only a non-empty, de-duplicated list of identifiers after confirmation, and shall show how many were anonymised, already anonymised and not found. | UI-32 |

### 2.9 Audit trail (`FR-AL`)

| ID | Requirement | Use case |
| --- | --- | --- |
| FR-AL-01 | A System Admin can list the audit trail, newest first and paginated, filtered by an inclusive range of local days, by exact action, actor identifier, target identifier and outcome. | UI-34 |
| FR-AL-02 | Each entry shows the instant in local date and time, the action, the outcome with its reason, and the actor (identifier and role) and target identifiers as returned. An entry with no actor — an anonymous action, or an attribution cleared after the attribution period or once the person was erased — reads "None"; nothing is resolved to a name. | UI-34 |
| FR-AL-03 | Actor and target filters accept only identifiers, trimmed and lowercased before they are sent. | UI-34 |

### 2.10 Registration and invitations (`FR-RG`)

| ID | Requirement | Use case |
| --- | --- | --- |
| FR-RG-01 | The client shall offer an **About** screen at `/about` to every role, last in the navigation, and signed out and in a restricted session as well: signed out it renders without the shell, and the sign-in screen links to it. It shows the interface's version, the API's version, the author "Artur Rios" and the links **Support the project** and **Documentation**. | UI-40 |
| FR-RG-02 | The client shall read the API's version through `GET /api/about`; when it cannot be read it shows "API version unavailable" and the rest of the screen is unaffected. | UI-40 |
| FR-RG-03 | The author links to `https://www.artur-rios.tech`, **Support the project** to `https://www.artur-rios.tech/support` and **Documentation** to `https://docs.artur-rios.tech/heimdall-docs/docs/`; each opens outside the app. | UI-40 |
| FR-RG-04 | The client shall show a scope's registration mode as a single choice of "Closed", "Invite only", "Open with invites" and "Open without invites", and set it through `PUT /api/scopes/{id}/registration-mode`, replacing the self-registration switch. A change asks first when it takes something away, naming the loss: leaving a mode that opens self-registration for one that does not warns that people who have signed up but not yet followed their email's link cannot finish; leaving a mode that accepts invitations for one that does not warns that pending invitations stop working until invitations are accepted again; both when both apply. It is titled "Close registration?" when the new mode is Closed and "Change registration?" otherwise. Opening self-registration (choosing Open with invites or Open without invites from Closed or Invite only) while the scope has no verification link also asks first, in the same dialog as any loss; moving between the two open modes does not ask that. | UI-41 |
| FR-RG-05 | While a scope is Closed the Google sign-in switch is disabled, with the reason "Open the scope's registration before enabling Google sign-in."; while Google sign-in is on, Closed is disabled, with the reason "Turn off Google sign-in before closing registration." A `409` to either change shows the API's message and reads the scope again, so both controls show its current state. | UI-41 |
| FR-RG-06 | The client shall let the user set or clear the scope's invitation link base beside the verification and password-reset links, sending the whole state of the three through `PUT /api/scopes/{id}/email-links`. | UI-41 |
| FR-RG-07 | A System Admin can read and set Heimdall's registration mode, "Closed" or "Invite only", from **System settings** (`/system-settings`), through `GET` and `PUT /api/system/registration-mode`; choosing Closed asks first. | UI-41 |
| FR-RG-08 | A System Admin, or an owning Scope Admin for the scope, can send invitations from 1 to 50 addresses at a time, separated by commas, semicolons or new lines and de-duplicated without regard to case, with a validity of 1 hour, 1 day, 7 days (default), 14 days, 30 days or a custom 1 to 720 hours, through `POST /api/scopes/{id}/registration-invitations` or `POST /api/system/registration-invitations`. More than 50, none, or a custom validity out of range is refused before any request. | UI-42 |
| FR-RG-09 | After a send the client shall show the outcome of each address — `Sent` ("Sent", with its expiry), `AlreadyRegistered` ("Already registered"), `CoolingDown` ("Sent recently — try again in a few minutes") or `Invalid` ("Not a valid address") — and shall disable the form, saying why, while the target's mode does not accept invitations: "This scope isn't accepting invitations. Change its registration mode first." for a scope, and, differing from it, "Heimdall isn't accepting invitations. Set Heimdall sign-up to Invite only first." for Heimdall. | UI-42 |
| FR-RG-10 | The same users can list the target's invitations, paginated and newest first, filtered by status (Pending, Used, Revoked, Expired, Exhausted), and revoke a pending one after confirming; on a `409` or `404` the API's message is shown and the list is read again. | UI-42 |
| FR-RG-11 | The client shall offer `/sign-up` to an anonymous visitor, asking for name, email, password, confirmation and an invitation code, and shall create the account through `POST /api/auth/register` with the code as typed, trimmed and never rejected locally for its format. A second tap while the request is in flight sends nothing more. | UI-43 |
| FR-RG-12 | The client shall check an invitation code through `POST /api/auth/invitations/check` as soon as it is prefilled or has 16 characters once spaces and hyphens are ignored, and say "Valid invitation" or "This invitation code is not valid." | UI-43, UI-44 |
| FR-RG-13 | The sign-in screen shall link to `/sign-up`, "Have an invitation? Create an account", only when `GET /api/auth/registration-mode` shows the scope's mode accepts invitations; with no scope or such a mode, `/sign-up` shows "This scope isn't accepting sign-ups by invitation." and no form. | UI-43 |
| FR-RG-14 | A successful sign-up by invitation shall lead to `/login` with "Your account is ready. You can sign in now."; a refusal, a conflict or a `429` shows the API's message verbatim. | UI-43, UI-44 |
| FR-RG-15 | A Google sign-up from `/sign-up` shall send the code typed in the form with the ID token. | UI-43 |
| FR-RG-16 | The `code` of an invitation link shall be taken at start-up only on `/sign-up` and `/admin-sign-up`, prefill the form once and be removed from the address bar. | UI-43, UI-44 |
| FR-RG-17 | The client shall offer `/admin-sign-up`, "Create your administrator account", to an anonymous visitor, creating a System Admin through `POST /api/auth/admin-registration` with an invitation code, with no Google sign-up; while Heimdall is Closed it shows "Sign-up is closed." and no form. | UI-44 |
| FR-RG-18 | The registration invitations list shall show an invitation an application sent with its own token as sent by that application: its name with an application icon, read as "Application <name>" (`invitedByApplicationName`). | UI-42 |

### 2.11 Public page and waiting list (`FR-WL`)

| ID | Requirement | Use cases |
| --- | --- | --- |
| FR-WL-01 | Heimdall's public page is the web image's static home page at `/` (FR-WL-10): it says what Heimdall is and does, links its documentation, shows the three plans, with the prices `GET /api/plans` gives in every currency it lists (FR-CA-18), and no price of its own: while they load, or when the API gives none or does not answer, a card shows its limits and no price; and a switch between monthly and yearly prices, says "New accounts are opened by invitation. Leave your email and we'll be in touch to set yours up." and offers the access form, which puts the address on the waiting list. The app has no public page of its own: `/welcome`, where it was, redirects to `/` (301). | UI-45 |
| FR-WL-02 | A full page load of `/` from the web image gets the static home page (FR-WL-10). A signed-out visitor the app itself takes to `/`, on the web as in the installed apps, goes to `/login?from=…`, as for any other protected route. The web sign-in screen's **Plans and pricing**, and the waiting-list link pages' **About Heimdall and its plans**, load the home page in place of the app; the installed apps, which have no site beside them, show neither. | UI-45 |
| FR-WL-03 | The home page's form, sent by its script, shall refuse an address that is not plausible before sending, send the trimmed address to `POST /api/waiting-list` once however often it is pressed, show the API's message and clear the field on success, and keep the address on a refusal, a `429` (with the wait `Retry-After` asks for) or a transport failure. Without JavaScript the form stays hidden and a note says to turn it on or to write to the contact address. | UI-45 |
| FR-WL-04 | `/waiting-list/confirm` shall call `POST /api/waiting-list/confirm` only on its **Confirm my place** button, and `/waiting-list/leave` shall call `POST /api/waiting-list/leave` only on its **Leave the waiting list** button, so that a mail scanner opening either link changes nothing. Both show the API's message as given, and "This link isn't valid." without calling when the link has no token. | UI-45 |
| FR-WL-05 | `/terms` and `/refunds` shall show the bundled terms of service and refund policy, public, as `/privacy` shows the notice. | UI-45 |
| FR-WL-06 | A System Admin can list the waiting list at `/system-settings/waiting-list`, confirmed or unconfirmed entries, oldest first, paged, with each entry's email, join time and confirmation time. | UI-46 |
| FR-WL-07 | A System Admin can remove a selection of entries after confirming; each refused removal is shown by its address while the others go through. | UI-46 |
| FR-WL-08 | A System Admin can invite a selection of waiting-list entries: Heimdall's invitations open with their addresses in the form. The list shows when each entry was invited, and **Not invited yet** keeps only those not invited. | UI-46 |
| FR-WL-09 | The web image shall serve `/pricing`, `/legal` (terms and policies, linking the others), `/terms`, `/privacy` and `/refunds` as HTML pages of their own, each with its own title, readable without JavaScript and written at build time from the bundled texts and the public page's plans. `/pricing` shows each plan's limits and features, and its monthly and yearly prices from `GET /api/plans` in every currency it lists (FR-CA-18); while they load, or when the API gives none or does not answer, a card shows its limits and no price. Every static page's footer links `/pricing` and `/legal`. | UI-45 |
| FR-WL-10 | The web image shall serve `/` as an HTML page of its own, readable without JavaScript but for its form, and written at build time from the product's words and plans, in the app's design and at its widths: its top bar (**Plans**, **Documentation**, a **Sign in** link to `/login`, **Request access**), what Heimdall is and does with Material icons, how it works, each plan's card with its limits and live prices, the waiting list's notice and form (FR-WL-03), who sells it (Artur Rios, billing through Moneta, with Stripe processing card payments), the legal texts' contact address, and a footer with the pricing and policy pages. `/index.html` redirects to `/` (302), every static page's header links `/` from the name **Heimdall**, and `/?scope=` still opens the app. A tab that holds the app's session is sent on to `/login`, which takes it home, so reloading the app's home screen returns to it. The installed web app starts at `/login`. | UI-45 |

### 2.12 Customer accounts (`FR-CA`)

| ID | Requirement | Use case |
| --- | --- | --- |
| FR-CA-01 | Heimdall's invitation form shall always send a kind, **Customer** (the default) or **System Admin**; a customer invitation may grant a free plan (Starter, Growth or Scale), with an optional last day. Heimdall's invitation list shows each invitation's kind and free plan. A scope's form offers neither. | UI-42 |
| FR-CA-02 | The client shall offer `/customer-sign-up`, "Create your customer account", to an anonymous visitor, checking the code with `kind: customer` and creating the account through `POST /api/auth/customer-registration`, as `/admin-sign-up` does otherwise. | UI-47 |
| FR-CA-03 | A Scope Admin whose token carries `customerAccount: "true"` is a customer: they are offered **Billing** at `/billing`, which shows their account's status, plan, free end and usage, and the actions of FR-CA-11 to FR-CA-15. | UI-48 |
| FR-CA-04 | A customer can create scopes, with no owners section: each is billed to their account and owned by them alone. | UI-10, UI-11 |
| FR-CA-05 | A System Admin can list customer accounts at `/system-settings/customer-accounts`, oldest first, filtered by status, each with its holder ("No holder" when gone), status, plan, free end and usage. | UI-50 |
| FR-CA-06 | A System Admin can grant a free plan to an account with a holder, end one, and open an account for a Scope Admin, optionally on a free plan; refusals show the API's message. | UI-50 |
| FR-CA-07 | Before deleting or erasing a person, the client shall show what the API's deletion impact names: the billed scopes deleted with them, those their own account pays for that stay frozen with their other owners, and the unbilled scopes that block it. A blocking scope keeps a person's deletion's confirmation off, but not an erasure request's, which the API records to wait; a preview that cannot be read keeps either off. | UI-19, UI-30 |
| FR-CA-08 | A System Admin can move a frozen scope, one whose paying account lost its holder, to the account of one of its owners from the scope's page. | UI-12 |
| FR-CA-09 | Dates a customer reads ahead, such as a free plan's last day, shall show their year. | UI-42, UI-48, UI-50 |
| FR-CA-10 | A customer shall edit, and logically delete, the scopes their own account pays for, so one at their plan's limit can free a place; a co-owner of another customer's scope sees it read-only. | UI-12, UI-13 |
| FR-CA-11 | A customer with no subscription shall be offered the plans with each one's prices (FR-CA-18) and **Subscribe**, which calls `POST /api/customer-account/checkout` and opens the address it answers, Moneta's hosted checkout, in the same window; a plan with no price is shown with its limits and without **Subscribe**. A customer with a subscription shall be offered **Change plan**, which asks for confirmation ("A change that costs more is charged now and shows once the payment is confirmed; one that costs less starts at your next renewal.") before calling `PUT /api/customer-account/plan`; the current plan stays choosable, asking "Keep your current plan?" ("A change waiting for your next renewal, if any, is canceled."), since Moneta drops a scheduled change when the current terms are asked for again; and **Manage payment**, which calls `POST /api/customer-account/portal` and opens its address, Moneta's customer area, in the same window. A past-due account shall be told so, with the date to choose a plan by when the API gives a grace end. The period's end reads "Renews on <date>", or "Ends on <date>" when the API says the subscription cancels at the period's end (`cancelsAtPeriodEnd`). | UI-48 |
| FR-CA-12 | Withdrawn (billing on Moneta): the checkout is Moneta's hosted page, opened from FR-CA-11; the client has no `/checkout` route, so the address shows the not-found screen. | UI-48 |
| FR-CA-13 | After a checkout Moneta shall return the customer to `/billing?checkout=completed`, where Billing says the payment was received and reads the account every 3 seconds, up to 10 times, until it shows the subscription; a checkout closed without paying returns to `/billing`. | UI-48 |
| FR-CA-14 | Withdrawn (billing on Moneta): the client holds no payment provider's code. Billing, the plan picker and the public pages talk only to the API, and open the addresses it answers. | UI-48 |
| FR-CA-15 | Withdrawn (billing on Moneta): no build setting chooses a provider. The client learns whether billing is on from the API: plans without prices, and the API's `503` to **Subscribe**, so turning billing on needs no rebuild. | UI-48 |
| FR-CA-16 | The client shall show the account holder, under the verification banner, one billing message by priority (suspended; past due by cause; over the scope limit; at the user limit) with **Open Billing** (left out on Billing itself), and refresh it after Billing loads, a checkout poll, a plan change and a scope's creation or deletion. Billing shall word a past-due account's line by its cause (a lapse not yet recorded reads as the free plan ending for a free grant, and as a failed payment otherwise) and, for a suspended account, show when it was suspended and when its scopes are deleted with the plan choice and without **Manage payment**; a suspended account that still holds its subscription (the provider suspended it for an unpaid bill, and gives no deletion date) is told to pay the open bill, with **Manage payment** and without the plan choice, which the API would refuse. | UI-48 |
| FR-CA-17 | A scope whose paying account is suspended shall be shown read-only to its owners, with a notice: create and edit actions are hidden or locked, while viewing, deleting, revoking and withdrawing stay; a System Admin keeps every action. A `402` shows the API's message without a Retry, and on the scope itself a "Scope unavailable" state with a way back to the scopes. | UI-12 |
| FR-CA-18 | The plan picker and the public pages shall show a plan's prices for a cycle in every currency the API lists, BRL first and then USD, joined by " / " (`R$ 49,00 / US$ 9.90 per month`), with the note "You pay in BRL or USD, depending on your billing country." (on the public pages, shown once a price is; several currencies in a smaller size there); a plan with no price shows none, and a price with a negative amount or a currency code other than three letters is left out. No price is written into the client or its pages: prices come only from `GET /api/plans`. | UI-45, UI-48 |
| FR-CA-19 | A System Admin can forget a customer account's pending checkout (UC-84) from its row on the customer accounts screen, which offers **Forget pending checkout** only while the API lists `pendingCheckout`, and shows "Checkout pending since <date>" (or "Checkout pending" when the API doesn't know since when) under the status. The confirmation says the customer can then check out again, and that the payment must be refunded and its subscription canceled in Moneta first, or the customer pays twice; a refusal shows the API's message. | UI-50 |

---

## 3. Screen inventory

| Route | Screen | Use case |
| --- | --- | --- |
| `/login` | Sign in | UI-01, UI-06 |
| `/login/two-factor` | Second-factor challenge | UI-02 |
| `/password-recovery` | Request password reset | UI-03 |
| `/password-reset` | Set a new password | UI-04 |
| `/verify-email` | Verify an email address | UI-05 |
| `/restricted` | Restricted session — lift the restriction, download one's data, request erasure | UI-30 |
| `/` | Home. A full page load gets the static home page (FR-WL-10), which sends a tab holding a session on to `/login` and so back here | UI-07 |
| `/profile` | Own profile; restrict processing of one's own account | UI-08, UI-33 |
| `/profile/security` | Two-factor and recovery codes | UI-09 |
| `/scopes` | Scope listing | UI-10 |
| `/scopes/new` | Create a scope | UI-11 |
| `/scopes/:scopeId` | Scope detail | UI-12, UI-13 |
| `/scopes/:scopeId/owners` | Scope owners | UI-14 |
| `/scopes/:scopeId/sign-in-settings` | Sign-in & sign-up | UI-31, UI-15 |
| `/scopes/:scopeId/pending-registrations` | Pending registrations — list and discard | UI-35 |
| `/scopes/:scopeId/invitations` | Registration invitations — send, list, filter and revoke | UI-42 |
| `/scopes/:scopeId/persons` | Person listing | UI-16 |
| `/scopes/:scopeId/persons/new` | Create a person | UI-17 |
| `/scopes/:scopeId/persons/:personId` | Person detail, with the account emails card | UI-18, UI-19, UI-36 |
| `/scopes/:scopeId/applications` | Application listing | UI-20 |
| `/scopes/:scopeId/applications/new` | Create an application | UI-21 |
| `/scopes/:scopeId/applications/:applicationId` | Application detail, with the invitation permission and credentials cards | UI-22, UI-23, UI-37, UI-51 |
| `/scopes/:scopeId/permissions` | Permission listing | UI-24 |
| `/scopes/:scopeId/permissions/new` | Create a permission | UI-25 |
| `/scopes/:scopeId/permissions/:permissionId` | Permission detail | UI-26, UI-27 |
| `/scopes/:scopeId/google-users` | Google user listing | UI-28 |
| `/scopes/:scopeId/google-users/:googleUserId` | Google user detail | UI-29 |
| `/system-admins` | System Admins — list, search and page; rows open the person page | UI-38 |
| `/system-admins/:personId` | Person detail without a scope, opened from the System Admins list; back returns to it. `/persons/:personId`, its earlier address, redirects here | UI-38, UI-18, UI-19 |
| `/erasure-requests` | Outstanding erasure requests; re-apply erasures after a restore | UI-32 |
| `/audit-log` | Audit trail — filter by dates, action, actor, target and outcome | UI-34 |
| `/system-settings` | System settings — Heimdall's sign-up mode (Closed, Invite only) | UI-41 |
| `/system-settings/invitations` | Heimdall's registration invitations — send, list, filter and revoke | UI-42 |
| `/system-settings/waiting-list` | Waiting list — confirmed or unconfirmed entries, oldest first, optionally not yet invited; invite or remove a selection | UI-46 |
| `/system-settings/customer-accounts` | Customer accounts — filter by status; grant or end a free plan; forget a pending checkout; open an account | UI-50 |
| `/billing` | Billing — a customer's plan, status and usage | UI-48 |
| `/customer-sign-up` | Sign up as a customer by invitation; `?code=` prefills the code | UI-47 |
| `/waiting-list/confirm` | Confirm a waiting-list entry from its email; `?token=` | UI-45 |
| `/waiting-list/leave` | Leave the waiting list from its email, on a button press; `?token=` | UI-45 |
| `/terms` | Terms of service. A full page load gets the static page written from the same text (FR-WL-09) | UI-45 |
| `/refunds` | Refund policy. A full page load gets the static page written from the same text | UI-45 |
| `/about` | About — interface and API versions, author, support and documentation links; public, shown without the shell when signed out | UI-40 |
| `/sign-up` | Sign up to a scope by invitation; `?code=` prefills the invitation code | UI-43 |
| `/admin-sign-up` | Create an administrator account by Heimdall invitation; `?code=` prefills the code | UI-44 |
| `/privacy` | Privacy notice — the Heimdall API's own, shown verbatim; the privacy policy link on Google's consent screen. A full page load gets the static page written from the same text (FR-WL-09) | [#73](https://github.com/artur-rios/heimdall-ui/issues/73) |
| `/not-found` | Not found — where a route whose id is not a `PublicId` lands | UI-07 |

Served by the web image beside the app, and not routes of it (FR-WL-09, FR-WL-10): `/pricing` and `/legal`, and `/`,
`/terms`, `/privacy` and `/refunds` when they are loaded in full rather than reached from inside the app. `/welcome`,
the app's public page until the home page took its place, redirects to `/`.

---

## 4. Authorization matrix

What each role is offered. The API remains the authority: this table describes what the interface
shows, and a request the API refuses is refused regardless of what appears here.

| Screen | System Admin | Scope Admin | User | Anonymous |
| --- | --- | --- | --- | --- |
| Sign in, recovery, reset, verification | — | — | — | Full |
| Privacy notice | Full | Full | Full | Full |
| About | Full | Full | Full | Full |
| Public page, waiting-list links, terms, refund policy | Full | Full | Full | Full |
| Not found | Full | Full | Full | Full |
| Second-factor challenge | Full | Full | Full | Held challenge only |
| Restricted session | Restricted session only | Restricted session only | Restricted session only | Hidden |
| Home | Full | Full | Full | Hidden |
| Own profile and security | Full | Full | Full | Hidden |
| Scope listing | All scopes | Owned scopes only | Hidden | Hidden |
| Create scope | Full | Customers only | Hidden | Hidden |
| Scope detail | Full | Owned scopes only | Hidden | Hidden |
| Scope update (name, description) | Full | Read-only | Hidden | Hidden |
| Logical delete scope | Full | Hidden | Hidden | Hidden |
| Permanent delete scope | Full | Hidden | Hidden | Hidden |
| Scope owners | Full | Owned scopes only | Hidden | Hidden |
| Sign-in & sign-up settings | Full | Owned scopes only | Hidden | Hidden |
| Pending registrations: list, discard | Full | Owned scopes only | Hidden | Hidden |
| Scope registration mode and invitation link (Sign-in & sign-up) | Full | Owned scopes only | Hidden | Hidden |
| Scope invitations: send, list, revoke | Full | Owned scopes only | Hidden | Hidden |
| Person listing, create, update | Full | Owned scopes only | Hidden | Hidden |
| Logical delete person | Full | Owned scopes only | Hidden | Hidden |
| Permanent delete person | Full | Hidden | Hidden | Hidden |
| Account emails: resend verification, send password reset | Full | Users of owned scopes only | Hidden | Hidden |
| System Admins: list | Full | Hidden | Hidden | Hidden |
| Person detail without a scope (`/system-admins/:personId`) | Full | Hidden | Hidden | Hidden |
| Application listing, create, update | Full | Owned scopes only | Hidden | Hidden |
| Logical delete application | Full | Owned scopes only | Hidden | Hidden |
| Permanent delete application | Full | Hidden | Hidden | Hidden |
| Application credentials: list, issue, revoke | Full | Owned scopes only | Hidden | Hidden |
| Permission listing, create, update | Full | Owned scopes only | Hidden | Hidden |
| Logical delete permission | Full | Owned scopes only | Hidden | Hidden |
| Permanent delete permission | Full | Hidden | Hidden | Hidden |
| Google user listing and detail | Full | Owned scopes only | Hidden | Hidden |
| Logical delete Google user | Full | Owned scopes only | Hidden | Hidden |
| Permanent delete Google user | Full | Hidden | Hidden | Hidden |
| Erasure requests | Full | Hidden | Hidden | Hidden |
| Audit log | Full | Hidden | Hidden | Hidden |
| System settings (Heimdall sign-up), Heimdall's invitations and the waiting list | Full | Hidden | Hidden | Hidden |
| Customer accounts; move a frozen scope | Full | Hidden | Hidden | Hidden |
| Billing | Hidden | Customers only | Hidden | Hidden |
| Sign up by invitation (`/sign-up`, `/admin-sign-up`, `/customer-sign-up`) | — | — | — | Full |

A **restricted session** — one holding the subject-rights-only token the API issues to an identity
whose processing is restricted (UI-30) — is offered the restricted session screen, the privacy
notice, the About screen and the public pages that need no account (`/terms`, `/refunds` and the waiting-list
link pages), whatever its role, and nothing else: the API refuses that token everywhere but the data
export, erasure, restriction and lift endpoints. A full session is not offered the restricted
session screen.

---

## 5. Non-functional requirements

| ID | Requirement |
| --- | --- |
| NFR-01 | Every screen shall be usable at the compact (`< 600`), medium (`600 – 1024`), and expanded (`> 1024`) breakpoints, with no horizontal scrolling of the page itself. |
| NFR-02 | Every screen shall be legible in both the light and the dark theme, with no hard-coded color that ignores the active scheme. |
| NFR-03 | The same source shall build and run on web, Windows, Linux, and Android, with no behavioral difference beyond what a platform itself imposes. |
| NFR-04 | The bearer token shall be held in the platform's secure storage, and the challenge token shall never be written to storage at all. On the web the bearer token shall be held in the tab's session storage, so that it is kept per tab and not shared with other tabs, and signing out shall clear it. A browser that restores a closed tab, or a whole browsing session, may restore its session storage and the session with it, so on a shared machine signing out is what ends the session. Browser storage is readable by any script on the page, so this limits how widely the token is kept rather than protecting it at rest. |
| NFR-05 | No secret shall be committed to the repository or embedded in a built artifact. |
| NFR-06 | Every collection shall be paginated through the API; the client shall never fetch a whole collection to page it in memory. |
| NFR-07 | Every screen shall be operable by keyboard, shall preserve a sensible focus order, and shall give every icon-only control a semantic label. |
| NFR-08 | The client shall enforce no authorization the API does not; hiding a control is a usability decision, never a security control. |
| NFR-09 | The web target shall reach interactive in under three seconds over a warm cache on a broadband connection. |
| NFR-10 | The web build shall be served with an enforced Content-Security-Policy that allows script only from its own origin and Google Sign-In's library, and connections only to its own origin, the configured API's origin, Google Sign-In's endpoints, Google profile pictures (`*.googleusercontent.com`) and the fallback fonts the renderer fetches. The token of a password reset or verification link shall be removed from the address as the application starts, so that no request the application makes carries it in its Referer; where the server's own headers reach the browser, the pages such a link opens shall also send no Referer at all. |

---

## 6. Assumptions and dependencies

- The Heimdall API is reachable over HTTPS and permits the client's origin by CORS on the web target.
- The API's OpenAPI specification at `docs/openapi/heimdall.json` describes the deployed API; the
  vendored copy in `api/heimdall.json` is refreshed whenever it changes.
- Google Sign-In requires a client id issued for each target, and the target scope must have the
  feature enabled by its owner.
- Email delivery, token issuance, hashing, and every authorization decision belong to the API.

---

## 7. References

- [Vision Document](Vision%20Document.md)
- [Use Case Specification Document](Use%20Case%20Specification%20Document.md)
- [Technology Stack Document](Technology%20Stack%20Document.md)
- [Testing Specification Document](Testing%20Specification%20Document.md)
- [Operations & Infrastructure Document](Operations%20%26%20Infrastructure%20Document.md)
- [Heimdall API System Requirements](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/System%20Requirements%20Document.md)
