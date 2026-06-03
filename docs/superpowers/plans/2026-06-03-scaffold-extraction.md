# Scaffold Extraction Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Extract the reusable Go-backend + Expo-app scaffolding from the Chara project into a clean, runnable, documented boilerplate at `/home/lucas/app-scaffold-dow` with no bill-splitting domain logic.

**Architecture:** Hybrid extraction (approach C). Reusable infra files are copied verbatim with only their Go import path rewritten (`github.com/DowLucas/chara` → `github.com/DowLucas/app-scaffold`). Bootstrap, router, config, the example job/avatar, the single-account app API/auth, and all docs are hand-authored. The example surface is magic-link auth → `/api/me` profile → avatar upload (S3) → async email job (River) → protocol handshake.

**Tech Stack:** Go 1.25 (Chi, sqlc, pgx, River, golang-jwt, minio-go, golang-migrate), Expo/React Native (expo-router, i18next), Postgres 16, MinIO, Docker Compose.

**Source repo:** `/home/lucas/dev/projects/chara` (read-only reference; never modified).

---

## Phase 0: Project skeleton & git

### Task 0.1: Initialize the project

**Files:**
- Create: `/home/lucas/app-scaffold-dow/.gitignore`, `README.md`, `run-backend`

- [ ] Create directory tree: `backend/{cmd/api,internal,migrations,sqlc/queries,testutil}`, `app/{app,components,lib,assets}`, `docs`.
- [ ] `git init` in `/home/lucas/app-scaffold-dow` (spec + plan already present under `docs/`).
- [ ] Copy `/home/lucas/dev/projects/chara/.gitignore`; add `*.aab`, `credentials*`, `*.jks`, `google-play-service-account.json`.
- [ ] Commit: `chore: project skeleton + design docs`.

**Verify:** `git -C /home/lucas/app-scaffold-dow status` shows clean tree after commit.

---

## Phase 1: Backend — verbatim infra

The import-path rewrite is mechanical: every copied `.go` file gets
`github.com/DowLucas/chara` → `github.com/DowLucas/app-scaffold` via
`sed -i 's#github.com/DowLucas/chara#github.com/DowLucas/app-scaffold#g'`.

### Task 1.1: go.mod + copy infra packages

**Files (copy from chara, rewrite import path):**
- `backend/go.mod` — change `module github.com/DowLucas/chara` → `module github.com/DowLucas/app-scaffold`. Keep `go.sum`; prune unused requires at the end via `go mod tidy`.
- Copy verbatim: `internal/auth/{jwt.go,jwt_test.go,magiclink.go,magiclink_test.go}`
- Copy verbatim: `internal/middleware/` (auth, protocol, rate-limit, real_ip, request_logger, security_headers — and their tests). **Audit each** for chara-only references; rate-limit/real-ip/security-headers are domain-free. The auth middleware references `db.Queries` user lookup — keep (users survive).
- Copy verbatim: `internal/storage/`
- Copy verbatim: `internal/email/` — then strip any chara-branded default copy/subject in the templates to generic "Scaffold" (see Task 3 docs note); keep Resend+SMTP+DevMode logic.
- Copy verbatim: `internal/ulid/`
- Copy verbatim: `testutil/`

- [ ] Copy each package, run the sed rewrite across `backend/**/*.go`.
- [ ] Open `internal/email` sender + templates; replace "Chara"/"Quits" strings with "Scaffold", magic-link URL copy stays generic.
- [ ] Commit: `feat(backend): copy reusable infra packages (auth, middleware, storage, email, ulid, testutil)`.

**Verify:** files present; defer compilation to Task 1.5 (needs db + config + server).

### Task 1.2: config — trimmed

**Files:**
- Create: `backend/internal/config/config.go`, `config_test.go`

