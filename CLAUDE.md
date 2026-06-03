# CLAUDE.md

Guidance for Claude Code (and humans) working in this repository.

## Project

Scaffold is a boilerplate: a Go backend + Expo app with auth, storage, jobs, a
design system, and i18n wired up, and no business domain. Build your product on
top of it. See `docs/architecture.md` and `docs/extending.md`.

## Working in this codebase

- **Think first.** State assumptions before implementing. Surface multiple
  interpretations instead of silently picking one. If a simpler approach exists,
  say so.
- **Minimum diff.** Write the smallest change that solves the problem. No
  abstractions for single-use code, no unrequested flexibility, no error handling
  for impossible scenarios.
- **Surgical changes.** Touch only what the task requires. Match the surrounding
  style. Remove imports/functions your change leaves unused.
- **Verifiable goals.** Turn fuzzy tasks into checkable ones: "add validation" →
  write the failing test for invalid input first, then make it pass.

## TDD

Write the failing test first, then the implementation. The backend uses Go's
`testing` + `testify`; Docker-backed integration tests are behind the
`integration` build tag and use `testcontainers` (`testutil/`). The app uses
Jest + ts-jest (`pnpm test`).

## Stack

| Layer | Choice |
|-------|--------|
| Backend | Go — Chi, sqlc, pgx, River, golang-jwt |
| Mobile/Web | Expo (React Native) — iOS, Android, Web |
| Database | Postgres 16 — golang-migrate SQL migrations |
| Storage | S3-compatible — MinIO in Docker Compose |
| Jobs | River (Postgres-native) |
| Auth | Magic link → JWT (HS256 self-host / RS256 hosted) |

## Backend conventions

- **Config is env-only.** All config flows through `internal/config`; add new
  vars there with a default and (if required) validation. Never read `os.Getenv`
  from handlers.
- **DB access is generated.** Write SQL in `sqlc/queries/`, run `sqlc generate`,
  call the generated methods on `*db.Queries`. Never hand-write row scanning.
- **Handlers are thin.** Construct them in `internal/server/server.go`, mount the
  route there, keep request/response shapes in the handler file.
- **Middleware is reusable and security-relevant.** Preserve the comments in
  `internal/middleware` (RealIP trust model, request-log token scrubbing, CORS
  allowlist rationale) when you touch them.
- **IDs are ULIDs** (`internal/ulid`), not auto-increment ints.
- **Errors:** use the shared `respondJSON` / `writeError` helpers
  (`internal/handler/errors.go`); don't `http.Error` ad hoc.

## App (mobile) conventions

### API access
- All backend calls go through the typed client in `lib/api.ts`
  (`createClient(baseUrl, getToken)`), surfaced via `useAuth()` /
  the auth context. Don't `fetch` a backend route directly from a screen.
- Every authenticated request carries `Authorization: Bearer <jwt>` and
  `X-Scaffold-App-Protocol`. Non-2xx responses throw a typed `ApiError`.

### Popups & modals
- **Never use `Alert.alert(...)`.** All confirmations/errors/notices go through
  `showAlert(...)` from `@/lib/app-alert`. It returns `Promise<string | null>`
  (the tapped button's `key`, or `null` on backdrop dismiss). The host is
  mounted at the root layout.
- **Never use `ActionSheetIOS`.** Use the shared `<ActionSheet>` component.
- **Backdrop tap-through guard.** Every sheet calls `markPopupClosed()` on
  dismiss; every row handler that opens a popup starts with
  `if (isPopupJustClosed()) return;` (`@/lib/popup-guard`).

### Theme & typography
- Pull colors/spacing/radii/typography from `@/lib/theme`. Never hardcode hex,
  px spacing, or font families in a `StyleSheet`.
- Render text through `components/Text.tsx` (handles OS font scaling).
- `fontDisplay` for titles/headers, `fontBody` for prose, `fontMono` for digits,
  dates, codes, and eyebrow labels. Use `fontVariant: ['tabular-nums']` on
  numeric columns.

### i18n
- **All user-facing strings go through `t()`** — no hardcoded English in JSX,
  `showAlert`, `placeholder`, or `accessibilityLabel`. Catalog:
  `lib/locales/<lang>.json`, namespaced by screen. English is the only language
  today; add a locale by dropping a JSON file and registering it in
  `lib/i18n.ts`. Run `pnpm i18n:extract` after adding keys.

## Money (if your domain needs it)

If you add monetary values, store and compute them as **int64 minor units**
(cents/öre) and pass decimal strings on the wire. Never use floats for money.
(No money code ships in the scaffold — this is the convention to follow if you
add it.)

## Key files

- `backend/cmd/api/main.go` — bootstrap (migrations → pool → JWT → storage →
  River → HTTP server → graceful shutdown).
- `backend/internal/server/server.go` — router; where every route is mounted.
- `backend/internal/config/config.go` — every config var.
- `app/app/_layout.tsx` — providers, font loading, auth gate.
- `app/lib/api.ts`, `app/lib/auth.tsx` — API client + single-account session.
