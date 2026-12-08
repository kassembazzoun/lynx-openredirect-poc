# Lynx open-redirect PoC (authorized bug-bounty test)

Benign, self-contained proof-of-concept for a `CWE-601` open redirect via TikTok's Lynx
`app.openBrowser` bridge on the first-party signed "Recover account" page.

- `index.html` — demo lure page. Builds a `tiktok://lynxview?...&urlAgeAppeal=<this-origin>/landed.html`
  deeplink. Tapping it launches TikTok's signed Recover-account page; tapping "Verify now" opens the
  external browser on `landed.html`.
- `landed.html` — a benign placeholder standing in for where an attacker would host a phishing clone.
  **Collects nothing.**

Not affiliated with or endorsed by TikTok / ByteDance. For authorized security testing only.
