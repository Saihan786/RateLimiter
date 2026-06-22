# Feature: Logger Middleware

## Mini-Milestones

### 1. Create Middleware Skeleton
- [ ] Create `internal/middleware/logger.go`.
- [ ] Write a standard Go HTTP middleware wrapper function that accepts an `http.Handler` and returns an `http.Handler`.

### 2. Capture Client IP
- [ ] Inside the middleware, read `r.RemoteAddr` to extract the incoming request's IP address.
- [ ] (Optional) Check for the `X-Forwarded-For` header in case of proxies.

### 3. Log the Request
- [ ] Use `log.Printf` to print the format: `[TIMESTAMP] Method - URL - IP` (e.g., `GET /api/v1/data - 127.0.0.1`).
- [ ] Call `next.ServeHTTP(w, r)` to ensure the request continues to the actual handler.

### 4. Mount & Test
- [ ] Register the logger middleware in `cmd/server/main.go` so it runs on all routes.
- [ ] Hit an endpoint and verify the log output in your terminal.