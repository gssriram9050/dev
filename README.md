# Portfolio — Dark-Only Hybrid Theme Preview

A single-file static portfolio redesign showcasing a **Dark-Only Hybrid Theme** combining **Dark Bento Grid**, **Glassmorphism**, and **Dark Neumorphism** for **Sriram G S**.

- **Live Production Site:** [https://gssriram.live](https://gssriram.live)

## Design System (Pure Vanilla CSS)

- **Dark Bento Grid Foundation:** Deep charcoal canvas (`#09090B`) with subtle ambient radial gradients and structured Bento card surfaces (`#18181B`) framed by crisp `1px solid rgba(255, 255, 255, 0.08)` borders and overhead `inset 0 1px 0 rgba(255, 255, 255, 0.12)` highlights.
- **Glassmorphism Overlays:** Frosted translucent glass (`rgba(24, 24, 27, 0.65)` + `backdrop-filter: blur(16px)`) on the sticky navbar, hero card, mobile drawer, featured highlight cards, certificate preview modal, and footer.
- **Dark Neumorphism Controls:** Tactile mid-dark slate (`#1E2028`) controls with dual shadows (`#15161C` / `#272A34`) for nav pills, filter tabs, buttons, and action chips, plus `inset` recessed shadows for the certificate search input, active tabs, pressed states, and progress bars.

## Architecture & Highlights

- **Zero-build single-file setup:** Pure HTML, CSS, and vanilla JavaScript inside `index.html`—no frameworks, bundlers, build tools, or local asset files.
- **Deployment ready:** Drop-in compatible with **GitHub Pages** and **Cloudflare Pages**.
- **SEO & integration ready:** Preserves all meta/Open Graph/Twitter tags, structured JSON-LD schemas, 55 interactive credentials with search/tier filtering and modal preview, and `#hero-tagline` / `hero_tagline` sync hooks.

## Repository Structure

```text
.
├── index.html   # Self-contained Dark-Only Hybrid portfolio (HTML/CSS/JS)
└── README.md    # Project overview and design notes
```
