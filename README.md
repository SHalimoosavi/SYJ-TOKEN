# SYJ Token — Official Website

Official website for the SYJ Token, the planned utility token for **SAYANJALI BLOCKCHAIN**, an independent Layer-1 network built by SAYANJALI NEXUS PRIVATE LIMITED. A single-file static site — no build step, no framework — deployed on GitHub Pages and maintained entirely from Android via Termux.

**Live site:** `https://shalimoosavi.github.io/SYJ-TOKEN/`
**Blockchain repo:** `https://github.com/SHalimoosavi/SAYANJALI-BLOCKCHAIN`
**Blockchain site:** `https://shalimoosavi.github.io/syj-blockchain-web/`
**GitHub:** `https://github.com/SHalimoosavi/SYJ-TOKEN`

---

## Overview

This site is the pre-launch hub for the SYJ Token: what it's for, how SAYANJALI BLOCKCHAIN works, the protocol's supply rules, the roadmap, and where to follow real updates. **The token has not launched.** Every page is written to make that status impossible to miss — no live price ticker, no "Buy" button, no fabricated market data. Status labels ("Planned", "Pre-Launch", "Coming Soon") stay attached to anything not yet real.

**This is a hard rule for all future edits to this file, not just a starting choice.** If you're ever tempted to add a price ticker, a "Buy SYJ" button, exchange listings, or specific token launch dates before they're actually confirmed and legally cleared — don't. A live-looking price feed for an unlaunched token is a pattern strongly associated with scam sites, even when unintentional, and it's the fastest way to lose credibility with anyone doing real diligence.

