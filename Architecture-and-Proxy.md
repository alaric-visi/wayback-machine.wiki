# Architecture & Proxy API

Wayback Machine Explorer uses a **host-neutral TypeScript API layer** (`server/`) so local Vite development, Netlify Functions, and the standalone Node.js production server (`server.mjs`) behave identically at `GET /.netlify/functions/wayback-proxy`.

## Request Flow

1. **Runtime Adapter** (`server/node-adapter.ts` for Vite & `server.mjs`, `netlify/functions/wayback-proxy.ts` for Netlify) normalises the incoming HTTP request into an `ApiRequest` and calls `handleRequest()` in `server/handler.ts`.
2. **Rate Limiting** (`server/rate-limit.ts`) checks a per-IP sliding window (`RATE_LIMIT_PER_MINUTE`, default `90`).
3. **Validation & URL Construction** (`server/requests.ts`) validates all query parameters and builds the upstream `web.archive.org` URL server-side—clients never pass arbitrary upstream URLs.
4. **Response Cache** (`server/cache.ts`) serves repeat CDX queries for **1 hour** and immutable snapshot fetches for **24 hours**.
5. **Upstream Fetcher** (`server/upstream.ts`) fetches from `https://web.archive.org` with:
   - **50-second time budget** (to fit comfortably under Netlify's 60s function timeout)
   - **5 MB response cap** (`TOO_LARGE` triggers automatic client chunk shrinking in `src/lib/archive/client.ts`)
   - **Manual redirect following** (max 5 hops, strictly confined to `https://web.archive.org`)
   - **Bot-block detection** (`429` with `"suspected abusive bot traffic"` → `503` `ARCHIVE_REFUSED` with no retries)

## API Operations (`shared/contract.ts`)

| `op` | Query Parameters | Upstream Endpoint | Response |
| --- | --- | --- | --- |
| `captures` | `target`, `scope`, `content`, `detail`, `from`, `to`, `limit`, `cursor` | `https://web.archive.org/cdx/search/cdx` | `{ rows: CaptureRow[], cursor: string \| null }` |
| `robots` | `target`, `cursor` | `https://web.archive.org/cdx/search/cdx` (`{host}/robots.txt`, `statuscode:200`, `collapse=digest`) | `{ rows: CaptureRow[], cursor: string \| null }` |
| `snapshot` | `url`, `timestamp` (14 digits) | `https://web.archive.org/web/{timestamp}id_/{url}` | `{ content, timestamp, url, contentType }` |

### `CaptureRow` Tuple Format
Each row in `rows` is a 6-element tuple:
```ts
[urlkey, timestamp, originalUrl, mimeType, statusCode, digest]
```

## Client-Side Analysis (`src/lib/archive/`)

- `dataset.ts`: Canonicalises URLs, infers missing status codes on `warc/revisit` records from matching digests, and classifies each page (`live`, `lost`, `failing`, `redirected`, `unknown`) using a 180-day active-variant window so HTTPS migrations don't misclassify working pages as redirected.
- `events.ts`: Detects protocol moves, host moves, redirect waves, error spikes, and new/retired sections.
- `seo-elements.ts`: Uses browser-native `DOMParser` (scripts never run, subresources never load) to extract SEO metadata, JSON-LD/Microdata `@type`s, link counts, missing alt attributes, and visible text.
- `robots.ts`: Implements Google's `robots.txt` matching specification (longest-match precedence, `Allow` wins ties, wildcard `*` and `$` anchors without catastrophic regex backtracking).
- `demo-data.ts`: Implements the same `ArchiveClient` interface in memory for `northstar.example` (2017–2025).
