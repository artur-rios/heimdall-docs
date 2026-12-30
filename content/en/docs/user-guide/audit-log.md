---
title: Audit log
linkTitle: Audit log
weight: 120
description: >
  Read the audit trail and filter it by date, action, actor, target and outcome.
---

The API records every write operation in an audit trail, whether it succeeded
or was refused. This screen reads it. How the entries are written is described
in the API's [Audit logging]({{< relref "/docs/api/flows/audit-logging" >}})
flow.

**Who can reach it:** System Admin only. The trail cannot be divided by scope,
so a Scope Admin is refused. A Scope Admin or a User who asks for the address
gets "Not available for your role".

## UI-34: Review the audit trail

Screen: `/audit-log`, **Audit log** in the navigation.

1. Open **Audit log**. The entries are listed newest first, as cards on a narrow
   window and as a table on a wide one.
2. Each entry shows when it was recorded, the action, an **Outcome** chip,
   **Succeeded** or **Refused**, with the reason for a refusal, the **Actor**'s
   identifier and role, and the **Target**'s identifier. An entry with no actor
   reads "None", and one with no target "—".
3. Each identifier has a copy button and a filter button, "Filter by this
   actor" or "Filter by this target". Nothing is looked up by identifier: the
   screen shows identifiers, not names.

Filtering:

1. **Dates** picks a range of days, from 2020 to today. A clear button beside
   it removes the range alone.
2. **Action** takes the exact name of an action, for example
   `CreateScopeCommand`. **Actor** and **Target** each take an identifier.
   These three apply when you press Enter or the search button.
3. **All**, **Succeeded** and **Refused** choose the outcome.
4. Every change returns to the first page. **Clear filters** removes all of
   them.

On a narrow or short window the filters fold behind a **Filters** button, which
counts the active ones, for example "Filters (2)". The filters and the page are
kept while you move around the app, and are forgotten when you sign out.

The screen notes: "An entry shows no actor when the action was anonymous, such
as a sign-in, or when its attribution was cleared — after the attribution
period, or once the person was erased. Filtering by actor cannot find these."

Other things that can happen:

- **Nothing matches.** "No entries match these filters. Try a wider date range
  or fewer filters.", with **Clear filters**.
- **The log is empty.** "The audit log is empty. Nothing has been recorded yet."
- **Actor or Target is not an identifier.** The field says "Enter an
  identifier." Nothing is sent.
- **The API refuses the filters.** Its messages are shown and the filters are
  kept.
- **The request fails.** An error panel shows the API's messages and offers a
  retry.
