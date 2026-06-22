# Feature: Project Scaffold

## Mini-Milestones

### 1. Initialize Module
- [ ] Run `go mod init github.com/username/api-rate-limiter` in your root directory.
- [ ] Verify `go.mod` is created.

### 2. Create Project Structure
- [ ] Create the following folders:
  - `cmd/server/` (for `main.go`)
  - `internal/handler/` (for HTTP logic)
  - `internal/middleware/` (for interception logic)

### 3. Build Basic Server
- [ ] Inside `cmd/server/main.go`, set up a standard `net/http` server listening on port `:8080`.
- [ ] Create two dummy endpoints:
  - `GET /api/v1/health` -> returns `{"status": "OK"}`
  - `GET /api/v1/data` -> returns `{"data": "sample"}`

### 4. Verification
- [ ] Run `go run cmd/server/main.go`.
- [ ] Use `curl http://localhost:8080/api/v1/health` to confirm it responds.