---
title: 'Waiting list'
linkTitle: 'Waiting list'
weight: 47
description: 'UC-70 to UC-73 — joining from the public page, confirming or leaving by the emailed link, and the System Admins reading and pruning the list.'
---

Heimdall takes customers by invitation for now. Whoever wants an account leaves an address on the
**waiting list** from heimdall-ui's public page, `/welcome`, and System Admins read the list to choose whom
to invite. An address counts once it is confirmed from its email, so nobody is put on the list by someone
else typing their address.

## Joining — UC-70

`POST /api/waiting-list` `{ email }` is anonymous and shares the rate limit of the other anonymous account
endpoints. It answers before it looks anything up, and the answer is the same `202` for every valid address
— new, unconfirmed or already confirmed — so the endpoint cannot be used to learn who is listed:

> Thanks. If the address is new, a confirmation email is on its way.

What happens next runs after the response:

```mermaid
sequenceDiagram
    actor V as Visitor
    participant UI as heimdall-ui /welcome
    participant API as heimdall-api
    participant Q as Waiting-list queue
    participant DB as PostgreSQL
    participant M as Mail

    V->>UI: Email, Join the waiting list
    UI->>API: POST /api/waiting-list { email }
    API->>API: Validate the address (400 if malformed)
    API->>Q: Enqueue the trimmed address
    API-->>UI: 202 — one message for every case
    Q->>DB: Insert an unconfirmed entry with a token digest
    alt Address already listed
        Q->>DB: Last mailed an hour ago or more: replace the digest
    end
    Q->>M: Confirm and leave links, or only the leave link once confirmed (for a new or replaced token)
```

- An address is one entry whatever its case or surrounding spaces: a unique index on `lower(email)` holds it.
- A listed address is mailed at most once an hour. A join within the hour sends nothing; one after it sends a
  new link, and the old links stop working, since only the new token's digest is stored.
- A confirmed address that joins again is sent only a link to leave, under the same hour: there is nothing left
  to confirm, and a member who lost the first email can still leave.
- While `HEIMDALL_WAITING_LIST_URL` is unset the list is closed: a join answers `503` "The waiting list isn't
  open." and stores nothing, since an entry nobody can confirm would serve no purpose.

The token is 48 random letters and digits, mailed once and stored only as its SHA-256 digest: it is never
in a response, the audit trail or a log, and neither is the address.

## Confirming or leaving — UC-71

The email links to heimdall-ui's `/waiting-list/confirm?token=…` and `/waiting-list/leave?token=…`
(`HEIMDALL_WAITING_LIST_URL` with `/confirm` or `/leave` appended):

| Request | Effect | Answer |
| --- | --- | --- |
| `POST /api/waiting-list/confirm` `{ token }` | Sets the entry's confirmation time; a second confirmation keeps the first | `200` "Your place on the waiting list is confirmed." |
| `POST /api/waiting-list/leave` `{ token }` | Deletes the entry, confirmed or not | `200` "You've left the waiting list." |
| Either, with a token that is unknown, replaced by a later email, or whose entry is gone | Nothing | `400` "This link isn't valid." |

A successful answer's `data` is an empty object: the caller holds only the token, so the entry's id, which
the audit trail records, is not sent back.

Both pages post only when their button is pressed — **Confirm my place** or **Leave the waiting list** — so a
mail scanner that opens every link in a message can neither confirm an address a stranger typed nor take anyone
off the list.

## Reading and pruning — UC-72, UC-73

System Admins only, in heimdall-ui at **System settings → Waiting list**:

- `GET /api/waiting-list?pageNumber=&pageSize=` lists the confirmed entries, oldest first, each with its
  address, when it joined, when it was confirmed and `invitedAt`, when a customer invitation was sent to it;
  `&confirmed=false` lists the unconfirmed ones instead, and `&invited=false` (or `true`) keeps only the
  entries not invited (or invited).
- `DELETE /api/waiting-list/{entryId}` removes one entry; an unknown id answers `404`.

To invite, a System Admin selects entries and chooses **Invite selected**: Heimdall's invitation form opens with
their addresses, and sends a [customer invitation](../customer-accounts/#inviting-a-customer--uc-64-uc-74).
Sending one sets the entry's `invitedAt`. The entry stays until the customer signs up, which deletes it in
the same transaction that creates their account.

## Retention

An unconfirmed entry is deleted seven days after its last email, so a link sent again works for the seven
days its email states, and a confirmed one 365 days after it was confirmed, by the same hourly run that purges expired tokens. Each write — a join, a confirmation, a leave
and a removal — is audited.
