---
title: User guide
linkTitle: User guide
weight: 40
description: >
  How to use Heimdall UI, task by task: signing in, managing your account, administering scopes, persons, applications, permissions and Google users, billing, the waiting list, erasure requests and the audit log.
---

This guide describes what you can do in Heimdall UI and how to do it. It follows
the UI's own Use Case Specification Document: each task is one use case, named
`UI-01` to `UI-51`, with the steps of its main flow and the notable things that
can go differently. Every use case appears once, on the page for its group.
`UI-49`, a checkout screen, was withdrawn: the checkout is the billing system's
own page.

You need a running Heimdall API and UI first. The
[Installation]({{< relref "/docs/installation" >}}) page covers both. The terms
used here (scope, role, person, application, permission) are explained in the
[Overview]({{< relref "/docs/overview" >}}).

## The pages of this guide

| Page | What it covers | Use cases | Who uses it |
| --- | --- | --- | --- |
| [Signing in]({{< relref "/docs/user-guide/signing-in" >}}) | Sign in with a password, the second factor, Google Sign-In, and how the UI decides which screens you may open. | UI-01, UI-02, UI-06, UI-07 | Everyone |
| [Password and email]({{< relref "/docs/user-guide/password-and-email" >}}) | Recover a forgotten password, set a new one, and verify an email address. | UI-03, UI-04, UI-05 | Anyone, signed in or not |
| [Restricted sessions]({{< relref "/docs/user-guide/restricted-sessions" >}}) | The single screen a person gets when processing of their account is restricted. | UI-30 | Restricted subjects |
| [Your account]({{< relref "/docs/user-guide/your-account" >}}) | Your own profile, your two-factor settings, and restricting processing of your account. | UI-08, UI-09, UI-33 | System Admin, Scope Admin, User |
| [Scopes]({{< relref "/docs/user-guide/scopes" >}}) | Browse, create, update and delete scopes, manage owners, switch Google Sign-In, set a scope's email links, discard pending registrations, answer an invitation to co-own a scope. | UI-10 to UI-15, UI-31, UI-35, UI-39 | System Admin, Scope Admin |
| [Sign-up and invitations]({{< relref "/docs/user-guide/sign-up-and-invitations" >}}) | Choose how people join a scope or Heimdall, send and revoke invitations, and create an account with an invitation code. | UI-41 to UI-44 | System Admin, Scope Admin, and anyone invited |
| [Persons]({{< relref "/docs/user-guide/persons" >}}) | The people of a scope, the emails an administrator sends on a person's behalf, and the list of System Admins. | UI-16 to UI-19, UI-36, UI-38 | System Admin, Scope Admin |
| [Applications]({{< relref "/docs/user-guide/applications" >}}) | The applications of a scope, their credentials, and whether an application may send registration invitations. | UI-20 to UI-23, UI-37, UI-51 | System Admin, Scope Admin |
| [Scope permissions]({{< relref "/docs/user-guide/permissions" >}}) | The named permissions of a scope and whether they go into tokens. | UI-24 to UI-27 | System Admin, Scope Admin |
| [Google users]({{< relref "/docs/user-guide/google-users" >}}) | The identities created when someone signs in to a scope with Google. | UI-28, UI-29 | System Admin, Scope Admin |
| [Public page and waiting list]({{< relref "/docs/user-guide/public-page-and-waiting-list" >}}) | The public home page with its plans and access form, the links of the waiting-list email, and the waiting list itself. | UI-45, UI-46 | Anyone; System Admin for the list |
| [Customers and billing]({{< relref "/docs/user-guide/customers-and-billing" >}}) | Sign up as a customer, read your plan and usage, subscribe, change plan and manage payment, and administer the customer accounts. | UI-47 to UI-50 | Anyone invited as a customer; Scope Admin with a customer account; System Admin |
| [Erasure requests]({{< relref "/docs/user-guide/erasure-requests" >}}) | The erasure requests still outstanding, and re-applying erasures after a database restore. | UI-32 | System Admin |
| [Audit log]({{< relref "/docs/user-guide/audit-log" >}}) | The audit trail and its filters. | UI-34 | System Admin |

`UI-40`, About, is described on this page, below.

## Who can reach what

What the UI shows follows the role in your session. There are three roles, and a
fourth case, a restricted session, that is described on its own page. The
[Architecture]({{< relref "/docs/architecture#role-based-ui" >}}) page has a
diagram of the same rules.

