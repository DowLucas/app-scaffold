# Scaffold

A production-shaped starter for a **Go backend + Expo (React Native) app**,
extracted from a real shipped product. It gives you working magic-link
authentication, a typed API client, an S3-backed file upload, a Postgres-native
background-job queue, a design system, and i18n — with the domain logic stripped
out so you can drop your own on top.

## What's in the box

| Layer | Choice |
|-------|--------|
| Backend | Go — Chi router, sqlc, pgx, River job queue, golang-jwt |
| Mobile/Web | Expo (React Native) — iOS, Android, Web from one codebase |
| Database | Postgres 16 — plain SQL migrations via golang-migrate |
| Storage | S3-compatible — MinIO bundled in Docker Compose |
| Background jobs | River (Postgres-native, no Redis) |
| Auth | Email magic link → JWT (HS256 self-host / RS256 hosted) |

The example surface that exercises every subsystem: **magic-link sign-in →
`/api/me` profile → avatar upload (S3) → async email job (River) → protocol
version handshake on every request.**

## Prerequisites

- Go 1.25+ (the repo pins `go 1.25`; with `GOTOOLCHAIN=auto` the toolchain is
  fetched automatically)
- Docker (for Postgres + MinIO, and the backend container)
- Node 20+ and `pnpm`
- Expo CLI is invoked via `pnpm` scripts — no global install needed

## Quickstart (about 5 minutes)

### 1. Backend

```bash
cp backend/.env.example backend/.env.local   # dev defaults work as-is
./run-backend                                 # postgres + minio + backend
curl http://localhost:8080/api/health/liveness        # {"status":"ok"}
curl http://localhost:8080/.well-known/scaffold-instance
```

`./run-backend` is idempotent: it ensures a `scaffold-postgres` container on
host port **5433**, then `docker compose up` for the backend + MinIO, and waits
for liveness. `DEV_MODE=true` (the default) returns the magic-link token inline
in the API response so you can sign in without an inbox.

For fast iteration without Docker rebuilds:

```bash
cd backend && set -a && . ./.env.local && set +a && go run ./cmd/api
```

### 2. App

```bash
cd app
pnpm install
EXPO_PUBLIC_API_URL=http://localhost:8080 pnpm web   # or: pnpm ios / pnpm android
```

Sign in with any email; in `DEV_MODE` the token comes back inline, so you land
straight on the profile screen.

### 3. Try the full flow from the CLI

```bash
TOKEN=$(curl -s -X POST localhost:8080/api/auth/magic-link \
  -H 'content-type: application/json' -d '{"email":"you@example.com"}' \
  | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')
JWT=$(curl -s -X POST localhost:8080/api/auth/verify \
  -H 'content-type: application/json' -d "{\"token\":\"$TOKEN\"}" \
  | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')
curl -s localhost:8080/api/me -H "Authorization: Bearer $JWT" -H 'X-Scaffold-App-Protocol: 1'
```

## Tests

```bash
cd backend && go test ./...                       # unit tests
cd backend && go test -tags=integration ./...     # + Docker-backed (testcontainers)
cd app && pnpm test && npx tsc --noEmit
```

## Where to go next

- [`docs/architecture.md`](docs/architecture.md) — how the pieces fit, auth flow,
  protocol handshake.
- [`docs/extending.md`](docs/extending.md) — **add a resource end-to-end**, add
  Google/Apple/OIDC auth, enable push, add a background job.
- [`CLAUDE.md`](CLAUDE.md) — conventions for working in this codebase (also read
  by Claude Code).

## License

Yours to set — no license file is included.
