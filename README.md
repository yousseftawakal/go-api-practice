# Go API

Small HTTP API in Go for learning: Chi router, JSON handlers, auth middleware, and a mock data layer you can replace later.

**Run:** `go run ./cmd/api` ? serves `http://localhost:8000`.

**Stack:** Go modules, [chi](https://github.com/go-chi/chi), [logrus](https://github.com/sirupsen/logrus), [gorilla/schema](https://github.com/gorilla/schema).

**Endpoint:** `GET /account/coins?username=<name>` ? JSON balance; requires `Authorization` header. Valid usernames/tokens live in `internal/tools/mockdb.go`.

**Layout:** `cmd/api` (main), `internal/handlers`, `internal/middleware`, `internal/tools`, shared types in `api/`.
