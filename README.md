# Adyen Session Playground

A single-file, zero-build dev tool for running an [Adyen
Sessions-flow](https://docs.adyen.com/online-payments/build-your-integration/sessions-flow/)
card payment through the [Adyen Web Drop-in](https://docs.adyen.com/online-payments/build-your-integration/?platform=Web&integration=Drop-in)
straight from your browser.

Paste a **session id** + **session data** that your backend created with `POST /sessions`,
add your public **client key**, pick the **environment** and **country code**, and the
Drop-in renders the card form. On completion the **session id** and **session result** are
shown as one-click-copyable fields, ready to feed into your backend's
`GET /sessions/{id}?sessionResult={sessionResult}` verification call.

Useful for exercising your Adyen session-creation endpoint end to end without building a
full frontend first.

## Scope

- **Card payments only** — only the `Card` component is registered with the Drop-in.
- **Session-agnostic** — the amount, tokenization/zero-auth behaviour and allowed payment
  methods are all properties of the session, set server-side when you create it. This page
  just runs whatever card session you give it.
- **No secrets in the browser** — only the public client key is entered here; your Adyen
  API key never touches this page.

## Usage

Adyen blocks requests from `file://` origins (they send origin `null`, which can't be
allow-listed), so serve the page over `http://localhost`:

```bash
python3 -m http.server 8080
# or: npx serve -l 8080
```

Then open <http://localhost:8080/>.

### Allowed origins

Add the origin you serve from (e.g. `http://localhost:8080`) to your client key's
**Allowed origins** in the Adyen Customer Area:
Developers → API credentials → *your client key* → Allowed origins.

### Inputs

- **Session ID** / **Session Data** — returned by your backend when it creates an Adyen
  session (`POST /sessions`). Sessions are short-lived and single-use, so generate fresh
  values per attempt.
- **Client Key** — public Adyen client key (`test_…` / `live_…`). Safe in the browser.
- **Environment** — `test` or `live`.
- **Country Code** — ISO 3166-1 alpha-2 (e.g. `GB`, `US`, `AU`). Required by the Drop-in
  to decide which payment methods to render.

### Prefilling via URL params

Any field can be prefilled from the query string (param names match the field names):

```
http://localhost:8080/?session-id=CS…&session-data=…&client-key=test_…&environment=test&country-code=GB
```

Note that putting `session-data` in the URL leaks it into server access logs — prefer
pasting it into the field.

## How it works

- Adyen Web v6, loaded as a single-file browser ES module via jsDelivr's `+esm` bundle;
  the stylesheet is served from the same CDN. No build step, no dependencies, no install.
- Test cards: <https://docs.adyen.com/development-resources/testing/test-card-numbers/>

## License

MIT — see [LICENSE](LICENSE).
