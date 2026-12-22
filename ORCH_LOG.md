# ORCH_LOG — openbelfry-nextjs-starter

## Milestone 1: OpenBelfry Sign-In Protocol Verified

Verified the OpenBelfry Sign-In protocol against `/home/ivan/openbelfry/server`:

- **Discovery**: `/.well-known/belfry.json` (`discovery.py`).
- **OAuth flow**: `/connect/authorize`, `/connect/token`, `/connect/logout` (`connect.py`) using OAuth 2.0 + PKCE S256.
- **Redirect URIs**: localhost redirect_uri support and admin approval at `belfry.<domain>/apps` (`apps.py`).
- **API access**: Server-side API proxying adopted to avoid `API_CORS_ORIGINS` issues.

## Milestone 2: Next.js 15 App Router TypeScript Starter Built

- **Library modules** (`src/lib/`): `belfry-auth.ts`, `session.ts`, `export.ts`, `demo-data.ts`, `config.ts`, `types.ts`.
- **API routes**: `/api/auth/{login,callback,demo,logout}` and `/api/belfry/{me,export}`.
- **UI pages**: `/` and `/dashboard`.
- **Docs & tooling**: `README.md`, `VIDEO_WALKTHROUGH.md`, `Dockerfile`.

## Milestone 3: Verification Complete

- **Typecheck**: `tsc --noEmit` — 0 errors.
- **Unit & route tests**: Vitest — 4 files, 84 tests passed.
- **Production build**: `next build` — 9 routes compiled.
- **Live HTTP smoke tests** on `localhost:3195` — all 10 checks passed:
  - `/`
  - `/api/auth/login` PKCE redirect
  - 401/200 `/api/belfry/me`
  - `/api/auth/demo`
  - `/dashboard`
  - CSV & JSON exports with attachment headers
  - `/api/auth/logout`

## Milestone 4: Ready for Publication

Ready for git commit and GitHub repository publication.
