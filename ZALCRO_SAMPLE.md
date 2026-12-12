# Zalcro sample: Solo Studio CRM

**Source-only sample** for Zalcro planning. Not hosted by Zalcro. **Not** endorsed by the upstream author or Replit.

## App purpose

Freelancer/solo-maker CRM: leads, clients, proposals, projects, tasks, time, invoices, expenses. PWA with offline **marketing** assets only (not private CRM data).

## Platform provenance

| Field | Value |
| --- | --- |
| Upstream | [AndrewBlumson/Solo-Studio-CRM](https://github.com/AndrewBlumson/Solo-Studio-CRM) |
| Upstream license | MIT (`LICENSE`) |
| Pinned upstream commit | `6fa2c07d6a55fc7ae986d3a7e0ce80591f63f273` |
| Origin stack | Replit-native (Clerk Auth + Replit DB) at upstream |
| Publication approach | Clean snapshot; no upstream credentials in tree |

## Local setup (optional)

Zalcro does not require running the app. To run outside Replit you must supply **your own** PostgreSQL and **Clerk** application.

**Prerequisites:** Node.js 20+, pnpm (see `package.json` / `pnpm-workspace.yaml`).

```sh
pnpm install
pnpm run typecheck
pnpm run build   # see platform notes below
```

Copy `.env.example` values into environment for the API server and Vite app (never commit secrets).

### Independent Clerk + PostgreSQL

| Variable | Used by | Notes |
| --- | --- | --- |
| `DATABASE_URL` | API, Drizzle (`lib/db`) | Your Postgres connection string |
| `CLERK_SECRET_KEY` / `CLERK_PUBLISHABLE_KEY` | API | From your Clerk dashboard |
| `VITE_CLERK_PUBLISHABLE_KEY` | Frontend | Publishable key for Vite build |
| `VITE_CLERK_PROXY_URL` | Frontend | Optional; Clerk proxy for custom domains |

Apply schema/migrations per `lib/db` and upstream docs. Starter records use `example.com` emails — replace with synthetic data for demos.

### Platform / build verification

| Check | macOS (prep host) | Notes |
| --- | --- | --- |
| `pnpm run typecheck` | Passed during sample prep | |
| API server build | Passed during sample prep | |
| Full Vite frontend production build | **Failed** on macOS during prep | Treat Linux/Replit/CI as reference for frontend `build`; instructions **unverified** for macOS Vite bundling |

Mark any runtime path you have not executed locally as **unverified**.

## External services

| Service | Replit path | Self-hosted path |
| --- | --- | --- |
| Clerk Auth | Managed in Replit | Your Clerk app (free tier available) |
| PostgreSQL | Replit DB | Your Postgres instance |
| Stripe / email OAuth | Optional features | Your credentials if enabled |

No Zalcro-managed services or production keys.

## Known limitations & demo scenarios

- **Recurring invoices** and **client profitability** feature gaps are documented catalog scenarios for planning (upstream scope, not fixed in this sample).
- shadcn/ui notices: `THIRD_PARTY_NOTICES.md`.

## Hygiene

See `PUBLICATION.md`.