- [ ] Author `config.go` based on chara's, **removing** these fields and their `Load`/`validate`/helper lines: `GoogleClientID/Secret`, all `Apple*`, `OIDC*`, `GeminiAPIKey`, `Android*`, `ExpoAccessToken`, FX, and rename `RecurringEnabled` → `JobsEnabled` (env `JOBS_ENABLED`, default false). Keep: Addr, BaseURL, DatabaseURL, InstanceMode, DevMode, DemoLoginEmails, JWT (secret/PEMs/TTL), email (Resend/SMTP), S3, MinAppProtocol/MaxAppProtocol, TrustedProxies. Drop helper methods `HasGoogle/HasApple/HasOIDC/HasGemini`; keep `IsHosted/IsSelfHost/IsDemoLogin`, env helpers, `parseEmailList`. Change `SMTPFrom` default to `noreply@scaffold.app`, `S3Bucket` default to `scaffold`.
- [ ] Port `config_test.go` keeping only tests for surviving fields/validation.
- [ ] Commit: `feat(backend): trimmed config (magic-link + storage + jobs + protocol)`.

**Verify:** `cd backend && go test ./internal/config/...` → PASS (after Task 1.5 module is buildable; if isolated, `go vet ./internal/config`).

### Task 1.3: db + migrations + sqlc — users & magic links only

**Files:**
- Create: `backend/migrations/000001_create_users.{up,down}.sql`, `000002_create_magic_link_tokens.{up,down}.sql`
- Create: `backend/sqlc/sqlc.yaml`, `backend/sqlc/queries/{users.sql,magic_link_tokens.sql}`
- Generate: `backend/internal/db/{db.go,models.go,users.sql.go,magic_link_tokens.sql.go}`

