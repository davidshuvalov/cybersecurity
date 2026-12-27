# cybersecurity

A friendly "phishing test" you send to someone you know. Whoever clicks lands on
an education page that reveals the joke and teaches how to spot and handle
phishing scams (Australian contacts).

## Pages

- **`index.html`** — the partner landing page. This is the original link. It shows
  "you clicked the link", runs a short scam-or-legit quiz, and explains what to do
  after clicking a real phishing link.
- **`flamecheck.html`** — the friend version. A clearly fictional parody dating
  app called **FlameCheck** (no real brand, no login fields, no personal-data
  collection). Supports `?name=Alex` for the clicker and optional
  `?partner=Sam` for their spouse or partner (falls back to “your partner”).
  After a short "Loading match…" beat it stamps **GOTCHA — PRANK**, teases how
  fast they clicked, offers a pre-filled apology note, then runs a visual
  scam-or-legit quiz. A 4/5 or 5/5 score unlocks a downloadable certificate.
- **`screenshots.html`** — the gossip / betrayal friend version. A clearly
  fictional parody card called **The Tea Receipt** (no real messaging app, no
  login fields, no personal-data collection). Supports `?name=Alex` for the
  clicker and optional `?about=Jess` for the person who was supposedly talking
  smack (falls back to “your friend”). After a short "Loading screenshots…"
  beat it stamps **GOTCHA — PRANK**, then offers the same apology card, visual
  quiz and certificate as FlameCheck.
- **`send.html`** — the sender console ("The Bait Shop"). Opens in
  **FlameCheck (Cheating)** by default, with **Gossip / Betrayal** and
  **Partner** still available. Pick a tone, shuffle for a randomised opener
  with the link baked in, then copy it, copy a masked HTML hyperlink for Gmail
  or Outlook, or open WhatsApp / email to send it **from your own phone**. In
  FlameCheck mode, **Their partner's name** bakes `?partner=` into the
  FlameCheck link. In Gossip mode, **Who was 'talking'** bakes `?about=` into
  the Tea Receipt link. **Masked link text** sets the hyperlink words (default
  “See it here”). Mode and masked link text are remembered in the browser.
  **Preview link** opens the personalised page, and **Copy subject** copies the
  email subject.

Live (once GitHub Pages is on):

- Partner landing page: https://davidshuvalov.github.io/cybersecurity/
- Friend FlameCheck page: https://davidshuvalov.github.io/cybersecurity/flamecheck.html
- Friend Tea Receipt page: https://davidshuvalov.github.io/cybersecurity/screenshots.html
- Sender console: https://davidshuvalov.github.io/cybersecurity/send.html

## Sending a masked email link

On `send.html`, **Copy** grabs the raw URL. **Copy masked link (HTML)** copies
rich text such as `<a href="…">See it here</a>` (or whatever you typed in
**Masked link text**) plus a plain-text fallback. **Copy subject** copies the
email subject so you can paste subject and masked link into Gmail or Outlook.
**Preview link** opens the exact personalised URL in a new tab. Paste the
masked link into Gmail or Outlook and the raw GitHub URL stays hidden behind
your custom hyperlink text. **WhatsApp** and **Open in Email** open ready to
send with the current opener and link. The selected mode and masked link text
stay saved in `localStorage` between visits.

Use this only with people you know, and only as a joke that immediately reveals
itself on the landing page.

## Instant email click alerts (about 1 minute)

`flamecheck.html` and `screenshots.html` can email you when a mate opens the page.
The public repo never stores your email address. You paste an **opaque endpoint
URL** instead.

1. Create a form endpoint with [FormSubmit.co](https://formsubmit.co) or
   [Formspree](https://formspree.io) using your email on *their* site.
2. Copy the ajax / form URL they give you:
   - FormSubmit: `https://formsubmit.co/ajax/<your-token>`
   - Formspree: `https://formspree.io/f/<your-id>`
3. Open `flamecheck.html` or `screenshots.html` and set the constant at the top of the `<script>`:

   ```js
   const ALERT_ENDPOINT = "https://formsubmit.co/ajax/<your-token>";
   ```

4. Commit and push. Leave `ALERT_ENDPOINT` as `""` to keep alerts off.

When the endpoint is set, the page sends one silent `POST` with only:

```json
{ "name": "Alex", "partner": "Sam", "page": "FlameCheck", "clickedAt": "2026-12-27T00:00:00.000Z" }
```

or, from the gossip page:

```json
{ "name": "Alex", "about": "Jess", "page": "Gossip", "clickedAt": "2026-12-27T00:00:00.000Z" }
```

If no `?name=` is present, `name` is `"Someone"`. `partner` is included only
when `?partner=` is present. `about` is included only when `?about=` is
present. The page does not collect IP addresses, user agents, cookies, or any
other visitor personal data. An empty, blocked, or offline endpoint fails
silently.

FormSubmit sends a one-time activation email the first time the endpoint is
used; click that link so later alerts arrive.

## Notes

No backend of our own, no SMS gateway. Optional click alerts go only to the
FormSubmit or Formspree endpoint you paste in. It is one person messaging
someone they know — not a bulk or anonymous sender — and the link only ever
leads to the education page.
