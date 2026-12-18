# sati.cc.cd

Free, instant `*.sati.cc.cd` subdomains for SATI Vidisha student projects, portfolios, and hackathon demos—hosted on GitHub Pages and routed through Cloudflare.

> **Disclaimer:** Independent, unofficial student project. Not affiliated with, endorsed by, or an official platform of Samrat Ashok Technological Institute (SATI), Vidisha.

**Live site:** [sati.cc.cd](https://sati.cc.cd) · [Guides](https://sati.cc.cd/#guides) · [Discussions](https://sati.cc.cd/#giscus) · [FAQs](https://sati.cc.cd/#faqs) · [Privacy](https://sati.cc.cd/#privacy)

---

## Features

- **Instant claiming:** No manual approval queue—sign in, pick an available handle, and go live over HTTPS right away.
- **College-verified accounts:** Uses Google Workspace OAuth (`openid email` scopes only) restricted to verified `@satiengg.in` accounts.
- **Self-service controls:** Update your target `https://*.github.io` URL, edit project details, or release an active subdomain anytime.
- **Beginner-friendly guides:** Step-by-step walkthroughs covering creating `index.html`, uploading via the browser, enabling GitHub Pages, fixing relative paths (`./`), and exporting React, Vite, or Next.js static builds.
- **Built-in community board:** Campus announcements, setup help, and project showcases powered by Giscus (GitHub Discussions).
- **Clean theming:** Dark and warm light modes with responsive desktop and mobile navigation.

## Quick Start

1. Build a static site (a single `index.html` file is enough) and upload it to a public GitHub repository—on standard free GitHub accounts, GitHub Pages generally requires a public repo.
2. Open **Settings → Pages** in your repo, select **Deploy from a branch** (`main`, `/(root)`), and wait about 1–2 minutes for your `https://username.github.io/...` URL.
3. Visit [sati.cc.cd](https://sati.cc.cd), sign in with your `@satiengg.in` Google account, check an available handle, paste your GitHub Pages URL, and claim it.

New to making websites? Start with the [Guides tab](https://sati.cc.cd/#guides).

## Rules & Limits

- **Subdomain format:** Lowercase letters, numbers, and hyphens only (`2–24` characters; no leading or trailing hyphens, no spaces).
- **Quota:** `1` subdomain per verified `@satiengg.in` account by default (email `contact@sati.cc.cd` if you need an extra handle for another live project).
- **Allowed hosts:** Static frontends hosted on `https://*.github.io` only (backends, databases, and server-side logins need separate hosting).
- **Reserved & blocked handles:** Institutional roles, departments, official SATI clubs, system names, impersonation combinations (such as `erp-*`, `hod-*`, or `sati-*`), and abusive, NSFW, or phishing terms are blocked automatically.
- **Permanent backup:** Because `sati.cc.cd` runs on a third-party DNSHE registration, keep your underlying `https://username.github.io/...` URL saved on your resume or README.

## How It Works

```text
*.sati.cc.cd → Cloudflare Wildcard DNS → sati-router Worker → Cloudflare D1 → https://*.github.io
```

| Component | Role |
| :--- | :--- |
| **Cloudflare Pages** | Serves the single-file portal frontend (`index.html`) directly from this repository. |
| **Cloudflare Worker (`sati-router`)** | Handles wildcard `*.sati.cc.cd` HTTPS proxying, Google OAuth + PKCE (`S256`), `/api/*` endpoints, and server-side handle restrictions. |
| **Cloudflare D1** | SQLite database storing claimed handles, target URLs, sessions, bans, and private ownership links with atomic uniqueness. |
| **GitHub Pages & Giscus** | Students host their own static code; campus discussions run in this repository's GitHub Discussions tab. |
| **Cloudflare Email Routing** | Forwards `contact@`, `report@`, and `abuse@sati.cc.cd` to the maintainer inbox. |

## Security & Privacy

- **Strict proxy allowlist:** Only read-only (`GET`/`HEAD`) requests to `https://*.github.io` targets are proxied; nested subdomains (such as `a.b.sati.cc.cd`) are rejected, and `www.sati.cc.cd` redirects (`301`) to `sati.cc.cd`.
- **Cookie isolation:** The portal session cookie (`sati_session`) is host-only to `sati.cc.cd` (`HttpOnly`, `Secure`, `SameSite=Lax`). Incoming `Cookie` headers are stripped before reaching student sites, outgoing `Set-Cookie` / `Set-Cookie2` headers are stripped on responses, and `X-Content-Type-Options: nosniff` is applied.
- **Private ownership records:** Verified `@satiengg.in` emails and Google account IDs are stored privately in Cloudflare D1—never exposed publicly—solely to enforce per-account limits, enable self-service edits/releases, and moderate misuse. Data is not sold or used for marketing.
- **Moderation & takedowns:** Reported subdomains can be flagged for review or suspended immediately, along with banning the owning account from future claims. Flagged or suspended entries cannot be self-deleted.

Read the full note at [sati.cc.cd/#privacy](https://sati.cc.cd/#privacy).

## Repository Contents

- `index.html` — The 5-tab portal (`Register`, `Guides`, `Giscus`, `FAQs`, `About`).
- `og-preview.png` — Social preview image (`1200×630`).
- `README.md` — Project overview, quick start, and rules.

*(Backend routing logic, database schema, OAuth secrets, and moderation credentials live in Cloudflare—never commit secrets or user data dumps to this public repository.)*

## Contact

- **General queries, limits & privacy:** [contact@sati.cc.cd](mailto:contact@sati.cc.cd)
- **Technical support (routing, SSL, broken proxies):** [report@sati.cc.cd](mailto:report@sati.cc.cd)
- **Report misuse (impersonation, spam, takedowns, appeals):** [abuse@sati.cc.cd](mailto:abuse@sati.cc.cd)

You can also ask setup questions or suggest a new guide in the **Discussions** tab of this repository.

## Acknowledgments

Thanks to [DNSHE](https://dnshe.com), [GitHub](https://github.com), and [Cloudflare](https://cloudflare.com) for the domain, hosting, and edge infrastructure that make `sati.cc.cd` possible.
