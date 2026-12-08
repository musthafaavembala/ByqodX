# ByqodX Portfolio

ByqodX is a React, TypeScript, and Vite portfolio with an Express development server and Cloudflare Pages Functions for production APIs.

## Local development

```sh
npm ci
npm run dev
```

The Vite client runs on port 5173 and proxies API requests to the local Express server on port 5000. Run `npm run build` to type-check the client and Pages Functions and create the production site in `dist/`.

The Node version is pinned in `.node-version` and `.nvmrc`. If `data/admin.json` must be initialized, set `ADMIN_PASSWORD` before starting the server. Set `JWT_SECRET` for a stable local admin session secret.

## Cloudflare Pages

Configure the Pages project with:

- Repository: `musthafaavembala/byqodx`
- Production branch: `main`
- Root directory: `/`
- Build command: `npm run build`
- Build output directory: `dist`
- Node.js version: `22.23.4`

Pages Functions require these production bindings:

- D1 database binding `DB`; apply `migrations/0001_initial.sql`.
- Secret `JWT_SECRET` with a randomly generated value.

The first request to `/api/content` seeds D1 with `data/content.json`. The first admin login seeds the admin record from `data/admin.json`; change the password from the admin dashboard after first login. Contact submissions and content changes are stored in D1. Once R2 is enabled and bound, uploaded images are stored there.

Admin image uploads also require an R2 bucket binding named `UPLOADS`. R2 must be enabled on the Cloudflare account and the bucket created before adding the binding. Until then, upload and retrieval endpoints return HTTP 503.

The frontend is served as static assets. The Express server remains for local development; production API routes are implemented under `functions/`.
