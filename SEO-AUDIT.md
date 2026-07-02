# SEO Audit — kneuralabs.com

_Last updated: 2026-07-02 · Static site (GitHub Pages), apex domain `kneuralabs.com`._

This document records the technical/content SEO audit of the site and tracks the
continuous-improvement backlog. It is the companion to `DESIGN-CRITIQUE.md` and
`CONTENT-CRITIQUE.md`.

---

## Executive Summary

The site was already in strong shape — clean semantic HTML, one `<h1>` per page,
rich JSON-LD on most pages, an `FAQPage` on Insights, a `WebApplication` on the
savings calculator, sensible titles/descriptions, and AI-crawler-friendly
`robots.txt`. The highest-impact problems were **infrastructural**, not content.

Scores are informed estimates (no live Lighthouse/CrUX field data available from
this environment — see backlog item B7).

| Dimension            | Before | After (latest) |
|----------------------|:------:|:--------------:|
| Overall SEO          |  ~78   |       ~91         |
| Technical SEO        |  ~72   |       ~92         |
| Content SEO          |  ~88   |       ~88         |
| Performance          |  ~70   |       ~88         |
| Accessibility        |  ~90   |       ~90         |
| AI Search Readiness  |  ~86   |       ~92         |

### Top issues found (all Critical/High fixed this pass)

1. **Canonical host mismatch (Critical).** `CNAME` serves the apex
   `kneuralabs.com`, but all 90 canonical/OG/Twitter/sitemap/JSON-LD URLs pointed
   at `www.kneuralabs.com` — a host that (at best) 301-redirects to the apex and
   (if the `www` DNS record is absent) does not resolve at all. Self-referential
   canonicals pointing at a redirecting/dead host split ranking signals.
2. **Trust pages blocked from crawl (High).** `robots.txt` had `Disallow: /pages/`,
   hiding Privacy and Terms — EEAT trust signals — from crawlers, and they were
   absent from the sitemap.
3. **424 KB logo on every page (High).** `logo.png` was 627×627 / 424 KB but is
   never rendered larger than 60 px. It loads on every page (nav + footer),
   inflating transfer size and hurting LCP/FCP.
4. **`studio.html` had no structured data (Medium).** The only page with zero
   JSON-LD, despite being the largest page.
5. **Home meta description 2× too long (Low).** 305 chars → truncated in SERPs.

---

## Fixed — first pass (host, crawl, logo, schema)

| # | Change | Why it matters | Impact |
|---|--------|----------------|--------|
| 1 | Rewrote all 90 host references `www.kneuralabs.com` → `kneuralabs.com` (canonicals, `og:url`, `og:image`, `twitter:image`, JSON-LD `@id`/`url`/`publisher`, sitemap, robots). | Aligns every ranking signal with the host the site is actually served from (per `CNAME`). Consolidates link equity onto one canonical host. | High |
| 2 | `robots.txt`: removed `Disallow: /pages/`; refreshed the AI-crawler allow-list (added `OAI-SearchBot`, `ChatGPT-User`, `Google-Extended`); apex `Sitemap:`. | Makes Privacy/Terms crawlable (EEAT); explicitly welcomes AI-search crawlers for citation. | Medium |
| 3 | `sitemap.xml`: apex host, added `pages/privacy.html` + `pages/terms.html`, refreshed `lastmod`. | Complete, accurate index coverage. | Medium |
| 4 | Downscaled `logo.png` 627×627/424 KB → 256×256/63 KB (LANCZOS, optimized). Still 4.3× the 60 px display size and >112 px Google org-logo minimum. | ~357 KB saved on **every** page load → faster LCP/FCP, less bandwidth, better crawl efficiency. | High |
| 5 | Added `WebPage` + `BreadcrumbList` JSON-LD to `studio.html` (matches house style). | Schema parity; breadcrumb eligibility. | Medium |
| 6 | Tightened `index.html` meta description 305 → ~160 chars, entity-forward. | Full display in SERPs; no truncation. | Low |

All 10 JSON-LD blocks validated as parseable after the changes.

