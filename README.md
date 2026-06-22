## ⚡ Getting Started

### Prerequisites

* Go (1.20 or higher)
* Docker & Docker Compose

### 1. Clone & Setup

```bash
git clone [https://github.com/yourusername/distributed-rate-limiter.git](https://github.com/yourusername/distributed-rate-limiter.git)
cd distributed-rate-limiter
go mod download

```

### 2. Start Dependencies

Spin up the local Redis instance using Docker Compose:

```bash
docker-compose up -d

```

### 3. Run the Server

```bash
go run cmd/server/main.go

```

The server will start listening on `:8080`.

---

## 🧪 Testing & Benchmarking

### Run Unit Tests

To verify the token bucket/sliding window logic using Go's table-driven test pattern:

```bash
go test -v ./...

```

### Run Performance Benchmarks

To stress-test the middleware and measure latency overhead under high parallel loads:

```bash
go test -bench=. -benchmem ./...

```

---

## 📡 API Endpoints

| Method | Endpoint | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/health` | Service health check | None |
| `GET` | `/api/v1/data` | Dummy data endpoint (Rate limited) | Client IP |

### Example Response (Throttled)

When a client exceeds the limit (e.g., 100 requests/min), the server responds with a `429 Too Many Requests` status code and a `Retry-After` header.

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 30

{
  "error": "Rate limit exceeded. Please try again later."
}

```

---

## 🔮 Future Roadmap (Out of Scope for MVP)

* **Token-Based Limiting:** Transition from Client IP tracking to JWT/OAuth claim identification.
* **Resilience Fallbacks:** Implement a "fail-open" circuit breaker pattern if the Redis cluster drops offline.
* **Telemetry:** Integrate Prometheus metrics and Structured Logging (`zap`) for production visibility.

```

```