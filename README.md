# SYJ Token website

Static GitHub Pages site for the planned native asset of SAYANJALI BLOCKCHAIN, developed by SAYANJALI NEXUS PRIVATE LIMITED. SYJ has not launched. The blockchain is in development, not production-ready or mainnet-ready. This site does not offer tokens for sale.

## Local preview

No build step is required. From the repository directory, run `python -m http.server 8000` (or `python3 -m http.server 8000` where appropriate), then open http://localhost:8000/ in a browser. This works on Linux, macOS, Windows and Android with Python installed. The site can also be opened directly as an HTML file, although HTTP is recommended for testing.

## Files

- `index.html`: semantic static content, styles, structured data and progressive-enhancement JavaScript.
- `assets/`: owner-provided logos and social preview. The 2048px token master and light-background company logo are retained but not loaded on the page.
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

The page uses static HTML, CSS and vanilla JavaScript. Core content and FAQ remain readable without JavaScript. Motion is reduced when requested by the operating system; the canvas pauses off-screen and in hidden tabs. Google Fonts is optional and falls back to system fonts when unavailable. Links and native FAQ disclosures are keyboard accessible.

## Verification and limitations

- GitHub Pages project paths use relative asset URLs; social metadata uses the canonical absolute URL.
- Company logo PNGs are retained at their original size and lazy-loaded; optimize them to WebP when a binary-capable workflow is available.
- Browser viewport, Lighthouse, HTML validator and live link checks must be run before release; no scores are claimed here.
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

## Not yet verified
Lighthouse scores, HTML validator, screen reader pass, external links, and rendering with Google Fonts loaded.
