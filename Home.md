# Wayback Machine Explorer Wiki

Welcome to the **Wayback Machine Explorer** documentation.

Wayback Machine Explorer is a standalone TypeScript web application for **website history analysis built for SEO professionals**, using the Internet Archive's Wayback Machine CDX Server API. It helps you audit historical site architecture, HTTP status code trends, migrations, lost `404`/`410` URLs, on-page SEO element changes, and `robots.txt` evolution.

![Wayback Machine Explorer landing page](https://raw.githubusercontent.com/alaric-visi/wayback-machine/main/docs/screenshots/01-landing-hero.png)

## Important: `archive.org` Server Permission

> **Note:** Until `archive.org` explicitly allows your server, the **Page Inspector** (HTML SEO elements & page text diff) and the **`robots.txt` comparison, crawler tester, and history audit** cannot load archived file contents live from the server. To obtain permission, **you must email `archive.org`** (`info@archive.org`) to request allowlisting for your server IP and `User-Agent`.
>
> See [[archive.org Access & Permission|Archive-org-Access-and-Limits]] for full details and an email template.

All CDX index tabs (**Overview**, **Structure**, **Status codes**, **Page inventory**, **Lost pages**, and **Export**) work directly, and the app includes a built-in **offline sample dataset (`northstar.example`, 2017–2025)** so you can explore every feature—including Page Inspector and `robots.txt` diffs/audits—with zero server requests.

## Wiki Contents

| Page | Description |
| --- | --- |
| [[Features and Tabs\|Features-and-Tabs]] | Visual guide to all 7 tabs, Page Inspector, and offline sample mode |
| [[Architecture and Proxy\|Architecture-and-Proxy]] | Host-neutral API layer (`server/`), `shared/contract.ts`, caching, rate limiting & security |
| [[archive.org Access & Permission\|Archive-org-Access-and-Limits]] | Why snapshot content is blocked, what works without permission, and how to email `archive.org` |
| [[Deployment and Embedding\|Deployment-and-Embedding]] | Deploying to Netlify or Node.js, environment variables, and embedding `<ArchiveExplorer />` |
