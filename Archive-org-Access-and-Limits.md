# `archive.org` Access, Limits & Getting Permission

## Why Page Inspector and `robots.txt` Content Cannot Load Without Permission

Wayback Machine Explorer talks to two different endpoints on `web.archive.org`:

1. **CDX Server Index (`/cdx/search/cdx`)** — Returns metadata tables (URLs, timestamps, HTTP status codes, MIME types, content digests). This powers:
   - **Overview** & key event detection
   - **Structure** (folders by year)
   - **Status codes**
   - **Pages** inventory table
   - **Lost pages** & redirect suggestions
   - **Export** (raw capture CSV)
   - Listing `robots.txt` capture timestamps

2. **Wayback Replay Snapshots (`/web/{timestamp}id_/{url}`)** — Returns the raw archived HTML or `robots.txt` file content. This powers:
   - **Page Inspector** (SEO elements over time & page text diff)
   - **`robots.txt` comparison** (side-by-side version diff)
   - **`robots.txt` crawler tester** (testing paths against rules)
   - **`robots.txt` history audit** (checking past versions for accidental blocks)

**The limitation:** The Internet Archive aggressively protects its replay servers against automated scraping. Server-side requests from cloud hosts (such as Netlify Functions or VPS/datacenter IPs) to `/web/{timestamp}id_/...` are routinely refused with HTTP `429` containing `"suspected abusive bot traffic"`.

When this happens, `server/upstream.ts` detects the refusal immediately, stops retrying (to avoid escalating the block), and returns `ARCHIVE_REFUSED`:

> *"The Internet Archive is refusing this server’s requests for page content as automated traffic. You can still open each version on archive.org."*

Until `archive.org` explicitly allows your server, **the Page Inspector and the `robots.txt` comparison, tester, and history audit cannot load live archived file contents**.

---

## How to Request Permission from `archive.org`

To enable live snapshot loading from your deployed server, **email the Internet Archive** (`info@archive.org`) and ask for permission / allowlisting for your server.

Include the following details in your email:
1. **What your application does** (e.g., an interactive, user-initiated SEO history analysis tool—not a bulk crawler or mirror).
2. **Your `User-Agent` string** (configured in `server/upstream.ts`, e.g., `Mozilla/5.0 (compatible; WaybackExplorer/2.0)` — you should customise it with your site URL or contact email before deploying).
3. **Your egress IP address(es)** (or hosting provider/platform details).
4. **Your built-in safeguards**:
   - Sequential client-side snapshot fetching (never parallel bursts)
   - Per-IP sliding-window rate limiting (`RATE_LIMIT_PER_MINUTE`)
   - 24-hour server-side response caching for snapshots (`server/cache.ts`)
   - Immediate halt on `429` / `ARCHIVE_REFUSED` without retry loops

### Sample Email Template

> **To:** info@archive.org  
> **Subject:** Request for Wayback Machine replay access / allowlisting — Wayback Machine Explorer
>
> Hello Internet Archive team,
>
> We host an interactive SEO analysis tool (Wayback Machine Explorer) that helps site owners inspect their historical site structure, status codes, page metadata, and `robots.txt` changes.
>
> Currently, server-side requests from our proxy to `https://web.archive.org/web/{timestamp}id_/{url}` are being refused as suspected automated traffic. All requests are strictly user-initiated (one snapshot at a time, cached for 24 hours, with per-IP rate limiting and no retry storms).
>
> Could you please advise on how to obtain permission or allowlisting for our server?
> - **Application URL:** `<your-url>`
> - **User-Agent:** `<your-custom-user-agent-with-contact>`
> - **Server IP(s):** `<your-egress-ip>`
>
> Thank you for everything you do to preserve the web!

---

## Workarounds While Waiting for Permission

- **Direct `web.archive.org` links**: Every capture in the Page Inspector and `robots.txt` history table links directly to `web.archive.org` so you can open any historical snapshot in your own browser.
- **Offline sample dataset**: Open the app with no query (or click **Load sample data**) to explore the full Page Inspector and `robots.txt` comparison, tester, and history audit using the built-in `northstar.example` dataset (2017–2025).
