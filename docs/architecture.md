# Architecture

Two deployables: a Go HTTP backend and an Expo app (iOS / Android / Web). They
talk over JSON HTTP. The app discovers the backend's capabilities and protocol
range at launch, then authenticates with a magic link and uses a JWT for every
subsequent request.

## Backend

```
cmd/api/main.go          bootstrap & lifecycle
  └─ internal/config     env → typed Config (+ validation)
  └─ migrations/         golang-migrate SQL, run at startup
  └─ internal/db         sqlc-generated queries (from sqlc/queries/*.sql)
  └─ internal/auth       JWT service + magic-link token logic
  └─ internal/email      magic-link delivery (SMTP / dev-inline / noop)
  └─ internal/storage    S3-compatible client (MinIO/AWS)
  └─ internal/jobs       River client + workers (async email)
  └─ internal/server     Chi router — mounts everything
       └─ internal/middleware   auth, protocol, rate-limit, real-IP, logging, headers
       └─ internal/handler      auth, health, avatar
       └─ internal/wellknown    /.well-known/scaffold-instance
  └─ internal/ulid       ULID id generation
  └─ testutil            testcontainers Postgres/MinIO harness (integration tests)
```

### Startup sequence (`cmd/api/main.go`)

1. Load + validate config (`config.Load`).
2. Run migrations (`golang-migrate`, `file://migrations`).
3. Open a `pgxpool` and build `db.Queries`.
4. Build the JWT service (HS256 with `JWT_SECRET` for self-host, RS256 with PEM
   keys for hosted).
5. If `S3_ENDPOINT` is set, build the storage client (else avatar routes 404).
6. If `JOBS_ENABLED`, start the River client + workers.
7. Start the HTTP server; block on SIGINT/SIGTERM; graceful shutdown.

### Request middleware order (`internal/server/server.go`)

`TrustedProxyRealIP → RequestID → RequestLogger → Recoverer → SecurityHeaders →
CORS → Compress`, then per-group: rate-limit on auth routes, and
`ProtocolVersion → Authenticate` on the `/api/me*` group.

- **RealIP** only honors `X-Forwarded-For`/`X-Real-IP` from CIDRs in
  `TRUSTED_PROXIES` (empty = ignore — safe default).
- **RequestLogger** scrubs `?token=`/`?code=` from logged URLs.
- **ProtocolVersion** returns `426` when the client's `X-Scaffold-App-Protocol`
  is outside `[MIN_APP_PROTOCOL, MAX_APP_PROTOCOL]`. It runs *inside* the authed
  group (not on `/.well-known` or `/api/health`) so an out-of-range client can
  still read the current bounds and recover.

### Routes

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/.well-known/scaffold-instance` | none | discovery (name, version, mode, protocol bounds, features) |
| GET | `/api/health/{liveness,readiness}` | none | health |
| POST | `/api/auth/magic-link` | none (rate-limited) | request a sign-in token |
| POST | `/api/auth/verify` | none (rate-limited) | exchange token → JWT |
| GET/PATCH/DELETE | `/api/me` | JWT | profile |
| POST | `/api/me/logout` | JWT | revoke session |
| POST/DELETE | `/api/me/avatar` | JWT | upload/remove avatar (when storage on) |
| GET | `/api/users/{id}/avatar` | JWT | fetch avatar bytes |

## Auth flow

```
app                          backend
 │  POST /api/auth/magic-link {email}
 │ ───────────────────────────────────▶  create user if new, mint magic-link
 │                                        token (TTL), send email — OR return it
 │ ◀───────────────────────────────────  inline in DEV_MODE / demo allowlist
 │  POST /api/auth/verify {token}
 │ ───────────────────────────────────▶  validate + consume token, mint JWT
 │ ◀───────────────────────────────────  {token: <jwt>, user}
 │  GET /api/me   Authorization: Bearer <jwt>,  X-Scaffold-App-Protocol: N
 │ ───────────────────────────────────▶  Authenticate middleware → claims → user
 │ ◀───────────────────────────────────  {id, email, name, phone}
```

- **Self-host** signs JWTs with HS256 (`JWT_SECRET`, ≥32 chars). **Hosted** uses
  RS256 (`JWT_PRIVATE_KEY_PEM` / `JWT_PUBLIC_KEY_PEM`).
- **DEV_MODE** (and the `DEMO_LOGIN_EMAILS` allowlist) return the magic-link
  token inline so you can sign in without email delivery configured.
- When `JOBS_ENABLED`, the magic-link email is sent by a River worker off the
  request path; otherwise it's sent inline.

## App

```
app/_layout.tsx        fonts, SafeAreaProvider, AuthProvider, AppAlertHost, i18n
  └─ (auth)/sign-in    request magic link → verify → signInWithToken
  └─ (tabs)/index      home (greets the signed-in user)
  └─ (tabs)/you        settings hub: avatar, language, sign out
  └─ settings/about    app name + version

lib/api.ts        createClient(baseUrl, getToken) → typed ApiClient + ApiError
lib/auth.tsx      AuthProvider / useAuth — single-account session in SecureStore
lib/storage.ts    SecureStore wrapper for the `scaffold.session` blob
lib/discovery.ts  fetchInstanceInfo + protocol compatibility check
lib/protocol.ts   APP_PROTOCOL_VERSION + the X-Scaffold-App-Protocol header
lib/theme.ts      colors, spacing, radii, typography tokens
lib/i18n.ts       i18next setup + date/time/locale helpers
components/*       design-system primitives (Text, Button, Field, ListRow, …)
```

The app holds a **single account** (one server, one JWT). The auth gate in
`_layout.tsx` redirects to `(auth)/sign-in` whenever there's no session. The base
URL comes from `EXPO_PUBLIC_API_URL` (via `app.config.ts` → expo-constants
`extra.apiBaseUrl`), defaulting to `http://localhost:8080`.

## Protocol handshake

`lib/protocol.ts` defines the app's `APP_PROTOCOL_VERSION`, sent as
`X-Scaffold-App-Protocol` on every authenticated request. The backend rejects
out-of-range clients with `426`. Bump the version on breaking contract changes;
additive optional fields don't require a bump. `lib/discovery.ts` checks the
server's advertised `[min, max]` at launch so the app can warn before the user
hits a hard `426`.
