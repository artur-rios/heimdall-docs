---
title: 'Registration invitations'
linkTitle: 'Registration invitations'
weight: 45
description: 'UC-62 to UC-69 and FR-RI-23 — registration modes, sending and checking invitation codes, registering by code, System Admin sign-up, and Google sign-up with a code.'
---

A registration invitation is a single-use code that an owner or a System Admin has Heimdall email to
one address. It is bound to that address and to one target — a scope, where it creates a `User`, or
Heimdall itself, where it creates a `SystemAdmin` — and works for no other. Scope ownership keeps its
own invitations (UC-21), which are unrelated to these.

## Registration modes — UC-62, UC-63

Whether a target takes invitations at all is its **registration mode** (**FR-RI-01**, **FR-RI-02**).
A scope has one of four, set with `PUT /api/scopes/{id}/registration-mode` `{ mode }` by a System
Admin or an owner of the scope (UC-62):

| Mode | Accepts a code | Opens self-registration (UC-47) | Google sign-in allowed |
| --- | --- | --- | --- |
| `Closed` | No — invitations cannot be sent | No — only owners and System Admins create Users (UC-06) | No (**FR-RI-03**) |
| `InviteOnly` | Yes | No — a codeless `POST /api/auth/register` answers `403` | Yes — a new Google sign-up needs a code |
| `OpenWithInvites` | Yes | Yes | Yes — no code needed; a code given is spent |
| `OpenWithoutInvites` | No — a code is refused, and invitations cannot be sent | Yes | Yes — a code is refused |

Heimdall's own mode governs `SystemAdmin` sign-up (UC-69) and has two values only, read and set by
System Admins at `GET` and `PUT /api/system/registration-mode` (UC-63, **FR-RI-06**):

| Heimdall's mode | Meaning |
| --- | --- |
| `Closed` | No one registers as a System Admin; `POST /api/auth/admin-registration` answers `403` |
| `InviteOnly` | A System Admin registers with a Heimdall code only. The migration that adds the mode sets it here, on a new deployment and an upgraded one alike |

Heimdall has no open mode, since that would let anyone become a System Admin: a request for one answers
`400` "Heimdall's registration can only be Closed or InviteOnly." (AF-63b), and a check constraint
refuses it in the database too. It has no Google sign-up either, since a Google identity is always a
`User` (**FR-GO-04**).

A mode is written and read by name (`"InviteOnly"`); a number that names a mode is accepted too. A
scope whose Google sign-in is on cannot be closed: `409` "Turn off Google sign-in before closing
registration." (AF-62d). Changing a mode never revokes open invitations — a mode that does not accept
them suspends them, and they work again if an accepting mode returns before they expire (**FR-RI-05**).
Every scope response carries `registrationMode` beside `selfRegistrationEnabled`, which is `true` for
the two open modes only.

## The code

A code carries 80 bits from a cryptographically secure generator: sixteen characters of Crockford's
base32, shown and mailed as `XXXX-XXXX-XXXX-XXXX` (for example `ABCD-EFGH-JKMN-PQRS`). A presented code
is matched ignoring case, hyphens and whitespace, with Crockford's aliases applied (O read as 0, I and L
as 1) (**FR-RI-09**).