---

## Fixed — second pass (2026-07-02)

| # | Change | Why it matters | Impact |
|---|--------|----------------|--------|
| 7 | **Self-hosted the fonts** (backlog B1). Replaced the Google Fonts `<link>` + two cross-origin `preconnect`s on all 12 pages with a local `css/fonts.css` + latin-subset `.woff2` (Inter Variable roman+italic, JetBrains Mono Variable) under `assets/fonts/`, plus a `preload` for the primary Inter file. | Removes a render-blocking third-party request and its extra DNS/TLS handshake on every page → faster FCP/LCP; fonts cached first-party. Same glyph coverage (verified: every letter on the site is Latin-1). | High |
| 8 | Removed `pages/privacy.html` + `pages/terms.html` from `sitemap.xml`. | Both are deliberately `noindex`; listing `noindex` URLs in a sitemap triggers a "Submitted URL marked noindex" warning in Search Console. They stay crawlable (robots + footer links) so Google still sees them and their `noindex`. | Low |

Verified in headless Chromium (light + dark): all three font faces load with correct variable weight ranges, zero failed requests, layout unchanged.

---

## Fixed — third pass (2026-07-02) — verification + polish

Full-site working-state check in headless Chromium (all 12 pages): every page
renders with nav + footer injected, exactly one `<h1>`, canonical + title
present, and **zero console errors and zero failed/404 requests**. All 12
internal link targets resolve on disk — no broken links.

| # | Change | Why it matters | Impact |
|---|--------|----------------|--------|
| 9  | `<html lang="en">` → `<html lang="en-US">` on all 12 pages (backlog B6). | Matches the JSON-LD `inLanguage: en-US` — a precise language/region signal for search and assistive tech. | Low |
| 10 | Tightened 5 over-long meta descriptions (services, journey, launch-program, insights, careers) from ~205–240 → ~153–160 chars. | Full display in SERPs without truncation; entity-forward. | Low |

---

## Fixed — fourth pass (2026-07-02) — modern image formats

| # | Change | Why it matters | Impact |
|---|--------|----------------|--------|
| 11 | Serve the logo as **AVIF (3 KB) + WebP (3 KB)** via `<picture>` in nav + footer, with the PNG (63 KB) as fallback (backlog B2). Extended `components.js` `fixPaths` to also rewrite `srcset`, so the `<picture>` sources resolve correctly on `/pages/` subdir pages. | The logo loads on every page; ~60 KB → ~3 KB for the ~all browsers that support AVIF/WebP, PNG kept for older ones. Verified in Chromium: root + subdir pages both load `logo.avif` (200), no 404s. | Med |

`og-image.png` was intentionally left as PNG — social and AI scrapers handle PNG
most reliably, and WebP/AVIF OG images risk broken preview cards.

---

## Fixed — fifth pass (2026-07-02) — dedicated service pages

Created four dedicated, keyword-targeted service landing pages from the existing
`services.html` content (backlog B3):

| # | Change | Why it matters | Impact |
|---|--------|----------------|--------|
| 12 | New pages `ai-risk-assessment.html`, `governance-framework-setup.html`, `ai-standards-readiness.html`, `it-modernization.html` — each with hero, six deliverables, a 3-question FAQ, the S1→S4 program chain, and CTA, reusing the existing CSS (no new styles). | Commercial-intent long-tail targeting (e.g. "AI risk assessment", "ISO 42001 readiness") that one combined page can't rank for. | High |
| 13 | Per-page JSON-LD: `Service` + `BreadcrumbList` + `FAQPage`. | Rich-result eligibility (breadcrumbs, FAQs) and an AI-search citation surface. | Med |
| 14 | Internal linking: nav "Services" dropdown + footer now link to all four; `services.html` rows deep-link via "Full details →"; each page cross-links the other three. Added all four to `sitemap.xml`. | Hub-and-spoke topical cluster; no orphans; crawl paths from every page. | Med |

Verified in headless Chromium (all 16 pages): every new page renders with the
shared design system, one `<h1>`, canonical, valid schema, nav/footer injected,
zero console errors, zero failed requests; all 16 internal link targets resolve.

