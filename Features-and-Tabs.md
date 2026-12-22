# Features & Tabs Walkthrough

All screenshots below use the built-in offline sample dataset (`northstar.example`, 2017–2025), which loads automatically when opening the app without a `?q=` query parameter.

---

## 1. Overview & Automatic Event Detection

Summarises total discovered URLs, working vs. lost pages, and pages that changed over time. Automatically detects key SEO events in the archive:
- **Protocol migrations** (`http` → `https`)
- **Host changes** (e.g. apex → `www.`)
- **Redirect waves** (`3xx` share spikes)
- **New & retired site sections** (e.g. `/docs/` launched, `/press/` retired)
- **Error spikes** (`4xx` / `5xx` share surges)

![Overview tab](https://raw.githubusercontent.com/alaric-visi/wayback-machine/main/docs/screenshots/02-overview.png)

---

## 2. Structure

Groups URLs by top-level folder (`/blog/`, `/docs/`, `/press/`, `/products/`, etc.) per year. Switch between **Unique URLs** and **Captures**, toggle **Bars** vs. **Area**, or expand **View as table** for an accessible tabular view.

![Structure tab](https://raw.githubusercontent.com/alaric-visi/wayback-machine/main/docs/screenshots/03-structure.png)

---

## 3. Status Codes

Visualises annual distributions of `2xx` working, `3xx` redirect, `4xx` missing/blocked, and `5xx` server error responses so migrations and outages stand out immediately.

![Status codes tab](https://raw.githubusercontent.com/alaric-visi/wayback-machine/main/docs/screenshots/04-status-codes.png)

---

## 4. Pages Inventory & Page Inspector

Filter every discovered URL by substring and last known state (`All`, `Working`, `Missing`, `Other error`, `Redirects`), and sort by change count, capture count, or first/last seen dates.

![Page inventory](https://raw.githubusercontent.com/alaric-visi/wayback-machine/main/docs/screenshots/05-pages-inventory.png)

Click any URL to open the **Page Inspector**, which samples captures across the page's lifetime, parses HTML safely via browser-native `DOMParser` (without executing scripts), and highlights changes to:
- **Title**, **Meta description**, **H1**, **Canonical**, **Meta robots**, **Hreflang**, **Structured data** (`JSON-LD` & Microdata), **Open Graph title**
- **Word count**, **Internal links**, **External links**, and **Images without alt text**
- **Compare page text**: semantic diff of visible page copy between any two captures

> **Note:** On live domains, loading historical HTML snapshots requires `archive.org` server permission. See [[archive.org Access & Permission|Archive-org-Access-and-Limits]].

![Page Inspector](https://raw.githubusercontent.com/alaric-visi/wayback-machine/main/docs/screenshots/05b-page-inspector.png)

---

## 5. Lost Pages & Redirect Suggestions

Lists URLs that previously returned `200 OK` but returned `404` or `410` when last captured. Suggests closest-match live URLs using path token similarity and exports ready-to-review rules for **CSV**, **Apache**, and **Nginx**.

![Lost pages tab](https://raw.githubusercontent.com/alaric-visi/wayback-machine/main/docs/screenshots/06-lost-pages.png)

---

## 6. `robots.txt` Comparison, Tester & Audit

- **Host-aware version timeline**: Separates `robots.txt` history per host and filters rapid server-disagreement oscillations.
- **Version diff**: Semantic diff between any two revisions.
- **Crawler tester**: Tests any path against Google's published `robots.txt` matching rules for `Googlebot`, `Googlebot-Image`, `Bingbot`, and AI crawlers (`GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `Google-Extended`, `PerplexityBot`, `CCBot`, `Bytespider`, `Applebot-Extended`).
- **History audit**: Checks historical versions for accidental homepage blocks, missing sitemaps, `Crawl-delay`, and deprecated `Noindex` directives.

> **Note:** On live domains, loading `robots.txt` file contents requires `archive.org` server permission. See [[archive.org Access & Permission|Archive-org-Access-and-Limits]].

![robots.txt tab](https://raw.githubusercontent.com/alaric-visi/wayback-machine/main/docs/screenshots/07-robots.png)

---

## 7. Export

Downloads the raw capture dataset as CSV, optionally filtered by file type or deduplicated to the latest capture per URL.

![Export tab](https://raw.githubusercontent.com/alaric-visi/wayback-machine/main/docs/screenshots/08-export.png)
