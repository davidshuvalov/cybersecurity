# cybersecurity

A friendly family "phishing test". A partner sends their own partner a link; whoever
clicks lands on an education page that reveals the joke and teaches how to spot and
handle phishing scams (Australian contacts).

## Pages

- **`index.html`** — the landing page. This is the link you send. It shows "you clicked
  the link", runs a short scam-or-legit quiz, and explains what to do after clicking a
  real phishing link.
- **`send.html`** — the sender console ("The Bait Shop"). Pick a tone, shuffle for a
  randomised opener with the link baked in, then copy it or open WhatsApp to send it
  **from your own phone**.

Live (once GitHub Pages is on):

- Landing page: https://davidshuvalov.github.io/cybersecurity/
- Sender console: https://davidshuvalov.github.io/cybersecurity/send.html

## Notes

No backend, no SMS gateway, no personal data collected. It is one person messaging
someone they know — not a bulk or anonymous sender — and the link only ever leads to
the education page.
