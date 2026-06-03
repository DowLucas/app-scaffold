# Scaffold extraction — design

**Date:** 2026-06-03
**Goal:** Extract the reusable scaffolding of the Chara app (Go backend + Expo
React Native app) into a clean, well-documented boilerplate project at
`/home/lucas/app-scaffold-dow`, with no bill-splitting domain logic.

## Identity

- Go module path: `github.com/DowLucas/app-scaffold`
- Project name in code/UI/docs: **Scaffold** (backend service `scaffold`)
- Well-known endpoint: `/.well-known/scaffold-instance`
- App scheme: `scaffold://`

## Decisions (from brainstorming)

| Question | Decision |
|----------|----------|
| Boilerplate flavor | **Working starter** — full infra + a minimal example that runs |
| Components | Go backend + Expo app + Docs/CLAUDE.md |
| Multi-server/multi-account aggregation | **Dropped** — single-server, single-account |
| Auth | **Magic link only** (Google/Apple/OIDC removed, documented as "how to add") |
| Example domain | **Minimal** — authenticated `/me` profile + avatar; no CRUD domain resource |
| Optional infra kept | River background jobs, S3/MinIO storage, protocol-version handshake |
| Optional infra dropped | Expo push notifications |
| Extraction method | **Hybrid (C)** — copy reusable infra verbatim; hand-write example + bootstrap + docs |

## Backend (`backend/`)

### Kept verbatim (copy, rename import path only)
- `internal/auth` — `jwt.go` (HS256 selfhost / RS256 hosted), `magiclink.go`
- `internal/middleware` — auth, protocol-version, rate-limit, real-IP,
  request-logger (token scrubbing), security-headers
- `internal/storage` — S3/MinIO client
- `internal/email` — magic-link sender (Resend optional, SMTP, DevMode inline)
- `internal/ulid` — id generation
- `testutil` — testcontainers Postgres harness

### Adapted
- `cmd/api/main.go` — bootstrap: migrations → pgx pool → JWT → storage (optional)
  → River (gated by `JOBS_ENABLED`) → HTTP server + graceful shutdown.
  **FX syncer removed.** `RecurringEnabled` → generic `JobsEnabled`.
- `internal/config` — keep server/DB/instance/DevMode/demo-login/JWT/email/S3/
  protocol/trusted-proxies/jobs. **Strip** Google, Apple, OIDC, Gemini, FX,
  Android assetlinks, recurring-specific naming.
- `internal/server/server.go` — router keeping: well-known, health
  (liveness/readiness), magic-link auth (`/api/auth/magic-link`, `/api/auth/verify`),
  authenticated group with protocol + auth middleware mounting `/api/me`
  (GET/PATCH/DELETE), `/api/me/logout`, and `/api/me/avatar` (POST/DELETE/GET,
  only when storage configured). CORS, security headers, request logger.
  **All group/expense/balance/activity/fx/receipt/import/recurring/waitlist/
  push/apple/google/aasa/assetlinks routes removed.**
- `internal/handler` — keep `auth.go` (MagicLink, Verify, Me, UpdateMe, DeleteMe,
  Logout), `health.go`, `avatar.go` (S3 example). Drop all others.
- `internal/jobs` — River client setup + **one example worker**: async
  magic-link email send (replaces recurring-expense worker). Demonstrates
  enqueue-from-handler + worker pattern.
- `internal/wellknown` — `/.well-known/scaffold-instance` advertising instance
  mode + protocol bounds + feature flags (`storage`, `jobs`).
- `internal/db` — sqlc-generated code for **only** `users` + `magic_link_tokens`.
  Drop expense/group/balance/etc.
- `migrations` — renumbered clean: `000001_create_users`,
  `000002_create_magic_link_tokens`, `000003_river` (River's own migration or
  embedded), avatar column folded into users. Drop all domain migrations.
- `sqlc/queries` — users + magic_link_tokens only.

### Dropped entirely
`internal/{money,currency,fx,expense,split,settle,receipt,recurring,importer,billing,language}`,
all domain handlers + tests, domain migrations, `testdata`.

