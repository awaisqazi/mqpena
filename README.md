# mqpena.com

Personal site for Margarita Quiñones-Peña: founder and executive director of
The Latina Sweat Project, senior technical product manager, author. A single
long-scroll editorial profile + résumé, built as a real-world networking tool
(floating business card with QR + vCard, chat-style contact widget, print
resume, mobile highlight reel).

Built with [Astro](https://astro.build). No other runtime dependencies.

## Develop

```sh
npm install
npm run dev        # http://localhost:4321
```

## Build

```sh
npm run build      # output in dist/
npm run preview    # serve the built site locally
```

## Domain

The production domain is **https://mqpena.com** (decided 2026-07; owner is
registering it). If it ever changes, update all three of these together:

1. `astro.config.mjs` → `site`
2. `src/layouts/Layout.astro` → `SITE_URL` const (drives canonical, OG/Twitter
   URLs, the Person JSON-LD, and the share/QR page URL read at runtime from the
   canonical tag)
3. `public/margarita.vcf` → the `item1.URL` Profile line

Then regenerate the business-card QR code so it points at the new domain:

```sh
npx --yes qrcode -t svg -o public/images/margarita-qr.svg "https://mqpena.com"
```

## Chat contact widget

The "Say hola" chat widget posts submissions to a Google Form. Its
configuration lives in one const near the top of the `<script>` block in
`src/pages/index.astro` (search for `CHAT_FORM`): the form `action` URL plus
the `entry.*` field IDs for intent, message, name, email, phone, and context.
If `action` contains the string `PLACEHOLDER`, the network call is silently
skipped (safe mode for rewiring).

## Bot protection

The chat's final submission is gated by a Cloudflare Turnstile widget
("mqpena chat", Managed mode; allowed hostnames include mqpena.com,
www.mqpena.com, awaisqazi.github.io, localhost, and 127.0.0.1 so dev works).
The public sitekey lives next to `CHAT_FORM` in `src/pages/index.astro`
(`const TURNSTILE`). The script is lazy-loaded on first chat open, the widget
renders as a chat bubble right before the POST, retries once on error, and
falls back to a direct Google Form link if the check fails twice or the
script never loads (5s timeout), so no lead is ever lost.

This is a client-side gate only: the token is not verified anywhere and is
not sent with the form POST. Real verification needs a server-side proxy
(e.g. a Cloudflare Worker) that calls Turnstile's siteverify with the secret
key stored in the gitignored `.env` (`TURNSTILE_SECRET_KEY`) and then
forwards the submission to the Google Form.

## Content rules (owner requirements)

- No em-dashes anywhere in copy.
- Never describe her as an "engineer at Microsoft": she is an industrial
  engineer by training and a product leader at CDW specializing in Microsoft
  cloud technologies.
- Never publish her personal phone, personal email, or home address. Contact
  is LinkedIn + the chat widget + The Latina Sweat Project site only.
