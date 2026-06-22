# Feature: Local Rate Limiter Engine

## Mini-Milestones

### 1. Define the Interface
- [ ] Create `internal/limiter/limiter.go`.
- [ ] Define a `RateLimiter` interface with a single method: 
  `Allow(ip string) (bool, time.Duration, error)`

### 2. Setup Memory Storage & Mutex
- [ ] Create a struct (e.g., `MemoryLimiter`) that implements the interface.
- [ ] Add an internal map to track clients: `map[string]*ClientTrackingStruct`.
- [ ] Embed a `sync.RWMutex` in the struct to prevent data races.

### 3. Implement Algorithm Logic
- [ ] Write the tracking math (Token Bucket or Sliding Window).
- [ ] **Lock** the mutex before reading/writing to the map, and **Unlock** it immediately after.
- [ ] Logic returns `true` if the request is allowed. If blocked, it returns `false` and calculates the time until a retry is allowed.