### Infra files kept
`docker-compose.yml` (Postgres + MinIO), `Dockerfile`, `Makefile`,
`run-backend` (repo root), `sqlc.yaml`, `.env.example`, `.gitignore`.

## App (`app/`)

### Routes (expo-router)
- `app/_layout.tsx` — fonts, SafeAreaProvider, **AuthProvider** (single account),
  AppAlertHost, i18n. Deep-link/push/multi-account recovery removed.
- `app/(auth)/sign-in.tsx` — magic-link request + verify (DevMode shows token).
- `app/(tabs)/index.tsx` — home (shows signed-in profile, hello world).
- `app/(tabs)/you.tsx` — settings hub (profile, avatar, language, about, sign out).
- `app/settings/about.tsx`, `app/settings/language` (or inline).

### `lib/` kept / rewritten
- Verbatim: `theme.ts`, `i18n.ts`, `locales/en.json` (trimmed), `app-alert.ts`,
  `popup-guard.ts`, `responsive.ts`, `use-responsive.ts`, `protocol.ts`,
  `server-url.ts`, `storage.ts` (secure store wrapper), `discovery.ts`.
- **Rewritten** `api.ts` — single-server, single-account typed client (replaces
  `apiFor`/`accounts-store`/`aggregated-reads`). Reads base URL from config/env.
- **Rewritten** `auth.tsx` — single-account `AuthProvider` + `useAuth()` holding
  one JWT + profile in SecureStore.
- Dropped: accounts-store, accounts.tsx, aggregated-reads*, compat-recovery,
  push, deep-link, invite-*, analytics, money/currency/split/settle/standings,
  google-signin, migrate-legacy-auth, and all domain libs.

### `components/` kept
`Text`, `Button`, `Field`, `IconButton`, `TopBar`, `ListRow`, `EmptyState`,
`Chip`, `ContentContainer`, `Avatar`, `AppAlert/*`, `ActionSheet`,
`LanguagePicker`. Domain components dropped.

### `assets/`
`fonts/` (SNPro + JetBrainsMono — theme depends on them). Generic icon/splash
placeholders.

### Config files
`app.config.ts` (name Scaffold, scheme `scaffold://`), `package.json` with
trimmed deps (remove `@react-native-google-signin`, `expo-apple-authentication`,
`expo-camera`, `react-native-qrcode-svg`, `react-native-wheel-color-picker`,
`posthog-react-native`, `date-fns-tz` if unused), `tsconfig.json`,
`babel.config.js`, `metro.config.js`, jest config, `i18next-parser.config.js`,
`pnpm-workspace.yaml`.

## Docs + CLAUDE.md

- `CLAUDE.md` — stack table, conventions worth keeping: popups via `showAlert`
  (no `Alert.alert`), no `ActionSheetIOS`, theme tokens + typography rules,
  i18n `t()` everywhere, money-as-int64-minor-units note (optional/general),
  TDD, minimum-diff working philosophy.
- `README.md` — 5-minute getting started: `./run-backend`, then `cd app &&
  pnpm install && pnpm start`. Prereqs, env setup.
- `docs/architecture.md` — how backend + app fit; auth flow; protocol handshake.
- `docs/extending.md` — **adding a resource end-to-end** (migration → sqlc gen →
  handler → route → app api method → screen); **adding auth providers back**
  (Google/Apple/OIDC); **enabling push**; **adding a background job**.

## Demonstrative path (touches every kept subsystem)

magic-link sign-in (auth + email + jobs async send) → `GET /api/me` profile
(JWT middleware) → `PATCH /api/me` → avatar upload (S3) → protocol handshake on
every authenticated request → well-known discovery on app launch.

## Verification

- Backend: `go build ./...` and `go test ./...` green (testcontainers).
- App: `pnpm install`, `pnpm test` (jest) green, `tsc --noEmit` clean.
- End-to-end smoke: `./run-backend` up, app boots, magic-link sign-in (DevMode)
  reaches the profile screen.
- No string `chara`/`quits`/bill-splitting term remains except in historical
  spec/docs context; no dangling imports.

## Non-goals

- EAS build config / store credentials (left as user's responsibility).
- CI workflows (mention in docs, don't author).
- Production deploy manifests.
