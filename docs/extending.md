# Extending the scaffold

Recipes for the things you'll do first. The running example is a `notes`
resource: a user owns notes; they can list and create them.

- [Add a resource end-to-end](#add-a-resource-end-to-end)
- [Add an auth provider (Google / Apple / OIDC)](#add-an-auth-provider)
- [Enable push notifications](#enable-push-notifications)
- [Add a background job](#add-a-background-job)

---

## Add a resource end-to-end

### 1. Migration

Create `backend/migrations/000009_create_notes.up.sql` (next free number after
the River migrations — check `ls backend/migrations`):

```sql
CREATE TABLE notes (
    id         TEXT PRIMARY KEY,
    user_id    TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    body       TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_notes_user ON notes (user_id, created_at DESC);
```

And `000009_create_notes.down.sql`:

```sql
DROP TABLE notes;
```

Migrations run automatically at backend startup (`cmd/api/main.go`).

### 2. Queries + sqlc

Create `backend/sqlc/queries/notes.sql`:

```sql
-- name: ListNotesByUser :many
SELECT * FROM notes WHERE user_id = $1 ORDER BY created_at DESC;

-- name: CreateNote :one
INSERT INTO notes (id, user_id, body) VALUES ($1, $2, $3) RETURNING *;
```

Generate the typed Go (`*db.Queries` gains `ListNotesByUser` / `CreateNote`):

```bash
cd backend && sqlc generate
```

### 3. Handler

Create `backend/internal/handler/notes.go`. Note the conventions: constructor
takes `(pool, queries)`, the caller's id comes from
`middleware.ClaimsFromContext(r.Context()).UserID`, ids are ULIDs
(`ulid.New()`), and responses go through the shared `writeJSON` / `writeError`
helpers in `errors.go`.

```go
package handler

import (
	"encoding/json"
	"net/http"

	"github.com/DowLucas/app-scaffold/internal/db"
	"github.com/DowLucas/app-scaffold/internal/middleware"
	"github.com/DowLucas/app-scaffold/internal/ulid"
	"github.com/jackc/pgx/v5/pgxpool"
)

type NotesHandler struct {
	pool    *pgxpool.Pool
	queries *db.Queries
}

func NewNotesHandler(pool *pgxpool.Pool, queries *db.Queries) *NotesHandler {
	return &NotesHandler{pool: pool, queries: queries}
}

func (h *NotesHandler) List(w http.ResponseWriter, r *http.Request) {
	claims := middleware.ClaimsFromContext(r.Context())
	notes, err := h.queries.ListNotesByUser(r.Context(), claims.UserID)
	if err != nil {
		writeError(w, http.StatusInternalServerError, "failed to list notes")
		return
	}
	writeJSON(w, http.StatusOK, notes)
}

func (h *NotesHandler) Create(w http.ResponseWriter, r *http.Request) {
	claims := middleware.ClaimsFromContext(r.Context())
	var req struct {
		Body string `json:"body"`
	}
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil || req.Body == "" {
		writeError(w, http.StatusBadRequest, "body is required")
		return
	}
	note, err := h.queries.CreateNote(r.Context(), db.CreateNoteParams{
		ID:     ulid.New(),
		UserID: claims.UserID,
		Body:   req.Body,
	})
	if err != nil {
		writeError(w, http.StatusInternalServerError, "failed to create note")
		return
	}
	writeJSON(w, http.StatusCreated, note)
}
```

> The authed group guarantees `claims != nil`; the existing handlers still guard
> defensively — match the surrounding style. Map `db` rows to a response shape
> with a small helper (see `userToResponse` in `auth.go`) if you don't want to
> leak column names to the wire.

### 4. Mount the route

In `backend/internal/server/server.go`, inside the authenticated group (the
`r.Group` that uses `ProtocolVersion` + `Authenticate`), add:

```go
notesH := handler.NewNotesHandler(pool, queries)
r.Get("/api/notes", notesH.List)
r.Post("/api/notes", notesH.Create)
```

Verify: `cd backend && go build ./... && go test ./...`.

### 5. App API client method

In `app/lib/api.ts`, add the types and methods to the `ApiClient` interface and
`createClient` (mirror the existing `getMe` / `updateMe`; the client already
attaches the auth + protocol headers):

```ts
export interface Note { id: string; body: string; created_at: string; }

// in interface ApiClient:
listNotes(): Promise<Note[]>;
createNote(body: string): Promise<Note>;

// in createClient(...) — the private request<T>(path, options) helper attaches
// the auth + protocol headers and throws ApiError on non-2xx:
listNotes: () => request<Note[]>('/api/notes'),
createNote: (body) =>
  request<Note>('/api/notes', { method: 'POST', body: JSON.stringify({ body }) }),
```

### 6. Screen

Add a screen under `app/app/` that calls the client via `useAuth()` (the client
is built with the session token). Use the design-system components
(`Text`, `Field`, `Button`, `ListRow`, `EmptyState`) and `t()` for every string.
Add the new keys to `app/lib/locales/en.json` and run `pnpm i18n:extract`.

---

## Add an auth provider

Magic link is the only provider in the scaffold. To restore Google / Apple
(hosted) or OIDC (self-host), the shapes were intentionally removed but are easy
to reconstruct:

1. **Config** (`internal/config/config.go`): add the fields and `Has*()`
   helpers — e.g. `GoogleClientID`, `AppleBundleID`/`AppleTeamID`/`AppleKeyID`/
   `ApplePrivateKeyPEM`, or `OIDCIssuerURL`/`OIDCClientID`/`OIDCClientSecret`.
2. **Handler**: a `Native(w, r)` (mobile ID-token) endpoint that verifies the
   provider token, upserts the user (`UpsertUser`), and mints a JWT with the same
   `auth.JWTService` magic link uses. `coreos/go-oidc` + `golang.org/x/oauth2`
   are the libraries the source project used (re-add them to `go.mod`).
3. **Route**: mount under a group gated on `cfg.IsHosted()` (for Google/Apple)
   and on the relevant `Has*()` check, alongside the auth rate-limit middleware.
4. **Discovery**: advertise the enabled methods in
   `internal/wellknown/wellknown.go` so the app can render the right buttons.
5. **App**: add the native sign-in SDK
   (`@react-native-google-signin/google-signin`,
   `expo-apple-authentication`) and an API method that posts the ID token to the
   new endpoint, then `signInWithToken` with the returned JWT.

---

## Enable push notifications

1. **Migration + queries**: a `push_tokens` table keyed by `(user_id, token)`.
2. **Handler**: `POST /api/me/push-token` (register) and `DELETE` (unregister);
   mount in the authed group.
3. **Sending**: call the Expo Push API from a River worker (see below) so a slow
   push provider never blocks the request path.
4. **App**: add `expo-notifications`, request permissions, register the Expo
   token on sign-in, and post it to the register endpoint. Handle notification
   taps in `app/_layout.tsx`.

---

## Add a background job

River is already wired (`internal/jobs`). The scaffold ships one worker that
sends the magic-link email; copy its shape:

1. Define args implementing `river.JobArgs` (a `Kind()` method):

```go
type CleanupArgs struct{ OlderThanDays int `json:"older_than_days"` }
func (CleanupArgs) Kind() string { return "cleanup" }
```

2. Implement a `river.Worker[CleanupArgs]` with a `Work(ctx, job)` method that
   does the work (inject `*db.Queries` / `email.Sender` as the email worker
   does).
3. Register it in `internal/jobs` where the existing worker is registered
   (`river.AddWorker(workers, &CleanupWorker{...})`).
4. **Enqueue** from a handler via the River client (the `EmailEnqueuer`-style
   interface), or schedule it periodically with River's periodic-job config.
5. Run with `JOBS_ENABLED=true` (the River migrations ship in `migrations/`).
