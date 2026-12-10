---
title: "Operations & Infrastructure Document"
linkTitle: "Operations & Infrastructure Document"
slug: "operations--infrastructure-document"
weight: 70
description: "How Heimdall UI is configured, built, packaged, and released for each of its four targets and four environments."
---

# Operations & Infrastructure Document — Heimdall UI

## 1. Purpose

This document covers everything between a checkout and a running application: how the client is
configured, how it is built for each target, what each build produces, what the host needs, and what
continuous integration does. The technologies themselves are recorded in the
[Technology Stack Document](Technology%20Stack%20Document.md).

Heimdall UI has **no server-side component of its own**. It is a client; the
[Heimdall API](https://github.com/artur-rios/heimdall-api) is the only backend, and every operational
concern about data, tokens, and email belongs there.

---

## 2. Configuration

Configuration is supplied at **build time** through Dart defines. Nothing is read from a file at
runtime, and no value is baked into source.

| Key | Required | Default | Purpose |
| --- | --- | --- | --- |
| `HEIMDALL_API_BASE_URL` | Yes, in any real deployment | `http://localhost:8080` | The API root. A trailing slash is trimmed. The default is the local heimdall-api (§2.2). A release build of the Windows, Linux or Android app refuses to start unless it is `https://`, or `http://` to `localhost` or `127.0.0.1`; it shows the reason on screen and in the log, naming the define to set. |
| `HEIMDALL_GOOGLE_CLIENT_ID` | Only for Google Sign-In | unset | The Google client id for the target. When unset, the Google control is hidden rather than shown broken. |
| `HEIMDALL_SCOPE_ID` | Only when no calling application supplies one | unset | The `PublicId` of the scope this build acts in. See §2.1 — on the web the calling application's value wins. |
| `HEIMDALL_BILLING_PROVIDER` | Only to let customers pay | unset | The payment provider the checkout page uses: empty, or `paddle`. Empty here with the API on Paddle: **Subscribe** reaches `/checkout`, which says it isn't set up. With the API's billing off, the API refuses **Subscribe**. The two values must agree. |
| `HEIMDALL_PADDLE_CLIENT_TOKEN` | Only with `paddle` | unset | Paddle's client-side token for the environment. It is **public by Paddle's design** (it is compiled into the page and sent to Paddle.js); the API's key and webhook secret never reach this build. |
| `HEIMDALL_PADDLE_ENVIRONMENT` | Only with `paddle` | unset | `sandbox` or `production`; it must match the token's. Development and homologation use Paddle's sandbox. |

### 2.1 The target scope

Heimdall UI is opened by the applications that use Heimdall's services, and **the scope being entered
is theirs to name**. There is no screen here that asks for it, and no endpoint an anonymous caller
could list scopes from, so it arrives from outside.

On the **web**, the calling application names the scope's `PublicId` as the `scope` query parameter
of the URL it sends the user to, on any route:

```text
https://heimdall.example.com/login?scope=<scope-public-id>
```

At start-up, before the router reads the address, the UI checks that the value is a GUID, copies it
into its own session storage under `heimdall.scopeId`, and replaces the address with one without it
(`history.replaceState`), so the history entry does not keep it either. A value that is not a GUID is
ignored, and removed all the same. Session storage is per origin, so a caller on another origin
could never have written the UI's; the URL is what lets the caller live elsewhere.

**The calling application must not be hosted on the UI's origin.** Script on that origin can read
everything the UI keeps in the browser, the session token included, so a flaw in a co-hosted caller
would hand over Heimdall sessions. A caller that does share the origin may still write the value
itself, as earlier versions required, and that keeps working; a stored value that is not a GUID is
ignored there too:

```js
sessionStorage.setItem('heimdall.scopeId', '<scope-public-id>');
```

Session storage rather than a cookie, deliberately:

- It is scoped to the tab, so two tabs can act in two scopes at once.
- It is never attached to a request, so the scope cannot become a header the API did not ask for,
  and cannot be replayed by a third party's form.
- It dies with the tab, so a scope does not outlive the visit on a shared machine.

The value is read on every use rather than captured at start-up, so opening the UI again with another
`scope` changes it.

On **Windows, Linux, and Android** there is no calling web application, so `HEIMDALL_SCOPE_ID` is the
whole answer. On the web it is the fallback used when the caller left nothing — a build opened
directly rather than handed off to.

When neither supplies a scope, the request is made without one and the API decides what that means.
Nothing is invented on the client's side.

Supply them per command:

```bash
flutter run --dart-define=HEIMDALL_API_BASE_URL=https://heimdall.example.com
```

Or keep them in a file that is **not committed** — `config/local.json` is git-ignored. The tracked
`config/local.json.example` holds the local environment's values; copy it and fill in what applies:

```json
{
  "HEIMDALL_API_BASE_URL": "http://localhost:8080",
  "HEIMDALL_GOOGLE_CLIENT_ID": "",
  "HEIMDALL_SCOPE_ID": "",
  "HEIMDALL_BILLING_PROVIDER": "",
  "HEIMDALL_PADDLE_CLIENT_TOKEN": "",
  "HEIMDALL_PADDLE_ENVIRONMENT": ""
}
```

```bash
flutter run --dart-define-from-file=config/local.json
```

> A Google client id is not a secret, but the API base URL of a private deployment can be. Neither
> belongs in the repository.

The three billing values are build arguments of the container image too (the Dockerfile's `ARG`s, passed on as
`--dart-define`s), and yggdrasil's `heimdall-ui` stack passes them from the environment's env file, empty by
default. On the Application Server, as `ygg`, set them for each environment that takes
payments (yggdrasil with the three build arguments is required), then deploy it:

```bash
ygg vars set heimdall-ui@<env> HEIMDALL_BILLING_PROVIDER=paddle
ygg vars set heimdall-ui@<env> HEIMDALL_PADDLE_ENVIRONMENT=<sandbox|production>
ygg vars set heimdall-ui@<env> HEIMDALL_PADDLE_CLIENT_TOKEN=<client-side token> --no-secret
```

The token needs `--no-secret`: the variables store masks a name that ends in `TOKEN` as a secret otherwise, and
this value is rendered into the build in clear either way. The three are compiled into the bundle, so they take
effect at the next deploy of that environment, and an environment left without `HEIMDALL_BILLING_PROVIDER` builds
as before.

### 2.2 Environments

The UI is deployed to the same four environments as the
[Heimdall API](https://github.com/artur-rios/heimdall-api). It has no env file of its own: a deployed
build's values are build arguments, kept in [yggdrasil](https://github.com/artur-rios/yggdrasil)'s env
files on the VPS (`/etc/yggdrasil/<environment>/heimdall-ui.env`). `example.com` stands for the real
domain.

| Environment | Where | Deployed by | UI at | `HEIMDALL_API_BASE_URL` |
| --- | --- | --- | --- | --- |
| `local` | The developer's Windows machine, Docker Desktop | By hand — `flutter run`, or yggdrasil's `scripts/deploy.sh local heimdall-ui ...` | `http://localhost:8081` | `http://localhost:8080`, the local heimdall-api |
| `development` | The VPS, on demand (started only when used) | Jenkins, on every push to `develop`; a stopped environment stays stopped, and `scripts/ygg.sh env start development` on the VPS turns it on | `https://heimdall-dev.example.com` | `https://heimdall-dev.example.com` |
| `homologation` | The VPS, on demand | Jenkins, on every push of a `release/x.y.z` branch | `https://heimdall-hml.example.com` | `https://heimdall-hml.example.com` |
| `production` | The VPS, always on | Jenkins, on a green `release/x.y.z → main` pull request, which it then merges and tags | `https://heimdall.example.com` | `https://heimdall.example.com` |

**On the VPS the API base URL is the UI's own origin.** Traefik routes `/api/` on the UI's host to
the same environment's heimdall-api, and every API route begins with `/api/`, so the browser never
makes a cross-origin request and the API needs no CORS entry for the UI. **Locally they are two
origins** — the UI on `8081`, the API on `8080` — so the local heimdall-api lists
`http://localhost:8081` in `HEIMDALL_CORS_ALLOWED_ORIGINS`, and `flutter run -d chrome` takes
`--web-port 8081` to be that origin.

Because the values are compiled into the bundle, the image is built once per environment — the same
commit, a different bundle — and tagged `<environment>-<version>` by yggdrasil.

---

## 3. Prerequisites

| Target | Requirements |
| --- | --- |
| All | Flutter 3.47.7 or newer on the stable channel |
| Web | A Chromium-based browser for `flutter run -d chrome` |
| Windows | Visual Studio (or Build Tools) with the *Desktop development with C++* workload **and the C++ ATL component** |
| Linux | `clang`, `cmake`, `ninja-build`, `pkg-config`, `libgtk-3-dev`, `liblzma-dev`, `libstdc++-12-dev`, `libsecret-1-dev` |
| Android | The Android SDK including `cmdline-tools`, the **API 37 platform** (`platforms;android-37.0`), accepted SDK licences, and JDK 17 |

> **The Windows ATL component is not optional.** `flutter_secure_storage_windows`, which holds the
> session token in DPAPI, includes `atlstr.h`. Without *C++ ATL for latest v143 build tools* in the
> Visual Studio Installer, `flutter build windows` fails with
> `error C1083: Cannot open include file: 'atlstr.h'`. Install it from the Visual Studio Installer's
> *Individual components* tab.

> **Android needs more than the SDK directory.** `flutter doctor` reports `cmdline-tools component is
> missing` and `Android license status unknown` on a partial installation, and the build fails. Install
> the command-line tools and run `flutter doctor --android-licenses` once. Note that the command-line
> tools package Google's manifest lists is old enough to misread a current SDK's XML; use it to
> install `cmdline-tools;latest` and then discard it.

> **The app compiles against API 37, not Flutter's default of 36.** `flutter_secure_storage` 11
> publishes AAR metadata requiring its consumers to compile against 37, so `android/app/build.gradle.kts`
> sets `compileSdk = 37` explicitly. `minSdk` and `targetSdk` are untouched — this changes what the app
> compiles against, not which devices it runs on. Google publishes that platform as
> `platforms;android-37.0`; there is no plain `platforms;android-37` package.

On Debian or Ubuntu:

```bash
sudo apt-get update && sudo apt-get install -y clang cmake ninja-build pkg-config libgtk-3-dev liblzma-dev libstdc++-12-dev libsecret-1-dev
```

Confirm the toolchain before building:

```bash
flutter doctor
```

---

## 4. Building

Each command below produces a release build configured for a real API.

**Web** — a static bundle in `build/web`:

```bash
flutter build web --release --dart-define=HEIMDALL_API_BASE_URL=https://heimdall.example.com
```

**Windows** — an executable and its DLLs in `build/windows/x64/runner/Release`:

```bash
flutter build windows --release --dart-define=HEIMDALL_API_BASE_URL=https://heimdall.example.com
```

**Linux** — a bundle in `build/linux/x64/release/bundle`:

```bash
flutter build linux --release --dart-define=HEIMDALL_API_BASE_URL=https://heimdall.example.com
```

**Android** — an APK in `build/app/outputs/flutter-apk`, or an App Bundle in
`build/app/outputs/bundle/release`:

```bash
flutter build apk --release --dart-define=HEIMDALL_API_BASE_URL=https://heimdall.example.com
```

```bash
flutter build appbundle --release --dart-define=HEIMDALL_API_BASE_URL=https://heimdall.example.com
```

---

## 5. Hosting the web build

`build/web` is a static bundle. Any static host serves it, with two requirements:

1. **Single-page routing.** Unknown paths must fall back to `index.html`, or a deep link such as
   `/scopes/{id}` returns a 404 from the host instead of reaching the router. `/` itself is the static home
   page (below), not the shell.
2. **CORS.** The API must permit the origin the bundle is served from. This is configured on the API,
   not here — unless, as in the VPS environments (§2.2), the API is served under the bundle's own
   origin, in which case there is nothing to permit.

The image also serves six pages that are not the app: the home page at `/`, `/pricing`, `/legal` (terms and
policies), `/terms`, `/privacy` and `/refunds`, each a plain HTML page that `tool/build_static_pages.dart` writes
into `build/web/static-pages/` after the web build, from the bundled Markdown and the plans of the public page.
They are what the payment provider's domain review, a search engine or a browser without JavaScript reads at those
addresses; the app's shell would show them nothing. The tool fails the build when a text holds raw HTML or a link
that is not http(s), `mailto:` or relative: the privacy notice is copied from the API, and nothing on these pages
should be markup or a `javascript:` link that nobody reviewed as such. nginx serves them by exact path (a trailing
slash reaches the same page) with the headers and policy of §5.1. A full page load of `/terms`, `/privacy` or
`/refunds` therefore shows the static page, while the app's own navigation to them still shows its screens. The
pricing page's script, `/static-pages/pricing.js`, which the home page loads too, reads `GET /api/plans` from
`HEIMDALL_API_BASE_URL`, written into the page at build time, and replaces each plan's listed monthly and yearly
price (the Paddle catalogue's, written into the page at build time) with the API's; without an answer, or with no
prices (billing off), the listed prices stay. Another static host serves
`static-pages/<name>.html` at `/<name>` the same way, and `static-pages/home.html` at `/`.

**The home page.** `/` is Heimdall's public page (UI-45), in plain HTML and CSS in the app's design: a top bar, a
hero, the features, how it works, the plans, the waiting list and a footer, in the product's words
(`lib/features/welcome/domain/product.dart` and `plans.dart`), at the app's three widths (compact below 600 pixels,
medium below 960) and in its light and dark colours. The app has no public page of its own: `/welcome`, where it
was, answers a 301 to `/`. The feature, badge, documentation and check icons are Material icons, drawn as inline
SVG from the glyphs of the font Flutter bundles
(`tool/src/material_icons.dart`, Apache 2.0), and the mark is `web/favicon.svg`'s. The text is the Roboto the image
bundles for the app (`/assets/fonts/fallback/Roboto-Regular.ttf`, there because the Dockerfile builds with
`--no-web-resources-cdn`), loaded from the same origin. The plans' prices come from the pricing page's script, and a
pair of radio buttons chooses monthly or yearly without a script where the browser supports `:has()`; elsewhere the
monthly prices show, without the choice. The waiting list's form is hidden in the page and shown by its script,
`/static-pages/waiting-list.js`, which sends it to `POST /api/waiting-list` on `HEIMDALL_API_BASE_URL` (in
`connect-src` already) and shows the API's answer, a 429's wait or that the API could not be reached; without
JavaScript a note says to turn it on, or to write to the contact address. The page also names the seller and the
merchant of record as the terms do and gives the legal texts' contact address. The other five pages share its top
bar and footer. nginx serves it from an exact `location = /` with the headers and policy of §5.1, and redirects
`/index.html` to `/` with a 302, which browsers do not keep. The fallback and `/checkout` therefore serve the shell
as a file (`try_files … /index.html =404`): a bare `/index.html` at the end would be an internal redirect into that
redirect. Two things still open the app at `/`:

- **A calling application's `/?scope=<id>` hand-off.** The app takes the scope from the address on any route, so a
  request for `/` with a `scope` parameter gets the shell (the `$heimdall_home_document` map). Hand-offs should
  use `/login?scope=` (§2.2) all the same.
- **A tab that is signed in.** `/` is also the address of the app's home screen, so reloading it, or coming back to
  it from another site, loads the home page. Its one script, `/static-pages/home.js`, loaded before the page is
  drawn, looks for the app's session entry in the tab's session storage and, if there is one, replaces the page
  with `/login`, which takes a signed-in person home (or asks them to sign in again if the session has ended).
  Inside the app, navigation to `/` never reaches the server.

The installed web app starts at `/login` (`web/manifest.json`); its manifest `id` is `/`, the identity browsers
derived from the old start address `.`, so apps installed before keep theirs.

Check them after deploying: each prints `200` and its own title.

```bash
for page in '' pricing legal terms privacy refunds; do
  curl -s -o /tmp/page -w "%{http_code} " "https://<host>/$page"; grep -o '<title>[^<]*' /tmp/page
done
```

Serve the bundle under a sub-path by building with a base href:

```bash
flutter build web --release --base-href=/heimdall/
```

### 5.1 Security headers

The container image's [`docker/nginx.conf`](../../docker/nginx.conf) sends these headers; another
host should send the same (NFR-10).

| Header | Value | Why |
| --- | --- | --- |
| `Content-Security-Policy` | Enforced; see below | A second line of defence against injected script |
| `Referrer-Policy` | `no-referrer` on `/password-reset` and `/verify-email`; `strict-origin-when-cross-origin` elsewhere | The reset and verification pages are opened with a token in the URL. Elsewhere Google Identity Services asks for `strict-origin-when-cross-origin`, and a stricter policy would send it nothing. yggdrasil's edge (0.7.4 and later) passes it through; see below |
| `X-Frame-Options` | `DENY` | No framing, alongside `frame-ancestors 'none'` |
| `X-Content-Type-Options` | `nosniff` | |

**Referrer-Policy behind a proxy.** nginx's per-route value reaches the browser when the image is
served directly, and behind yggdrasil's Traefik from 0.7.4: the UI's routers carry the
`secure-headers-ui` middleware, which is the shared `secure-headers` set without `referrerPolicy`.
The edge still sends `Strict-Transport-Security: max-age=31536000; includeSubDomains` and
`X-Content-Type-Options: nosniff`, and removes `Server` and `X-Powered-By`.

Behind a proxy that does replace the header (yggdrasil before 0.7.4, whose `secure-headers` set
`strict-origin-when-cross-origin` on every response, or another proxy's security-headers
middleware), those two routes get the proxy's value. There the protection is that the
application removes a link token from the address as it starts, so the requests it makes afterwards
do not carry it.

> [!NOTE]
> Confirm after deploying. The first two commands each print exactly one line, ending
> `no-referrer`; the last prints one ending `strict-origin-when-cross-origin`. A second line means
> a proxy is adding its own header:
>
> ```bash
> curl -sI 'https://<host>/password-reset?token=x' | grep -i '^referrer-policy'
> curl -sI 'https://<host>/verify-email?token=x' | grep -i '^referrer-policy'
> curl -sI 'https://<host>/' | grep -i '^referrer-policy'
> ```
>
> The same responses carry `Strict-Transport-Security` and `X-Content-Type-Options: nosniff`, and no
> `Server` header. All of this was verified in production on 2026-10-20, with heimdall-ui 1.9.0
> behind yggdrasil 0.7.4.

The Content-Security-Policy below is that of every page except `/checkout`, the static pages of §5 included:
their stylesheet is inline (`'unsafe-inline'` in `style-src`), the pricing and home pages' scripts come from
`'self'`, and the pricing page's request goes to the API's origin in `connect-src`.

| Directive | Sources | For |
| --- | --- | --- |
| `default-src` | `'self'` | Everything not listed below |
| `script-src` | `'self' 'wasm-unsafe-eval' https://accounts.google.com/gsi/client` | The bundle; compiling CanvasKit's or skwasm's WebAssembly; Google Sign-In's library |
| `style-src` | `'self' 'unsafe-inline' https://accounts.google.com/gsi/style` | The engine and Google Sign-In inject `<style>` elements and style attributes; Google Sign-In's stylesheet |
| `connect-src` | `'self'`, the API's origin, `https://accounts.google.com/gsi/`, `https://*.googleusercontent.com`, `https://fonts.gstatic.com` | API calls; Google Sign-In's endpoints; Google profile pictures, which the engine fetches; the Noto fallback fonts the engine fetches for text the bundled Roboto has no glyphs for (emoji, CJK, Arabic and other scripts). The engine registers those bytes itself, so `font-src` needs no entry for them |
| `img-src` | `'self' data: https://*.googleusercontent.com` | Inline images; Google profile pictures shown as images |
| `font-src`, `manifest-src` | `'self'` | The bundled fonts (`--no-web-resources-cdn` bundles CanvasKit and Roboto) and the manifest |
| `frame-src` | `https://accounts.google.com/gsi/` | The Google Sign-In button and its prompts |
| `object-src`, `base-uri`, `form-action`, `frame-ancestors` | `'none'`, `'self'`, `'self'`, `'none'` | Nothing else may embed, re-base, post from or frame the page |

The API's origin is taken from `HEIMDALL_API_BASE_URL` when the image is built: the Dockerfile
replaces the `@HEIMDALL_API_ORIGIN@` placeholder in `nginx.conf`, and refuses to build when the URL is
not an absolute `http(s)` URL with a plain host name. On the VPS it is the page's own origin, and the
entry repeats `'self'`.

The policy was verified against release builds, CanvasKit and `--wasm` alike, served by the image's
nginx with headless Chromium: the sign-in screen, Google Sign-In's button, a sign-in request to an API
on another origin, an API answer in emoji, CJK and Arabic (its fallback fonts load from
`fonts.gstatic.com` and render), the reset and verification links, and the not-found screen, with no
violation. Without `https://fonts.gstatic.com` in `connect-src` such text renders as empty boxes.
`'unsafe-inline'` in `style-src` is required; without it the engine's own styles are refused. No
worker source is listed: neither renderer starts a worker on a page that is not cross-origin isolated,
which this one is not, so skwasm runs single-threaded. Google profile pictures were not exercised. Before
widening the policy, check the browser console for `Refused to …` messages, and add the narrowest
source that silences them.

`flutter run` serves without these headers, so a development session runs without the policy.

### 5.2 The checkout page's policy

The payment provider's hosted checkout (Paddle.js, for Paddle) runs on one document, `/checkout`. Because that
script runs in the same origin as the tab's session storage, this is an accepted trust extension limited to that
one page, like Google Sign-In's script (NFR-04, NFR-10). Billing reaches
it by full navigation, so nginx gives it its own `location = /checkout` that serves `index.html` with every header
above and the policy above **plus** the provider's sources, and no other page allows them. For Paddle the additions
are:

| Directive | Added for Paddle | For |
| --- | --- | --- |
| `script-src`, `style-src` | `https://cdn.paddle.com` | Paddle.js and its stylesheet |
| `frame-src` | `https://buy.paddle.com`, `https://sandbox-buy.paddle.com` | The checkout's frame, by environment |
| `connect-src`, `img-src` | `https://*.paddle.com` | Paddle.js's calls and the images it shows |

The list was written from Paddle's documentation; a source the browser console reports as blocked (`Refused to
…`) on `/checkout` is added there, narrowly, after homologation. The location repeats every header because nginx
does not inherit `add_header` into a location that declares its own: **keep it in step with the policy above.**
`test/docker/nginx_conf_test.dart` fails when the fallback, the home page, the static pages of §5 and `/checkout`
stop sending the same headers, when the home page's or the static pages' policy is not the fallback's, when
`/checkout`'s drops one of its sources, or when the fallback or `/checkout` would reach the shell by an internal
redirect instead of as a file.
The Dockerfile replaces `@HEIMDALL_API_ORIGIN@` in both.

### 5.3 Changing the payment provider

The provider is replaceable: Billing, the repositories and the public page talk to the API and to a
provider-neutral port, `HostedCheckout`, and an architecture test fails when anything else names a provider. Adding
a second provider (or replacing Paddle) in the UI means:

1. **Its folder.** `lib/features/checkout/<name>/`, with a class that implements `HostedCheckout`
   (`lib/features/checkout/domain/hosted_checkout.dart`): `configured` says whether the build can open a checkout,
   and `open` opens the checkout of the transaction the page's address names, sends the customer to the success
   address when they have paid, and calls `onClosed` when they close it without paying. Everything the provider's
   script needs, including a stub for the targets that are not the web, stays in this folder. The name is the
   same short, lowercase name the API's provider has, which is what `HEIMDALL_BILLING_PROVIDER` holds.
2. **Its selection.** One new branch in `lib/features/checkout/checkout_providers.dart`, the only place that
   chooses a provider.
3. **Its settings.** In `lib/core/config/app_config.dart`, a `<name>ClientToken`-style getter for each value it
   reads, with its `String.fromEnvironment('HEIMDALL_<NAME>_…')` key; in the `Dockerfile`, an `ARG` for each and a
   matching `--dart-define`; in yggdrasil's `stacks/heimdall-ui.yml`, the build arguments, and its env examples;
   and in §2 of this document and `config/local.json.example`. Name them `HEIMDALL_<NAME>_…`; a value whose name
   ends in `TOKEN` is set with `--no-secret` when it is public.
4. **Its sources.** The provider's script, stylesheet, frame and connection origins in nginx's
   `location = /checkout` (§5.2) and in the table there. Do not add them to the policy of the other pages.
5. **Its place in the test.** Add its name to `_providers` in
   `test/architecture/billing_provider_isolation_test.dart`: the test then fails for any file outside
   `lib/features/checkout/<name>/`, `checkout_providers.dart` and the settings lines of `app_config.dart` that
   names it. Its own tests go under `test/features/checkout/<name>/`.
6. **The bundled legal texts.** `assets/legal/terms_of_service.md` and `assets/legal/refund_policy.md` name Paddle
   as merchant of record (with a link to its buyer terms), and `assets/privacy/privacy_notice.md` names it in §5
   and its version table. Update the terms and the refund policy, and refresh the privacy notice from the API's
   with `tool/refresh_privacy_notice.dart` (the API owns it). The static pages of §5 are written from these
   texts, but their footer, the pricing page's note, the home page's seller section and two descriptions name Paddle in
   `tool/src/static_pages.dart`: change those too. The legal test
   `GivenTheTexts_WhenRead_ThenEachNamesPaddleAsMerchantOfRecord` pins the name, so change its expectation too;
   the isolation test scans only `lib/`.
7. **The existing subscriptions.** They live at the provider that took them and Heimdall cannot move them; cancel
   them at the old provider, and expect customers to check out again. That is the API's to explain, with the
   query that lists them: see *Changing the payment provider* in the
   [Heimdall API Operations & Infrastructure](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Operations%20%26%20Infrastructure%20Document.md)
   (§0.3), whose checklist this one is the UI's part of. The API's and the UI's providers must be changed together.

Billing, the plan picker, `GET /api/plans` and the public page need no change.

---

## 6. Desktop and Android distribution

- **Windows and Linux** builds are unsigned by default. Signing and packaging (MSIX, AppImage, deb)
  are deployment decisions and are not part of this repository.
- **Android** release builds are signed with a keystore held outside the repository, read from the
  environment variables `HEIMDALL_UI_KEYSTORE_PATH`, `HEIMDALL_UI_KEYSTORE_PASSWORD`,
  `HEIMDALL_UI_KEY_ALIAS` and (optionally, defaulting to the keystore password)
  `HEIMDALL_UI_KEY_PASSWORD`, or from a git-ignored `android/key.properties` with the keys `storeFile`,
  `storePassword`, `keyAlias` and `keyPassword`. When none is set, `flutter build apk --release` signs
  with the debug key and prints a warning in its output (at Gradle's error level, so Flutter's quiet
  Gradle run shows it); that APK is suitable for testing and not for distribution. A partial
  configuration, or a keystore that does not exist, fails the release build. `ci/release-build.sh` maps
  the Jenkins credentials `heimdall-ui-android-keystore` (the keystore, base64-encoded, decoded to a file in
  a temporary directory), `heimdall-ui-android-keystore-password`, `heimdall-ui-android-key-alias` and
  `heimdall-ui-android-key-password` to those variables; they are bound only on the release build. Without
  them it warns and produces a debug-signed file named `heimdall-ui-android-<version>-debug-signed.apk`.
- No target auto-updates. Distribution and update are the operator's responsibility.

---

## 7. Refreshing the API client

The generated client tracks `api/heimdall.json`, a committed snapshot of the API's specification.
When the API changes:

```bash
dart run tool/refresh_openapi.dart ../heimdall-api/docs/openapi/heimdall.json
```

```bash
dart run tool/generate_api_client.dart
```

The generator also rewrites every path parameter of the generated clients to go through a small
`_pathSegment` helper, which percent-encodes it as one segment and refuses `.`, `..` and the empty
string: retrofit would otherwise interpolate an id as it is, and an id holding `/` or `?` would reach
a different endpoint.

Commit the refreshed specification together with the regenerated client. CI regenerates and fails if
the committed output differs, so the two cannot drift apart.

The privacy notice shown at `/privacy` is the API's own `docs/requirements/Privacy Notice.md`,
bundled verbatim as `assets/privacy/privacy_notice.md`. When the API publishes a new version, copy it
from the API's `main`:

```bash
dart run tool/refresh_privacy_notice.dart "https://raw.githubusercontent.com/artur-rios/heimdall-api/main/docs/requirements/Privacy%20Notice.md"
```

`https://<host>/privacy` is the **Application privacy policy link** on Google Auth Platform's
Branding page.

---

## 8. Continuous integration

Jenkins runs these checks (`yggdrasil.yml`, scripts under `ci/`) on every pull request into `develop` or
`main`:

| Check | What it does |
| --- | --- |
| `analyze-and-test` | `dart format --set-exit-if-changed`, `flutter analyze`, `flutter test --coverage` (keeps `coverage/lcov.info`, no threshold) |
| `build-web` | `flutter build web --release` |
| `api-client-drift` | Regenerates the client and fails if the committed output differs |
| `branch-policy` | Checks the branching model described in [CONTRIBUTING.md](../../CONTRIBUTING.md#branching-model), and that a release's `pubspec.yaml` says its version |

The release files are built when a release pull request is merged: `ci/release-build.sh` on the release
agent (web zip, Linux tarball, signed Android package) and the `Release Windows` workflow
(`release-windows.yml`, dispatched on the tag, on the GitHub copy) for the Windows zip. There is no scheduled
build.

CI never receives a real API base URL: the analyze-and-test job needs none, and the build jobs use
the default so that no deployment address is exposed in a public log.

The web container image (see the README's *Container image (web)*) is built and deployed by the
self-hosted Jenkins in [yggdrasil](https://github.com/artur-rios/yggdrasil), which builds the repository's
`Dockerfile` (Jenkins does not read a `Jenkinsfile` from the repository): a push to
`develop` deploys to development, a pushed `release/x.y.z` branch to homologation, and its pull
request into `main` to production once every check passes (§2.2) — see
[CONTRIBUTING.md](../../CONTRIBUTING.md#releasing).

---

## 9. Runtime behavior worth knowing

- **The token is the only stored state**, held in the platform's secure storage. Signing out deletes
  it. A challenge token is never stored.
- **On the web the token lives in the tab's session storage.** It is kept per tab and not shared:
  other tabs sign in on their own, and signing out clears it. A reload keeps the session, and so may
  a tab the browser brings back: a duplicated tab starts with a copy of the original's session
  storage, and reopening a closed tab or restoring the browser's last session can restore it too.
  On a shared machine, signing out is what ends the session; closing the tab may not. The token is
  encrypted there, but its key is kept in the same storage, so it is not protected from scripts
  running on the UI's own origin: what limits it on the web is the token's own lifetime.
- **An older build's token is removed.** Builds before per-tab sessions kept the token in local
  storage, beside the raw key it was encrypted with. Start-up on the web removes both, so it does not
  linger there until it expires.
- **Reset and verification links lose their token at start-up.** On the web the UI keeps the
  `token` of a `/password-reset` or `/verify-email` link in memory and removes it from the address,
  so neither the history entry nor the Referer of a later request carries it. Reloading the page
  afterwards drops it, and the link has to be opened again. Once used (a password set, or any answer
  to the verification) it is forgotten, so going back to the screen does not send it again.
- **Theme mode** is the only other persisted preference, in `shared_preferences`.
- **A `401` to any request made under the session** clears it and returns the user to sign-in; a
  session cannot outlive the API's opinion of its token. The exception is a `401` refusing a password
  or code typed into the request (a wrong second factor, or the password asked for to disable
  two-factor): that is the person's to correct, and the session is left alone.
- **A secure store the platform cannot use** — on Linux, a Secret Service keyring that is not
  running or is locked — means no session: start-up settles on sign-in, and signing in says the
  session could not be stored. On Android the app opts out of auto backup, so a restored device never
  holds a token it cannot decrypt.
- **Nothing is cached across launches.** Every listing is fetched from the API, paginated by it.
- **A session that ends takes what it showed with it.** Every screen's state is reset when the
  session ends, and an answer to a request made before that is dropped when it arrives, so the next
  person to sign in on the device starts from nothing.

---

## 10. Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Every request fails on the web target while the API is reachable in a browser | The API does not permit the bundle's origin by CORS — locally, the page is not on `http://localhost:8081`; deployed, the base URL is not the UI's own origin (§2.2) |
| Sign-in succeeds, then every subsequent request answers `401` | The API base URL points at a different deployment from the one that issued the token |
| The Google control never appears | No `HEIMDALL_GOOGLE_CLIENT_ID` was supplied at build time, or the scope has Google Sign-In switched off |
| A deep link 404s in production but works locally | The static host is not falling back to `index.html` |
| Reloading the app's home screen shows the public home page | The tab holds no session (it was signed out, or is a new tab): the page's **Sign in** opens the app. Otherwise `/static-pages/home.js` did not load, or the app's session entry changed name: see `SecureTokenStore.webSessionEntry` |
| `flutter build linux` fails on a fresh machine | The apt packages in §3 are not installed |
| `flutter build linux` fails with `required packages were not found: libsecret-1` | `libsecret-1-dev` is missing — it is a plugin dependency, not part of Flutter's generic desktop list |
| `flutter build windows` fails with `Cannot open include file: 'atlstr.h'` | The C++ ATL component is missing from Visual Studio (see §3) |
| `flutter build apk` fails after `flutter doctor` flags the Android toolchain | `cmdline-tools` is missing, or the SDK licences were never accepted (see §3) |
| `flutter build apk` fails with `Failed to find target with hash string 'android-37'` | The API 37 platform is not installed — `sdkmanager --install "platforms;android-37.0"` |
| A plugin module fails with `Could not close incremental caches in ...caches-jvm` | Kotlin incremental compilation; `kotlin.incremental=false` in `android/gradle.properties` turns it off, and is already set |
| **Subscribe** works but `/checkout` says "Checkout isn't set up here." | The build has no `HEIMDALL_BILLING_PROVIDER`, or lacks the provider's token or environment (§2) |
| `/checkout` says "The secure checkout couldn't be loaded." | The provider's script is blocked or slow; check the browser console for a `Refused to …` message, which names a source to add to `/checkout`'s policy (§5.2) |
| CI fails on `api-client-drift` | The specification changed without the client being regenerated, or the reverse |

---

## 11. References

- [Technology Stack Document](Technology%20Stack%20Document.md)
- [Development Workflow Document](Development%20Workflow%20Document.md)
- [System Requirements Document](System%20Requirements%20Document.md)
- [Heimdall API Operations & Infrastructure](https://github.com/artur-rios/heimdall-api/blob/main/docs/requirements/Operations%20%26%20Infrastructure%20Document.md)