- [ ] Copy chara migrations `000001_create_users` and `000010_create_magic_link_tokens` → renumber the latter to `000002`. Fold the avatar column (look at chara's avatar migration) into `000001_create_users` up/down so avatar upload works. Drop every other migration.
- [ ] Copy `sqlc.yaml` + the `users.sql` and `magic_link_tokens.sql` query files only. Confirm queries reference no dropped tables.
- [ ] Run `cd backend && sqlc generate` (or hand-copy the matching generated files from chara's `internal/db` for just these tables: `db.go`, the `users.sql.go`, `magic_link_tokens.sql.go`, and a trimmed `models.go` with only `User` + `MagicLinkToken`).
- [ ] Commit: `feat(backend): users + magic_link_tokens schema, queries, sqlc`.

**Verify:** `cd backend && sqlc generate` exits 0 and produces no diff on re-run.

### Task 1.4: River jobs + example worker

**Files:**
- Create: `backend/internal/jobs/jobs.go` (River client setup), `backend/internal/jobs/email_worker.go`, `email_worker_test.go`
- Create: `backend/migrations/000003_river.up.sql` / `.down.sql` (River's schema) OR document `river migrate-up`.

- [ ] Port chara's `internal/jobs` River client setup (`New`, `RegisterWorkers`, `Start/Stop`) but replace the recurring-expense worker with a `SendMagicLinkEmailArgs` worker that calls `email.Sender`. The worker's `Work` sends the magic-link email; the auth handler enqueues it (Task 1.5).
- [ ] Obtain River's migration SQL: run `go run github.com/riverqueue/river/cmd/river migrate-get --up --line main` (or copy from chara's migrations if present) into `000003_river.up.sql`; the down counterpart via `--down`.
- [ ] Write `email_worker_test.go`: enqueue args, assert the worker invokes a fake sender with the right email/token.
- [ ] Commit: `feat(backend): River jobs setup + async magic-link email worker`.

**Verify:** `cd backend && go test ./internal/jobs/...` → PASS.

### Task 1.5: handlers, wellknown, server router, main

**Files:**
- Create: `backend/internal/handler/{auth.go,auth_test.go,health.go,avatar.go,avatar_test.go,errors.go}` (port from chara, trimmed)
- Create: `backend/internal/wellknown/wellknown.go`
- Create: `backend/internal/server/server.go`
- Create: `backend/cmd/api/main.go`

- [ ] Port `handler/health.go` verbatim. Port `handler/auth.go` keeping `MagicLink`, `Verify`, `Me`, `UpdateMe`, `DeleteMe`, `Logout` only; the `MagicLink` handler enqueues the email job (Task 1.4) when `JobsEnabled`, else sends inline (preserve DevMode inline-token return). Port any shared JSON helpers (`respondJSON`, `respondError`) into `handler/errors.go` if chara keeps them elsewhere.
- [ ] Port `handler/avatar.go` (upload/delete/get against `storage.Client`); drop any expense/group coupling.
- [ ] Author `wellknown/wellknown.go`: serve `/.well-known/scaffold-instance` JSON: `{ name, version, instance_mode, protocol: {min,max}, features: {storage, jobs} }`.
- [ ] Author `server/server.go` from the chara router, keeping ONLY: TrustedProxyRealIP, RequestID, RequestLogger, Recoverer, SecurityHeaders, CORS (allow header `X-Scaffold-App-Protocol`), Compress; routes: `/.well-known/scaffold-instance`, `/api/health/{liveness,readiness}`, rate-limited `/api/auth/magic-link` + `/api/auth/verify`; authed group (ProtocolVersion + Authenticate) with `/api/me` GET/PATCH/DELETE, `/api/me/logout`, and avatar routes when `store != nil`. Remove `NewWithImport`, billing, importer, all domain handlers. CORS default origins keep Expo dev ports.
- [ ] Author `cmd/api/main.go` from chara's, removing the FX syncer goroutine and renaming the recurring gate to `cfg.JobsEnabled`; keep migrations, pool, JWT, optional storage, optional River, graceful shutdown.
- [ ] Port `handler/auth_test.go` + `avatar_test.go` trimmed to surviving endpoints (use `testutil` Postgres + `server.New`).
- [ ] Commit: `feat(backend): auth/health/avatar handlers, well-known, router, bootstrap`.

**Verify:** `cd backend && go build ./... && go vet ./... && go test ./...` → all PASS. `go mod tidy` leaves go.mod with no unused infra deps (gemini/oauth/oidc libs gone).

### Task 1.6: Docker, Makefile, env, run-backend

**Files:**
- Create: `backend/docker-compose.yml`, `backend/Dockerfile`, `backend/Makefile`, `backend/.env.example`, `/home/lucas/app-scaffold-dow/run-backend`

- [ ] Copy `docker-compose.yml` (backend + MinIO), `Dockerfile`, `Makefile`, `run-backend`; rename container/service `chara` → `scaffold`, postgres db/user `chara` → `scaffold`, image/module refs.
- [ ] Author `.env.example` documenting every surviving config var with safe dev defaults (`INSTANCE_MODE=selfhost`, `DEV_MODE=true`, `JWT_SECRET=<32+ chars>`, `DATABASE_URL`, S3/MinIO block, `JOBS_ENABLED=false`, `MIN/MAX_APP_PROTOCOL`).
- [ ] Commit: `feat(backend): docker compose, Dockerfile, Makefile, run-backend, .env.example`.

**Verify:** `./run-backend` brings up Postgres + backend + MinIO; `curl localhost:8080/api/health/liveness` → 200; `curl localhost:8080/.well-known/scaffold-instance` → JSON.

---

## Phase 2: App — Expo single-account starter

### Task 2.1: project config + deps

**Files:**
- Create: `app/package.json`, `app.config.ts`, `tsconfig.json`, `babel.config.js`, `metro.config.js`, `pnpm-workspace.yaml`, `i18next-parser.config.js`, `expo-env.d.ts`

- [ ] Copy chara's config files. In `package.json`: name `scaffold`, remove deps `@react-native-google-signin/google-signin`, `expo-apple-authentication`, `expo-camera`, `expo-image-picker` (keep if avatar pick needed — KEEP, avatar upload uses it), `react-native-qrcode-svg`, `react-native-wheel-color-picker`, `posthog-react-native`, `date-fns-tz`, `expo-local-authentication` (drop — no PIN/FaceID), `expo-notifications` (drop — no push). Keep expo-router, secure-store, font, localization, constants, linking, image-picker, safe-area, screens, svg, web, i18next stack.
- [ ] `app.config.ts`: app name "Scaffold", slug `scaffold`, scheme `scaffold`, bundle ids generic, `extra.apiBaseUrl` from `process.env.EXPO_PUBLIC_API_URL ?? 'http://localhost:8080'`.
- [ ] Commit: `feat(app): expo project config with trimmed dependencies`.

**Verify:** `cd app && pnpm install` succeeds.

### Task 2.2: assets + theme + i18n + UI primitives (verbatim)

**Files:**
- Copy: `app/assets/fonts/*`, generic `icon.png`/`splash.png`
- Copy verbatim: `app/lib/theme.ts`, `responsive.ts`, `use-responsive.ts`, `popup-guard.ts`, `app-alert.ts`, `protocol.ts` (header name → `X-Scaffold-App-Protocol`), `server-url.ts`
- Copy verbatim components: `Text.tsx`, `Button.tsx`, `Field.tsx`, `IconButton.tsx`, `TopBar.tsx`, `ListRow.tsx`, `EmptyState.tsx`, `Chip.tsx`, `ContentContainer.tsx`, `Avatar.tsx`, `AppAlert/*`, `ActionSheet.tsx`, `LanguagePicker.tsx`
- Create: `app/lib/i18n.ts`, `app/lib/locales/en.json` (trimmed)

- [ ] Copy fonts + the listed lib + component files. For each component, check imports resolve to only kept files; if one pulls a dropped lib (e.g. money-utils), either inline the needed bit or drop the component.
- [ ] Port `i18n.ts` (drop multi-locale registrations beyond en; keep `formatDate`, `formatTime`, `currentLocale`; drop currency formatter if it pulls money libs, or keep a generic `Intl.NumberFormat` helper).
- [ ] Build `en.json` with only the namespaces the surviving screens use: `common`, `signIn`, `home`, `you`, `settings`, `language`, `errors`.
- [ ] Commit: `feat(app): theme, i18n, design-system components, fonts`.

**Verify:** `cd app && npx tsc --noEmit` has no errors in copied files (some screens not yet present — acceptable; re-verify in 2.5).

### Task 2.3: single-account API client + auth (TDD)

**Files:**
- Create: `app/lib/api.ts`, `app/lib/__tests__/api.test.ts`
- Create: `app/lib/storage.ts` (SecureStore wrapper), `app/lib/discovery.ts`
- Create: `app/lib/auth.tsx`

- [ ] Write `api.test.ts`: a `createClient(baseUrl, getToken)` builds requests with `Authorization: Bearer <token>` and `X-Scaffold-App-Protocol` header; `verify` and `requestMagicLink` hit the right paths; non-2xx throws a typed `ApiError`. Mock `fetch`.
- [ ] Run test → FAIL.
- [ ] Implement `api.ts`: typed methods `requestMagicLink(email)`, `verify(token)`, `getMe()`, `updateMe(patch)`, `deleteMe()`, `logout()`, `uploadAvatar(blob)`, `getInstanceInfo()`. Single base URL from `expo-constants` extra. Inject token via callback.
- [ ] Run test → PASS.
- [ ] Implement `storage.ts` (SecureStore get/set/delete of the `scaffold.session` blob: `{ token, user }`), `discovery.ts` (`fetchInstanceInfo(baseUrl)` + protocol compat check), and `auth.tsx` (`AuthProvider` + `useAuth()` exposing `session`, `signInWithToken`, `signOut`, `refreshMe`; loads from SecureStore on mount).
- [ ] Commit: `feat(app): single-account api client, auth context, secure storage`.

**Verify:** `cd app && pnpm test` → api tests PASS.

### Task 2.4: screens

**Files:**
- Create: `app/app/_layout.tsx`, `app/app/(auth)/_layout.tsx`, `app/app/(auth)/sign-in.tsx`, `app/app/(tabs)/_layout.tsx`, `app/app/(tabs)/index.tsx`, `app/app/(tabs)/you.tsx`, `app/app/settings/about.tsx`

- [ ] `_layout.tsx`: fonts (verbatim font map), SafeAreaProvider, `AuthProvider`, `AppAlertHost`, i18n import. Stack with `(auth)`, `(tabs)`, `settings/about`. Auth gate: if no session → redirect to `(auth)/sign-in`. Remove all deep-link/push/recovery code.
- [ ] `(auth)/sign-in.tsx`: email Field → request magic link → token Field (shown always in DevMode, or "paste link" flow) → verify → `signInWithToken`. Uses Button/Field/Text/showAlert.
- [ ] `(tabs)/index.tsx`: greet the user by name from `useAuth().session.user`; EmptyState-style hello.
- [ ] `(tabs)/you.tsx`: settings hub (NavRow to about, LanguagePicker, avatar upload via expo-image-picker → `uploadAvatar`, sign out). Follow the You-tab list pattern from theme conventions.
- [ ] `settings/about.tsx`: app name, version from expo-constants, link to repo.
- [ ] Commit: `feat(app): auth gate, sign-in, home, settings, about screens`.

**Verify:** `cd app && npx tsc --noEmit` clean; `pnpm test` green.

### Task 2.5: app smoke

- [ ] With backend running (`./run-backend`, `DEV_MODE=true`), `cd app && EXPO_PUBLIC_API_URL=http://localhost:8080 pnpm web` (or start). Sign in via DevMode inline token, land on home, open settings, change language, sign out.
- [ ] Commit any fixes: `fix(app): smoke-test corrections`.

**Verify:** Manual: sign-in → profile reachable; no red-box errors.

---

## Phase 3: Docs

### Task 3.1: CLAUDE.md + README + architecture + extending

**Files:**
- Create: `/home/lucas/app-scaffold-dow/CLAUDE.md`, `README.md`, `docs/architecture.md`, `docs/extending.md`

- [ ] `README.md`: what this is, prereqs (Go 1.25, Docker, Node+pnpm, Expo), 5-min quickstart (backend then app), env setup, where docs live.
- [ ] `CLAUDE.md`: stack table; conventions kept from chara — `showAlert` (no `Alert.alert`), no `ActionSheetIOS` (use `<ActionSheet>`), backdrop popup-guard rule, theme tokens + typography rules, i18n `t()` everywhere + `pnpm i18n:extract`, TDD, minimum-diff / surgical-changes working philosophy. Note money-as-int64-minor-units as an optional convention if the app handles money.
- [ ] `docs/architecture.md`: backend layering (cmd → server → handler → db; middleware; jobs; storage), auth flow (magic-link + JWT modes), protocol handshake, well-known discovery, app structure (expo-router groups, AuthProvider, api client).
- [ ] `docs/extending.md`: (a) add a resource end-to-end — migration → `sqlc generate` → query → handler → route in `server.go` → `api.ts` method → screen, with a concrete `notes` walkthrough; (b) add Google/Apple/OIDC back (point at chara's handler shapes + config fields to restore); (c) enable push (expo-notifications + push_tokens table + register endpoint); (d) add a background job (River worker + enqueue).
- [ ] Commit: `docs: README, CLAUDE.md, architecture, extending guide`.

**Verify:** Links resolve; quickstart steps match actual file names/commands.

---

## Phase 4: Final verification

### Task 4.1: clean-room check

- [ ] `cd backend && go build ./... && go test ./... && go mod tidy && git diff --exit-code go.mod go.sum` (tidy stable).
- [ ] `cd app && pnpm install && npx tsc --noEmit && pnpm test`.
- [ ] `grep -ri 'chara\|quits\|splitwise\|expense\|settle' backend app --include='*.go' --include='*.ts' --include='*.tsx'` returns nothing outside comments/docs that legitimately reference the source. Fix stragglers.
- [ ] Full smoke: fresh `./run-backend`, app sign-in → profile → avatar upload (MinIO) → sign out.
- [ ] Commit: `chore: final extraction cleanup` (if any).

**Verify:** all green; grep clean.

---

## Notes for the implementer

- The chara repo at `/home/lucas/dev/projects/chara` is the reference. Read the real file before porting; this plan names shapes but the source is authoritative for comment text and edge-case handling worth preserving.
- Preserve the security-relevant comments verbatim when copying middleware (RealIP trust model, token scrubbing, CORS allowlist rationale).
- When a copied file imports something dropped, the rule is: inline the small needed piece, or drop the dependent code — never re-introduce a domain package.
