<div align="center">

# Sriram G S

**Software Developer & Competitive Programmer**<br>
B.Tech Information Technology · Karpagam College of Engineering

[![Live site](https://img.shields.io/badge/Live-gssriram.is--a.dev-191919?style=for-the-badge)](https://gssriram.is-a.dev)

![HTML5](https://img.shields.io/badge/HTML5-191919?style=flat-square&logo=html5)
![CSS3](https://img.shields.io/badge/CSS3-191919?style=flat-square&logo=css)
![JavaScript](https://img.shields.io/badge/JavaScript-191919?style=flat-square&logo=javascript)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-191919?style=flat-square&logo=cloudflarepages)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-191919?style=flat-square&logo=cloudflareworkers)
![Apps Script](https://img.shields.io/badge/Apps_Script-191919?style=flat-square&logo=googleappsscript)

</div>

> [!NOTE]
> This repository is a **showcase and architecture overview** of my personal portfolio. It is not a starter template or a setup guide for reuse.

---

## Overview

A dark, editorial portfolio on a `#191919` canvas, set in Inter. It is hand-written HTML, CSS and JavaScript with no framework and no build step.

## Routes

One document, nine clean URLs. A client-side router swaps views and updates the title and canonical link.

| Route | View |
|---|---|
| `/` | Home |
| `/education` | Education |
| `/research` | Research |
| `/projects` | Projects |
| `/experience` | Experience |
| `/profiles` | Coding and professional profiles, with search |
| `/achievements` | Achievements |
| `/certificates` | Certifications, with search and filters |
| `/contact` | Contact form |

`_redirects` serves each route on Cloudflare Pages and sends `/about` to `/`. Unknown paths get a matching dark `404.html` that returns visitors home.

## Architecture

```mermaid
flowchart LR
    V([Visitor]) --> P[Cloudflare Pages<br/>static site]
    P -->|HTTPS POST| W[Cloudflare Worker<br/>origin check and validation]
    W -->|shared secret| A[Google Apps Script<br/>mail relay]
    A --> O([Owner alert])
    A --> R([Auto-reply to sender])
    P -.->|on failure| M([Visitor's mail app])
```

## Contact pipeline

| Layer | Responsibility |
|---|---|
| **Browser** | Checks input, shows sending and result states, renders status messages as plain text |
| **Worker** | Allows only the `https://gssriram.is-a.dev` origin, handles CORS preflight, enforces field limits and email format |
| **Apps Script** | Sends the owner alert and the auto-reply, and keeps the conversation threaded in both directions |
| **Fallback** | If delivery fails, the form offers a prefilled `mailto:` draft |

The relay is protected by a `CONTACT_SHARED_SECRET` held server-side. Secrets and the relay URL are never shipped to the browser or committed here. The origin allowlist restricts browsers; it is not authentication, since other clients can spoof the header.

## SEO and metadata

- Consistent `Page | Sriram G S` titles for each route
- Unified description, Open Graph and Twitter Card tags
- JSON-LD structured data
- `robots.txt`, `sitemap.xml` and `llms.txt` for search engines and AI crawlers

## Structure

```text
.
├── index.html      # All views, styles and scripts
├── 404.html        # Dark fallback page
├── _redirects      # Clean-route rules
├── robots.txt
├── sitemap.xml
├── llms.txt
├── profile.png
├── favicon.png
└── resume.pdf
```

---

<div align="center">

[Website](https://gssriram.is-a.dev) · [GitHub](https://github.com/gssriram9050) · [LinkedIn](https://linkedin.com/in/gssriramofficial) · [Codolio](https://codolio.com/profile/gssriram)

© Sriram G S

</div>