**The code exists only in the email.** Heimdall stores the SHA-256 digest of its canonical form and
nothing else; the code is never in a response, the audit trail or a Production log, and it cannot be
retrieved afterwards. An owner who has lost one sends a new invitation, which revokes the old code.
(Without mail credentials, outside Production, the logging sender writes it to the log instead of
mailing it, as it does verification tokens — see
[Person onboarding](../person-onboarding/#without-mail-credentials).)

## Sending invitations — UC-64

`POST /api/scopes/{id}/registration-invitations` (a System Admin, an owner of the scope, or the scope's
own application with its token once an owner allows it) and
`POST /api/system/registration-invitations` (System Admins only) take `{ emails, lifetimeInSeconds? }`.
An application's send, list and revoke are described in
[Application authentication](../application-authentication/#inviting-people-with-the-applications-token--uc-83).
Heimdall's also takes a required `kind`, `systemAdmin` or `customer`, and a customer invitation may grant a
free plan: see [Customer accounts](../customer-accounts/#inviting-a-customer--uc-64-uc-74).

```mermaid
sequenceDiagram
    autonumber
    actor A as Actor (SystemAdmin or owning ScopeAdmin)
    participant RC as RegistrationInvitationController
    participant AH as AuditingCommandHandler
    participant H as SendRegistrationInvitationsCommandHandler
    participant OC as IScopeOwnershipChecker
    participant RI as IRegistrationInvitations
    participant S as IRegistrationInvitationSender
    participant DB as PostgreSQL

    A->>RC: POST /api/scopes/{id}/registration-invitations {emails, lifetimeInSeconds?}
    RC->>AH: ExecuteCommandAsync
    AH->>H: HandleAsync

    H->>H: validate — 1 to 50 addresses after collapsing duplicates,<br/>lifetime 3600 to 2592000 s (AF-64a…c)
    H->>DB: SELECT scope — live? (AF-64d)
    H->>OC: may the actor manage it? (AF-64e)
    H->>H: does the mode accept invitations? (AF-64f)
    alt Closed or OpenWithoutInvites (Heimdall: Closed)
        H-->>A: 409 Registration here doesn't accept invitations.
    end

    loop each address, in the order given
        alt fails the person-email rules (AF-64g)
            H->>H: Invalid
        else already held in the target (AF-64h)
            H->>H: AlreadyRegistered — nothing sent
        else invited by the target within the cooldown (AF-64i)
            H->>H: CoolingDown — nothing sent
        else
            H->>H: InvitationCode.New() — 80 bits
            H->>RI: OpenAsync(digest, address, expiry)
            RI->>DB: revoke the address's open invitation + INSERT the new one, one write
            H->>S: SendAsync(code, link)
            Note over S: a failed delivery is logged, not raised —<br/>the result is still Sent (AF-64j)
        end
    end

    H-->>AH: DataOutput{results}
    AH->>DB: INSERT AuditLog SendRegistrationInvitationsCommand (the request)
    AH->>DB: INSERT AuditLog RegistrationInvitationSent per Sent address (target: the invitation)
    AH-->>A: 200 Invitations processed. — a result per address
```

Each address gets one result (**FR-RI-13**):

| Result | When | Effect |
| --- | --- | --- |
| `Sent` | Otherwise | A new invitation, with its `invitationId` and `expiresAt` in the answer; the code goes only to the address |
| `AlreadyRegistered` | The address is held — in a scope by a live person or a Google User of the scope; for Heimdall by any `ScopeAdmin` or `SystemAdmin` not logically deleted | Nothing |
| `CoolingDown` | The target sent the address an invitation within `HEIMDALL_ADMIN_EMAIL_COOLDOWN_IN_SECONDS` (5 minutes by default) | Nothing; the earlier code keeps working unless it was revoked or has ended |
| `Invalid` | The address fails the person-email rules | Nothing |

**A new invitation revokes the open one** (**FR-RI-08**). A target holds at most one open invitation
per address, so the write that stores a new code revokes the address's unused, unrevoked one in the
same write: an address never holds two working codes.

**The email carries the link, or the code alone** (**FR-RI-14**). With a link base configured, the
email holds the base followed by `?code=<code>`, plus `&scope=<scopeId>` for a scope invitation. A
scope invitation's base is the scope's own `registrationInvitationUrl` (set with
`PUT /api/scopes/{id}/email-links`), else `HEIMDALL_REGISTRATION_INVITATION_URL`; a Heimdall
invitation's is `HEIMDALL_ADMIN_INVITATION_URL`. With no base the email carries the code alone, which
the registrant types.

**A scope invitation comes from the scope's sender** (**FR-SR-16**, **FR-SR-17**). A System Admin may
give a scope the address and name its email goes out from, with `senderAddress` and `senderName` on
`PUT /api/scopes/{id}/email-links`; its invitations, like every email to its users, then come from
that sender instead of Heimdall's. See [Email sender](#a-scopes-email-sender) below.

### An application delivering the code itself — FR-RI-27, FR-RI-28

An application that runs its own sign-up journey can keep Heimdall out of the invitee's inbox
altogether: sending with its own token, it adds `"delivery": "caller"`, and Heimdall mails nothing.
Each `Sent` result carries the invitation's `code` instead, for the application to put in its own
email, with a link to its own page:

```json
POST /api/scopes/{id}/registration-invitations
{ "emails": ["invitee@example.com"], "delivery": "caller" }

200 { "data": { "results": [
  { "email": "invitee@example.com", "outcome": "Sent", "invitationId": "…", "expiresAt": "…",
    "code": "ARN6-P18V-9W2N-C654" } ] } }
```

- The code is answered **once**, in that response. Heimdall stores only its digest and never logs it,
  so an application that loses it sends again: the new invitation revokes the old one.
- **No cooldown applies** (AF-64i is about how often Heimdall mails an address; here it mails none),
  so an application can resend at once. The account-creation rate limit still counts the request.
- Only an application acting with its own token may ask: a person's token answers `400` "Only an
  application may receive invitation codes." Any other value answers `400` "Delivery must be email
  or caller." `email`, the default, is the delivery described above.
- `AlreadyRegistered`, `Invalid` and every other outcome carry no code. Listing shows each invitation's
  `delivery`, so the scope's owners can see which ones Heimdall never emailed.

The code is redeemed like any other (UC-67, UC-68): the application's page checks it and registers
the person with it on their behalf.

### A scope's email sender

`senderAddress` and `senderName` are part of the scope's email settings, but **only a System Admin
may change them**: Hermes lists every address Heimdall may use, first-party applications' included,
so an owner — a customer who created the scope among them — must not pick one (TH-71). An owner's
change answers `403` "Only a System Admin may change a scope's email sender."; an owner's request
that sends the stored values back unchanged still saves its links. An omitted field keeps its value;
`null` or an empty one clears it, and Heimdall's own sender applies again. Hermes sends
only from the addresses it lists for Heimdall's client, so Heimdall asks it when an address is set:
one it doesn't list answers `400` "Heimdall may not send from this address.", and a Hermes that
can't be reached `503`, with nothing changed. If Hermes later refuses the sender of an email, the
email goes once more from Heimdall's own sender, and a warning naming the scope is logged.

The lifetime is chosen per request, from 3600 seconds (1 hour) to 2592000 (30 days), 604800 (7 days)
when omitted; one outside the bounds answers `400` "An invitation must be valid for between 1 hour and
30 days." and is not clamped.

## Checking a code — UC-67

`POST /api/auth/invitations/check` `{ code, scopeId?, kind? }` is anonymous. A sign-up page calls it as soon as
a code is typed or prefilled from the emailed link. No `scopeId` names Heimdall; a `kind` answers
`valid: false` for a code of any other kind.

```mermaid
sequenceDiagram
    autonumber
    actor C as Client (sign-up page)
    participant AC as AuthController
    participant QH as CheckInvitationCodeQueryHandler
    participant IC as InvitationCode
    participant DB as PostgreSQL

    C->>AC: POST /api/auth/invitations/check {code, scopeId?}
    AC->>QH: HandleAsync
    QH->>IC: HashOf(code) — normalise, then SHA-256
    alt not a code
        QH-->>C: 200 {valid: false}
    end
    QH->>DB: SELECT the open invitation with that digest
    QH->>DB: for the named target? target live? its mode accepts invitations now?
    alt every answer yes
        QH-->>C: 200 {valid: true, expiresAt}
    else any cause (AF-67a)
        QH-->>C: 200 {valid: false}
    end
```

**One answer for every cause.** Unknown, used, revoked, expired, exhausted, another target's, or a
target that does not accept invitations now — all answer `valid: false` and nothing else
(**FR-RI-18**). The answer never carries the address the invitation was sent to, its sender, or
anything else about it. It is a `POST` so the code stays out of access logs, it writes nothing, and it
charges no wrong-address attempt.

## Registering by code — UC-68

`POST /api/auth/register` takes an optional `invitationCode` beside `{ name, email, password, scopeId }`.
Without one, it is UC-47's self-registration — queued, answered `202`, decided afterwards — in a scope
open to it. With one, the request is decided before it is answered.

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant AC as AuthController
    participant AH as AuditingCommandHandler
    participant H as RegisterCommandHandler
    participant IR as InvitationRedemption
    participant RI as IRegistrationInvitations
    participant DB as PostgreSQL

    C->>AC: POST /api/auth/register {name, email, password, scopeId, invitationCode}
    AC->>AH: ExecuteCommandAsync
    AH->>H: HandleAsync
    H->>H: validate, as UC-06 path a (AF-68d)
    H->>DB: SELECT scope
    alt missing, deleted or Closed (AF-68a)
        H-->>C: 403 This instance is not accepting new accounts.
    end
    alt OpenWithoutInvites — takes no code
        H-->>C: 400 This invitation code is not valid.
    end

    H->>IR: ClaimAsync(code, scope, email)
    IR->>RI: FindByHashAsync(digest)
    alt unknown, not open, or another target's
        IR-->>H: InvalidCode
        H-->>C: 400 This invitation code is not valid.
    else open, but for another address
        IR->>RI: TryChargeWrongAddressAsync — one attempt, before answering (FR-RI-11)
        IR-->>H: InvalidCode
        H-->>C: 400 This invitation code is not valid.
    end

    H->>H: hash the password (Argon2id)
    H->>IR: RedeemAsync
    IR->>DB: BEGIN
    alt address already held in the scope (AF-68c)
        IR->>DB: ROLLBACK
        H-->>C: 409 This address already has an account. Sign in instead.
    end
    IR->>DB: INSERT person — User, EmailVerified = true, SCOPE_USER row, legal basis
    IR->>RI: TrySpendAsync — only while open, for this address
    alt spent by a concurrent registration
        IR->>DB: ROLLBACK
        H-->>C: 400 This invitation code is not valid.
    end
    IR->>DB: COMMIT
    H-->>AH: DataOutput{personId}
    AH->>DB: INSERT AuditLog(RegisterCommand) — target the new person, no actor
    AH-->>C: 201 {personId} — Your account is ready. You can sign in now.
```

**The account is verified at once.** The invitation email proved the address, so the `User` is
created with `EmailVerified = true`, and no pending registration or confirmation link is involved
(**FR-RI-21**). The person can sign in (UC-11) straight away.

**The code is spent in the same transaction** that creates the person, by one conditional write that
takes only while the invitation is open (**FR-RI-10**). Both or neither: of simultaneous registrations
with one code, exactly one creates a `User`, and the others are answered as an invalid code.

**Every failure of the code answers the same `400`** — "This invitation code is not valid." —
malformed, unknown, used, revoked, expired, exhausted, another scope's or Heimdall's, another
address's, spent a moment earlier, or given to an `OpenWithoutInvites` scope (AF-68b, **FR-RI-20**).
A codeless request to an `InviteOnly` scope is different: `403` "This scope accepts registrations by
invitation only." (AF-68e), so a client knows to ask for one.

**Five wrong-address attempts exhaust a code** (**FR-RI-11**). Presenting an open code with another
address charges it one attempt before the answer, by a conditional write; the fifth exhausts it, and
it then answers as invalid everywhere. A caller holding a leaked code cannot learn whom it was for,
nor guess the address in more than five tries.

The `409` for an address already held is named on purpose: the caller has shown they hold the code
mailed to that address, so it tells a stranger nothing. The code is not spent and no attempt is
charged.

## System Admin sign-up — UC-69

`POST /api/auth/admin-registration` `{ name, email, password, invitationCode }` is anonymous. A
Heimdall code of the `systemAdmin` kind makes its holder a System Admin; a `customer` code is answered as an
invalid one here, and registers a customer instead (UC-74).

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant AC as AuthController
    participant AH as AuditingCommandHandler
    participant H as RegisterAdminCommandHandler
    participant IR as InvitationRedemption
    participant RI as IRegistrationInvitations
    participant DB as PostgreSQL

    C->>AC: POST /api/auth/admin-registration {name, email, password, invitationCode}
    AC->>AH: ExecuteCommandAsync
    AH->>H: HandleAsync
    H->>H: validate, as UC-06 path b (AF-69d)
    H->>DB: SELECT SYSTEM_SETTINGS — Heimdall's mode
    alt Closed (AF-69a)
        H-->>C: 403 Sign-up is closed.
    end
    H->>IR: ClaimAsync(code, Heimdall, email)
    alt missing, not valid, a scope's, or another address's — charged first (AF-69b)
        H-->>C: 400 This invitation code is not valid.
    end
    H->>H: hash the password (Argon2id)
    H->>IR: RedeemAsync
    IR->>DB: BEGIN
    alt any ScopeAdmin or SystemAdmin holds the address (AF-69c)
        IR->>DB: ROLLBACK
        H-->>C: 409 This address already has an account. Sign in instead.
    end
    IR->>DB: INSERT person — SystemAdmin, EmailVerified = true, no scope, legal basis
    IR->>RI: TrySpendAsync — only while open, for this address
    alt spent by a concurrent registration (AF-69b)
        IR->>DB: ROLLBACK
        H-->>C: 400 This invitation code is not valid.
    end
    IR->>DB: COMMIT
    H-->>AH: DataOutput{personId}
    AH->>DB: INSERT AuditLog(RegisterAdminCommand) — target the new administrator, no actor
    AH-->>C: 201 {personId} — Your account is ready. You can sign in now.
```

While Heimdall is `Closed` the code is not looked at. A missing code answers as an invalid one
(**FR-RI-22**).

## Google sign-up with a code — FR-RI-23

`POST /api/auth/google` takes an optional `invitationCode`. It matters only when the call would create
a Google User; an existing Google User signs in as before, and a code it sends is neither checked nor
spent. The full sign-in sequence is on [Google Sign-In](../google-sign-in/); this is its sign-up branch.

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant H as GoogleSignInCommandHandler
    participant IR as InvitationRedemption
    participant RI as IRegistrationInvitations
    participant DB as PostgreSQL

    Note over C,H: the ID token is verified and the scope read first (UC-25)
    C->>H: {idToken, scopeId, nonce?, invitationCode?} — no Google User yet
    alt email_verified is not true (AF-25f)
        H-->>C: 403 Google sign-up requires a verified email address.
    end
    alt no code, and the scope is InviteOnly (AF-25h)
        H-->>C: 403 This scope accepts registrations by invitation only.
    else a code, and the scope is OpenWithoutInvites (AF-25i)
        H-->>C: 400 This invitation code is not valid.
    else a code, and the scope accepts invitations
        H->>IR: ClaimAsync(code, scope, the token's verified email)
        alt not valid, or another address's — charged first (AF-25i)
            H-->>C: 400 This invitation code is not valid.
        end
    end
    H->>IR: RedeemAsync (with a code)
    IR->>DB: BEGIN
    alt address held in the scope (AF-25c)
        IR->>DB: ROLLBACK
        H-->>C: 409 A person with this email already exists. — the code is not spent
    end
    IR->>DB: INSERT GoogleUser
    IR->>RI: TrySpendAsync — only while open, for this address
    alt spent by a concurrent registration (AF-25i)
        IR->>DB: ROLLBACK
        H-->>C: 400 This invitation code is not valid.
    end
    IR->>DB: COMMIT
    H-->>C: 200 {token, expiresAt, emailVerified}
```

The code is checked against the address Google vouches for, so it must be the code mailed to that
Google account's address. Spent with the Google User it creates, it lists as `Used` for the owner.
Without a code, in an `OpenWithInvites` or `OpenWithoutInvites` scope, the sign-up is the one
[Google Sign-In](../google-sign-in/) describes.

## Looking up the mode

`GET /api/auth/registration-mode?scopeId=` is anonymous and answers `200` with `{ mode }`, so a sign-up
page knows whether to ask for a code before it has one (**FR-RI-19**). It answers the scope's mode,
`Closed` alike for a scope that is missing or logically deleted, and Heimdall's mode when no `scopeId`
is given. It reveals nothing about any person.

## Listing and revoking — UC-65, UC-66

The same actors who send list a target's invitations — `GET /api/scopes/{id}/registration-invitations`
or `GET /api/system/registration-invitations`, paginated, newest first, optionally by `status` — and
revoke one with `DELETE …/registration-invitations/{invitationId}`.

Each invitation shows its identifier, address, status, when it was created and expires, when it was
used or revoked, and who sent it — the sender withheld while their processing is restricted and absent
once they are removed or anonymised (**FR-RI-16**). An invitation an application sent names the
application instead, in `invitedByApplicationId` and `invitedByApplicationName`, while it exists
(**FR-RI-26**). An application listing with its own token sees only the invitations it sent. Never the code or its digest. The status is the
first that applies of:

| Status | Meaning |
| --- | --- |
| `Used` | The code was spent |
| `Exhausted` | 5 wrong-address attempts |
| `Expired` | `ExpiresAt` no later than its revocation, or than now when it is not revoked |
| `Revoked` | Revoked while still open |
| `Pending` | Open |

A revocation answers `200` "Invitation revoked." and the code then answers as invalid everywhere. An
unknown invitation, or another target's, answers `404` "Invitation not found."; one no longer open
answers `409` with the reason by the same order: "This invitation was already used.", "This
invitation has already expired." (expired or exhausted), or "This invitation was already revoked."
(**FR-RI-17**).

## Retention

An invitation that has ended — used, revoked, expired or exhausted — is purged 30 days after it ended
by the scheduled single-use-token purge (**FR-RI-24**). A used one counts from its use; an unused one
from the earlier of its revocation and its expiry; an exhausted one from its expiry. Invitations are
deleted with their scope. The sender reference of the invitations someone sent is set to null when that
sender is hard-deleted and cleared when they are erased, the application sender of an invitation is
cleared when that application is hard-deleted, and the
used invitation of an erased person or Google User, which holds their address, is deleted with the
erasure.

## Rate limits

| Endpoints | Limit |
| --- | --- |
| `POST /api/auth/register`, `POST /api/auth/admin-registration`, `POST /api/auth/invitations/check`, `GET /api/auth/registration-mode` | The anonymous authentication endpoints' limit, 10 requests per minute per IP |
| `POST /api/scopes/{id}/registration-invitations`, `POST /api/system/registration-invitations` | The account-creation limit, shared with the person-creation endpoints: 30 requests a minute per acting person and 30 per client address; an application sending with its own token, 30 a minute per application, never per address |

Over a limit the answer is `429` "Too many requests." with `Retry-After`, and nothing is sent or
created. The account-creation limit counts requests, not addresses, so one actor's worst case is about
1,500 invitation emails a minute (Threat Model TH-51); the per-address cooldown bounds how often one
target mails one inbox. See [Operations](../../operations/#rate-limiting-and-lockout).

The authoritative descriptions, with every alternative flow, are UC-62 to UC-69 and UC-83 in the
[Use Case Specification Document](../../requirements/documents/use-case-specification-document/), and
FR-RI-01 to FR-RI-26 in the
[System Requirements Document](../../requirements/documents/system-requirements-document/).
