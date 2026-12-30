---
title: Erasure requests
linkTitle: Erasure requests
weight: 110
description: >
  Review the erasure requests that are still outstanding, and re-apply erasures after a database restore.
---

A person can ask for their data to be erased (see
[Restricted sessions]({{< relref "/docs/user-guide/restricted-sessions" >}}) for
where they ask). The API records each request with its deadline. This screen
lists the requests that are still outstanding, so that one which is blocked or
overdue gets attention.

**Who can reach it:** System Admin only. A Scope Admin is excluded on purpose:
who has asked to be erased is not theirs to know. A Scope Admin or a User who
asks for the address gets "Not available for your role".

## UI-32: Review outstanding erasure requests

Screen: `/erasure-requests`, **Erasure requests** in the navigation.

1. Open **Erasure requests**.
2. The screen says "Names and email addresses are not shown: these people have
   asked to be erased." The list is shown as cards on a narrow window and as a
   table on a wide one, the soonest deadline first.
3. Each request shows the subject's identifier with a copy button, its
   **Kind** (Person or Google user), the dates it was **Requested** and is
   **Due**, its **Status** (an **Overdue** chip, or "Within deadline"), and
   under **Blocked** the reason it cannot be carried out yet, or "—". A blocked
   request is one that needs an administrator, usually to transfer the
   ownership of a scope.
4. Switch **Overdue only** to list only the requests past their deadline.

Other things that can happen:

- **No outstanding requests.** "No outstanding erasure requests. Every request
  made so far has been carried out."
- **Overdue only, and none is overdue.** "Nothing is overdue. Every outstanding
  request is still within its deadline.", with **Show all**.
- **The request fails.** An error panel shows the API's messages and offers a
  retry.

### Re-apply erasures after a restore

A database restored from a backup brings back the identities that were erased
after the backup was taken. **Re-apply erasures** erases them again. It is a
step of the restore procedure, not an everyday action.

1. Press **Re-apply erasures**. The dialog says "Paste the identifiers the
   anonymisation pass logged since the backup was taken. Commas, spaces and new
   lines all separate them."
2. Paste them into **Identifiers**. Repeats are dropped, whatever their case.
3. Press **Re-apply**. A confirmation, "Re-apply erasure to &lt;n&gt;
   identifiers?", says "Each identity the restore brought back is anonymised
   again. Running this twice anonymises nothing extra." Press **Re-apply**.
4. The dialog cannot be closed while the run is in progress. It then shows
   **Anonymised**, **Already anonymised** and **Not found**, each with a count,
   the identifiers that were not found with a **Copy** button, and the note
   "Not found is the ordinary case for most of the ledger."
5. Press **Done**. The list is read again.

Other things that can happen:

- **Nothing was pasted.** "Paste at least one identifier." Nothing is sent.
- **Some entries are not identifiers.** "These are not identifiers:" followed
  by the entries. Nothing is sent.
- **You cancel the confirmation.** Nothing is sent and what you pasted is kept.
- **The API refuses, or cannot be reached.** The errors are shown in the dialog
  and what you pasted is kept.
