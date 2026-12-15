# HL STREAM — project foundation

**Connect. Create. Stream. Share.**

This repository is a runnable monorepo foundation for HL STREAM. It includes:
- Expo React Native mobile app (Android/iOS)
- Next.js web app
- NestJS API with a health endpoint
- Prisma/PostgreSQL data model
- Supabase Auth client setup
- Docker Compose for local PostgreSQL

This is **Stage 1 plus a thin Stage 2 foundation**, not a finished social network. Video delivery, live streaming, calls, push notifications, moderation workflows and production hardening require provider credentials and further implementation.

## Requirements
- Node.js 20+
- pnpm 9+
- Docker Desktop (or a PostgreSQL 15+ instance)
- Expo Go for quick mobile preview; native builds require EAS or Xcode/Android tooling

## Quick start

```bash
corepack enable
pnpm install
cp .env.example .env
docker compose up -d db
pnpm db:generate
pnpm db:migrate
pnpm dev
```

Apps:
- Web: http://localhost:3000
- API: http://localhost:4000/api/health
- Mobile: Expo dev server shown in terminal

The mobile app can be opened with Expo Go by scanning the QR code. Configure `EXPO_PUBLIC_API_URL` to an address reachable by your phone (your computer's LAN IP, not `localhost`).

## Environment
Fill in `.env` before using authentication. Create a Supabase project and copy its project URL and anon key. Never put a Supabase service-role key in a client app.

See `.env.example`. The API uses `DATABASE_URL` for PostgreSQL. Keep secrets out of source control.

## Useful commands

```bash
pnpm dev                 # start web, API and Expo
pnpm lint
pnpm test
pnpm db:generate
pnpm db:migrate
pnpm db:studio
```

## Architecture decisions
- **Expo + React Native**: shared mobile code for Android and iOS.
- **Next.js**: responsive web client and future creator/admin surfaces.
- **NestJS**: modular API boundary for business logic and provider webhooks.
- **PostgreSQL + Prisma**: relational data, migrations and typed access.
- **Supabase Auth**: managed identity; API-side JWT verification must be added before protected production routes are exposed.
- **LiveKit** is the recommended later integration for live rooms and calls. Keep room-token generation server-side.
- Use object storage (e.g. Supabase Storage or S3-compatible storage) and a CDN for media; do not stream large media through the API.

## Security notes before production
1. Enable Supabase email/phone verification and configure redirect URLs.
2. Add server-side JWT verification and authorization guards to NestJS.
3. Add PostgreSQL row-level security policies for client-accessible tables.
4. Add upload size/type limits, signed upload URLs, malware/content checks and moderation.
5. Add rate limiting, audit logs, abuse reporting, account deletion and data-retention workflows.
6. Never trust client-supplied roles, ownership, subscriber counts or permissions.
7. Have privacy, child-safety, community-guideline and legal documents reviewed for every launch region.

## Build and release
- Android: configure EAS, then `pnpm --filter @hl-stream/mobile exec eas build --platform android`.
- iOS: configure an Apple Developer account and EAS credentials, then `pnpm --filter @hl-stream/mobile exec eas build --platform ios`.
- Web/API: deploy to your chosen host; provision managed PostgreSQL, set environment variables, run migrations as a release step, and configure HTTPS/domains.
- Store approval is not guaranteed. Complete privacy disclosures, age rating, moderation/report/block flows and review credentials before submission.

## Development stages
The schema and shell apps are the starting point. Implement and test each product area incrementally: profiles/auth → feed/media → channels → live → messaging/friends → calls → consent-based location/contact sharing → notifications/discovery → admin/moderation → security/release.
