# Feature: Middleware Throttling Integration

## Mini-Milestones

### 1. Create Throttling Middleware
- [ ] Create `internal/middleware/rate_limit.go`.
- [ ] Define a constructor function `NewRateLimitMiddleware(l limiter.RateLimiter)` that returns an HTTP middleware.

### 2. Connect Limiter Logic
- [ ] Inside the middleware, extract the client IP.
- [ ] Call `l.Allow(ip)` using the injected rate limiter.

### 3. Handle Throttling & Headers
- [ ] If `Allow` returns `true`, call `next.ServeHTTP(w, r)`.
- [ ] If `Allow` returns `false`:
  - Set the `Retry-After` header with the calculated wait time in seconds.
  - Write the HTTP status code `429 Too Many Requests`.
  - Return early to stop the request from hitting the dummy endpoints.

### 4. Wire to Main
- [ ] In `cmd/server/main.go`, instantiate your `MemoryLimiter`.
- [ ] Pass it into your new rate-limiting middleware and apply it to your routes.