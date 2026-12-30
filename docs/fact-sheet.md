# Heimdall — fact sheet

The cited facts this site is written from, compiled 2026-12-30 from
`heimdall-api` and `heimdall-ui`. When a page and its source disagree, the
source wins: fix the page, then this file.

Compiled 2026-12-30 from the `origin/main` branch of each repository's clone (read-only), which is the
released code: heimdall-api **v9.0.0** and heimdall-ui **v5.0.0**. Every fact carries a source. Nothing
here was taken from GitHub's or Forgejo's web side; where a fact could only be known there, the text
says "not re-checked on 2026-12-30". It replaces the sheet compiled 2026-10-13 from heimdall-api
v1.4.0 and heimdall-ui v1.6.1.

**Source abbreviations**

- `API/` = a path in heimdall-api at `origin/main` = commit `d755d98` "release: v9.0.0 (#372)"
  (2026-12-22), tagged `v9.0.0`. Home: https://git.techcraftsmen.net/artur-rios/heimdall-api
  (Forgejo); the GitHub repository of the same name is a read-only mirror (API/README.md, "Legal").
- `UI/` = a path in heimdall-ui at `origin/main` = commit `e1d886c` "release: v5.0.0 (#277)"
  (2026-12-22), tagged `v5.0.0`. Home: https://git.techcraftsmen.net/artur-rios/heimdall-ui; GitHub
  holds a mirror (UI/README.md, "Legal").
- `API-req:` = `API/docs/requirements/<file>`; `UI-req:` = `UI/docs/requirements/<file>`. This site
  shows copies of both sets, taken at each release (§9.1).