| Pages | System Admin | Scope Admin | User | Not signed in | Restricted session |
| --- | --- | --- | --- | --- | --- |
| Sign in | Not offered once signed in | Not offered once signed in | Not offered once signed in | Full | Not offered |
| Second-factor challenge | Not offered once signed in | Not offered once signed in | Not offered once signed in | Only with a held challenge | Not offered |
| Password recovery, password reset, email verification | Full | Full | Full | Full | Not offered |
| Privacy notice | Full | Full | Full | Full | Full |
| About (`/about`) | Full | Full | Full | Full | Full |
| Terms of service (`/terms`), refund policy (`/refunds`), waiting-list link pages (`/waiting-list/confirm`, `/waiting-list/leave`) | Full | Full | Full | Full | Full |
| Sign-up by invitation (`/sign-up`, `/admin-sign-up`, `/customer-sign-up`) | Not offered once signed in | Not offered once signed in | Not offered once signed in | Full | Not offered |
| Home | Full | Full | Full | Not offered | Not offered |
| Restricted sessions | Not offered | Not offered | Not offered | Not offered | Full |
| Your account (profile, two-factor, restricting processing) | Full | Full | Full | Not offered | Not offered |
| Scope owner invitations, on Home | Full | Full | Not offered | Not offered | Not offered |
| Scopes: listing, detail, owners | All scopes | Owned scopes only | Not offered | Not offered | Not offered |
| Scopes: sign-in and sign-up settings (registration mode, Google Sign-In, email links), pending registrations, invitations (`/scopes/:scopeId/invitations`) | All scopes | Owned scopes only | Not offered | Not offered | Not offered |
| Scopes: create | Full | Customers only | Not offered | Not offered | Not offered |
| Scopes: change name and description, delete | Full | Customers only, for the scopes their account pays for; read-only otherwise | Not offered | Not offered | Not offered |
| Scopes: permanent delete, move a frozen scope to another account | Full | Not offered | Not offered | Not offered | Not offered |
| Persons, applications, permissions: list, create, update, delete | Full | Owned scopes only | Not offered | Not offered | Not offered |
| Account emails to a person (resend verification, send password reset) | Full | Users of owned scopes only | Not offered | Not offered | Not offered |
| Application credentials | Full | Own applications in owned scopes | Not offered | Not offered | Not offered |
| Google users: list, detail, delete | Full | Owned scopes only | Not offered | Not offered | Not offered |
| Any permanent delete (person, application, permission, Google user) | Full | Not offered | Not offered | Not offered | Not offered |
| Billing (`/billing`) | Not offered | Customers only | Not offered | Not offered | Not offered |
| System Admins list (`/system-admins`), erasure requests (`/erasure-requests`), audit log (`/audit-log`) | Full | Not offered | Not offered | Not offered | Not offered |
| System settings, Heimdall's invitations, the waiting list and the customer accounts (`/system-settings`, `/system-settings/invitations`, `/system-settings/waiting-list`, `/system-settings/customer-accounts`) | Full | Not offered | Not offered | Not offered | Not offered |

"Not offered" means the screen or control is hidden, or a screen says it is not
available for your role. "Owned scopes only" means the screen works for the
scopes you own; asking for another scope shows a "Not available for your role"
panel. "Customers only" means a Scope Admin who holds a customer account (see
[Customers and billing]({{< relref "/docs/user-guide/customers-and-billing" >}})).

### Screens outside the use cases

Two screens belong to no numbered use case but are part of what you see.

- **Home** is the first screen after you sign in. Everyone sees their own
  account there: the address and whether it is verified, whether two-factor
  authentication is on, and the role. A System Admin or Scope Admin also sees an
  overview of the scopes they administer, such as how many there are and how many
  Users, applications, permissions and Google users they hold, summed over the
  first ten scopes.
- **Privacy notice** at `/privacy` shows the Heimdall API's own Privacy Notice.
  Anyone can open it, signed in or not, and a restricted session may open it too.

## UI-40: About

Screen: `/about`, **About** in the navigation, last, for every role. It is
public: signed out, the sign-in screen links to it with an **About** button
beside **Privacy notice**, and a restricted session may open it too.

1. Open **About**.
2. The screen shows the UI's own version and, once the API answers, the API's,
   as "API version" followed by the number.
3. It also shows three links, each opened outside the app: **Author: Artur
   Rios** (`https://www.artur-rios.tech`), **Support the project**
   (`https://www.artur-rios.tech/support`) and **Documentation**
   (`https://docs.artur-rios.tech/heimdall-docs/docs/`).

If the API's version cannot be read, the line says "API version unavailable"
and the rest of the screen is unchanged. Signed out, the screen is a plain page
with a back button to the sign-in screen.

## Things that work the same everywhere

- **Errors come from the API.** When a request is refused, the UI shows the
  messages the API returned, next to the field they name or in a banner when no
  field is named. The API is the only authority; the UI hides what your role
  cannot use, but it never grants anything.
- **Records are read-only until you press Edit.** On the profile and on the
  scope, person, application and permission detail screens, the fields open for
  editing only after **Edit**. Editing offers **Cancel**, which puts back what
  the API holds, and **Save changes**, which stays disabled until something
  differs. If you may not change a record, **Edit** is not offered.
- **Deleting asks first.** Every deletion opens a confirmation that names the
  record. A permanent deletion also asks you to type the record's name before the
  confirm button works; for a person or a Google user you type the email address.
- **Listings** show cards on a narrow window and a table on a wide one. They have
  a search field, an **Include deleted** switch and paging. Changing the search or
  the switch returns to the first page. An empty listing tells "nothing yet" apart
  from "nothing matches your search".
- **Leaving unsaved work asks first.** A form you have changed asks before you
  discard it.

## What the UI does not cover

The UI covers the use cases listed above. A few API capabilities have no screen
in the UI that calls them, and are done through the API.

| Capability | API use case | Endpoint |
| --- | --- | --- |
| Register a password User without an invitation code (self-registration) | UC-47, Register a Password User | `POST /api/auth/register` without `invitationCode` |
| Open or close self-registration with the older switch; the UI sets the registration mode instead (UI-41) | Scope setting that belongs to UC-47, superseded by UC-62 | `PUT /api/scopes/{id}/self-registration` |
| Exchange an application's secret for a token, and check that token | UC-56 and UC-57, done by the application itself | `POST /api/applications/token`, `GET /api/applications/self` |
| Receive the payment provider's events | UC-79, done by the payment provider | `POST /api/billing/{provider}/webhook` |

Use the API's [API reference]({{< relref "/docs/api/reference" >}})
for who may call each one and what it expects, or the
[API Explorer]({{< relref "/docs/api/explorer" >}}) to
read their request and response shapes (it does not send requests).

The source of this guide is the UI's
[Use Case Specification Document]({{< relref "/docs/application/requirements/documents/use-case-specification-document" >}})
and its
[System Requirements Document]({{< relref "/docs/application/requirements/documents/system-requirements-document" >}}).
Where the screens differ from the specification, this guide describes the
screens.