**The same rule applies to allocation percentages and a vesting schedule.** An earlier version of this page published a specific allocation breakdown and unlock curve before either was decided — that content has been removed. The only supply figure this site states is the **720,000,000 SYJ protocol-level maximum supply**, because that number is enforced in code and verifiable. Don't reintroduce allocation percentages, a vesting curve, or a different supply figure here until they're genuinely finalized — and when you do, make sure this page and the [blockchain site](https://shalimoosavi.github.io/syj-blockchain-web/) agree with each other and with the codebase.

---

## Folder Structure

```
/
├── index.html        ← the entire site (HTML + CSS + JS, single file)
├── robots.txt         ← crawler rules + sitemap pointer
├── sitemap.xml         ← tells search engines what to index
└── LICENSE             ← MIT license
```

Everything — layout, styling, canvas/CSS effects, scroll reveals, and interactivity — lives inside `index.html`, using vanilla JavaScript and CSS animations (no Three.js, no GSAP, no build pipeline), so it stays editable from a phone with `nano` and `git`.

---

## Termux Setup

```bash
pkg install git -y
git clone https://github.com/SHalimoosavi/SYJ-TOKEN.git
cd SYJ-TOKEN
```

Local preview (optional):
```bash
pkg install python -y
python -m http.server 8000
# open http://localhost:8000
```

---

## Editing Content

Sections, in order, by `<section id="...">`:

| Section ID | What it holds |
|---|---|
| `hero` | Headline, status console (network stage, tests, max supply), CTA buttons |
| `tokenomics` | Protocol max supply (720,000,000 SYJ) + implemented-vs-not-yet-published split — no allocation % or vesting chart |
| `features` | 8 planned utility cards (fees, governance, AI access, etc.) |
| `roadmap` | Phase timeline (done / active / upcoming), numbered to match the blockchain site's Phase 1–4 |
| `ecosystem` | Network diagram of ecosystem products |
| `education` | Planned SYJ Academy |
| `whitepaper` | Whitepaper status + link to blockchain source |
| `community` | Social links |
| `faq` | FAQ accordion — kept in sync with the `FAQPage` JSON-LD block in `<head>` |
| `contact` | Contact emails + ecosystem links |

Find a section fast:
```bash
grep -n 'id="roadmap"' index.html
```

### Updating the roadmap
Edit the `phases` array inside the `<script>` block (search `var phases`). Each phase has a `status` of `'done'`, `'active'`, or `'upcoming'` — this controls the badge shown (✓ SHIPPED / ● ACTIVE / ○ UPCOMING). Move a phase from `upcoming` → `active` → `done` as things actually ship — don't mark something done that isn't. Keep the phase numbers and titles aligned with the blockchain site's roadmap; they describe the same underlying project.

### Adding a new FAQ item
Add an entry to the `faqs` array inside `<script>` (search `var faqs`), **and** add a matching `Question`/`Answer` object to the `FAQPage` JSON-LD block in `<head>` — keep both in sync.

### Adding a new open-source project card
Copy an `.eco-card` block inside `#ecosystem`, point `href` at the repo or live URL.

### Changing colors
CSS variables at the top of `<style>`:
```css
:root{
  --bg:#0A0C18;
  --blue:#4C6FFF;
  --violet:#8B5CF6;
  --amber:#FFB454;
}
```

---

## Deploying to GitHub Pages

```bash
cd SYJ-TOKEN
git add index.html robots.txt sitemap.xml README.md
git commit -m "Update site content"
git push origin main
```
Rebuilds automatically in 1–2 minutes. First-time setup: repo → Settings → Pages → Source → `main` branch, root folder.

---

## SEO / AEO / GEO Checklist

- [x] `robots.txt` + `sitemap.xml` in repo root
- [x] Canonical URL set in `<head>`
- [x] `Organization` and `FAQPage` JSON-LD present
- [x] Question-first FAQ headings, answer-first paragraphs (optimized for AI Overviews / ChatGPT / Perplexity extraction)
- [ ] `Person`, `WebSite`, `SoftwareApplication`, `BreadcrumbList` JSON-LD — not yet added; add only if they'd genuinely help, not just to check a box
- [ ] `og:image` / `twitter:image` — not currently set; add once a real social-preview image exists
- [ ] Submit `sitemap.xml` in Google Search Console (add this property separately from your other sites — different URL prefix)
- [ ] Request indexing on the homepage URL via URL Inspection
- [ ] Update JSON-LD dates/status as TGE progresses

---

## Performance & Accessibility Checklist

- [x] Fonts preconnected
- [x] `prefers-reduced-motion` respected
- [ ] Run Lighthouse before each major content push

---

## Troubleshooting

**Mobile layout breaks (overlapping hero text/buttons):** `#hero` uses `display:flex` with no explicit direction, meaning **row** by default. Any element that becomes `position:static` inside it becomes a flex row item, not a stacked block. If you add new static children to `#hero`, make sure `flex-direction:column` is set in the mobile media query, or the layout will scramble.

**Footer links overflow off-screen:** `.ftr-links` needs `flex-wrap:wrap` — if you add more footer links later and this isn't set, the last ones will run off the right edge on narrow screens.

**Layout looks broken after an edit:** check for an unmatched `<div>`:
```bash
python3 -c "
c=open('index.html').read()
print('div open', c.count('<div'))
print('div close', c.count('</div>'))
"
```
Both numbers must match.

---

## Roadmap

- [x] Phase 1 — Foundation & MVP shipped
- [x] Phase 2 — Native SYJ monetary protocol (720,000,000 SYJ max supply enforced, 244 tests passing)
- [x] Phase 3 — Testnet Foundation: multi-node P2P networking, 3-node testnet verified, 250 tests passing (current)
- [ ] Whitepaper v1.0 published — once live, update the `#whitepaper` section to link the actual PDF instead of the "in progress" state
- [ ] Phase 4 — expanded public testnet, validator program, block explorer
- [ ] TGE — when scheduled, update hero, ticker, and FAQ answers together; don't let one go stale while the others update. If allocation/vesting are finalized at the same time, update both this site and the blockchain site together so the numbers never disagree
- [ ] Verify/fix Telegram, X, and Discord links in `#community` — confirm each points to a real, active account before heavy promotion
