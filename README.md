# Distributed Rate Limiter + API Gateway

[![CI](https://github.com/Nandha1306/rate-limiter-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/Nandha1306/rate-limiter-gateway/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-blue)
![Spring Boot 3.5](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F)
![Redis 7](https://img.shields.io/badge/Redis-7-DC382D)

An API gateway that rate-limits each client per route and tier, and keeps those limits **correct across several gateway instances**. Three Spring Boot gateways run behind Nginx and share their rate-limit state in Redis. A Lua script checks and updates each client's token bucket in one atomic step. In a load test of 1000 concurrent requests spread across the three gateways, the Lua limiter allowed exactly the configured 100. A naive read-then-increment limiter, used for comparison, allowed up to 116.

> **Scope:** this README describes what the code on this branch does. The full design, including later phases (more algorithms, Redis failure modes, consistent hashing, circuit breakers, dynamic config and metrics), is in [distributed-rate-limiter-gateway.md](distributed-rate-limiter-gateway.md). The [limitations](#current-limitations) section lists what isn't built yet.

## Architecture

| Layer | Technology |
|---|---|
| Gateway and mock backend (runtime) | Java 21, Spring Boot 3.5 (Spring MVC on virtual threads), Spring Data Redis with Lettuce, JDK `HttpClient` through Spring `RestClient` |
| Shared state | Redis 7 (no persistence) with a Lua script |
| Load balancer | Nginx (round robin over the 3 gateways) |
| Packaging | Multi-stage Dockerfiles (non-root, heap capped at 75% of container memory), Docker Compose |
| Build and test (dev only) | Maven wrapper, JUnit 5, MockMvc, Testcontainers (`redis:7-alpine`), k6 (`grafana/k6` image), GitHub Actions |

```mermaid
flowchart LR
    client["Client (curl)"] -->|"HTTP, host port 8088"| nginx["Nginx<br/>round robin, sets X-Real-IP"]
    k6["k6 container<br/>(Compose network)"] -->|"http://nginx:80"| nginx
    nginx -->|"forwards request"| gw1["gateway1 (gw-1)"]
    nginx -->|"forwards request"| gw2["gateway2 (gw-2)"]
    nginx -->|"forwards request"| gw3["gateway3 (gw-3)"]
    gw1 <-->|"rate-limit check (Lua EVALSHA)"| redis[("Redis 7<br/>holds all bucket state")]
    gw2 <-->|"rate-limit check (Lua EVALSHA)"| redis
    gw3 <-->|"rate-limit check (Lua EVALSHA)"| redis
    gw1 -->|"forwards allowed requests"| b1["backend-1"]
    gw2 -->|"forwards allowed requests"| b2["backend-2"]
    gw3 -->|"forwards allowed requests"| b3["backend-3"]
```

- **Nginx** is the only way in: the gateways publish no host ports. Nginx overwrites `X-Real-IP` and `X-Forwarded-For` with the caller's address, so clients can't fake their IP. It also returns `404` for `/actuator`.
- **The gateways are stateless.** Every limit decision is made in Redis, so it doesn't matter which gateway Nginx picks.
- **The backends** are three replicas of one mock service. Each gateway forwards to the first URL in its own `MOCK_BACKEND_URLS` list, so in Compose gw-1 uses backend-1, gw-2 uses backend-2 and gw-3 uses backend-3. Backend host ports 9081–9083 exist only to call the chaos endpoint.

## How rate limiting works

Every request passes through a chain of servlet filters, in this order:

| # | Filter | What it does |
|---|---|---|
| 1 | `GatewayIdFilter` | Sets `X-Gateway-Id` (from `INSTANCE_ID`) on every response, errors included |
| 2 | `CorrelationIdFilter` | Reuses `X-Correlation-Id` if it is 1–64 characters of `[A-Za-z0-9_-]`, otherwise generates a UUID. Returns it, forwards it, and adds it to log lines |
| 3 | `RouteResolutionFilter` | Picks the route with the **longest matching path prefix**, matching whole segments only (`/api/orders` matches `/api/orders/1` but not `/api/ordersXYZ`). No match: `404 {"error":"no_route"}`. `/actuator/**` is served by the gateway itself |
| 4 | `AuthFilter` | **Private route:** looks up `X-API-Key` (keys are stored as SHA-256 hashes). A missing or unknown key gets `401 {"error":"invalid_api_key"}`. **Public route:** the client is `ip:<address>` from `X-Real-IP` (if it's an IP literal) or the socket address, with the route's default tier |
| 5 | `RateLimitFilter` | Checks the limit (below) and answers `429` or lets the request through |
| 6 | `ProxyController` | Forwards the request to the backend and copies the response back |

### The algorithm: a token bucket in Redis

Each tier of a route has a limit spec `{limit, windowSeconds, burst}` (`LimitSpec`):
- **Capacity** = `burst`, or `limit` when `burst` is 0.
- **Refill rate** = `limit / windowSeconds` tokens per second.

For example, the `orders` free tier (`60 per 60 s, burst 10`) gives a bucket of 10 tokens that refills at 1 token per second.

**Policy selection:**
1. The route comes from the path.
2. The tier is the client's tier if the route lists it, otherwise the route's `defaultTier`. Public routes always use `defaultTier`.
3. The tier picks the limit spec.

**Storage key:** `rl:{routeId:tier:clientId}:code`, for example `rl:{orders:free:user_1}:tb`.
- The braces are a Redis Cluster hash tag.
- The tier is in the key, so a client whose tier changes gets a new bucket.
- `code` names the limiter that actually ran (`tb` for the token bucket, `nfw` for the naive demo). Two limiters therefore never share a key.

**State update:** [`token_bucket.lua`](gateway/src/main/resources/lua/token_bucket.lua) runs as one atomic `EVALSHA`. It does the following:
1. Reads the time from Redis (`TIME`), so every gateway uses the same clock.
2. Loads the hash `{tokens, ts}`. If the key doesn't exist, it starts with a full bucket.
3. Adds `elapsed × rate` tokens, up to the capacity.
4. If at least one token is available, takes it and allows the request. Otherwise it denies, with `retry-after = time to refill the missing fraction of a token`.
5. Saves the hash with `HSET` and sets `PEXPIRE` to twice the full-refill time (capped at 30 days), so idle clients' keys expire on their own.
6. Returns `{allowed, whole tokens remaining, retry-after ms}`.

**Concurrency:** Redis runs a Lua script without interleaving other commands. When many gateways check one key at the same moment, each check sees the result of the one before. That is why the total allowed stays at the capacity (see [Results](#results)).

**Rejected request:** the gateway does not forward it, and the backend never sees it. The client gets:

```
HTTP/1.1 429
Retry-After: 1                      (seconds, rounded up, at least 1)
X-RateLimit-Limit: 10               (bucket capacity)
X-RateLimit-Remaining: 0

{"error":"rate_limited","retryAfterMs":834}
```

Allowed requests carry `X-RateLimit-Limit` and `X-RateLimit-Remaining` along with the backend's response.

**When a dependency is unavailable:**

| Situation | What the client gets |
|---|---|
| Redis down or slower than the command timeout (100 ms by default, 250 ms in Compose) | `500 Internal Server Error`. The request isn't forwarded. There is no fallback yet |
| Backend refuses the connection or doesn't answer within the read timeout (connect 500 ms, read 2 s) | `503 {"error":"no_healthy_backend"}` with `Retry-After: 5` |
| Backend answers with a 5xx error | The backend's response is passed through unchanged |

Redis is deliberately left out of `/actuator/health`, so a Redis outage doesn't mark the gateways unhealthy. At startup, `RedisWarmup` pings Redis up to 10 times, 250 ms apart. This opens the connection before the first request arrives, and startup never fails because of it.

**Other limiters:**
- **`NAIVE_FIXED_WINDOW`** (`/api/demo/naive` only) does `GET`, compare, `INCR` (+ `EXPIRE`) as separate calls. It is deliberately racy, to show what the Lua script prevents.
- **`NONE`** allows everything and sends no rate-limit headers.
- **`LIMITER_STORE=MEMORY`** replaces Redis with an in-process token bucket (`synchronized` per key). Limits are then per instance. It is meant for local runs without Redis.

### Request lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant N as Nginx
    participant G as Gateway (filters)
    participant R as Redis
    participant B as Backend

    C->>N: GET /api/orders/1 with X-API-Key
    N->>G: forward, X-Real-IP set
    Note over G: X-Gateway-Id and X-Correlation-Id set on every response
    alt no route matches the path
        G-->>C: 404 no_route (backend not called)
    else private route, missing or unknown key
        G-->>C: 401 invalid_api_key (backend not called)
    else client identified
        G->>R: EVALSHA token_bucket.lua on key rl:{orders:free:user_1}:tb
        alt Redis error or timeout
            G-->>C: 500 (backend not called)
        else token taken
            R-->>G: allowed=1, remaining, 0
            G->>B: forward with X-Client-Id and X-Correlation-Id, without X-API-Key
            alt backend answers
                B-->>G: response (any status)
                G-->>C: backend status and body, X-RateLimit-Limit, X-RateLimit-Remaining, X-Served-By
            else connection fails or read times out
                G-->>C: 503 no_healthy_backend, Retry-After 5
            end
        else bucket empty
            R-->>G: allowed=0, 0, retry-after ms
            G-->>C: 429 rate_limited, Retry-After, X-RateLimit-Limit, X-RateLimit-Remaining 0 (backend not called)
        end
    end
```

## Run it locally

**Prerequisites:** Docker with Compose v2. Running the tests also needs JDK 21; the Maven wrapper downloads Maven.

### Start the stack

```bash
docker compose up -d --build --wait     # Redis, 3 backends, 3 gateways, Nginx; returns once all are healthy
```

The first build downloads base images and dependencies and takes a few minutes. No environment variables are needed. The optional overrides are:

| Variable | Default | Effect |
|---|---|---|
| `NGINX_PORT` | `8088` | Host port for Nginx |
| `REDIS_TIMEOUT` | `250ms` | Gateways' Redis command timeout in Compose (the application default is `100ms`) |

| Service | Host port | Container port |
|---|---|---|
| `nginx` | 8088 | 80 |
| `gateway1/2/3` | none (reachable only through Nginx) | 8080 |
| `backend-1/2/3` | 9081 / 9082 / 9083 | 8081 |
| `redis` | none | 6379 |

### Quick demo

The `orders` route gives free-tier clients a 10-token bucket that refills 1 token per second. Send 12 requests back to back as `user_1`:

```bash
for i in $(seq 1 12); do
  curl -s -o /dev/null -w "%{http_code} %header{x-gateway-id} %header{x-ratelimit-remaining}\n" \
    -H "X-API-Key: demo-free-key-1" http://localhost:8088/api/orders/1
done
```

PowerShell:

```powershell
1..12 | ForEach-Object { curl.exe -s -o NUL -w "%{http_code} %header{x-gateway-id} %header{x-ratelimit-remaining}`n" -H "X-API-Key: demo-free-key-1" http://localhost:8088/api/orders/1 }
```

Expected result: ten `200`s, with `Remaining` counting down from 9 to 0 while the requests rotate through gw-1, gw-2 and gw-3, then `429`s. The three gateways share **one** bucket. One token refills every second, so a slow loop may see an extra `200`. (`%header{}` needs curl 7.83 or later.)

Try these next:

```bash
curl -i -H "X-API-Key: demo-free-key-1" http://localhost:8088/api/orders/1      # once blocked: 429, Retry-After: 1
curl -i -H "X-API-Key: demo-premium-key-3" http://localhost:8088/api/orders/1   # premium: separate 100-token bucket
curl -i http://localhost:8088/api/products                                      # 401 invalid_api_key
curl -i http://localhost:8088/nope                                              # 404 no_route
curl -i -X POST http://localhost:8088/auth/login                                # public route, limited per IP (5 tokens)
docker compose down                                                             # stop and remove everything
```

**Demo API keys** (sent as `X-API-Key`): `demo-free-key-1` (`user_1`, free), `demo-free-key-2` (`user_2`, free), `demo-premium-key-3` (`user_3`, premium).

### Configuration

Routes, tiers and API keys are in [`gateway/src/main/resources/application.yml`](gateway/src/main/resources/application.yml). The gateway checks them at startup and refuses to start if any are invalid. These settings come from environment variables:

| Variable | Default | Used by |
|---|---|---|
| `INSTANCE_ID` | `gateway-local` / `mock-local` | Gateway (`X-Gateway-Id`) / backend (`X-Instance-Id`) |
| `REDIS_HOST`, `REDIS_PORT` | `localhost`, `6379` | Gateway |
| `LIMITER_STORE` | `REDIS` | Gateway: `REDIS` (shared) or `MEMORY` (per instance) |
| `MOCK_BACKEND_URLS` | `http://localhost:8081` | Gateway: comma-separated list; only the first URL is used |

**Without Docker:** set `LIMITER_STORE=MEMORY`, then run `./mvnw -f mock-backend/pom.xml spring-boot:run` (port 8081) and `./mvnw -f gateway/pom.xml spring-boot:run` (port 8080). If port 8080 is taken, create the gitignored `gateway/src/main/resources/application-local.yml` containing `server.port: 8090`. On Windows, use `.\mvnw.cmd`.

## API reference

**Gateway-owned endpoints.** Nginx answers `/actuator` with `404`, so these are reachable only on a gateway directly:

| Method | Path | Response |
|---|---|---|
| GET | `/actuator/health` | `{"status":"UP"}` |
| GET | `/actuator/info` | `{}` |

**Forwarded routes.** The path and query are forwarded unchanged to the mock backend:

| Route | Prefix | Auth | Configured algorithm | Algorithm that runs | Limit (capacity, refill) | Backend endpoints |
|---|---|---|---|---|---|---|
| `orders` | `/api/orders` | API key | Token bucket | Lua token bucket | free 10, 1/s · premium 100, 10/s | `GET /api/orders/{id}` (per-client cache, `X-Cache: MISS/HIT`), `POST /api/orders` → `201` |
| `products` | `/api/products` | API key | Sliding window counter | Lua token bucket | free 100, 100/min · premium 1000, 1000/min | `GET /api/products` |
| `login` | `/auth/login` | Public (per IP) | Sliding window log | Lua token bucket | anonymous 5, 5/min | `POST /auth/login` → random token |
| `demo-lua` | `/api/demo/lua` | API key | Token bucket | Lua token bucket | free 100, 100/hour | `GET /api/demo/**` |
| `demo-naive` | `/api/demo/naive` | API key | Naive fixed window | Naive fixed window | free 100 per hour | `GET /api/demo/**` |

**Mock backend only** (on ports 9081–9083 in Compose, not routed through the gateway): `GET`/`POST /chaos` with `{"failureRate": 0..1, "latencyMs": 0..60000}`. This makes `/api/**` and `/auth/**` on that replica slower, or makes them fail with `503`.

```bash
curl -X POST http://localhost:9081/chaos -H "Content-Type: application/json" -d '{"failureRate":1.0}'   # backend-1 fails; gw-1 passes the 503 through
curl -X POST http://localhost:9081/chaos -H "Content-Type: application/json" -d '{}'                    # back to normal
```

### Repository layout

```
gateway/                 Spring Boot gateway + Dockerfile
  src/main/java/.../filter    gateway ID, correlation ID, route, auth and rate-limit filters
  src/main/java/.../limiter   RateLimitService, LimitSpec, keys; redis/ (Lua + naive), local/ (in-memory)
  src/main/java/.../proxy     catch-all controller, RestClient proxy, header rules
  src/main/java/.../config    typed config, route matcher, startup validation
  src/main/resources/lua/     token_bucket.lua
mock-backend/            Spring Boot mock service (orders, products, login, demo, chaos) + Dockerfile
nginx/nginx.conf         load balancer in front of the gateways
loadtest/k6-script.js    accuracy load test
docker-compose.yml       full local stack
docs/                    NOTES.md (decisions, bugs, measurements), TEST-MANUAL.md
```

## Engineering decisions

- **Lua instead of separate read and write calls.** Read, refill, take and save happen in one atomic Redis operation. The naive limiter keeps the separate calls on purpose, so the race it causes can be measured.
- **Redis server time inside the script.** Clock drift between gateways can't change the refill math.
- **One key per route, tier, client and algorithm, with a hash tag.** Changing a tier or an algorithm never reads stale data of another shape (a WRONGTYPE error), and all of a client's keys for a route would land in the same Redis Cluster slot.
- **Short Redis timeouts** (100 ms command, 200 ms connect) instead of Lettuce's 60 s default, so a Redis outage fails fast instead of hanging requests. Compose uses 250 ms: at 100 ms, the laptop used for testing had sporadic client-side timeouts under load, even though the script itself takes about 0.15 ms inside Redis (`docs/NOTES.md`).
- **Spring MVC on virtual threads instead of a reactive gateway.** The code stays simple and blocking, while handling many concurrent requests.
- **The gateway owns identity headers.** The API key is never forwarded. `X-Client-Id` and `X-Correlation-Id` are always overwritten. Hop-by-hop headers are stripped in both directions.
- **One Nginx worker.** Each worker keeps its own round-robin position, so with 12 workers a few requests all landed on gw-1. A single worker rotates predictably.

## Testing

```bash
./mvnw -B -ntp clean verify      # Windows: .\mvnw.cmd -B -ntp clean verify
```

This builds both modules and runs 137 gateway tests and 13 mock-backend tests. CI runs the same command on every push. A second CI job builds both Docker images and checks that they don't run as root.

| Area | Tests |
|---|---|
| Lua token bucket against real Redis (Testcontainers) | `RedisTokenBucketLimiterTest`: allows up to capacity then denies with retry-after, refills on the Redis clock, stores a hash with expiry, keeps keys separate, caps retry-after and expiry. **3 Redis clients × 60 threads × 1020 attempts → exactly 100 allowed, repeated 5 times** |
| Naive limiter against real Redis | `NaiveFixedWindowLimiterTest`: never allows fewer than the limit, and the Redis counter equals the number allowed. The over-admission is logged, not asserted, because it depends on timing |
| In-memory bucket | `InMemoryTokenBucketTest`: 100 threads against a 100-token bucket → exactly 100 allowed, repeated 20 times |
| Filters and HTTP contract | `RateLimitFilterTest`, `AuthFilterTest`, `RouteResolutionFilterTest`, `CorrelationIdFilterTest`, `GatewayIdFilterTest`, `ClientIpResolverTest`, `RouteMatcherTest` |
| Proxy | `ProxyIntegrationTest` (real HTTP stub: header rules, 5xx pass-through), `ProxyUpstreamDownTest` (`503` + `Retry-After: 5`) |
| Config | Binding, validation and startup-failure tests |
| Mock backend | `ApiEndpointsTest`, `ChaosTest` |

The Redis tests need Docker and are skipped when it isn't available (`@Testcontainers(disabledWithoutDocker = true)`).

### Accuracy test (k6)

[`loadtest/k6-script.js`](loadtest/k6-script.js) has one scenario, `accuracy`: 1000 `GET` requests shared by 50 virtual users, sent to `http://nginx` from inside the Compose network. It counts `200`s (per gateway), `429`s and any other status. Both demo routes allow 100 requests per hour, so practically nothing refills during the run, and the correct answer is **100**.

```bash
# 1. Warm up the JVMs with a different client (repeat until "unexpected: 0")
docker run --rm --network rate-limiter-gateway_default -v "$PWD/loadtest:/scripts:ro" \
  -e API_KEY=demo-free-key-2 -e TARGET_PATH=/api/demo/lua grafana/k6 run --quiet /scripts/k6-script.js

# 2. Clear user_1's demo buckets, then measure each route
docker compose exec redis redis-cli DEL "rl:{demo-lua:free:user_1}:tb" "rl:{demo-naive:free:user_1}:nfw"
docker run --rm --network rate-limiter-gateway_default -v "$PWD/loadtest:/scripts:ro" \
  -e TARGET_PATH=/api/demo/lua grafana/k6 run --quiet /scripts/k6-script.js
docker run --rm --network rate-limiter-gateway_default -v "$PWD/loadtest:/scripts:ro" \
  -e TARGET_PATH=/api/demo/naive grafana/k6 run --quiet /scripts/k6-script.js
```

In PowerShell, write `${PWD}\loadtest` instead of `$PWD/loadtest`, and put each command on one line.

### Results

These were recorded on one Windows laptop running Docker Desktop, with k6 and all 9 containers on the same machine. Each run sent 1000 requests from 50 virtual users through Nginx to 3 gateways, with a limit of 100, warm JVMs and cleared buckets. The details are in [docs/NOTES.md](docs/NOTES.md).

| Redis timeout | Lua token bucket allowed | Naive fixed window allowed |
|---|---|---|
| 100 ms (3 runs) | 100, 100, 100 | 104, 111, 116 |
| 250 ms, the Compose default (5 runs) | 100 in all 5 runs | 113, 102, 102, 113, 103 |

- The Lua limit held exactly in every run, with allowed requests spread over all three gateways (for example 35 / 33 / 32).
- The naive limiter went over in every run. Redis's own counter matched k6's count each time.
- With cold JVMs and the 100 ms timeout, some requests failed with `500` (Redis command timeouts on the client side). Even then, Lua never allowed more than 100.

No throughput or latency benchmarks have been recorded yet.

## Current limitations

The plan's later phases cover each of these; none of them is in the code yet.
- **Only the token bucket runs in Redis.** Routes configured as `SLIDING_WINDOW_LOG`, `SLIDING_WINDOW_COUNTER` or `FIXED_WINDOW` are enforced with the Lua token bucket (`RateLimitService.select`).
- **The `failureMode` setting (`FAIL_OPEN`, `FAIL_CLOSED`, `LOCAL_FALLBACK`) is parsed but not used.** A Redis failure always returns `500`.
- **Only the first URL in an upstream's list is used.** There is no consistent hashing, circuit breaker or retry yet.
- **There is no admin API, metrics endpoint, Prometheus/Grafana stack, or structured JSON logging.** Logs are plain text that include the correlation ID and client ID.
