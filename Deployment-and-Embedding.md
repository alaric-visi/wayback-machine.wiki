# Deployment & Embedding

## Local Development

Requires **Node.js `>= 22.12`** and **npm `>= 9`**.

```bash
git clone https://github.com/alaric-visi/wayback-machine.git
cd wayback-machine
npm install
npm run dev
```

Vite serves the app on `http://localhost:5173` and mounts `/.netlify/functions/wayback-proxy` automatically.

---

## Production Deployment

### Option 1: Netlify

Push the repository to GitHub and connect it to Netlify. `netlify.toml` configures everything automatically:
- **Build command**: `npm run build`
- **Publish directory**: `dist`
- **Functions directory**: `netlify/functions` (`esbuild` bundler)
- **Security headers**: Strict `Content-Security-Policy`, `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, and immutable caching for `/assets/*`.

### Option 2: Standalone Node.js

```bash
npm install
npm run build
PORT=8765 npm start
```

`server.mjs` serves static assets from `./dist` (with SPA fallback and path-traversal protection) and handles `/.netlify/functions/wayback-proxy` using the shared `server/node-adapter.ts`.

### Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `8765` | Listen port for `server.mjs` |
| `RATE_LIMIT_PER_MINUTE` | `90` | Maximum API requests per client IP per minute |
| `ALLOWED_ORIGINS` | *(empty — same-origin only)* | Comma-separated list of origins permitted to call the API via CORS |

---

## Embedding `<ArchiveExplorer />` in Another React App

The explorer is designed to be embeddable via `src/components/archive-explorer/index.ts`:

```tsx
import { ArchiveExplorer } from '@/components/archive-explorer';

export function MySeoTool() {
  return (
    <ArchiveExplorer
      query="example.com"
      endpoint="https://your-api-host.example/.netlify/functions/wayback-proxy"
      showSearch={true}
    />
  );
}
```

### Props

- `query?: string | ArchiveQuery | null` — Domain or full query object to analyse.
- `showSearch?: boolean` — Set to `false` if your host app renders its own search input.
- `endpoint?: string` — Custom API URL when hosting the proxy on another origin (add your app's origin to `ALLOWED_ORIGINS`).
- `client?: ArchiveClient` — Optional custom client implementation (used by offline demo mode).
- `onSearch?: (query: ArchiveQuery) => void` — Callback fired when the user submits a search.