---

## Fixed — sixth pass (2026-07-02) — per-page OG images

| # | Change | Why it matters | Impact |
|---|--------|----------------|--------|
| 15 | Generated **13 branded per-page OG cards** (1200×630 PNG, ~44–60 KB each) under `assets/images/og/` — title, subtitle, eyebrow, logo, and standards line rendered in Inter on the site's paper/ink/sienna palette — and rewired `og:image` + `twitter:image` on all 13 pages (services hub, the four S1–S4 pages, journey, launch-program, savings, studio, insights, about, contact, careers). | Each shared/cited link now shows a page-specific card instead of one generic image — better CTR from social and AI-search surfaces, and clearer link previews. | Med |

The home page keeps the flagship shared `og-image.png` by design;
`pages/privacy.html`/`pages/terms.html` are `noindex` and carry no OG tags.
Titles auto-fit/wrap (verified on the longest, "Governance Framework Setup").
All 28 `og:image`/`twitter:image` refs resolve to real files; full 16-page
audit re-run clean.

---

## Continuous Improvement Backlog

Ordered by (impact ÷ effort). None are blocking; the Critical/High items are done.

| ID | Priority | Item | Impact | Effort |
|----|----------|------|--------|--------|
| ~~B1~~ | ✅ Done | ~~Self-host fonts.~~ Done in the second pass above — latin-subset Inter + JetBrains Mono, self-hosted under `assets/fonts/`, render-blocking Google Fonts request removed. | High | Med |
| ~~B2~~ | ✅ Done | ~~Modern image formats.~~ Logo shipped as AVIF + WebP via `<picture>` (fourth pass); `og-image` left PNG for scraper compatibility. | Med | Med |
| ~~B3~~ | ✅ Done | ~~Dedicated S1–S4 service pages.~~ Four pages shipped (fifth pass) with Service + BreadcrumbList + FAQPage schema and full hub-and-spoke internal linking. | High | High |
| B4 | Med | Add `Article`/`BlogPosting` schema to Insights entries if/when they become dated articles (currently `FAQPage`, which is correct for the Q&A format). | Med | Low |
| ~~B5~~ | ⊘ Won't do | `BreadcrumbList` JSON-LD on `pages/privacy.html`/`pages/terms.html` — evaluated and skipped: both are `noindex`, so schema is inert (no rich results). Reconsider only if they're made indexable. | Low | Low |
| ~~B6~~ | ✅ Mostly done | `lang="en-US"` set on all 12 pages (third pass). `<meta name="keywords">` left in place — deprecated/ignored by search engines but harmless; removing it is pure churn. | Low | Low |
| B7 | High | **Post-deploy verification** (needs live site — blocked in this env by outbound network policy): run Lighthouse + PageSpeed Insights, validate schema in Google Rich Results Test, and submit `sitemap.xml` in Google Search Console + Bing Webmaster Tools. | High | Low |
| ~~B8~~ | ✅ Done | ~~Per-page OG images.~~ 13 branded cards shipped (sixth pass) under `assets/images/og/`; home keeps the flagship shared card. | Low | Med |
| B9 | Ongoing | Content depth + linkable assets (original research, benchmarks on NIST AI RMF / ISO 42001 readiness) to earn citations and backlinks — the durable lever for topical authority and AI-search inclusion. | High | High |

---

## Notes / Non-issues (verified, no action needed)

- `WebSite` JSON-LD intentionally omits `SearchAction` — the site has no search endpoint, so a `SearchAction` would point nowhere.
- One `<h1>` per page across all 16 pages ✓
- `skip-link`, ARIA labels on nav/menu/toggle, image `alt` text, and
  `width`/`height` on `<img>` (prevents CLS) are all present ✓
- Fonts are self-hosted (latin-subset Inter + JetBrains Mono `.woff2`) with
  `font-display: swap` and a `preload` on the primary face ✓
- `prefers-reduced-motion` respected (matrix canvas + reveal animations) ✓
