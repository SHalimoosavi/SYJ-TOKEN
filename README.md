# SYJ Token website

Static GitHub Pages site for the planned native asset of SAYANJALI BLOCKCHAIN, developed by SAYANJALI NEXUS PRIVATE LIMITED. SYJ has not launched. The blockchain is in development, not production-ready or mainnet-ready. This site does not offer tokens for sale.

## Local preview

No build step is required. From the repository directory, run `python -m http.server 8000` (or `python3 -m http.server 8000` where appropriate), then open http://localhost:8000/ in a browser. This works on Linux, macOS, Windows and Android with Python installed. The site can also be opened directly as an HTML file, although HTTP is recommended for testing.

## Files

- `index.html`: semantic static content, styles, structured data and progressive-enhancement JavaScript.
- `assets/`: owner-provided token marks, company logos and social preview. The dark-background company logo is served as the owner-provided WebP; original PNG masters remain in the repository.
- `llms.txt`: concise project facts and primary sources.
- `sitemap.xml`, `robots.txt`: crawler discovery files.
- `LICENSE`: repository license.

## Claim sources

The following source files in [SAYANJALI BLOCKCHAIN](https://github.com/SHalimoosavi/SAYANJALI-BLOCKCHAIN) are the authority for engineering statements. Recheck against the current main branch before publishing updates.

| Website claim | Source |
| --- | --- |
| Independent Layer-1 project, company, Go production-track node, Python reference, active development | [README](https://github.com/SHalimoosavi/SAYANJALI-BLOCKCHAIN/blob/main/README.md) |
| Maximum protocol supply (720,000,000 SYJ) | [Productionization state](https://github.com/SHalimoosavi/SAYANJALI-BLOCKCHAIN/blob/main/docs/PRODUCTIONIZATION_STATE.md) |
| Not production-ready or mainnet-ready; test coins have no value | [README](https://github.com/SHalimoosavi/SAYANJALI-BLOCKCHAIN/blob/main/README.md) |
| V1 compatibility, V2 identity and nonces, V3 time rules and opt-in solo mining; full proposed V3 not activated | [Protocol matrix](https://github.com/SHalimoosavi/SAYANJALI-BLOCKCHAIN/blob/main/docs/PROTOCOL_VERSION_MATRIX.md) |
| PoW current; BFT finality not implemented | [Protocol matrix](https://github.com/SHalimoosavi/SAYANJALI-BLOCKCHAIN/blob/main/docs/PROTOCOL_VERSION_MATRIX.md) |
| Node tooling, networking, storage, genesis tooling, automated verification | [README](https://github.com/SHalimoosavi/SAYANJALI-BLOCKCHAIN/blob/main/README.md) |
| Historical milestones and planned readiness gates | [Master roadmap](https://github.com/SHalimoosavi/SAYANJALI-BLOCKCHAIN/blob/main/docs/ROADMAP_MASTER.md) |
| Founder and managing director; token pre-launch; tokenomics not finalised | Owner-provided project information; confirm before publication. |

No allocation, circulating supply, sale, price, vesting, test count, launch date or partnership is asserted. The protocol maximum is not a public distribution plan. The architecture flow is conceptual, not a live network visualization.

## Design and accessibility

The page uses static HTML, CSS and vanilla JavaScript. Core content and FAQ remain readable without JavaScript. The architecture animation is an inline SVG stroke animation; card tilt and scroll reveal use transform/opacity only. Motion is disabled or simplified when reduced motion is requested. Google Fonts is optional and falls back to system fonts when unavailable. The FAQ uses native disclosures.

## Verification and limitations

- GitHub Pages project paths use relative asset URLs; social metadata uses the canonical absolute URL.
- Company logo PNGs are retained at their original size and lazy-loaded; optimize them to WebP when a binary-capable workflow is available.
- The latest architecture/timeline/card implementation has not been independently browser-tested in this work session. HTML validation, JSON-LD validation, external link checking, Lighthouse mobile/desktop, keyboard navigation, contrast checks, and viewport checks at 320, 360, 768 and 1440px are **not run**. No Lighthouse scores are claimed.
- The prior site hardcoded a 250-test count, Python-only architecture and imminent TGE wording. These are removed in favour of source-linked engineering status.
- The site is informational, not a wallet, exchange or sale portal. The roadmap is not a delivery commitment.
- On a project Pages site, crawlers use the domain-root robots.txt, not this repository's /SYJ-TOKEN/robots.txt. Submit the sitemap in Search Console and configure the domain-root file separately if needed.
- GitHub Actions workflow results are commit-specific; a green workflow is not a production certification.

## Bugs found in browser testing and fixed (January 2027)
- The square company logo was declared as 1200×630, reserving the wrong space while loading.
- The company logo was a 1.1 MB PNG for a 240px display; a 480px WebP (about 67 KB) replaces it on the page.
- The sticky header was 144px tall at 320–360px widths; it is now 90px with a scrolling link row.
- The desktop headline pushed the buttons below the fold at 1440×800.
- The hero block network drew no connecting lines on wide screens.

## Official contact information

The public Contact section uses the contact details published at [SAYANJALI NEXUS Contact](https://shalimoosavi.github.io/SAYANJALI_NEXUS/contact/). Company details: SAYANJALI NEXUS PRIVATE LIMITED, Hyderabad, Telangana, India; +91 8008123605, +91 6304225807; info.sayanjali@gmail.com, nexus.sayanjali@gmail.com. Leadership contacts: Syed Ali Hasan Moosavi (Founder), +91 8008123605, WhatsApp https://wa.me/918008123605, shalimoosavi@gmail.com; Hyder Ali Khan (Co-founder), +91 8179418649, WhatsApp https://wa.me/918179418649, khan66ali43@gmail.com. The Organization JSON-LD contactPoint contains the company phones and company emails only. No @syj-token.com addresses, social network destinations or careers email are published here.

## Latest change verification status
- FAQ HTML and FAQPage JSON-LD were kept unchanged while the page sections were redesigned.
- The roadmap wording follows `docs/ROADMAP_MASTER.md`: Phases 1–7 historical/completed (Phase 7 completion is scoped to ratio-based difficulty retarget); Phase 11 current/in progress; Phases 12–18 planned. Historical Phases 8–10 remain separately described in the source roadmap.
- The architecture diagram is conceptual, not a live network view. It describes wallet signing, node checks, mempool pending transactions, proof-of-work mining and parent-linked blocks.
- No JavaScript framework, external animation library or build step was added.

## Not yet verified
HTML validation, JSON-LD validation, external link checking, Lighthouse mobile/desktop, keyboard navigation, contrast, screen-reader behaviour, and visual rendering at 320, 360, 768 and 1440px are **not run** for this revision. No scores are claimed. Browser rendering with Google Fonts loaded is also not verified.

## Official contacts added (January 2027)
- Added the company and leadership contact cards from the official SAYANJALI NEXUS Contact page.
- Added telephone, email and WhatsApp actions using `tel:`, `mailto:` and `wa.me` links.
- Added company phone numbers and company email addresses to Organization JSON-LD `contactPoint`; personal leadership details remain in the visible Contact section and are not included as company contactPoint values.
- Added the same company contact details to `llms.txt`.
- Contact cards use a single-column layout on narrow screens and wrap long email addresses. Source-level checks were run; browser/320px visual testing was not run.

## Found in browser testing of commit 28e56b6 and fixed
- The architecture diagram labels rendered about 4–5px tall at 320–360px widths. The diagram is now hidden at 600px and below, where the step cards carry the same information.
- The hero network animation and supply counter had been removed; both are restored.

The master roadmap lists Phases 12–15 as planned although Go node code exists. The blockchain roadmap document should be reconciled.

## Fixed after launch
- The founder phone and WhatsApp number had two digits swapped, so WhatsApp reported it as not registered. Corrected to +91 8008123605.
- The navigation scrollbar was visible on phones, and the hero network competed with the headline. Both are toned down.