- `DOCS/` = a path in this repository (heimdall-docs), used only for facts about the site itself.
- The former `API-site:` (the API's own documentation site under `API/docs/content/`) no longer
  exists: that site moved into this repository in API 4.3.0 (API/CHANGELOG.md 4.3.0). A page of this
  site is never a source for a fact about the applications.

---

## 1. Pitch, what it is, what it is not

**Pitch (assembled only from sourced phrases).** Heimdall is "a centralized identity management
system with scope-based multi-tenancy: an ASP.NET Core API and the Flutter application that drives
it" (DOCS/README.md). The **Heimdall API** is "a centralized identity management API built with
ASP.NET Core (.NET 10)" that serves "multiple client systems through scope-based multi-tenancy —
each client system operates within its own isolated scope" (API/README.md intro); it is meant to be
"a single source of truth for person management, application management, authentication, role-based
access control, and multi-tenant scoping" (API-req Vision Document §1.1). **Heimdall UI** is "the
Flutter front-end for the Heimdall API", one codebase shipping to Web, Windows, Linux and Android
(UI/README.md, intro and "Overview").

**What it is**

- Person management, application (non-human identity) management, authentication and authorization,
  password recovery, email verification and Google Sign-In, via scope-based multi-tenancy
  (API/README.md intro).
- Scope-specific permissions optionally folded into the JWT (`IncludeAsJwtClaim`) (API/README.md,
  "Overview").
- Optional 2FA (authenticator app and/or email + single-use recovery codes) (API/README.md, "Overview").
- Logical (soft) and hard deletion with defined cascades (API/README.md, "Overview").
- LGPD/GDPR data-subject rights: export, erasure, restriction (UC-41…UC-45; API/README.md "Data
  Subject Rights").
- Registration governed by a mode per scope (`Closed`, `InviteOnly`, `OpenWithInvites`,
  `OpenWithoutInvites`), self-registration (UC-47) and registration invitations (UC-62…UC-69)
  (API/CHANGELOG.md 7.0.0; API-req SRD §3.8a, §3.8b).
- A waiting list for people who want to become customers (UC-70…UC-73) (API/CHANGELOG.md 7.1.0).
- Customer accounts on one of three plans (Starter, Growth, Scale) that pay for the scopes a customer
  creates, billed through Moneta (UC-74…UC-82, UC-84) (API/CHANGELOG.md 8.0.0, 8.1.0, 9.0.0; API-req
  SRD §3.8d).
- Application authentication: credentials, a ten-minute application token and a live check
  (UC-53…UC-57) (API/CHANGELOG.md 1.5.0; API-req SRD FR-AP-10…16).
- An audit trail a System Admin can read (UC-48) (API-req SRD §3.11).
- Tokens signed ES256, verified by consumers from a published key set (`GET /.well-known/jwks.json`)
  (API/CHANGELOG.md 3.0.0).
- An interface where "what each person sees follows their role"; "a usability decision, not a
  security one: the API remains the sole authority" (UI/README.md, "Overview").
- A public home page, pricing and legal pages served as static HTML by the web image (UI/README.md
  "Container image (web)"; UI-req SRD FR-WL-09, FR-WL-10).

**What it is not / exclusions (only those stated)**

- UI: "iOS and macOS are out of scope" (UI-req Vision Document §1.2); "No iOS or macOS platform
  folder exists" (UI-req Technology Stack Document §2).
- UI enforces no authorization: "hiding a control is a usability decision, never a security control"
  (UI-req System Requirements Document §5 NFR-08; Vision §7).
- UI holds no identity data, "caches nothing that outlives a session" (UI-req Vision §7).
- UI desktop/Android: "Signing and packaging (MSIX, AppImage, deb) are deployment decisions and are
  not part of this repository"; "No target auto-updates" (UI-req Operations & Infrastructure §6).
- UI holds no payment provider's code and has no `/checkout` route: the checkout is Moneta's hosted
  page (UI-req SRD FR-CA-12, FR-CA-14).
- API: Google sign-out "revokes nothing" (API/README.md, "Google Sign-In"). A person's tokens are
  revoked only by a credential change, through the security stamp (`sst` claim, FR-AU-11) (API-req
  SRD §3.4).
- API never migrates on start-up; it refuses to start with pending migrations (the container's
  entrypoint applies them) (API/README.md, "Migrations"; "What the container does at start-up").
- PostgreSQL is deliberately not a service in the Compose file (API/README.md, "Deploy with Docker").
- Google sign-in never creates/authenticates a Scope Admin or System Admin (FR-GO-04) (API-req SRD §3.8).
- 2FA is not available to Google Users (FR-2F-01) (API-req SRD §3.10).
- Billing is off unless `HEIMDALL_BILLING_PROVIDER` is set (`moneta`): the customer billing endpoints
  and the webhook then answer `503`, and `GET /api/plans` lists the plans without prices
  (API/README.md, "Payments").
- Heimdall never receives a card number; Moneta and Stripe are not sub-processors of a tenant's data
  (API-req Data Protection Document §6; Data Processing Agreement §7).
- The UI's metrics: "It exposes no metrics" (UI/CONTRIBUTING.md, "Where this is deployed from").

---

## 2. Domain concepts

Source unless noted: API-req Vision Document §1.3, §8; API-req System Requirements Document (SRD)
§1.3, §3, §4, §6, §8.

| Concept | Definition |
| --- | --- |
| **Scope** | Logical tenant boundary that isolates the owners, users and applications of one client system (Vision §1.3). Has `GoogleSignInEnabled`; a `RegistrationMode` — `Closed` (0), `OpenWithoutInvites` (1), `InviteOnly` (2), `OpenWithInvites` (3), default `Closed` (FR-RI-01), reported also as the computed boolean `selfRegistrationEnabled` (FR-SR-01); optional `EmailVerificationUrl` / `PasswordResetUrl` / `RegistrationInvitationUrl` (FR-SR-10); optional `EmailSenderAddress` / `EmailSenderName` (FR-SR-16); and `CustomerAccountId`, the paying account, null for an unbilled scope a System Admin created (SRD §4.1 `SCOPE`). Google sign-in requires a scope that is not `Closed` (FR-RI-03). |
| **Person** | Human identity: name, email, password hash + salt, security stamp, role, deletion flag, email-verified flag (SRD §4.1 `PERSON`). Its relationship to scopes depends on its role (Vision §1.3). The row also carries a `ScopeId` column, a copy of a `User`'s `SCOPE_USER` scope (SRD §4.2; see §10). |
| **Role** | One of `User`, `ScopeAdmin`, `SystemAdmin`, a row of the `Role` table referenced by `RoleId` (FR-RO-01). |
| **SystemAdmin** | Governs the whole system, exempt from scope-based checks (FR-RO-06); never a member of a scope, but may be a named owner of scopes (FR-PE-10, FR-SC-08). At least one active System Admin must always remain (NFR-32). |
| **ScopeAdmin / Scope Owner** | Owns one or more scopes; a scope may have several owners (Vision §1.3). A ScopeAdmin whose owned scopes are all logically deleted cannot authenticate (FR-AU-07), unless they hold a customer account (AF-11e, FR-BI-12). A scope must always keep at least one active owner (NFR-12). |
| **User / Scope User** | Belongs to exactly one scope (Vision §1.3). A User's email is unique only within its scope; an admin's is unique system-wide (FR-AU-01, FR-AU-02). |
| **Application** | Non-human identity in exactly one scope, with exactly one owner: a `ScopeAdmin` or `SystemAdmin` who owns that scope; "A `User` may never own an application" (FR-AP-03). May hold at most two live credentials (FR-AP-11) and, when allowed (`CanSendRegistrationInvitations`, off at creation), send its scope's registration invitations with its own token (FR-AP-17, FR-AP-18). |
| **Google User** | Authenticated by Google instead of a password; always `User`-equivalent; exactly one scope (Vision §1.3; FR-GO-04). |
| **Scope Permission** | Named permission inside a scope (`Name`, optional `Description`, `IncludeAsJwtClaim`, default `false`). No owner of its own: "owning the scope is the whole of the authorization" (FR-SP-01…03). Flagged names are folded into the token at issuance: a User gets its scope's; a ScopeAdmin the union over owned scopes; a SystemAdmin none (FR-AU-08). Nothing cascades from deleting one (FR-SP-07, FR-SP-08). |
| **Customer Account** | "A plan held by one Scope Admin, the customer, that pays for the scopes they create and limits how many scopes and users those scopes may have" (Vision §1.3). Status `NoPlan`, `Active`, `PastDue` or `Suspended` (FR-BI-02). Plans, seeded by migration: `starter` (1 scope, 1,000 users), `growth` (5, 10,000), `scale` (20, 50,000) (FR-BI-01). A token of its holder carries `customerAccount: "true"` (FR-BI-12). |
| **Registration invitation** | Bound to one address and one target (a scope, or Heimdall); kind `ScopeUser`, `SystemAdmin` or `Customer` (FR-RI-08, FR-RI-25). Its code is 80 bits shown as `XXXX-XXXX-XXXX-XXXX`, spent at most once, exhausted by the fifth wrong-address attempt (FR-RI-09…11). 1 to 50 addresses per send, lifetime 1 hour to 30 days (FR-RI-12). |
| **Heimdall's own registration mode** | `Closed` or `InviteOnly`, never an open mode, held in a single `SYSTEM_SETTINGS` row (FR-RI-06); it starts `InviteOnly` (API/CHANGELOG.md 7.0.0). |
| **Waiting list** | Addresses that asked to be invited to become customers: joined anonymously, confirmed or left by an emailed link, read and pruned by a System Admin (FR-WL-01…07). |
| **Two-Factor Auth** | Opt-in per person (all three roles): authenticator app (TOTP, RFC 6238, 6 digits, 30-second step), email (6-digit code, 10 minutes), or both; ten single-use recovery codes, 80 bits each (FR-2F-01…06, FR-2F-20). TOTP secret encrypted at rest; recovery codes stored only as hashes (NFR-16). |
| **Challenge token** | Returned by login instead of the full token when 2FA is active (FR-2F-07); marked MFA-pending, fixed lifetime **10 minutes** (NFR-17); rejected at every endpoint other than second-factor verification (FR-2F-10); read only from the `challengeToken` body field of `POST /api/auth/2fa/verify` and `POST /api/auth/2fa/challenge/resend` (API/docs/openapi/heimdall.json `info.description`); retired on the fifth wrong app or recovery code (FR-2F-17). |
| **Internal Id / PublicId** | `Id` bigint never leaves the database; `PublicId` GUID is used in paths, bodies and token claims (NFR-15; SRD §4.0). |
| **Logical deletion** | `IsDeleted = true`, the row stays. A scope's logical deletion cascades to its `SCOPE_USER` persons, Google Users and applications; a person, Google User or application sets only its own flag (SRD §8 diagram). |
| **Hard deletion** | The row is removed. Scope → its `SCOPE_OWNER`/`SCOPE_USER` rows, its Users, Google Users, applications and scope permissions. Person → the applications they own, their join rows, their two-factor configuration and recovery codes (SRD §8 diagram; NFR-11, NFR-14). Rejected if a scope would be left without an active owner (NFR-12). |
| **Anonymisation** | A logically deleted identity is anonymised in place after 30 days where the subject asked, 90 days where an administrator did (NFR-20; API-req Data Retention Schedule Document §3, §4). |
| **Restriction of processing** | NFR-24: subject-requested suspension, independent of deletion. A restricted identity that signs in gets a **subject-rights-only token** and `processingRestricted: true`; the token claims no scope and is accepted only by UC-41, UC-42, UC-44 and UC-45 (UC-11 AF-11i, API-req Use Case Specification Document). |
| **Three kinds of caller** | Password identities (`Person`; `POST /api/auth/login`; roles User/ScopeAdmin/SystemAdmin; optional 2FA), Google identities (`GoogleUser`; `POST /api/auth/google`; User only) and applications (`POST /api/applications/token`; no role) (SRD §5.4, §5.5; FR-AP-13). Authentication rebuilds the caller from the token's claims and reads no data store; `ActorLivenessFilter` then does one indexed read per authenticated request (two for a Google User) to refuse a deleted identity, a changed role or a stale security stamp (`API/src/Presentation/ArturRios.Heimdall.WebApi/Security/ActorLivenessFilter.cs`, doc comment). |

**Roles hierarchy (API-req Vision §8; SRD §3.3):** System Admin → all permissions across the system
(FR-RO-06); Scope Admin → manages users & applications in owned scopes, and may grant `ScopeAdmin`
only as a co-owner of a scope they own (FR-RO-03); User → authenticates, recovers password, verifies
email (Vision §5 context diagram).

**JWT claims.** A person token carries the person's `PublicId`, display name and role, plus the
scope's `PublicId` for a User and the owned scopes' `PublicId`s for a ScopeAdmin (FR-AU-04). Claim
names in code: `name`, `scopeId`, `ownedScopeIds`, `scopePermissions`, `mfaPending`, `challengeId`,
`subjectRightsOnly`, `sst` (security stamp), `customerAccount`
(`API/src/Presentation/ArturRios.Heimdall.WebApi/Security/IdentityUserMapper.cs`); the role travels
as the `roleId` claim (API-req SRD §6.4). An application token carries `tokenKind = application`,
`id`, `scopeId`, `credentialId` and `name`, with no role (FR-AP-13;
`API/src/Application/ArturRios.Heimdall.Shared/Security/ApplicationTokenClaims.cs`). Tokens are
signed ES256 with a `kid` (API/CHANGELOG.md 3.0.0). Audiences are distinct per kind: person, person +
`.2fa-challenge`, person + `.subject-rights`, and the application audience
(`…/Security/PersonTokenAudiences.cs`; API/README.md "Configure").

**Requirement ID conventions** (API-req SRD §3; API-req Use Case Specification Document): `FR-XX-nn`,
`NFR-nn`, `UC-nn`, `AF-nna`; FR groups in the SRD: SC, PE, RO, AU, PR, EV, AP, GO, SR, RI, WL, BI,
SP, 2F, AT (and HC, specified in API-req Operations & Infrastructure §3). UI uses
`FR-AU/SC/PE/AP/PM/GU/DA/AL/RG/WL/CA/UX`, `NFR`, `UI-nn`, `P-nn` (UI-req SRD §2; Use Case doc §1.5).

---

## 3. Architecture

### 3.1 API projects and layers (API/CONTRIBUTING.md "Project structure"; directory listing of `API/src`)

| Project | Path | Responsibility |
| --- | --- | --- |
| `ArturRios.Heimdall.Domain` | `src/Domain/` | Domain entities & enums (28 files under `Entities/`); folders `Billing`, `Email`, `Entities`, `Enums`, `Persistence` |
| `ArturRios.Heimdall.Command` | `src/Application/` | Command (write) handlers — CQRS; folders `Auditing`, `Billing`, `Handlers`, `Input`, `Output`, `Registration`, `Services` |
| `ArturRios.Heimdall.Query` | `src/Application/` | Query (read) handlers — CQRS; folders `Handlers`, `HealthChecks`, `Input`, `Output`, `Registration` |
| `ArturRios.Heimdall.Shared` | `src/Application/` | Shared messages/contracts; folders `Billing`, `Messages`, `Retention`, `Security`, `Services`, `Time` |
| `ArturRios.Heimdall.Data` | `src/Infrastructure/` | EF Core DbContext, entity maps, migrations, seeding |
| `ArturRios.Heimdall.WebApi` | `src/Presentation/` | ASP.NET Core Web API (entry point): controllers, security, billing, email, metrics, monitoring, retention |
| (`tools/ArturRios.Heimdall.OpenApiGen/`) | | Writes `docs/openapi/heimdall.json`; not in the solution |
| (`tools/ArturRios.Heimdall.LoadTest/`) | | Load test tool; not in the solution |

Solution: `src/ArturRios.Heimdall.sln`, six projects under `src/` and six test projects under
`tests/` that mirror them (unit + functional) (API/CONTRIBUTING.md; `API/tests` listing).

- **CQRS**: controllers call `ExecuteCommandAsync<TCommand, TOutput>` and the query equivalents on
  the mediators of `ArturRios.Mediator` (e.g. `API/src/Presentation/ArturRios.Heimdall.WebApi/Controllers/ScopeController.cs`);
  a successful answer is one of two envelopes, `DataOutput<T>` or `PaginatedOutput<T>`
  (API/docs/openapi/heimdall.json `info.description`).
- **Auditing**: write handlers are registered with `AddAuditedCommandHandler`, which wraps them in
  the `AuditingCommandHandler` decorator (`API/src/Application/ArturRios.Heimdall.Command/Auditing/`);
  every attempted write produces one audit entry, naming the acting person or application (NFR-09).
- **Request pipeline**: `EdgePipeline` runs first — the metrics port branch (scrape, internal health
  report, or 404), the developer exception page where allowed (NFR-28), trusted forwarded headers,
  HTTPS redirection, and the rewrite of root `/healthcheck` and `/healthcheck/ready` to
  `api/healthcheck…` — then the standard `WebApiStartup` pipeline (forwarded headers, tracing,
  exception handling, CORS, authentication), then `ApplicationTokenMiddleware` and the rate limiter
  (`…/WebApi/Registration/EdgePipeline.cs`; `…/WebApi/Startup.cs`; API-req Technology Stack §3).
  Global MVC filters, in registration order: `MfaPendingGuardFilter`, `SubjectRightsOnlyGuardFilter`,
  `ActorLivenessFilter`, `PasswordHashSaturationFilter`, `ServerErrorLoggingFilter`,
  `MalformedRequestFilter` (`…/WebApi/Registration/WebApiServiceCollectionExtensions.cs`).
- **Authorization**: `[RoleRequirement]` attributes on controller actions, `[BearerTokenKind]` to
  tell a person token from an application token, and `IScopeOwnershipChecker` inside handlers
  (`…/WebApi/Controllers/*.cs`; `API/src/Application/ArturRios.Heimdall.Shared/Services/IScopeOwnershipChecker.cs`);
  full matrix = API-req SRD §7.
- **Persistence**: single-use state is spent by conditional writes through `IAtomicWrites` (NFR-27;
  `API/src/Domain/ArturRios.Heimdall.Domain/Persistence/IAtomicWrites.cs`).
- **Data store**: PostgreSQL only; functional tests run on Testcontainers with `postgres:18-alpine`
  (API-req Testing Specification Document; `API/tests/Presentation/ArturRios.Heimdall.WebApi.Tests/Support/PostgresFixture.cs`);
  entities live in schema `heimdall` (API/README.md "Naming the login"). The Data Protection key ring
  is kept in the database (NFR-06).
- **Database roles**: the API can run as a role that owns nothing while migrations run as the schema
  owner (`HEIMDALL_MIGRATIONS_CONNECTIONSTRING`); `scripts/sql` sets the roles up (NFR-29;
  API/README.md "What the container does at start-up").
- **Response envelopes**: `DataOutput<T>` `{messages, errors, timestamp, success, data}`;
  `PaginatedOutput<T>` adds `pageNumber, pageSize, totalItems, totalPages, nextPageToken,
  hasNextPage`; filters answer `ProcessOutput` `{messages, errors, timestamp, success}`
  (API/docs/openapi/heimdall.json `components.schemas`).

### 3.2 External integrations

| Integration | What | Config | Source |
| --- | --- | --- | --- |
| **Hermes** ("the internal email service, which holds the Mailgun credentials and Heimdall's sender") | Verification, password reset, 2FA email codes, invitations, waiting-list and customer billing emails | `HERMES_BASE_URL`, `HERMES_API_KEY`; unset → tokens logged, with a start-up warning; Production refuses to start without them. `MAILGUN_*` is no longer read | API/README.md "Email delivery", "Platform"; API/CHANGELOG.md 5.0.0 |
| **Moneta** (the owner's billing system, which charges cards through the owner's Stripe account) | Checkout, plan change, customer area, signed webhook events | `HEIMDALL_BILLING_PROVIDER=moneta`, `HEIMDALL_MONETA_*`; through the `ArturRios.Billing` port and `ArturRios.Billing.Moneta` | API/README.md "Payments"; API-req Operations & Infrastructure §0.3; FR-BI-19 |
| **Google Identity** | ID-token verification (`Google.Apis.Auth`): signature, issuer, audience, expiry (NFR-13); a token is accepted once (FR-GO-21) | `HEIMDALL_GOOGLE_CLIENT_IDS`; unset → every Google token refused 401 | API/README.md "Google Sign-In"; API-req SRD §6 |
| **Prometheus** (OpenTelemetry exporter) | `/metrics` on port 9464 only, with `GET /internal/health` beside it | `HEIMDALL_METRICS_PORT` | API/README.md "Metrics"; API-req Operations & Infrastructure §3 |
| **MEGA** | Daily encrypted off-server DB backups, 35 days | (hosting, not app config) | API-req Operations & Infrastructure §0.1 |
| **yggdrasil** (Jenkins, Traefik, console) | Runs the checks and deploys development, homologation and production on one server | `yggdrasil.yml`; `/etc/yggdrasil/<environment>/heimdall-api.env` | API/yggdrasil.yml; API/CONTRIBUTING.md "Where this is deployed from" |

Sub-processor list: Mailgun (Sinch, US), Hosting provider (Brazil), MEGA (API-req Data Processing
Agreement §7). Google is a source, not a recipient; Moneta and Stripe are not sub-processors (same
section). Data is stored in **Brazil** (same section).

### 3.3 UI architecture (UI/CONTRIBUTING.md "Project structure"; UI-req Technology Stack §2–4)

| Path | Responsibility |
| --- | --- |
| `lib/app/` | App root, router + guard, themes (`app_version.dart`, `heimdall_app.dart`, `router.dart`, `route_access.dart`, `startup_guard.dart`, `theme.dart` …) |
| `lib/core/` | Config, HTTP + interceptors (`network/auth_interceptor.dart`, `dio_client.dart`, `envelope.dart`), result model, token storage, scope source |
| `lib/features/<feature>/{data,domain,presentation}/` | 21 feature directories: `about, applications, audit_log, auth, customer_accounts, data_rights, erasure_requests, google_users, health, home, legal, permissions, persons, plans, privacy, profile, registration, scope_invitations, scopes, waiting_list, welcome` (directory listing) |
| `lib/shared/` | Widgets with no feature knowledge — the adaptive shell, breakpoints, forms, paging |
| `packages/heimdall_api_client/` | **Generated** API client, never hand-edited |
| `api/heimdall.json` | Vendored snapshot of the API's OpenAPI specification |
| `tool/` | `refresh_openapi.dart`, `generate_api_client.dart`, `refresh_privacy_notice.dart`, `build_static_pages.dart`, `test_bundles.dart` |
| `assets/privacy/`, `assets/legal/` | Verbatim copy of the API's Privacy Notice, shown at `/privacy`; the terms of service and refund policy |

- **State/DI**: `flutter_riverpod` ^3.5.0; Riverpod's automatic retry is switched off app-wide
  (`UI/lib/main.dart`; UI/CHANGELOG.md 1.1.0).
- **Routing**: `go_router` ^18.1.4, one guard for every route by session and role (UI-07); web
  routes on the path, not the hash (`usePathUrlStrategy()` in `UI/lib/main.dart`).
- **HTTP**: one `dio` ^5.11.1 instance shared by every generated client, carrying the bearer-token
  interceptor; `retrofit` runtime (UI-req Technology Stack §3).
- **Generated client**: `swagger_parser` ^2.3.0 + `build_runner` + `json_serializable` +
  `retrofit_generator` from `api/heimdall.json`, written to `packages/heimdall_api_client/lib`
  (`UI/swagger_parser.yaml`); 19 clients, one per API tag (`AboutClient`, `ApplicationClient`,
  `ApplicationCredentialClient`, `ApplicationTokenClient`, `AuditClient`, `AuthClient`,
  `BillingWebhookClient`, `CustomerAccountClient`, `GoogleUserClient`, `HealthCheckClient`,
  `PersonClient`, `PlanClient`, `RegistrationInvitationClient`, `ScopeClient`,
  `ScopeInvitationClient`, `ScopePermissionClient`, `SigningKeysClient`, `SystemClient`,
  `WaitingListClient`); entry point `package:heimdall_api_client/api.dart` (UI-req Technology Stack
  §4.1). Presentation never imports the generated package; only `data/` does (UI/CONTRIBUTING.md).
- **Storage**: `flutter_secure_storage` ^11.2.0 for the token; on the web the token is kept in the
  tab's session storage; `shared_preferences` only for theme mode; the challenge token is never
  stored (UI-req SRD NFR-04; Ops & Infra §9; `UI/lib/core/storage/token_store.dart`).
- **Layout**: Material 3 from `material_ui`; breakpoints compact `< 600`, medium `600 – 1024`,
  expanded `> 1024`; bottom bar / rail / extended rail (UI-req SRD FR-UX-01, NFR-01; Technology Stack §2).
- **Static pages**: `tool/build_static_pages.dart` writes `/` (home), `/pricing`, `/legal`, `/terms`,
  `/privacy` and `/refunds` as HTML at build time; the plans' prices come from the API alone
  (UI/README.md "Container image (web)"; UI/CONTRIBUTING.md "Public home, pricing and legal pages").

### 3.4 How the UI talks to the API

- Base URL is compiled in at build time via `--dart-define` (`HEIMDALL_API_BASE_URL`, default
  `http://localhost:8080`). A release build of the Windows, Linux or Android app refuses to start
  unless it is `https://`, or `http://` to `localhost` or `127.0.0.1` (UI-req Ops & Infra §2).
- On the server the UI calls the API **under its own origin**: Traefik routes `/api/` on the UI host
  (`heimdall[-dev|-hml].example.com`) to that environment's API → no CORS entry needed. Locally the
  UI is on `http://localhost:8081`, the API on `http://localhost:8080`, and the local API lists
  `http://localhost:8081` in `HEIMDALL_CORS_ALLOWED_ORIGINS` (UI-req Ops & Infra §2.2).
- Bearer token on every authenticated request; a `401` clears the session and routes to sign-in,
  except a `401` refusing a password or code typed into that request (UI-req SRD FR-AU-07, FR-AU-08).
- **Target scope**: on the web the calling application names the scope's `PublicId` as the `scope`
  query parameter, on any route (`…/login?scope=<scope-public-id>`). At start-up the UI checks it is
  a GUID, copies it into session storage under `heimdall.scopeId` and removes it from the address. A
  caller on the UI's own origin may still write `sessionStorage.setItem('heimdall.scopeId', …)`, but
  "the calling application must not be hosted on the UI's origin". `HEIMDALL_SCOPE_ID` is the
  fallback (desktop/Android, or a build opened directly) (UI-req Ops & Infra §2.1; UI/README.md "The
  target scope").
- Password login sends the scope too: `LoginCommand(email: email, password: password, scopeId: scopeId)`
  (`UI/lib/features/auth/data/auth_repository_impl.dart`; UI-req SRD FR-AU-01).
- Billing needs no build setting: the client learns whether billing is on from the API's answers
  (plans without prices, `503` to **Subscribe**) and opens the addresses the API answers (UI-req Ops
  & Infra §2).
- Errors are shown "as returned" from the envelope's `errors` array (UI-req SRD FR-UX-05).

### 3.5 How other systems (e.g. Fortuna) consume Heimdall — only what the sources say

- Client systems "authenticate users, query persons" (API-req Vision §5 C4 context).
- **Token verification by published key**: consumers verify Heimdall's ES256 tokens against
  `GET /.well-known/jwks.json` (anonymous, `Cache-Control: public, max-age=300`) — inside yggdrasil
  at `http://heimdall-api.<environment>:8080/.well-known/jwks.json`, otherwise
  `https://<PUBLIC_HOST>/.well-known/jwks.json` — and refetch at most once a minute on an unknown
  `kid`. No service holds a signing key. The shared secret (`HEIMDALL_AUTH_TOKEN_SECRET`) was removed
  in 4.0.0, and HS256 tokens are refused (API/CHANGELOG.md 3.0.0, 4.0.0; API-req Threat Model
  Document §3, TB-5). Issuer and audience default to `heimdall` in `docker-compose.yml`
  (`HEIMDALL_AUTH_TOKEN_ISSUER`/`_AUDIENCE: ${…:-heimdall}`).
- **Scope permissions in the JWT**: flagged permission names travel in the `scopePermissions` claim
  (FR-AU-08; `…/Security/IdentityUserMapper.cs`).
- **Application tokens**: an application exchanges a credential (`hds_…` secret, shown once) at
  `POST /api/applications/token` for a token of 10 minutes by default; a consumer checks one live at
  `GET /api/applications/self` (FR-AP-10…16; API/CHANGELOG.md 1.5.0). An application allowed to may
  send, list and revoke its own scope's registration invitations with that token, and may ask for
  `"delivery": "caller"` to receive the codes and mail them itself (FR-AP-18, FR-RI-27, FR-RI-28).
- **Trusted caller key**: a client system may name its users' addresses to the anonymous-auth rate
  limiter: a request with one of `HEIMDALL_TRUSTED_CALLER_KEYS` (≥32 characters each) in
  `X-Heimdall-Caller-Key` is counted under the address in `X-Heimdall-Client-Address`
  (API/README.md "Configure"). IPv6 addresses are counted by `/56` (API/CHANGELOG.md 1.6.0).
- **Per-scope email links and sender** (FR-SR-10, FR-SR-16): `PUT /api/scopes/{id}/email-links` sets
  the verification, password-reset and registration-invitation link bases, and — System Admin only —
  `senderAddress` and `senderName` (API-req SRD §3.8a; API/README.md "Email delivery").
- **Scope handoff to the UI**: the `?scope=<scope-public-id>` query parameter (§3.4).
- Login for a `User` must name the scope; a ScopeAdmin or SystemAdmin logs in with email and
  password only (FR-AU-01, FR-AU-02; UC-11).
- A client system on the same host calls `http://heimdall-api.<environment>:8080/` (API/CHANGELOG.md
  4.0.0).

### 3.6 Diagram material

**(a) Component graph** — nodes: Client systems (e.g. Fortuna API) / Heimdall UI (web, Windows,
Linux, Android) → Heimdall API (WebApi → Command/Query → Shared/Domain → Data) → PostgreSQL;
API → Hermes (→ Mailgun); API ↔ Moneta (→ Stripe), with Moneta's webhook calling the API; UI → Google
Identity (obtain ID token); API verifies the Google ID token; consumers fetch the API's JWKS;
Prometheus scrapes API:9464; MEGA holds backups. Basis: API-req Vision §5 C4; API/README.md; API-req
Threat Model Document §3 (trust boundaries TB-1…TB-6); API-req Operations & Infrastructure §0.

**(b) Deployment/environments** (API/README.md "Deploy with Docker"; UI-req Ops & Infra §2.2):

| Env | Where | Deployed by | API `ASPNETCORE_ENVIRONMENT` | API host | UI host | DB |
| --- | --- | --- | --- | --- | --- | --- |
| `local` | Developer's Windows machine, Docker Desktop | By hand | `Development` | `http://localhost:8080` | `http://localhost:8081` | `heimdall_local` (PostgreSQL on Windows) |
| `development` | The server, on demand | Jenkins on push to `develop` | `Development` | `heimdall-api-dev.example.com` + `/api/` under `heimdall-dev.example.com` | `https://heimdall-dev.example.com` | `heimdall_development` |
| `homologation` | The server, on demand | Jenkins on push of `release/x.y.z` | `Staging` | `heimdall-api-hml.example.com` + `/api/` under `heimdall-hml.example.com` | `https://heimdall-hml.example.com` | `heimdall_homologation` |
| `production` | The server, always on | Jenkins on green `release/x.y.z → main` PR (then merges + tags) | `Production` | `heimdall-api.example.com` + `/api/` under `heimdall.example.com` | `https://heimdall.example.com` | `heimdall` |

`example.com` stands for the real domain (both READMEs). The three deployed environments share one
Ubuntu server ("the VPS" in the sources) and a PostgreSQL instance installed on the host; Traefik in
front with a wildcard certificate; Compose project `heimdall-api-<environment>`; Prometheus reaches
the container as `heimdall-api.<environment>:9464` (API/README.md "Deploy with Docker", "Metrics").
Each environment has its own database, login, signing key and master user (same).

**(c) Login + 2FA sequence summary** (API-req Use Case Specification Document UC-11, UC-38; API-req
SRD §3.4, §3.10):
1. Client `POST /api/auth/login {email, password, scopeId?}` (anonymous, rate-limited 10/min per
   client address).
2. Validate (400 on shape, AF-11f) → look up the person (User by email within the scope; admins by
   email system-wide) → verify the password against a hash, also for an address that belongs to
   nobody (FR-AU-10) → eligibility. Unknown email, wrong password, deleted person, deleted scope,
   ScopeAdmin with no live scope, lockout → the same `401` (AF-11a…e, AF-11h, FR-AU-09).
3. If active 2FA (AF-11g): `200` with a challenge token and the available methods; if the email
   method is enabled, a fresh email code is sent (FR-2F-08).
4. Else: issue the JWT (fold flagged scope permissions) → `200 {token, expiresAt, emailVerified}`.
5. Challenge: `POST /api/auth/2fa/verify` with `challengeToken` in the body + app code / email code /
   recovery code → full token. `POST /api/auth/2fa/challenge/resend` re-mails the email code (UC-46).
6. Restricted identity: `200` with `processingRestricted: true` + subject-rights-only token (AF-11i).
7. A `User` whose scope is billed to a `Suspended` account: `402 Payment Required` — "This app isn't
   available right now." (AF-11j).
UI side: UI-01 → AF-01c moves the session to `challenged` → `/login/two-factor` (UI-02) (UI-req Use
Case doc UI-01, UI-02).

**(d) Role-based UI**: see the authorization matrix in §5.3 (UI-req SRD §4).

---

## 4. Install / run

### 4.1 API prerequisites (API/README.md "Prerequisites"; API/CONTRIBUTING.md)

- **.NET 10 SDK** (`global.json`: `10.0.405`, `rollForward: latestFeature`); **PostgreSQL**;
  **Python 3** (the migration menu and helper scripts); **Docker** (Compose deploy; functional tests
  via Testcontainers).
- Pinned EF Core CLI: `dotnet tool restore` (`.config/dotnet-tools.json`: `dotnet-ef` `10.0.16`).
- Clone: `https://git.techcraftsmen.net/artur-rios/heimdall-api` (API/CONTRIBUTING.md). The
  repository has no submodule and no documentation site of its own: the site is this repository
  (API/CONTRIBUTING.md "Documentation").

### 4.2 API configuration (names only)

Template: `src/Presentation/ArturRios.Heimdall.WebApi/Environments/.env`, "a tracked template listing
every variable the API reads" (56 variables) → copy to `.env.local`
(`cp src/Presentation/ArturRios.Heimdall.WebApi/Environments/.env src/Presentation/ArturRios.Heimdall.WebApi/Environments/.env.local`)
(API/README.md "Configure"). Since API 7.0.0 an environment variable wins over the `.env` file
(API/CHANGELOG.md 7.0.0).

- **Required**: `HEIMDALL_DATA_CONNECTIONSTRING`, `HEIMDALL_DATA_DATABASETYPE` (`PostgreSql`),
  `HEIMDALL_AUTH_SIGNING_KEY` (ES256 private key: base64 of a P-256 PKCS#8 PEM, NFR-31),
  `HEIMDALL_APPLICATION_TOKEN_AUDIENCE` (must differ from the person audience),
  `HEIMDALL_MASTER_USER_NAME` / `_EMAIL` / `_PASSWORD`.
- **Auth/tokens**: `HEIMDALL_AUTH_TOKEN_ISSUER` / `_AUDIENCE`, `HEIMDALL_AUTH_TOKEN_EXPIRATION_IN_SECONDS`
  (3600), `HEIMDALL_AUTH_SIGNING_KEY_PREVIOUS` (rotation), `HEIMDALL_APPLICATION_TOKEN_EXPIRATION_IN_SECONDS`
  (600), `HEIMDALL_AUTH_MAX_CONCURRENT_PASSWORD_HASHES` (4), `HEIMDALL_INSECURE_TEST_PASSWORD_HASHING`
  (tests only; refused in Production and Staging),
  `HEIMDALL_EMAIL_VERIFICATION_TOKEN_EXPIRATION_IN_SECONDS` (86400),
  `HEIMDALL_PASSWORD_RESET_TOKEN_EXPIRATION_IN_SECONDS` (3600),
  `HEIMDALL_ADMIN_EMAIL_COOLDOWN_IN_SECONDS` (300), `HEIMDALL_SCOPE_INVITATION_LIFETIME_IN_SECONDS`
  (604800), `HEIMDALL_REGISTRATION_MAX_PENDING_PER_SCOPE` (1000).
- **Network**: `HEIMDALL_CORS_ALLOWED_ORIGINS`, `HEIMDALL_TRUSTED_PROXIES`, `HEIMDALL_CLOUDFLARE_PROXIED`,
  `HEIMDALL_TRUSTED_CALLER_KEYS`, `HEIMDALL_METRICS_PORT` (9464; 0 = off),
  `HEIMDALL_ALLOW_SENSITIVE_DIAGNOSTICS` (NFR-28).
- **Email and links**: `HERMES_BASE_URL`, `HERMES_API_KEY`, `HEIMDALL_EMAIL_VERIFICATION_URL`,
  `HEIMDALL_PASSWORD_RESET_URL`, `HEIMDALL_REGISTRATION_INVITATION_URL`,
  `HEIMDALL_ADMIN_INVITATION_URL`, `HEIMDALL_CUSTOMER_INVITATION_URL`, `HEIMDALL_WAITING_LIST_URL`
  (blank: the waiting list is closed and a join answers `503`).
- **Google**: `HEIMDALL_GOOGLE_CLIENT_IDS`.
- **Payments**: `HEIMDALL_BILLING_PROVIDER` (empty or `moneta`; any other value stops start-up),
  `HEIMDALL_BILLING_GRACE_DAYS` (14), `HEIMDALL_BILLING_DELETION_DAYS` (90),
  `HEIMDALL_MONETA_BASE_URL`, `_API_KEY`, `_WEBHOOK_SECRET`, `_PRICE_IDS`
  (`code:monthlyPriceId:yearlyPriceId` for `starter`, `growth`, `scale`), `_SUCCESS_URL`,
  `_CANCEL_URL`, `_RETURN_URL` (API/README.md "Payments").
- **Data/TLS**: `HEIMDALL_DATA_REQUIRE_TLS`.
- **Retention** (defaults from `API/src/Application/ArturRios.Heimdall.Shared/Retention/DataRetentionOptions.cs`):
  `HEIMDALL_RETENTION_TOKEN_GRACE_DAYS` (7), `_PURGE_INTERVAL_MINUTES` (60), `_PURGE_BATCH_SIZE` (500),
  `_MAX_BATCHES_PER_TICK` (20), `_PURGE_ENABLED` (true), `_ERASURE_DEADLINE_DAYS` (30),
  `_DELETION_WINDOW_DAYS` (90), `_ANONYMISATION_ENABLED` (true), `_AUDIT_ACTOR_DAYS` (548),
  `_AUDIT_PSEUDONYMISATION_ENABLED` (true), `_LOG_DAYS` (365) — all prefixed `HEIMDALL_RETENTION_`.
- **Monitoring** (same file): `HEIMDALL_MONITORING_ENABLED` (true), `_WINDOW_MINUTES` (15),
  `_REFUSAL_THRESHOLD` (20), `_LOCKOUT_THRESHOLD` (10); `HEIMDALL_LOG_DIRECTORY` (`logs`).
- **Container-only (Compose)**: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`,
  `DB_SEARCH_PATH` (`public`), `DB_CONNECTION_EXTRA`, `API_PORT` (8080), `API_IMAGE`, `API_IMAGE_TAG`,
  `HEIMDALL_RUN_MIGRATIONS` (true), `HEIMDALL_MIGRATIONS_CONNECTIONSTRING`, `COMPOSE_PROJECT_NAME`,
  `PUBLIC_HOST`, `UI_HOST` (`API/docker-compose.yml`; `API/docker/local.env.example`,
  `API/docker/production.env.example`).
- **Signal collector script** (`API/scripts/security_signals.py`): `HEIMDALL_SIGNAL_ALERT_TO`,
  `HEIMDALL_SIGNAL_STATE_FILE`, `HERMES_BASE_URL`, `HEIMDALL_SIGNAL_HERMES_API_KEY` (its own key,
  never the API's `HERMES_API_KEY`).

Defaults in brackets are from API/README.md "Configure" unless a file is named.

### 4.3 API commands

| Task | Command | Source |
| --- | --- | --- |
| Migrations (list/create/apply) | `python scripts/migrations.py` | API/README.md "Migrations" |
| Run from source | `dotnet run --project src/Presentation/ArturRios.Heimdall.WebApi` → `http://localhost:5177` (http profile), `https://localhost:7235` (https) | API/README.md "Run" |
| Swagger UI | `http://localhost:5177/swagger` | same |
| Build | `dotnet build src/ArturRios.Heimdall.sln` | API/CONTRIBUTING.md "Build" |
| Format | `dotnet format src/ArturRios.Heimdall.sln --verify-no-changes --exclude-diagnostics CS8618` | API/CONTRIBUTING.md "Format" |
| Tests | `dotnet test src/ArturRios.Heimdall.sln` (`--filter "Category=Unit"` / `"Category=Functional"`); CI runs `ci/test.sh`, which splits the WebApi tests into three processes | API/CONTRIBUTING.md "Test"; `API/ci/test.sh` |
| Coverage | `python scripts/coverage.py` (floor 90% merged line coverage) | same; API-req Testing Specification Document §2.1 |
| OpenAPI regen | `python scripts/openapi.py` (`--check` in CI) | API/CONTRIBUTING.md "OpenAPI document" |
| Local Docker | `cp docker/local.env.example docker/local.env` then `docker compose --env-file docker/local.env up -d --build` → `http://localhost:8080` | API/README.md "Deploy with Docker" |
| Server environment on/off | `scripts/ygg.sh env start <environment>` / `env stop <environment>` (on the server) | same |
| Bruno collection | `npx @usebruno/cli run Auth --env Local` | API/api-client/README.md |

Container: multi-stage (`mcr.microsoft.com/dotnet/sdk:10.0.405` → `mcr.microsoft.com/dotnet/aspnet:10.0.16`,
both pinned by digest), non-root `$APP_UID`, `ASPNETCORE_HTTP_PORTS=8080;9464`, `EXPOSE 8080 9464`,
entrypoint `/usr/local/bin/entrypoint.sh` applies the EF migrations bundle then starts the API;
Compose healthcheck `curl --fail --silent http://localhost:8080/healthcheck` (interval 15s, timeout
5s, retries 5, start period 30s); named volume `logs:/app/logs` (`API/Dockerfile`;
`API/docker-compose.yml`).
The master user is seeded at start-up and is the only account on a fresh database; first four calls
on an empty DB: Login → Create an administrator → Create a scope → Create a User in a scope
(API/api-client/README.md).

### 4.4 UI prerequisites and config (UI/README.md "Prerequisites", "Configure"; UI-req Ops & Infra §2, §3)

- **Flutter 3.47.7** or newer, stable (Dart 3.13.5+); the container image and CI pin Flutter
  **3.50.1** (`UI/Dockerfile`; `UI/ci/flutter-env.sh`; UI-req Technology Stack §2).
- Web: Chromium browser. Windows: Visual Studio / Build Tools, "Desktop development with C++" **and
  C++ ATL**. Linux: `clang`, `cmake`, `ninja-build`, `pkg-config`, `libgtk-3-dev`, `liblzma-dev`,
  `libstdc++-12-dev`, `libsecret-1-dev`. Android: SDK + `cmdline-tools`, API 37 platform
  (`platforms;android-37.0`), licences, JDK 17; `compileSdk = 37`.
- `git clone https://git.techcraftsmen.net/artur-rios/heimdall-ui.git`; `flutter pub get`.
- Build-time keys: `HEIMDALL_API_BASE_URL` (default `http://localhost:8080`),
  `HEIMDALL_GOOGLE_CLIENT_ID` (unset hides the Google control), `HEIMDALL_SCOPE_ID`. Local file:
  copy `config/local.json.example` to `config/local.json` (git-ignored), used with
  `--dart-define-from-file=config/local.json`.
- **Values are public**: compiled into the JS bundle — never pass a secret (UI/README.md warning).

### 4.5 UI run / build per target (UI/README.md "Run", "Build")

| Target | Run | Build | Artifact |
| --- | --- | --- | --- |
| Web | `flutter run -d chrome --web-port 8081 --dart-define-from-file=config/local.json` | `flutter build web --release --dart-define=HEIMDALL_API_BASE_URL=https://heimdall.example.com` | `build/web` (host must fall back to `index.html`) |
| Windows | `flutter run -d windows --dart-define-from-file=config/local.json` | `flutter build windows --release --dart-define=…` | `build/windows/x64/runner/Release` |
| Linux | `flutter run -d linux --dart-define-from-file=config/local.json` | `flutter build linux --release --dart-define=…` | `build/linux/x64/release/bundle` |
| Android | `flutter run -d android --dart-define-from-file=config/local.json` | `flutter build apk --release --dart-define=…` | `build/app/outputs/flutter-apk` |

Android release signing: `HEIMDALL_UI_KEYSTORE_PATH`, `HEIMDALL_UI_KEYSTORE_PASSWORD`,
`HEIMDALL_UI_KEY_ALIAS`, `HEIMDALL_UI_KEY_PASSWORD`, or `android/key.properties`; with none set the
release build signs with the debug key and warns (UI/README.md "Build").

UI web container (`UI/Dockerfile`; README "Container image (web)"): build stage `debian:13.8-slim`
with Flutter `3.50.1` (+ `FLUTTER_SHA256`), serve stage `nginxinc/nginx-unprivileged:1.31.7-alpine`
(both pinned by digest), non-root, port **8080**, deep-link fallback, `/healthz` probe, config
`docker/nginx.conf`, an enforced Content-Security-Policy. Build args `HEIMDALL_API_BASE_URL`
(required), `HEIMDALL_GOOGLE_CLIENT_ID`, `HEIMDALL_SCOPE_ID`, `FLUTTER_VERSION`/`FLUTTER_SHA256`.
Example: `docker build -t heimdall-ui:web --build-arg …` then `docker run --rm -p 8080:8080
heimdall-ui:web`. One image per environment (values baked in).

UI tests/gate: `dart format --set-exit-if-changed . && flutter analyze && flutter test`; CI runs
`flutter test --coverage`, with no coverage threshold; "There is no `integration_test/` directory"
(UI/CONTRIBUTING.md "Test").
Client regen: `dart run tool/refresh_openapi.dart ../heimdall-api/docs/openapi/heimdall.json` then
`dart run tool/generate_api_client.dart` (UI/CONTRIBUTING.md "Generated API client").

### 4.6 Where release artifacts come from (exact)

**API**
- Checks run in Jenkins, declared in `API/yggdrasil.yml`: `test` (`ci/test.sh` in the
  `mcr.microsoft.com/dotnet/sdk:10.0.405` image: script tests, restore, vulnerability check, format,
  build, `openapi.py --check`, pending-model-changes check, every test, coverage report; archives
  `docs/coverage-report/**` and the `.trx` files) and `docker` (`ci/docker.sh`: the image still
  builds). The `branch-policy` check is required on `develop` and `main` (API/CONTRIBUTING.md
  "Branching model"). The repository has no `Jenkinsfile` and no `.github/` directory (tree listing).
- Release flow: push to `develop` → development; push of `release/x.y.z` → homologation; green pull
  request `release/x.y.z → main` → production, then Jenkins merges and tags `vx.y.z`
  (API/CONTRIBUTING.md "Releasing"). Tags `v1.0.0` … `v9.0.0` exist in the clone, 28 in all, one per
  `CHANGELOG.md` release heading. `CHANGELOG.md` is the curated record; the release notes are
  "generated from the pull requests merged since the previous tag" (same). Whether each release
  carries files or notes on Forgejo or GitHub: not re-checked on 2026-12-30.
- Container image: built by Jenkins on the server (yggdrasil); a release branch is deployed as the
  image tag `<version>-<short commit>` (API/CONTRIBUTING.md "Versioning"). Compose image name default
  `${API_IMAGE:-heimdall-api}:${API_IMAGE_TAG:-latest}`. No file in the repository pushes an image to
  a registry.
- On each push to `main` the `sync` section of `API/yggdrasil.yml` copies `docs/requirements`,
  `docs/openapi/heimdall.json` and the `test` check's coverage report into heimdall-docs (§9.1).

**UI**
- Checks in Jenkins, declared in `UI/yggdrasil.yml`: `analyze-and-test` (archives
  `coverage/lcov.info`), `api-client-drift`, `build-web`, plus the `branch-policy` check
  (`ci/branch-policy.sh`, which also refuses a `release/x.y.z → main` pull request whose
  `pubspec.yaml` does not say `x.y.z`) (UI-req Ops & Infra §8; UI/CONTRIBUTING.md "Versioning").
  "Jenkins does not read a `Jenkinsfile` from the repository" (UI-req Ops & Infra §8).
- Release files, built when a release pull request is merged (`release:` in `UI/yggdrasil.yml`;
  `UI/ci/release-build.sh`): `heimdall-ui-web-<version>.zip`, `heimdall-ui-linux-x64-<version>.tar.gz`,
  `heimdall-ui-android-<version>.apk` from Jenkins (`-debug-signed` in the name when no keystore is
  bound), and the Windows build (`heimdall-ui-windows/*.zip`) from the `Release Windows` workflow
  (`.github/workflows/release-windows.yml`, `workflow_dispatch` with a `tag`, `windows-latest`) "on
  the GitHub copy" (UI/README.md "Build"; UI/CONTRIBUTING.md "Releasing"). That workflow is the only
  one in the repository. Whether a given release carries those files: not re-checked on 2026-12-30.
- Web container image built and deployed by Jenkins per environment, tagged `<environment>-<version>`
  (UI/README.md warning; UI-req Ops & Infra §2.2); CONTRIBUTING says a release branch is deployed as
  image tag `1.4.0-<short commit>` (see §10).
- Tags `v1.0.0` … `v5.0.0` exist in the clone, 31 in all, one per `CHANGELOG.md` release heading.
- On each push to `main` the `sync` section of `UI/yggdrasil.yml` copies `docs/requirements` into
  heimdall-docs (§9.1).

---

## 5. Usage — UI use cases and screens

Source: UI-req Use Case Specification Document §1.4 (inventory, traces), headings `### UI-nn`
(actors), UI/README.md "Use case status". The document specifies **UI-01 … UI-51**: 51 ids, 50 live
(UI-49 "Checkout" is withdrawn).

### 5.1 By group (actor → one-liner; API UC traced)

Groups are the README tracker's; UI-47…UI-51 are not in that tracker (see §10) and are grouped here
by subject.

**Authentication & Session**
- UI-01 Login — Anonymous; email + password, with the configured scope, via `POST /api/auth/login`; branches to 2FA (UC-11).
- UI-02 Complete two-factor challenge at login — Anonymous holding a challenge; code or recovery code; resend of the email code (UC-38, UC-46).
- UI-03 Request password recovery — Anonymous (UC-12).
- UI-04 Reset password — Anonymous; token from the emailed link (UC-13).
- UI-05 Verify email and resend verification (UC-14, UC-15).
- UI-06 Sign in and sign out with Google — when a client id is configured (UC-25, UC-26).
- UI-07 Guard routes by session and role — All (—).
- UI-30 Use a restricted session — Restricted subject (any role or Google User) (UC-11 AF-11i, UC-25 AF-25e, UC-38, UC-41, UC-42, UC-45).

**Profile & Security** (System Admin, Scope Admin, User)
- UI-08 View and edit own profile (UC-07, UC-08, UC-27).
- UI-09 Manage two-factor authentication (UC-36, UC-37, UC-39, UC-40).
- UI-33 Restrict processing of my account — anyone signed in with a full session (UC-44, UC-45).

**Scope Management**
- UI-10 Browse and search scopes — System Admin, Scope Admin (UC-02).
- UI-11 Create a scope — System Admin; a customer creates scopes billed to their account, with no owners section (UC-01; UI-req SRD FR-SC-03, FR-CA-04).
- UI-12 View and update a scope (UC-02, UC-03); a System Admin can move a frozen scope to another account (FR-CA-08).
- UI-13 Delete a scope, logically and permanently (UC-04, UC-05).
- UI-14 Manage scope owners — add existing ("Invitation sent" when the API invited them), create a co-owner, promote a User, remove (UC-21, UC-22, UC-23, UC-58).
- UI-15 Toggle Google Sign-In for a scope (UC-24).
- UI-31 Configure a scope's sign-in and sign-up — System Admin, Scope Admin (UC-24, UC-47).
- UI-35 Manage a scope's pending registrations — System Admin, or a Scope Admin who owns the scope (UC-49, UC-50).
- UI-39 Answer scope owner invitations — Scope Admin, System Admin (UC-59, UC-60, UC-61).

**Person Management** (System Admin, Scope Admin)
- UI-16 Browse and search persons in a scope (UC-07).
- UI-17 Create a person (UC-06).
- UI-18 View and update a person (UC-07, UC-08).
- UI-19 Delete a person, logically and permanently (UC-09, UC-10); the client first shows the API's deletion impact (FR-CA-07).
- UI-36 Send account emails to a person — System Admin for anyone; a Scope Admin for a User of a scope they own (UC-51, UC-52).
- UI-38 List System Admins — System Admin (UC-07).

**Application Management** (System Admin, Scope Admin)
- UI-20 Browse applications in a scope (UC-17); UI-21 Create (UC-16); UI-22 View and update (UC-17, UC-18); UI-23 Delete, logically and permanently (UC-19, UC-20).
- UI-37 Manage an application's credentials — System Admin; a Scope Admin who owns the application and still owns its scope (UC-53, UC-54, UC-55).
- UI-51 Let an application send registration invitations — System Admin; a Scope Admin who owns the application's scope (UC-83).

**Scope Permission Management** (System Admin, Scope Admin)
- UI-24 Browse (UC-32); UI-25 Create (UC-31); UI-26 View and update, incl. the JWT-claim flag (UC-32, UC-33); UI-27 Delete, logically and permanently (UC-34, UC-35).

**Google Users** (System Admin, Scope Admin)
- UI-28 Browse and view Google users (read-only detail, initials avatar fallback) (UC-27).
- UI-29 Delete a Google user, logically and permanently (UC-28, UC-29).

**Data Subject Erasure**
- UI-32 Review outstanding erasure requests — System Admin only; also re-applies erasures after a restore (UC-43; UI-req SRD FR-DA-01, FR-DA-02).

**Audit**
- UI-34 Review the audit trail — System Admin only (UC-48).

**Registration & Invitations**
- UI-40 About — everyone, signed out too; shows the interface's and the API's version (`GET /api/about`).
- UI-41 Registration settings — a scope's mode; Heimdall's own mode from **System settings** (UC-62, UC-63, UC-24).
- UI-42 Registration invitations — send (1 to 50 addresses), list, revoke (UC-64, UC-65, UC-66).
- UI-43 Sign up to a scope by invitation — Anonymous, `/sign-up` (UC-67, UC-68, UC-25).
- UI-44 Sign up to Heimdall by invitation — Anonymous, `/admin-sign-up` (UC-67, UC-69).

**Public page & Waiting list**
- UI-45 Public page and waiting list — Anonymous (UC-70, UC-71).
- UI-46 Waiting list — System Admin: list, remove, invite a selection (UC-72, UC-73, UC-64 customer kind).

**Customers & Billing** (UI-req Use Case doc §1.4; UI-req SRD FR-CA-01…19)
- UI-47 Sign up as a customer — Anonymous, `/customer-sign-up` (UC-67 customer kind, UC-74).
- UI-48 Billing — a Scope Admin holding a customer account: status, plan, usage, **Subscribe** (opens Moneta's hosted checkout), plan change, customer area (UC-75, UC-76, UC-77, UC-78).
- UI-49 Checkout — withdrawn.
- UI-50 Customer accounts — System Admin: list, grant or end a free plan, open an account, forget a pending checkout (UC-80, UC-81, UC-82, UC-84).

**Platform items** (UI-req Use Case doc §1.5): P-01 scaffolding; P-02 generated API client + drift
check; P-03 multi-platform build and release pipelines; P-04 API health and diagnostics screen —
"removed, the yggdrasil console shows it".

**Conventions**: destructive actions need a confirmation naming the record; permanent deletion
requires typing the record's name (email for Google users, FR-GU-05) (UI-req Use Case doc §1.6).

**Additional UI behaviour worth knowing** (UI-req SRD): light, dark and system theme, remembered
between launches (FR-UX-03); collections as cards when compact and a paginated table when expanded
(FR-UX-04); a `429` shows the API's message and "Try again in N seconds." and never ends the session
(FR-UX-09); the version is shown in the footer of every screen, "Heimdall UI v5.0.0"
(UI/CONTRIBUTING.md "Versioning"; `UI/lib/app/app_version.dart`); `/privacy`, `/terms` and
`/refunds` show the bundled privacy notice, terms of service and refund policy (FR-WL-05).

### 5.2 Screens (UI-req SRD §3 "Screen inventory"; matches `UI/lib/app/router.dart`)

`/login` · `/login/two-factor` · `/password-recovery` · `/password-reset` · `/verify-email` ·
`/restricted` · `/` Home · `/profile` · `/profile/security` · `/scopes` · `/scopes/new` ·
`/scopes/:scopeId` · `/scopes/:scopeId/owners` · `/scopes/:scopeId/sign-in-settings` ·
`/scopes/:scopeId/pending-registrations` · `/scopes/:scopeId/invitations` · `/scopes/:scopeId/persons` ·
`…/persons/new` · `…/persons/:personId` · `/scopes/:scopeId/applications` · `…/applications/new` ·
`…/applications/:applicationId` · `/scopes/:scopeId/permissions` · `…/permissions/new` ·
`…/permissions/:permissionId` · `/scopes/:scopeId/google-users` · `…/google-users/:googleUserId` ·
`/system-admins` · `/system-admins/:personId` (`/persons/:personId` redirects) · `/erasure-requests` ·
`/audit-log` · `/system-settings` · `/system-settings/invitations` · `/system-settings/waiting-list` ·
`/system-settings/customer-accounts` · `/billing` · `/sign-up` · `/admin-sign-up` ·
`/customer-sign-up` · `/waiting-list/confirm` · `/waiting-list/leave` · `/terms` · `/refunds` ·
`/privacy` · `/about` · `/not-found`. Static pages of the web image: `/` (home), `/pricing`, `/legal`
(and `/terms`, `/privacy`, `/refunds`); `/welcome` redirects to `/`. The router also has
`/not-available` and a not-ready fallback. There is no `/health` route any more (P-04 removed) and
no `/checkout` route (FR-CA-12).

### 5.3 Role-based UI matrix (UI-req SRD §4, condensed)

| Screen | System Admin | Scope Admin | User | Anonymous |
| --- | --- | --- | --- | --- |
| Sign in, recovery, reset, verification; sign up by invitation | — | — | — | Full |
| Privacy notice; About; public page, waiting-list links, terms, refund policy; Not found | Full | Full | Full | Full |
| Second-factor challenge | Full | Full | Full | Held challenge only |
| Restricted session | Restricted session only | Restricted session only | Restricted session only | Hidden |
| Home; own profile & security | Full | Full | Full | Hidden |
| Scope listing | All scopes | Owned scopes only | Hidden | Hidden |
| Create scope | Full | Customers only | Hidden | Hidden |
| Scope detail; scope owners; sign-in & sign-up settings; pending registrations; registration mode and invitation link; scope invitations | Full | Owned scopes only | Hidden | Hidden |
| Scope update (name, description) | Full | Read-only (but see §10: FR-CA-10) | Hidden | Hidden |
| Logical delete scope; permanent delete scope | Full | Hidden (but see §10: FR-CA-10) | Hidden | Hidden |
| Persons / applications / permissions: list, create, update, logical delete; application credentials | Full | Owned scopes only | Hidden | Hidden |
| Account emails: resend verification, send password reset | Full | Users of owned scopes only | Hidden | Hidden |
| Google users: list, detail, logical delete | Full | Owned scopes only | Hidden | Hidden |
| Any permanent delete (person, application, permission, Google user) | Full | Hidden | Hidden | Hidden |
| System Admins list; erasure requests; audit log; system settings, Heimdall's invitations and the waiting list; customer accounts, move a frozen scope | Full | Hidden | Hidden | Hidden |
| Billing | Hidden | Customers only | Hidden | Hidden |

A restricted session gets only the restricted session screen, the privacy notice, the About screen
and the public pages that need no account (`/terms`, `/refunds`, the waiting-list link pages),
whatever its role (SRD §4 note; FR-AU-22).

---

## 6. API surface summary

### 6.1 Endpoint groups and counts (counted from the committed `API/docs/openapi/heimdall.json`, OpenAPI 3.1.2: **112 operations over 90 paths**, in 19 tags; the UI's vendored `UI/api/heimdall.json` is byte-identical)

| Group (tag, route) | Count | Endpoints |
| --- | --- | --- |
| Auth — `api/auth` (`AuthController`) | 25 | `POST login, password-recovery, register, admin-registration, customer-registration, password-reset, verify-email, resend-verification, google, google/sign-out, 2fa/enable, 2fa/confirm, 2fa/verify, 2fa/challenge/resend, 2fa/disable, 2fa/recovery-codes/regenerate, data-export, erasure-request, processing-restriction, erasure-reconciliation, processing-restriction/lift, invitations/check`; `GET erasure-requests, 2fa, registration-mode` |
| Scope — `api/scopes` | 13 | `POST /`; `GET /`, `GET /{id}`, `GET /{id}/pending-registrations`; `PUT /{id}`, `/{scopeId}/customer-account`, `/{id}/google-signin`, `/{id}/registration-mode`, `/{id}/self-registration`, `/{id}/email-links`; `DELETE /{id}`, `/{id}/hard`, `/{id}/pending-registrations/{registrationId}` |
| Person — `api` | 18 | `POST persons`, `scopes/{scopeId}/persons`, `scopes/{scopeId}/owners`, `scopes/{scopeId}/owners/{personId}`, `scopes/{scopeId}/users/{personId}/promote`, `persons/{id}/verification-email`, `persons/{id}/password-reset`; `PUT persons/{id}`; `DELETE persons/{id}`, `persons/{id}/hard`, `scopes/{scopeId}/owners/{personId}`; `GET persons/{id}`, `persons/me/deletion-impact`, `persons/{id}/deletion-impact`, `scopes/{scopeId}/persons`, `scopes/{scopeId}/owners`, `persons/scope-admins`, `persons/system-admins` |
| ScopeInvitation (scope owner invitations) — `api` | 5 | `GET scopes/{scopeId}/owner-invitations`; `DELETE scopes/{scopeId}/owner-invitations/{invitationId}`; `GET persons/me/scope-invitations`; `POST scope-invitations/{invitationId}/accept`, `/decline` |
| Application — `api/scopes/{scopeId}/applications` | 7 | `POST /`; `GET /`, `GET /{id}`; `PUT /{id}`, `/{id}/registration-invitations`; `DELETE /{id}`, `/{id}/hard` |
| ApplicationCredential — `…/applications/{id}/credentials` | 3 | `POST /`; `GET /`; `DELETE /{credentialId}` |
| ApplicationToken — `api/applications` | 2 | `POST token`; `GET self` |
| ScopePermission — `api/scopes/{scopeId}/permissions` | 6 | CRUD + `/{id}/hard` |
| GoogleUser — `api/scopes/{scopeId}/google-users` | 4 | `GET /`, `GET /{id}`, `DELETE /{id}`, `DELETE /{id}/hard` |
| RegistrationInvitation — `api` | 6 | `POST`, `GET scopes/{id}/registration-invitations`, `DELETE scopes/{id}/registration-invitations/{invitationId}`; the same three under `system/registration-invitations` |
| System — `api/system` | 2 | `GET`, `PUT registration-mode` |
| WaitingList — `api` | 5 | `POST waiting-list`, `waiting-list/confirm`, `waiting-list/leave`; `GET waiting-list`; `DELETE waiting-list/{entryId}` |
| CustomerAccount — `api` | 9 | `GET customer-account`; `POST customer-account/checkout`, `customer-account/portal`; `PUT customer-account/plan`; `GET`, `POST customer-accounts`; `PUT`, `DELETE customer-accounts/{accountId}/complimentary`; `DELETE customer-accounts/{accountId}/pending-checkout` |
| Plan — `api/plans` | 1 | `GET /` (anonymous, FR-BI-13) |
| BillingWebhook — `api/billing` | 1 | `POST {provider}/webhook` |
| Audit — `api/audit-log` | 1 | `GET /` |
| About — `api/about` | 1 | `GET /` (the API's version) |
| SigningKeys — `.well-known` | 1 | `GET jwks.json` |
| HealthCheck — `api/healthcheck` | 2 | `GET /api/healthcheck`, `GET /api/healthcheck/ready` (root `/healthcheck`, `/healthcheck/ready` aliases are rewritten to them and are not in OpenAPI) |
| **Total** | **112** | |

The controllers (20 files under `API/src/Presentation/ArturRios.Heimdall.WebApi/Controllers/`) carry
115 `[Http*]` attributes: the three scope routes of `RegistrationInvitationController` each have two
actions, one for a person token and one for an application token (`[BearerTokenKind]`), which the
OpenAPI document counts once. `GET /metrics` and `GET /internal/health` are served on the metrics
port only and are not in the document (`…/WebApi/Registration/EdgePipeline.cs`).
`GET /api/healthcheck/detailed` was removed in 6.0.0 (API/CHANGELOG.md 6.0.0).

Who may call each endpoint: API-req SRD §5 (5.1–5.8) and §7. In-process rate limits
(`…/WebApi/Registration/RateLimitingConfiguration.cs`): policy `AuthAnonymous`, 10 requests a minute
per client address, named by 24 `[EnableRateLimiting]` attributes (18 in `AuthController`, the
application token exchange, one in `PersonController`, the JWKS, three of the waiting list);
`AccountCreation`, 30 a minute, named by 7 (four in `PersonController`, three invitation sends);
`BillingWebhook`, 300 a minute.
`erasure-reconciliation` is the System-Admin step that re-applies erasures after a restore (API-req
Ops & Infra §0.1).

Callers: `api-client/` holds `.http` (JetBrains HTTP Client) and Bruno collections "for every
operation" (API/README.md "Run"; see §10 for the count).

### 6.2 Use case groups (API/README.md "Use case status"; API-req Use Case Specification Document)

The Use Case Specification Document specifies UC-01…UC-29 and UC-31…UC-84 (83 use cases); UC-30 is
specified in API-req Operations & Infrastructure §3.5. **84 use cases** in all.

| Group | Use cases | Count |
| --- | --- | --- |
| Scope Management | UC-01–05, UC-21–23, UC-58–61 | 12 |
| Person Management | UC-06–10 | 5 |
| Authentication & Security | UC-11–15, UC-36–40, UC-46, UC-47, UC-49–52 | 16 |
| Application Management | UC-16–20 | 5 |
| Application Authentication | UC-53–57 | 5 |
| Scope Permission Management | UC-31–35 | 5 |
| Google Sign-In | UC-24–29 | 6 |
| Data Subject Rights | UC-41–45 | 5 |
| Audit Trail | UC-48 | 1 |
| Registration Invitations | UC-62–69 | 8 |
| Waiting List | UC-70–73 | 4 |
| Platform (health check) | UC-30 | 1 |
| Not in the README tracker: Customer Accounts and billing | UC-74–82, UC-84 | 10 |
| Not in the README tracker: an application's permission to send invitations | UC-83 | 1 |

The 72 tracked use cases and the platform items — scaffolding (#31), health check UC-30 (#32),
audit logging NFR-09 (#78), "Real email delivery (through Hermes)" — are all marked ✅ in the README
tracker. Project boards named by the READMEs: https://github.com/users/artur-rios/projects/7 (API);
https://github.com/users/artur-rios/projects/11 (UI). Their live state: not re-checked on 2026-12-30.

### 6.3 Milestones and status

API (README "Milestones" table, as written): MVP ✅ 18/18; Google Sign-In ✅ 6/6; LGPD & GDPR
Compliance 🚧 18/20, with a "Controller actions — all closed" table beside it. See §10. The live
counts of the milestones on the git server: not re-checked on 2026-12-30.

UI (README "Use case status"): UI-01…UI-46 and P-01…P-03 are marked ✅; P-04 is marked removed.
UI-47…UI-51 are not in the tracker (§10). Live milestone counts: not re-checked on 2026-12-30.

---

## 7. Operations

- **Environments**: §3.6(b). Development and homologation run on demand; a deploy leaves a stopped
  environment stopped; production is always on. Dev and hml hold no real personal data; tokens, 2FA
  codes and invitation codes are logged there (API-req Ops & Infra §0.2; API/README.md "Deploy with
  Docker"). `Staging` (homologation) keeps e-mails logged, "without serving Swagger or the developer
  exception page" (API/README.md). On an instance whose configuration names a public host, sensitive
  diagnostics are off unless `HEIMDALL_ALLOW_SENSITIVE_DIAGNOSTICS=true` (NFR-28; API-req Threat
  Model Document TH-42).
- **Health checks (UC-30)**: `GET /api/healthcheck` (anonymous liveness, no database read) and
  `GET /api/healthcheck/ready` (anonymous readiness: `200` when the database answers, `503` when it
  does not; bare status; the answer is held for five seconds); both also at root `/healthcheck…` for
  the container probe and yggdrasil's status catalog
  (`API/src/Presentation/ArturRios.Heimdall.WebApi/Controllers/HealthCheckController.cs`). The
  per-dependency report is `GET /internal/health` on the metrics port: `{status, services:[{name,
  status, reason?}]}`, Database (required) and Hermes (not required), statuses `Healthy`, `Degraded`,
  `Unhealthy`, `NotConfigured` (API-req Ops & Infra §3; API/CHANGELOG.md 6.0.0). UI web image probe
  `/healthz` (UI/README.md). The UI has no health screen (P-04 removed).
- **Metrics**: Prometheus text at `GET /metrics` on port 9464 only (never published; scraped as
  `heimdall-api.<environment>:9464`); `service.name = heimdall-api`; ASP.NET Core, Kestrel,
  HttpClient, runtime, EF Core and Npgsql meters, plus `heimdall_scheduled_pass_rows_processed_total`
  and `heimdall_scheduled_pass_last_success_timestamp` (API/README.md "Metrics"; API-req Ops & Infra
  §3.8; API/CHANGELOG.md 4.2.0).
- **Logging**: Serilog, JSON; files `<HEIMDALL_LOG_DIRECTORY>/log-<yyyyMMdd>.json` (API/CHANGELOG.md
  4.2.0); log files removed after `HEIMDALL_RETENTION_LOG_DAYS` (365); no log statement writes an
  email address (NFR-22); every request's client IP address is logged, kept 12 months (API-req Data
  Retention Schedule Document §3).
- **Rate limiting / lockout**: fixed window 10 req/min per client address on the anonymous
  credential endpoints, 30/min on account creation, 300/min on the billing webhook (§6.1); Traefik
  also answers `429` to `POST` under `/api/auth/` past 10 a minute per source (API/CHANGELOG.md
  7.0.0). Per-account budgets — 10 consecutive failed passwords → 15-minute lockout (FR-AU-09); the
  10th failed second factor locks it for 15 minutes, doubling up to 24 hours (FR-AU-12); 5 failed
  re-authentications in 15 minutes pause them for 15 minutes (FR-AU-13); an email code is retired on
  the fifth wrong guess (FR-2F-13); a TOTP code is accepted at most once (FR-2F-14); a challenge is
  retired on the fifth wrong app or recovery code (FR-2F-17). Trusted proxies / caller keys as in §3.5.
- **Security signals (NFR-26)**: `SecurityMonitoringService` writes `SECURITY_SIGNAL` warnings with
  kinds `REPEATED_REFUSALS`, `LOCKOUT_SPIKE`, `CREDENTIAL_VERIFICATION_SHEDDING`
  (`…/WebApi/Monitoring/SecurityMonitoringService.cs`;
  `API/src/Application/ArturRios.Heimdall.Query/Handlers/DetectSecuritySignalsQueryHandler.cs`);
  `scripts/security_signals.py` mails new ones through Hermes with its own key (`--stdout`, `--all`,
  `--since`, `--quiet`, `--log-directory`, `--state-file`; exit codes 0/1/2). A scheduled pass that
  fails logs `SCHEDULED_PASS_FAILED <pass>` (API/CHANGELOG.md 4.2.0).
- **Data retention (NFR-19…22)** (API-req Data Retention Schedule Document §3): hourly purge of
  expired single-use tokens (+7-day grace); anonymisation of deleted identities (30/90 days); audit
  attribution identifiable for 18 months, then pseudonymised and kept; logs 12 months; scope owner
  invitations 90 days after they end; registration invitations 30 days; waiting-list entries 7 days
  unconfirmed, 12 months confirmed; billing events 365 days; backups 35 days (proposed).
- **Customer billing pass** (FR-BI-20…24; API-req Ops & Infra §0.3): `CustomerBillingService` runs
  every hour; with billing off a run does nothing. Moneta retries a failed renewal on days 1, 3 and
  7 and suspends an unpaid subscription 14 days after it was due. At the defaults an account is
  suspended on day 14, its subscription canceled on day 44 and its scopes hard-deleted on day 134.
  While an account is `Suspended` its scopes answer `402 Payment Required` (FR-BI-22). The holder is
  emailed at each step, once.
- **Encryption / backups (NFR-25)**: database volume and backups encrypted (confirmed 10 September
  2026); daily full backup to MEGA, client-side encrypted, 35 days; restore testing quarterly
  "⚠️ Proposed"; `HEIMDALL_DATA_REQUIRE_TLS` for database TLS (API-req Ops & Infra §0.1).
- **Signing-key rotation**: set `HEIMDALL_AUTH_SIGNING_KEY_PREVIOUS` "only while rotating the
  signing key, to the key being retired": "its public half stays published and its tokens stay
  valid, but it never signs" (API/README.md "Configure"; NFR-31).
- **Scaling**: the API holds no state a second instance would need (NFR-06). Set
  `HEIMDALL_RUN_MIGRATIONS=false` when an environment runs more than one replica (API/README.md "What
  the container does at start-up").
- **Performance targets**: NFR-05 100 ms median / 250 ms tail at 128 callers in flight; NFR-18
  password endpoints 347–491 ms median on the reference configuration; Argon2id at 600 MB and 16
  lanes, at most `HEIMDALL_AUTH_MAX_CONCURRENT_PASSWORD_HASHES` (4) at once (API-req SRD §6;
  API/README.md "Configure").
- **Compliance documents** (API-req, all LGPD/GDPR): Data Retention Schedule Document; Data
  Protection Document (controller vs processor per scope — the tenant is controller of its scope's
  persons, Heimdall processor; Heimdall controller of System Admins, the audit trail and the logs,
  §3; recipients §6: Mailgun, tenant organisations, hosting provider, Moneta, Stripe); Data Protection
  Impact Assessment; Privacy Notice (Version 1.8 — 17 December 2026; controller and Encarregado:
  Artur Rios; contact published in §2); Data Processing Agreement (sub-processor list §7; EU SCCs
  Module Two incorporated by reference, §7.1); Incident Response Document (ANPD 3 working days per
  Res. 15/2024; GDPR Art. 33 72 hours); Threat Model Document (trust boundaries TB-1…TB-6, findings
  register §11). GDPR applies — determined 10 September 2026 (API-req Data Protection Document §7.2).
- **Process**: branching `feature/<name>`/`fix/<name>` → `develop` → `release/x.y.z` → `main` (tag
  `vx.y.z`); the `branch-policy` check is required on `develop` and `main`; Conventional Commits
  lowercase; SemVer with documented major/minor/patch rules; issue status Todo → In Progress →
  Testing → Done (API/CONTRIBUTING.md; UI/CONTRIBUTING.md; API-req Development Workflow Document §3).
  The yggdrasil console at `https://yggdrasil.<domain>` (or the Android app) shows each
  environment's version, commit, deploy time and health (UI/CONTRIBUTING.md "Releasing").

---

## 8. Versions

| Item | Version | Source |
| --- | --- | --- |
| Heimdall API latest release | **v9.0.0** (newest tag; `CHANGELOG.md` `[9.0.0] - 2026-12-18`; `<Version>9.0.0</Version>`; merged to `main` 2026-12-22) | `git tag` in the clone; API/CHANGELOG.md; `API/Directory.Build.shared.props`; commit `d755d98` |
| API releases (CHANGELOG dates) | 1.0.0 (2026-09-28), 1.1.0, 1.1.1, 1.2.0 (10-09), 1.3.0 (10-11), 1.4.0 (10-13), 1.5.0 (10-15), 1.6.0 (10-16), 1.7.0, 2.0.0, 3.0.0 (10-19), 4.0.0 (10-20), 4.0.1, 4.1.0 (10-21), 4.2.0 (10-29), 4.3.0 (11-03), 5.0.0 (11-09), 6.0.0 (11-10), 7.0.0 (12-02), 7.1.0 (12-03), 8.0.0 (12-04), 8.1.0 (12-06), 8.2.0 (12-07), 8.3.0 (12-08), 8.4.0 (12-10), 8.5.0, 8.5.1 (12-17), 9.0.0 (12-18) — 28 | API/CHANGELOG.md; tags |
| Heimdall UI latest release | **v5.0.0** (newest tag; `CHANGELOG.md` `[5.0.0] - 2026-12-18`; merged to `main` 2026-12-22) | `git tag` in the clone; UI/CHANGELOG.md; commit `e1d886c` |
| UI releases (CHANGELOG dates) | 1.0.0, 1.0.1 (2026-09-29), 1.1.0, 1.2.0, 1.3.0 (10-09), 1.4.0, 1.5.0 (10-11), 1.5.1, 1.6.0, 1.6.1 (10-12), 1.7.0 (10-15), 1.8.0 (10-16), 1.9.0 (10-19), 1.10.0 (10-30), 1.11.0 (11-03), 2.0.0 (11-10), 3.0.0, 3.1.0 (12-03), 3.2.0, 4.0.0 (12-04), 4.1.0 (12-06), 4.2.0 (12-08), 4.3.0, 4.3.1, 4.4.0 (12-09), 4.4.1, 4.5.0 (12-10), 4.6.0 (12-11), 4.7.0, 4.7.1 (12-17), 5.0.0 (12-18) — 31 | UI/CHANGELOG.md; tags |
| UI in-app version | `pubspec.yaml` `version: 5.0.0`; `lib/app/app_version.dart` `appVersion = '5.0.0'` → "Heimdall UI v5.0.0" footer; releases up to v1.5.1 had template `1.0.0+1` | UI/CONTRIBUTING.md "Versioning" |
| UI ↔ API compatibility notes | UI 5.0.0 "needs heimdall-api 9.0", deployed first; UI 4.7.0 is generated from API 8.5.0 and is deployed before it; UI 4.6.0 needs API 8.4.0; UI 4.1.0 requires API 8.1.0; UI 4.0.0 requires API 8.0.0; UI 3.1.0 requires API 7.1.0; UI 3.0.0 requires API 7.0.0; UI 1.4.0 requires API 1.3.0; UI 1.3.0 requires API 1.2.0. API 9.0.0 "needs heimdall-ui 5.0.0" | UI/CHANGELOG.md; API/CHANGELOG.md 9.0.0 |
| API version at run time | `GET /api/about` reports `<Version>` | API/CONTRIBUTING.md "Versioning" |
| OpenAPI document | OpenAPI `3.1.2`; `info.version` `v1` — the document's name, not the release version | `API/docs/openapi/heimdall.json`; API/CONTRIBUTING.md "Versioning" |

**API stack** (`API/Directory.Packages.props`; `API/Directory.Build.shared.props`; `API/global.json`):
.NET 10 (`net10.0`, SDK 10.0.405); ArturRios.Util 2.3.2, ArturRios.Util.WebApi 6.0.3,
ArturRios.Mediator 2.0.4, ArturRios.Jwt 1.5.1, ArturRios.Data.Relational.Core 5.0.4,
ArturRios.Data.PostgreSql 4.0.4, ArturRios.Messaging 1.5.3, ArturRios.Billing 0.3.0,
ArturRios.Billing.Moneta 0.1.0, ArturRios.Util.Test 6.1.3; EF Core 10.0.16,
EFCore.NamingConventions 10.0.1; FluentValidation 12.2.0; Serilog 4.4.2 / Serilog.AspNetCore 10.0.0;
Google.Apis.Auth 1.79.0; Microsoft.IdentityModel.JsonWebTokens 8.25.0; Swashbuckle.AspNetCore
11.0.1; Otp.NET 1.4.1; OpenTelemetry.Extensions.Hosting 1.22.0 (instrumentation 1.21.0, Prometheus
exporter 1.20.1-beta.1); tests xunit.v3.mtp-off 4.0.4, xunit.runner.visualstudio 4.0.2,
Microsoft.NET.Test.Sdk 18.13.0, coverlet.collector 10.1.1, Moq 4.21.0, Bogus 35.6.5,
Testcontainers.PostgreSql 4.17.0. Functional tests on PostgreSQL 18 (`postgres:18-alpine`). Container
images `dotnet/sdk:10.0.405` and `dotnet/aspnet:10.0.16` (`API/Dockerfile`). Password hashing
Argon2id (600 MB, 16 lanes) (API/README.md "Configure"). The API-req Technology Stack Document lists
older versions for many of these (§10).

**UI stack** (`UI/pubspec.yaml`; UI-req Technology Stack Document): Flutter 3.50.1, Dart
`sdk: ^3.13.5`, Material 3 from material_ui ^1.11.0; flutter_riverpod ^3.5.0, go_router ^18.1.4, dio
^5.11.1, retrofit ^4.10.0, json_annotation ^4.12.0, flutter_secure_storage ^11.2.0,
shared_preferences ^2.5.6, google_sign_in ^7.2.0, google_sign_in_web ^1.1.3, web ^1.1.2, qr ^4.0.1,
flutter_markdown_plus ^1.0.12, url_launcher ^6.3.3, path_provider ^2.1.6, cupertino_icons ^2.0.0;
dev: swagger_parser ^2.3.0, build_runner ^2.17.1, json_serializable ^6.15.2, retrofit_generator
^10.3.3, mocktail ^1.0.5, fake_async ^1.3.3, markdown ^7.3.1, flutter_lints ^6.0.0. Android: AGP
9.5.1, Kotlin Gradle Plugin 2.4.21, Gradle 9.9.1, compileSdk 37, JDK 17
(`UI/android/settings.gradle.kts`; `UI/android/gradle/wrapper/gradle-wrapper.properties`;
`UI/android/app/build.gradle.kts`).

**License**: both repositories, on `main`, "Artur Rios Attribution License" (each `LICENSE`; README
"Legal"); OpenAPI `info.license` "Artur Rios Attribution License" (`API/docs/openapi/heimdall.json`).

---

## 9. Deep-link map

### 9.1 This documentation site — https://docs.artur-rios.tech/heimdall-docs/

The API's own documentation site (formerly at `https://docs.artur-rios.tech/heimdall-api/`, built
from `API/docs/content`) no longer exists in heimdall-api: it moved into this repository in API
4.3.0 (API/CHANGELOG.md 4.3.0), and both READMEs now link here. The map below is derived from
`DOCS/hugo.toml` (`baseURL = "https://docs.artur-rios.tech/heimdall-docs/"`, `contentDir =
"content/en"`) and the content tree. **No URL was fetched on 2026-12-30** (no outside service was
queried); the paths follow from the files.

Four paths are copies that yggdrasil's `sync` rewrites at each release of the repository they come
from, and are never edited here (DOCS/README.md; `sync` in `API/yggdrasil.yml` and `UI/yggdrasil.yml`):
`content/en/docs/api/requirements/documents/` (from `API/docs/requirements/`, 14 documents),
`content/en/docs/application/requirements/documents/` (from `UI/docs/requirements/`, 7 documents),
`static/api/openapi/heimdall.json` (from `API/docs/openapi/heimdall.json`) and
`static/api/coverage-report/` (the `test` check's report). The API's CHANGELOG and CONTRIBUTING are
not site pages (API/CONTRIBUTING.md "Documentation").

| URL | Description (front-matter `description`) |
| --- | --- |
| https://docs.artur-rios.tech/heimdall-docs/ | Home |
| https://docs.artur-rios.tech/heimdall-docs/about/ | About Heimdall |
| https://docs.artur-rios.tech/heimdall-docs/docs/ | What Heimdall is, how it is put together, how to run it, and how to use it |
| https://docs.artur-rios.tech/heimdall-docs/docs/overview/ | What Heimdall is, what it is not, and the concepts and rules the rest of the documentation assumes |
| https://docs.artur-rios.tech/heimdall-docs/docs/architecture/ | The systems around it, the layers of the API with its mediators, auditing and request pipeline, the structure of the UI, and how the UI decides what each role sees |
| https://docs.artur-rios.tech/heimdall-docs/docs/architecture/domain-model/ | The API's entities, their relationships, the secrets they hold and the deletion cascade rules, as class diagrams |
| https://docs.artur-rios.tech/heimdall-docs/docs/installation/ | What you need, and the commands, to get a release, configure and run the API, run the UI, and point the one at the other |
| https://docs.artur-rios.tech/heimdall-docs/docs/installation/environments-and-deployment/ | The API's four environments and, step by step, what the PostgreSQL behind each has to allow |
| https://docs.artur-rios.tech/heimdall-docs/docs/integrating/ | What a system that delegates its people and its sign-in to Heimdall gets, how it authenticates them, what the caller key is for, and how Fortuna does it |
| https://docs.artur-rios.tech/heimdall-docs/docs/repositories/ | The repositories behind Heimdall, where they live, their releases, every specification document, and where to follow the work |
| https://docs.artur-rios.tech/heimdall-docs/docs/user-guide/ | How to use Heimdall UI, task by task; pages `signing-in`, `your-account`, `password-and-email`, `scopes`, `persons`, `applications`, `permissions`, `google-users`, `sign-up-and-invitations`, `restricted-sessions`, `public-page-and-waiting-list`, `customers-and-billing`, `erasure-requests`, `audit-log` |
| https://docs.artur-rios.tech/heimdall-docs/docs/api/ | The Heimdall API in detail |
| https://docs.artur-rios.tech/heimdall-docs/docs/api/reference/ | The endpoints it covers, the role that may call each, and the use case each implements |
| https://docs.artur-rios.tech/heimdall-docs/docs/api/explorer/ | Swagger UI over the published OpenAPI document |
| https://docs.artur-rios.tech/heimdall-docs/docs/api/flows/ | Sequence diagrams; pages `login`, `two-factor`, `google-sign-in`, `person-onboarding`, `password-recovery`, `scope-permission-claims`, `audit-logging`, `application-authentication`, `registration-invitations`, `waiting-list`, `customer-accounts`, `billing`, `missed-payments` |
| https://docs.artur-rios.tech/heimdall-docs/docs/api/operations/ | Migrations, start-up guards, health checks, metrics, logging, rate limiting, data retention, and the integrations |
| https://docs.artur-rios.tech/heimdall-docs/docs/api/test-coverage/ | The coverage report for the API's test suites |
| https://docs.artur-rios.tech/heimdall-docs/docs/api/use-case-status/ | Where the API's use cases stand |
| https://docs.artur-rios.tech/heimdall-docs/docs/api/requirements/ | The API specification index; each document under `documents/<slug>/` (`vision-document`, `system-requirements-document`, `use-case-specification-document`, `technology-stack-document`, `operations-infrastructure-document`, `testing-specification-document`, `development-workflow-document`, `threat-model-document`, `data-retention-schedule-document`, `data-protection-document`, `data-protection-impact-assessment`, `privacy-notice`, `data-processing-agreement`, `incident-response-document`) |
| https://docs.artur-rios.tech/heimdall-docs/docs/application/ | Heimdall UI in detail: what it is and where it runs, the scope it acts in, its environments, signing and releasing it, its web container image, and the specification |
| https://docs.artur-rios.tech/heimdall-docs/docs/application/use-case-status/ | Where the UI's use cases stand |
| https://docs.artur-rios.tech/heimdall-docs/docs/application/requirements/ | The UI specification index; each document under `documents/<slug>/` (`vision-document`, `system-requirements-document`, `use-case-specification-document`, `technology-stack-document`, `testing-specification-document`, `development-workflow-document`, `operations--infrastructure-document`) |
| https://docs.artur-rios.tech/heimdall-docs/api/openapi/heimdall.json | The OpenAPI document (raw JSON) |
| https://docs.artur-rios.tech/heimdall-docs/api/coverage-report/ | ReportGenerator coverage report (generated in CI, not committed in heimdall-api) |

The slug of the Operations & Infrastructure Document differs between the two sets: the API's copy
has front-matter `slug: "operations-infrastructure-document"`, the UI's
`slug: "operations--infrastructure-document"` (the files under `documents/`). The other API
documents carry no `slug`; their paths are the ones the index links, 14 in all
(`DOCS/content/en/docs/api/requirements/_index.md`).

Links the code repositories themselves make into this site (API/README.md "Documentation";
UI/README.md): `/docs/`, `/docs/overview/`, `/docs/installation/`, `/docs/architecture/`,
`/docs/architecture/domain-model/`, `/docs/api/reference/`, `/docs/api/explorer/`,
`/docs/api/flows/`, `/docs/api/operations/` (anchors `#environment-variables-at-a-glance`,
`#metrics--prometheus`), `/docs/installation/environments-and-deployment/`, `/docs/application/`.

### 9.2 Requirements documents in the repositories

Both repositories live on Forgejo (`https://git.techcraftsmen.net/artur-rios/<repo>`); GitHub
(`https://github.com/artur-rios/<repo>`) holds read-only mirrors (API/README.md "Legal";
UI/README.md "Legal"). The documents exist on `origin/main` of both clones; the links below use the
mirror's `main`, the form the READMEs and the requirement documents themselves use. Which branch is
each repository's default on the git server: not re-checked on 2026-12-30.

**heimdall-api** (`https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/…`) — 14 files
- [Vision Document](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Vision%20Document.md)
- [System Requirements Document](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/System%20Requirements%20Document.md)
- [Use Case Specification Document](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Use%20Case%20Specification%20Document.md)
- [Technology Stack Document](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Technology%20Stack%20Document.md)
- [Operations & Infrastructure Document](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Operations%20%26%20Infrastructure%20Document.md)
- [Testing Specification Document](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Testing%20Specification%20Document.md)
- [Development Workflow Document](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Development%20Workflow%20Document.md)
- [Threat Model Document](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Threat%20Model%20Document.md)
- [Data Retention Schedule Document](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Data%20Retention%20Schedule%20Document.md)
- [Data Protection Document](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Data%20Protection%20Document.md)
- [Data Protection Impact Assessment](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Data%20Protection%20Impact%20Assessment.md)
- [Privacy Notice](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Privacy%20Notice.md)
- [Data Processing Agreement](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Data%20Processing%20Agreement.md)
- [Incident Response Document](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Incident%20Response%20Document.md)

**heimdall-ui** (`https://github.com/artur-rios/heimdall-ui/blob/main/docs/requirements/…`) — 7 files;
the same documents are published in this site's Application section (UI/README.md "Documentation")
- [Vision Document](https://github.com/artur-rios/heimdall-ui/blob/main/docs/requirements/Vision%20Document.md)
- [System Requirements Document](https://github.com/artur-rios/heimdall-ui/blob/main/docs/requirements/System%20Requirements%20Document.md)
- [Use Case Specification Document](https://github.com/artur-rios/heimdall-ui/blob/main/docs/requirements/Use%20Case%20Specification%20Document.md)
- [Technology Stack Document](https://github.com/artur-rios/heimdall-ui/blob/main/docs/requirements/Technology%20Stack%20Document.md)
- [Testing Specification Document](https://github.com/artur-rios/heimdall-ui/blob/main/docs/requirements/Testing%20Specification%20Document.md)
- [Development Workflow Document](https://github.com/artur-rios/heimdall-ui/blob/main/docs/requirements/Development%20Workflow%20Document.md)
- [Operations & Infrastructure Document](https://github.com/artur-rios/heimdall-ui/blob/main/docs/requirements/Operations%20%26%20Infrastructure%20Document.md)

Requirement files of both repositories carry Hugo front matter (`title`, `linkTitle`, `weight`,
`description`), which is what lets this site show the copies as pages. Design specs/plans: `docs/superpowers/{specs,plans}` in
both repositories.

Other repository links: CHANGELOGs `https://github.com/artur-rios/heimdall-api/blob/main/CHANGELOG.md`,
`https://github.com/artur-rios/heimdall-ui/blob/main/CHANGELOG.md`; CONTRIBUTING likewise. The
Forgejo equivalents are under `https://git.techcraftsmen.net/artur-rios/<repo>`. Release pages on
either server: not re-checked on 2026-12-30. The UI's GitHub Actions badges of 2026-10-13
(`ci`, `build`, `check-api-client`) are gone with those workflows: only `release-windows.yml`
remains (`UI/.github/workflows/`).

---

## 10. Open uncertainties and contradictions (flagged)

1. **API compliance milestone status.** API/README.md "Milestones" still says LGPD & GDPR Compliance
   "🚧 18 / 20" and "the three items outstanding are marked `controller-action`", while the same
   README's "Controller actions — all closed" says all three are answered. "18/20" vs "three
   outstanding" is also internally inconsistent. The live milestone on the git server was not
   re-checked on 2026-12-30. Do not quote a fraction; cite the README's tables.
2. **README trackers stop short of the released use cases.** API/README.md "Use case status" has no
   entry for UC-74…UC-84 (customer accounts, billing, UC-83), which the Use Case Specification
   Document specifies and API 8.0.0–9.0.0 ship. UI/README.md says the use case document covers
   "UI-01 … UI-46" and its tracker ends at UI-46, while the document specifies UI-01…UI-51.
3. **UI coverage claim.** UI/README.md and UI-req Vision §1.2 say the UI covers "every use case the
   API exposes". The vendored `api/heimdall.json` is now identical to the API's (112 operations), and
   the UI's inventory (UI-req Use Case doc §1.4) traces to every API use case except four: UC-30
   (health, P-04 removed), UC-56 and UC-57 (an application's token and its live check) and UC-79
   (the payment provider's webhook). Say "every use case a person performs", or name the four.
4. **`api-client` request count.** API/README.md and API/api-client/README.md say the collections
   cover "every operation" of the OpenAPI document (112). The `.http` files hold 93 request lines
   and the Bruno collection 85 request files (counted on `origin/main`); neither has a folder for
   billing, customer accounts or registration invitations of their own (folders: applications,
   audit, auth, google-users, health, persons, scope-permissions, scopes, system, waiting-list).
   Not verified request by request.
5. **API-req Technology Stack Document is behind `Directory.Packages.props`.** It lists, for
   example, ArturRios.Util 2.1.0 (props: 2.3.2), ArturRios.Util.WebApi 5.1.0 (6.0.3), ArturRios.Jwt
   1.4.0 (1.5.1), Serilog 4.4.0 (4.4.2), Google.Apis.Auth 1.77.0 (1.79.0), OpenTelemetry 1.19.x
   (1.20–1.22), SDK 10.0.113 read "through actions/setup-dotnet" (`global.json`: 10.0.405; CI is
   Jenkins). §8 uses the props file. The props file's own comment says the OpenTelemetry packages
   "stay on 1.20", while only the Prometheus exporter is (1.20.1-beta.1): the others are at 1.21.0
   and 1.22.0.
6. **Application token algorithm.** API-req SRD FR-AP-13 says an application token is signed with
   "HMAC-SHA256 with the person tokens' keys"; since 3.0.0 every token Heimdall issues is ES256
   (API/CHANGELOG.md 3.0.0; `…/WebApi/Security/JwtAuthTokenIssuer.cs` doc comment), and 4.0.0 refuses
   HS256.
7. **System Admin as scope owner.** API-req Vision §9 still says a SystemAdmin "must not belong to
   any scope, either as an owner or as a user", and Vision §1.3 defines a Scope Owner as a Scope
   Admin; SRD FR-SC-08 and FR-PE-10 let a System Admin be a named owner. The SRD is the newer text.
8. **Application owner.** API-req Vision §9 allows "a User who belongs to it, or a Scope Admin who
   owns it", and API/README.md "Overview" says "each owned by a Scope Admin"; FR-AP-03 says the owner
   is a ScopeAdmin or SystemAdmin who owns the scope and "A `User` may never own an application".
   UI-req SRD FR-AP-03 says "an owner drawn from the persons of that scope", while UI/CHANGELOG.md
   1.1.0 says the owner "is chosen from the scope's owners only".
9. **"Person has no scope column."** API-req Vision §9 says `PERSON` has no `ScopeId` attribute and
   the SRD's ER diagram lists none, but SRD §4.2 documents a `ScopeId` column on the person row (a
   copy of a User's `SCOPE_USER` scope) and `Person.ScopeId` exists in
   `API/src/Domain/ArturRios.Heimdall.Domain/Entities/Person.cs`.
10. **Requirements count.** API/README.md's requirements list has 13 documents (the Threat Model
    Document is missing); 14 files exist in `API/docs/requirements`.
11. **Image tag format.** CONTRIBUTING (both repos) says a release branch is deployed as image tag
    `1.4.0-<short commit>`; UI/README.md and UI-req Ops & Infra §2.2 say yggdrasil tags each
    environment's image `<environment>-<version>`. Exact final tag format unclear from these two
    repositories.
12. **Token issuer/audience defaults.** API/README.md lists the default as "Empty" (from source);
    `docker-compose.yml` and `docker/production.env.example` default both to `heimdall` in
    containers.
13. **Hostnames are mostly placeholders.** Public hosts use `example.com` "standing for the real
    domain". The real domain does appear in a few places of heimdall-api (`techcraftsmen.net`, in
    API/README.md's Hermes sender example and in API-req Ops & Infra §0.3's Moneta and webhook
    addresses for homologation). No production URL of Heimdall itself was read; do not publish one
    from this sheet.
14. **UI authorization matrix vs customers.** UI-req SRD §4 gives a Scope Admin "Scope update:
    Read-only" and "Logical delete scope: Hidden", while FR-CA-10 (same document) says a customer
    edits and logically deletes the scopes their own account pays for.
15. **CI image vs pinned SDK (UI).** `UI/yggdrasil.yml` runs its checks and the release build in the
    image `ghcr.io/cirruslabs/flutter:3.44.0`, while `UI/ci/flutter-env.sh`, the Dockerfile and the
    Technology Stack Document pin Flutter 3.50.1 (the scripts fetch that SDK). UI/README.md and
    UI-req Ops & Infra §3 still give "Flutter 3.47.7 or newer" as the prerequisite.
16. **Wording left from GitHub.** API/CONTRIBUTING.md and both Development Workflow Documents still
    speak of GitHub issues, boards, checks or releases in places, and several requirement documents link
    `github.com/artur-rios/...`; the repositories' home is Forgejo and GitHub holds mirrors. Where an
    issue, board, milestone or release lives today was not re-checked on 2026-12-30.
17. **Mailgun wording.** API-req Ops & Infra §0 and the data protection documents still describe
    email as going "to Mailgun": true of the delivery (Hermes delivers through Mailgun, and Mailgun
    is the listed sub-processor), but the API itself talks only to Hermes since 5.0.0 and reads no
    `MAILGUN_*` variable.
18. **UI test coverage floor.** UI/CONTRIBUTING.md says CI collects coverage with "no coverage
    threshold"; only the API has a floor (90% merged line coverage, API-req Testing Specification
    Document §2.1).
19. **Fortuna.** Named only as an example client system in the API's CHANGELOG (for example
    fortuna-api 3.1.0 at API 4.0.0) and as one of the apps Moneta bills (API-req Ops & Infra §0.3);
    no Fortuna repository or integration contract was read for this sheet.
20. **Static page list (UI).** `UI/docker/nginx.conf` serves a static page for `about` as well as
    `pricing`, `legal`, `terms`, `privacy` and `refunds`; UI/README.md and FR-WL-09 do not list
    `/about` among the static pages (the app has an `/about` route, UI-40).

Resolved since 2026-10-13 and removed from this list: UI-30's status (now ✅ in UI/README.md); the
UI's password login sending no scope (it sends `scopeId`); the 49-vs-61 endpoint count; the
challenge-token lifetime on the old API site (NFR-17: 10 minutes); the ArturRios.Messaging version
(superseded by item 5); the licence difference between `develop` and `main` (both `main` branches
carry the Artur Rios Attribution License); the note about the stale local Windows checkout.
