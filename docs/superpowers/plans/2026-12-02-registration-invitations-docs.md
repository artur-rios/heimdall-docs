# Registration Invitations Documentation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Document invite mode — scope and Heimdall registration modes, registration invitations, sign-up by
invitation code, and the About page — on the hand-written pages of the Heimdall documentation site.

**Architecture:** One new API flow page with sequence diagrams, one new user-guide page, and corrections to every
hand-written page that still describes self-registration as an on/off switch. Sync-owned paths (the two
`requirements/documents/` folders and `static/api/openapi/heimdall.json`) are never edited: they update themselves
when heimdall-api and heimdall-ui are released.

**Issue:** #21

**Tech Stack:** Hugo extended + Docsy, Markdown with Mermaid, `scripts/check_site.py`.

**Spec:** `heimdall-api/docs/superpowers/specs/2026-12-02-registration-invitations-design.md` (§5 for the docs), with
the facts as merged: heimdall-api `CHANGELOG.md` `[Unreleased]` and `docs/requirements/` (UC-62..UC-69, FR-RI-*),
heimdall-ui `CHANGELOG.md` `[Unreleased]` and `docs/requirements/` (UI-40..UI-44, FR-RG-01..17). heimdall-api is
at `~/repositories/heimdall-api` (develop), heimdall-ui at `~/repositories/heimdall-ui`
(branch `feature/ui-40-44-registration-invitations`, PR #228).

## Global Constraints

- Never edit `content/en/docs/api/requirements/documents/`, `content/en/docs/application/requirements/documents/`,
  `static/api/openapi/heimdall.json` or `static/api/coverage-report/` (sync-owned).
- No `#anchor` link into a requirements document for UC-62..UC-69 or UI-40..UI-44: those headings reach the site only
  at the next release's sync, and `check_site.py` fails on a missing anchor. Link the document itself.
- No API or UI version number for the new behaviour ("since API x.y.z"): the release number is the owner's. Write
  the behaviour in the present tense.
- Every fact (status codes, limits, defaults, env var names, messages) is copied from heimdall-api's or heimdall-ui's
  requirements and CHANGELOG, never paraphrased into a different value. Mode names in code font as the API spells
  them: `Closed`, `InviteOnly`, `OpenWithInvites`, `OpenWithoutInvites`; in the user guide the UI's labels: Closed,
  Invite only, Open with invites, Open without invites.
- Never state Fortuna's current registration mode; say the owner switches it to Invite only once fortuna-api and
  fortuna-ui pass a code.
- An invitation code in any example is an obvious placeholder (`ABCD-EFGH-JKMN-PQRS`), never a realistic secret.
- The site's existing voice: short declarative sentences, tables for endpoints, `UC-…`/`AF-…`/`UI-…` cited, page
  front matter with `title`, `linkTitle`, `weight`, `description`.
- New pages are appended to `scripts/required_pages.txt`.
- Gate for every task: `npm ci` (once), then
  `PATH=$PWD/node_modules/.bin:$PATH hugo --minify 2>&1 | tee /tmp/…/hugo.log` and
  `python3 scripts/check_site.py --public public --build-log <that log>` both pass; then remove `public/` and the log.
- Commits: lowercase Conventional Commits (`docs: …`), subject ≤ 50 characters, body at 72 saying why, no
  attribution or Co-Authored-By lines. Branch `feature/registration-invitations` from `main`; no push.

## Review Focus

1. A page that still says self-registration is "on/off", "off by default", or that settings are "done through the
   API, not the UI" — every such sentence is rewritten (Task 3 owns the sweep, its test is a grep).
2. A status code or message that differs from the API's (e.g. register by code answers `201` with `personId`, every
   code failure the same `400`, codeless register to `InviteOnly` → `403`, Google into `OpenWithoutInvites` with a
   code → `400`) — Task 1's reviewer checks each against UC-64..UC-69.
3. A link that only resolves after the release sync (anchors, the explorer's new operations) — the gate catches
   anchors; Task 1 links the reference, not explorer operation ids.
4. The code's secrecy (never in a response, log or audit entry; stored as a SHA-256 digest; the address bar is
   cleared) stated wrongly or not at all — Tasks 1 and 4.
5. The migration's behaviour change (closed + Google on → `InviteOnly`, Google sign-ups then need a code) missing
   from the operator pages — Task 2.

---

### Task 1: API flow page and reference

