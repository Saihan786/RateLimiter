## Project Scope Document: Distributed API Rate Limiter (Go + Redis)

### Project Overview

The objective of this project is to build a high-performance, low-latency, distributed API rate-limiting middleware using **Go**. The service will sit in front of standard HTTP endpoints, intercept incoming requests, and determine whether they should be allowed through based on user-defined limits (e.g., 100 requests per minute). It will use **Redis** to share state across multiple app instances, preventing race conditions under high concurrent loads.

---

### Key Objectives

* **Learn Go Fundamentals:** Master Go syntax, pointers, structs, interfaces, and package management (`go mod`).
* **Concurreny & Thread Safety:** Understand how Go handles HTTP requests concurrently and manage shared state using native primitives (`sync.Mutex`) and external storage.
* **Production Stack Familiarity:** Gain hands-on experience using Docker to run dependencies (Redis) and connecting Go to external data stores.

---

### Technical Architecture & Stack

* **Language:** Go (Golang)
* **Routing/HTTP:** Go standard library `net/http` or a lightweight router like `go-chi/chi`.
* **Storage:** Redis (for distributed token tracking) via the `go-redis` client library.
* **Containerization:** Docker (for running local Redis instances).
* **Testing/Benchmarking:** Go's built-in `testing` package.

---

### Feature Scope & MVP Deliverables

#### Milestone 1: Local HTTP Server & Middleware Scaffold

* Set up a modular Go project structure.
* Create a basic HTTP server exposing 1-2 dummy endpoints (e.g., `/api/v1/health` and `/api/v1/data`).
* Implement a skeleton middleware function that intercepts requests and logs client IP addresses.

#### Milestone 2: In-Memory Rate Limiting (The Core Logic)

* Implement the **Token Bucket** or **Sliding Window** rate-limiting algorithm natively in Go.
* Store client counters in an in-memory map.
* Use `sync.Mutex` or `sync.RWMutex` to ensure the map is thread-safe against concurrent HTTP goroutines.
* Return appropriate HTTP status codes: `200 OK` if allowed, or `429 Too Many Requests` with a `Retry-After` header if throttled.

#### Milestone 3: Distributed State with Redis

* Create a `docker-compose.yml` file to spin up a local Redis container.
* Refactor the middleware to replace the in-memory map with Redis keys.
* Utilize atomic Redis commands (like `INCR` or Lua scripts) to handle updates safely without explicit Go mutexes.

#### Milestone 4: Verification & Benchmarking

* Write unit tests for the rate limiter logic using Go’s table-driven testing pattern.
* Write a simple load test script (or use Go's built-in benchmarking `go test -bench`) to stress-test the middleware and verify that it correctly blocks excessive traffic under heavy parallel load.

---

### Out of Scope (For the 1-Week Horizon)

* **Complex Auth Integration:** Rate limiting will be done by Client IP rather than JWT/OAuth token verification.
* **Dynamic Dashboard/UI:** All verification will be done via CLI curl commands, logs, and test results.
* **Cloud Deployment:** The entire system will run locally using Docker and Go binaries to maximize development speed.