**Files:**
- Create: `content/en/docs/api/flows/registration-invitations.md` (weight after `person-onboarding`; re-number
  later flows' weights only if needed)
- Modify: `content/en/docs/api/flows/_index.md` (a table row), `content/en/docs/api/flows/google-sign-in.md` (the
  `invitationCode` branch), `content/en/docs/api/reference.md` (rows in Authentication, Scopes, a new
  "System — `/api/system`" section, `GET /api/about`), `scripts/required_pages.txt`
  (`docs/api/flows/registration-invitations/`)

- [ ] **Step 1:** Write the flow page: an intro table of the four modes (accepts a code / opens self-registration /
  Google allowed) and Heimdall's two; then one `sequenceDiagram` each for
  (a) sending invitations (UC-64/UC-66: per-address results `Sent`, `AlreadyRegistered`, `CoolingDown`, `Invalid`;
  a new invitation revokes the open one; the email link or code alone),
  (b) checking a code (`POST /api/auth/invitations/check`: `valid` and expiry, never the address),
  (c) registering by code (UC-68: `201` + `personId`, verified at once, code spent in the same transaction; one
  `400` for every code failure; five wrong-address attempts exhaust it),
  (d) System Admin sign-up (UC-69, `POST /api/auth/admin-registration`, `403` while `Closed`),
  (e) Google with a code (FR-RI-23), and a short section on the mode lookup, list/revoke, retention (purged 30 days
  after ending) and the rate limits. Cite UC/AF/FR ids; link the Use Case Specification Document without anchors.
- [ ] **Step 2:** Add the flows index row ("One code, one address, one use — and the same answer for every way it
  fails.") and the Google page's code branch.
- [ ] **Step 3:** Add the reference rows and the System section, in the page's table style, the "Who" column per the
  API's authorization.
- [ ] **Step 4:** Run the gate; expected: hugo with no warnings, check_site passes.
- [ ] **Step 5:** Commit `docs: trace registration invitations`.

### Task 2: Operations, installation and architecture

**Files:**
- Modify: `content/en/docs/api/operations.md` (the email-links section gains `registrationInvitationUrl`; the rate
  limits table gains the invitation send, check, mode lookup and admin registration limits; the purge list gains
  ended invitations; the log/audit tables gain the new events if heimdall-api's operations docs or code name any; a
  "Registration modes after deploying" note with the migration's behaviour change and the rollback caution, from the
  API CHANGELOG `### Changed`; the environment table gains `HEIMDALL_REGISTRATION_INVITATION_URL` and
  `HEIMDALL_ADMIN_INVITATION_URL`), `content/en/docs/installation/_index.md` (the same two variables),
  `content/en/docs/architecture/_index.md` (line ~378 targeted writes: the registration mode),
  `content/en/docs/architecture/domain-model.md` (Scope's `RegistrationMode`, `RegistrationInvitation`, the one-row
  `system_settings`)

- [ ] **Step 1:** Make the edits, values copied from heimdall-api's README/requirements (Operations & Infrastructure
  Document) and CHANGELOG.
- [ ] **Step 2:** Run the gate.
- [ ] **Step 3:** Commit `docs: operate registration invitations`.

### Task 3: Overview and integrating

**Files:**
- Modify: `content/en/docs/overview/_index.md` (line ~29 and the Scopes concept: four registration modes, Google
  follows the mode and can't be on while `Closed`, Heimdall's own `Closed`/`InviteOnly`), `content/en/docs/integrating/_index.md`
  (the scope settings list: registration mode replaces "Self-registration is off by default"; the email links gain
  the invitation link; the "done through the API, not the UI" sentence corrected to the UI's sign-in settings; the
  Fortuna section: `fortuna-api` passes `invitationCode` to `register` and `google`, and uses
  `auth/invitations/check` and `auth/registration-mode`, as the plan for fortuna-api does — phrase it as what a
  client system does to support invitations, and say Fortuna's owner switches it to Invite only once that ships),
  `content/en/docs/api/reference.md` only if Task 1 left a self-registration row stale

- [ ] **Step 1:** Make the edits.
- [ ] **Step 2:** Sweep: `grep -rniE "self-registration (is )?(off|on)|off by default|through the API, not the UI"
  content --include=*.md | grep -v requirements/documents` → every remaining hit is true under the new model (say
  which in the report).
- [ ] **Step 3:** Run the gate.
- [ ] **Step 4:** Commit `docs: explain registration modes`.

### Task 4: User guide

**Files:**
- Create: `content/en/docs/user-guide/sign-up-and-invitations.md` with sections `## UI-41: Registration settings`
  (the scope's sign-in settings mode choice, the Google/Closed rules, the confirmations that say what a change takes
  away, the invitation link; System settings for Heimdall), `## UI-42: Registration invitations` (send up to 50,
  validity choices 1 hour / 1 day / 7 days default / 14 days / 30 days / custom hours, the per-address outcomes,
  list, filter, revoke), `## UI-43: Sign up to a scope by invitation` (the link with `?code=` or pasting the code,
  the check, "Your account is ready. You can sign in now.", Google with the code, the login link "Have an
  invitation? Create an account"), `## UI-44: Sign up to Heimdall by invitation` (`/admin-sign-up`), in
  `scopes.md`'s style (Screen line, numbered steps, "Other things that can happen").
- Modify: `content/en/docs/user-guide/_index.md` (the pages table; "Who can reach what" with `/about`,
  `/system-settings`, `/system-settings/invitations`, `/scopes/:scopeId/invitations`, `/sign-up`, `/admin-sign-up`;
  the row "Open or close self-registration for a scope" corrected; UI-40 About in "Screens outside the use cases"
  or its own short section: version, author link, support link, documentation link, public),
  `content/en/docs/user-guide/signing-in.md` (the login screen's invitation link and the account-ready notice),
  `content/en/docs/user-guide/scopes.md` (UI-15: Google can't be turned on while the scope is Closed; link to the
  new page), `scripts/required_pages.txt` (`docs/user-guide/sign-up-and-invitations/`)

- [ ] **Step 1:** Write the page from heimdall-ui's UI-40..UI-44 and FR-RG rows; every quoted UI string verbatim.
- [ ] **Step 2:** Make the other edits.
- [ ] **Step 3:** Run the gate.
- [ ] **Step 4:** Commit `docs: guide sign-up by invitation`.
