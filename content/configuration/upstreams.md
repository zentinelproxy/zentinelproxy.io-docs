+++
title = "Upstreams"
weight = 5
updated = 2026-10-20
+++

The `upstreams` block defines backend server pools. Each upstream contains one or more targets with load balancing, health checks, and connection pooling.

## Basic Configuration

```kdl
upstreams {
    upstream "backend" {
        target "10.0.1.1:8080"
        target "10.0.1.2:8080"
        target "10.0.1.3:8080"
        load-balancing "round_robin"
    }
}
```

## Targets

### Target Definition

```kdl
upstream "backend" {
    target "10.0.1.1:8080" weight=3
    target "10.0.1.2:8080" weight=2
    target "10.0.1.3:8080" weight=1
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `address` | Required | Target address (`host:port`) |
| `weight` | `1` | Weight for weighted load balancing |

The target parser reads only the address and `weight` (as a property,
`weight=2`, or in the block form `target { address "10.0.1.1:8080"; weight 2 }`).
A per-target `max-requests` limit is not configurable from KDL as of 26.10_3.

### Host-name Targets

A target can be a host name (`target "backend.internal:8080"`) instead of an IP
address. From 26.10_7:

- The name is resolved without blocking a worker thread, and the answer is
  cached. An answer is reused for 5 seconds, then refreshed in the background
  while requests keep using it. A request waits for DNS only on first use, or
  once refreshes have failed for 60 seconds; the old answer is then dropped,
  and the request fails if the new lookup fails too.
- An address that fails to connect is skipped for 30 seconds, and the request
  is retried on the name's other addresses. So `target "localhost:8080"`
  reaches a backend that listens only on `127.0.0.1`, although `localhost`
  usually resolves to `::1` first.

The retry goes back through target selection, so with several targets it can
land on another target. If the route has a
[`retry-policy`](/configuration/routes/#retry-policy), it uses one of its
attempts. Targets given as IP addresses are never retried this way. With a
[health check](#health-check-behavior), addresses the check marks unhealthy are
skipped first.

Host names are resolved by the system resolver, as the host itself resolves
them. From 26.12_17, [`system { resolvers }`](/configuration/server/#upstream-resolvers)
sends these lookups to nameservers you choose instead, for example a VPN's DNS
server for backends whose names only it serves.

Before 26.10_7 a host-name target was resolved with a blocking lookup on every
request, and without a health check only its first resolved address was ever
dialled.

### Target Metadata

Per-target `metadata` is not configurable from KDL as of 26.10_3: the target
parser reads only the address and weight, so a `metadata { }` block inside a
`target` is ignored. (Zones for locality-aware balancing are written into the
address instead; see [Locality-Aware](#locality-aware).)

## Load Balancing

```kdl
upstream "backend" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "round_robin"
}
```

### Algorithms

| Algorithm | Description |
|-----------|-------------|
| `round_robin` | Sequential rotation through targets (default) |
| `least_connections` | Route to target with fewest active connections |
| `weighted_least_conn` | Weighted least connections (connection/weight ratio) |
| `random` | Random target selection |
| `ip_hash` | Consistent routing based on client IP |
| `weighted` | Weighted random selection |
| `consistent_hash` | Consistent hashing for cache-friendly routing |
| `maglev` | Google's Maglev consistent hashing (minimal disruption) |
| `power_of_two_choices` | Pick best of two random targets |
| `adaptive` | Dynamic selection based on response times |
| `peak_ewma` | Latency-based selection using exponential moving average |
| `locality_aware` | Zone-aware routing with fallback strategies |
| `deterministic_subset` | Subset of backends per proxy (large clusters) |
| `least_tokens_queued` | Token-based selection for LLM workloads |
| `sticky` | Cookie-based session affinity, see [Sticky Sessions](#sticky-sessions) |

### Round Robin

```kdl
upstream "backend" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "round_robin"
}
```

Simple sequential rotation. Good for homogeneous backends.

### Weighted

```kdl
system {
    worker-threads 0
}

listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
    }
}

routes {
    route "default" {
        matches { path-prefix "/" }
        upstream "backend"
    }
}

upstreams {
    upstream "backend" {
        target "10.0.1.1:8080" weight=3
        target "10.0.1.2:8080" weight=2
        target "10.0.1.3:8080" weight=1
        load-balancing "weighted"
    }
}

```

Traffic distributed proportionally to weights. Use for:
- Different server capacities
- Gradual rollouts
- A/B testing

### Least Connections

```kdl
upstream "backend" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "least_connections"
}
```

Routes to the target with the fewest active connections. Best for:
- Varying request durations
- Long-running connections
- Heterogeneous workloads

### IP Hash

```kdl
upstream "backend" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "ip_hash"
}
```

Consistent routing based on client IP. Provides session affinity without cookies.

**Note:** Clients behind shared NAT will route to the same target. Behind a load
balancer, list it in the listener's
[`trusted-proxies`](/configuration/listeners/#trusted-proxies) so the hash uses
the client's address from `X-Forwarded-For` rather than the load balancer's.

Before 26.10_5 no client address reached peer selection: `ip_hash` sent every
client to the same target, and `consistent_hash` did not hash on the client.

### Sticky Sessions

```kdl
upstreams {
    upstream "backend" {
        target "10.0.1.1:8080"
        target "10.0.1.2:8080"
        load-balancing "sticky" {
            cookie-name "SERVERID"     // default "SERVERID"
            cookie-ttl 3600            // seconds, or a duration such as "1h"
            cookie-path "/"
            cookie-secure #true        // default #true
            cookie-same-site "lax"     // "strict", "lax" or "none"
            fallback "round_robin"     // algorithm for requests without a valid cookie
        }
    }
}
```

The proxy sets a signed affinity cookie and sends later requests
with that cookie to the same target. A request without a valid cookie is
balanced with `fallback` (default `round_robin`).

An unknown `fallback` or `cookie-same-site` value keeps the default (round
robin, `lax`). From 26.10_6 it is logged at load and reported by
`zentinel test` and `zentinel lint` as "is being ignored", with a suggestion
for a misspelled algorithm; before, it was used silently.

### Consistent Hash

```kdl
upstream "backend" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "consistent_hash"
}
```

Consistent hashing minimizes redistribution when targets are added/removed. Ideal for:
- Caching layers
- Stateful backends
- Maintaining locality

### Power of Two Choices

```kdl
upstream "backend" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "power_of_two_choices"
}
```

Randomly selects two targets, routes to the one with fewer connections. Provides:
- Near-optimal load distribution
- O(1) selection time
- Better than pure random

### Adaptive

```kdl
upstream "backend" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "adaptive"
}
```

Dynamically adjusts routing based on observed response times and error rates. The adaptive balancer continuously learns from request outcomes and automatically routes traffic away from slow or failing backends.

#### How It Works

1. **Weight Adjustment**: Each target starts with its configured weight. The balancer adjusts effective weights based on performance:
   - Targets with high error rates have their weights reduced
   - Targets with high latency have their weights reduced
   - Healthy, fast targets recover their weights over time

2. **EWMA Smoothing**: Error rates and latencies use Exponentially Weighted Moving Averages to smooth out transient spikes and focus on sustained trends.

3. **Circuit Breaker Integration**: Targets with consecutive failures are temporarily removed from rotation, then gradually reintroduced.

4. **Latency Feedback**: Every request reports its latency back to the balancer, enabling real-time performance awareness.

#### Selection Algorithm

For each request, the adaptive balancer:
1. Calculates a score for each healthy target: `score = weight / (1 + connections + error_penalty + latency_penalty)`
2. Uses weighted random selection based on scores
3. Targets with better performance get proportionally more traffic

#### Default Thresholds

| Parameter | Default | Description |
|-----------|---------|-------------|
| Error threshold | 5% | Error rate that triggers weight penalty |
| Latency threshold | 500ms | p99 latency that triggers penalty |
| Min weight ratio | 10% | Minimum weight (fraction of original) |
| Max weight ratio | 200% | Maximum weight (fraction of original) |
| Adjustment interval | 10s | How often weights are recalculated |
| Min requests | 100 | Minimum requests before adjusting |

#### When to Use Adaptive

**Best for:**
- Heterogeneous backends with varying performance
- Services with unpredictable load patterns
- Environments where backend health fluctuates
- Gradual degradation scenarios

**Consider alternatives when:**
- All backends have identical performance (use `round_robin`)
- Session affinity is required (use `ip_hash` or `consistent_hash`)
- You need deterministic routing (use `weighted`)

#### Example: API with Variable Backend Performance

```kdl
upstream "api" {
    target "api-1.internal:8080" weight=100
    target "api-2.internal:8080" weight=100
    target "api-3.internal:8080" weight=100
    load-balancing "adaptive"
    health-check {
        type "http" {
            path "/health"
            expected-status 200
        }
        interval-secs 5
        unhealthy-threshold 3
    }
}
```

If `api-2` starts responding slowly, traffic automatically shifts to `api-1` and `api-3`. When `api-2` recovers, it gradually receives more traffic again.

### Maglev

```kdl
upstream "cache-cluster" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "maglev"
}
```

Google's Maglev consistent hashing algorithm provides O(1) lookup with minimal disruption when backends are added or removed. Uses a permutation-based lookup table for fast, consistent routing.

#### How It Works

1. **Lookup Table**: Builds a 65,537-entry lookup table mapping hash values to backends
2. **Permutation Sequences**: Each backend generates a unique permutation for table population
3. **Minimal Disruption**: When backends change, only ~1/N keys are remapped (N = number of backends)
4. **Hash Key Sources**: Can hash on client IP, header value, cookie, or request path

#### When to Use Maglev

**Best for:**
- Large cache clusters requiring consistent routing
- Services where session affinity matters
- Minimizing cache invalidation during scaling
- High-throughput systems needing O(1) selection

**Comparison with `consistent_hash`:**
- Maglev: Better load distribution, O(1) lookup, more memory
- Consistent Hash: Ring-based, O(log N) lookup, less memory

### Peak EWMA

```kdl
upstream "api" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "peak_ewma"
}
```

Twitter Finagle's Peak EWMA (Exponentially Weighted Moving Average) algorithm tracks latency and selects backends with the lowest predicted completion time.

#### How It Works

1. **EWMA Tracking**: Maintains exponentially weighted moving average of each backend's latency
2. **Peak Detection**: Uses the maximum of EWMA and recent latency to quickly detect spikes
3. **Load Penalty**: Penalizes backends with active connections
4. **Decay Time**: Old latency observations decay over time (default: 10 seconds)

#### Selection Algorithm

For each request, Peak EWMA:
1. Calculates `load_score = peak_latency × (1 + active_connections × penalty)`
2. Selects the backend with the lowest load score
3. Reports actual latency after request completes

#### When to Use Peak EWMA

**Best for:**
- Heterogeneous backends with varying performance
- Latency-sensitive applications
- Backends with unpredictable response times
- Services where slow backends should be avoided

**Consider alternatives when:**
- All backends have identical performance (use `round_robin`)
- Session affinity is required (use `maglev` or `consistent_hash`)

### Locality-Aware

```kdl
upstream "global-api" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "locality_aware"
}
```

Prefers targets in the same zone or region as the proxy, falling back to other zones when local targets are unavailable.

#### Zone Configuration

A target's zone is taken from a prefix on its address, `zone/host:port` (or
`zone=zone,host:port`); targets without a prefix are in zone `unknown`. The
proxy's own zone comes from the `ZENTINEL_ZONE` environment variable (then
`ZONE`, then `REGION`; `default` if none is set).

```kdl
upstream "global-api" {
    load-balancing "locality_aware"
    target "us-east-1a/10.0.1.1:8080"
    target "us-east-1b/10.0.1.2:8080"
    target "us-west-2a/10.0.2.1:8080"
}
```

#### Fallback

When no local targets are healthy, requests are spread round-robin across the
healthy targets in other zones. The fallback strategy is not configurable from
KDL as of 26.10_3.

#### When to Use Locality-Aware

**Best for:**
- Multi-region deployments
- Minimizing cross-zone latency
- Reducing data transfer costs
- Geographic data residency requirements

### Deterministic Subsetting

```kdl
upstream "large-cluster" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "deterministic_subset"
}
```

For very large clusters (1000+ backends), limits each proxy instance to a deterministic subset of backends, reducing connection overhead while ensuring even distribution.

#### How It Works

1. **Subset Selection**: Each proxy uses a consistent hash to select its subset
2. **Deterministic**: Same proxy ID always selects the same subset
3. **Even Distribution**: Across all proxies, each backend receives roughly equal traffic
4. **Subset Size**: Default 10 backends per proxy (configurable)

#### When to Use Deterministic Subsetting

**Best for:**
- Very large backend pools (1000+ targets)
- Reducing connection overhead
- Limiting memory usage per proxy
- Services where full-mesh connectivity is impractical

**Trade-offs:**
- Each proxy only sees a subset of backends
- Subset changes when proxy restarts with different ID
- Less effective with small backend pools

### Weighted Least Connections

```kdl
upstream "mixed-capacity" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "weighted_least_conn"
}
```

Combines weight with connection counting. Selects the backend with the lowest ratio of active connections to weight.

#### Selection Algorithm

```
score = active_connections / weight
```

A backend with weight 200 and 10 connections (score: 0.05) is preferred over a backend with weight 100 and 6 connections (score: 0.06).

#### Example: Mixed Capacity Backends

```kdl
system {
    worker-threads 0
}

listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
    }
}

routes {
    route "default" {
        matches { path-prefix "/" }
        upstream "mixed-capacity"
    }
}

upstreams {
    // Large server can handle 2x traffic, medium is standard, small is half capacity
    upstream "mixed-capacity" {
        target "large-server:8080" weight=200
        target "medium-server:8080" weight=100
        target "small-server:8080" weight=50
        load-balancing "weighted_least_conn"
    }
}
```

#### When to Use Weighted Least Connections

**Best for:**
- Heterogeneous backend capacities
- Mixed old/new hardware
- Gradual capacity scaling
- Long-running requests with varying backend power

**Comparison with `least_connections`:**
- `least_connections`: Ignores weight, pure connection count
- `weighted_least_conn`: Accounts for backend capacity via weight

### Least Tokens Queued

```kdl
upstream "llm-backend" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "least_tokens_queued"
}
```

Specialized algorithm for LLM/inference workloads. Selects the backend with the fewest estimated tokens currently being processed.

#### How It Works

1. **Token Estimation**: Parses request body to estimate input tokens
2. **Queue Tracking**: Tracks estimated tokens queued per backend
3. **Selection**: Routes to backend with lowest token queue
4. **Completion Tracking**: Updates queue when requests complete

#### When to Use Least Tokens Queued

**Best for:**
- LLM inference backends (OpenAI-compatible APIs)
- Services where request cost varies by input size
- GPU-bound workloads with token-based processing
- Balancing across heterogeneous inference hardware

## Health Checks

### HTTP Health Check

```kdl
upstream "backend" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    health-check {
        type "http" {
            path "/health"
            expected-status 200
            host "backend.internal"  // Optional Host header
        }
        interval-secs 10
        timeout-secs 5
        healthy-threshold 2
        unhealthy-threshold 3
    }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `type` | Required | Check type (`http`, `tcp`, `grpc`, `mcp`, `inference`) |
| `interval-secs` | `10` | Time between checks |
| `timeout-secs` | `5` | Check timeout |
| `healthy-threshold` | `2` | Successes to mark healthy |
| `unhealthy-threshold` | `3` | Failures to mark unhealthy |

The HTTP check sends a `GET` for `path` with a `Host` header (`host`, or `localhost` if unset),
and counts the target healthy when the status equals `expected-status` and the
answer arrives within `timeout-secs`. Before 26.10_5 only `200` counted, the
timeout was a fixed second, and probes for a `path` other than `/` were sent
without a `Host` header.

### TCP Health Check

```kdl
upstream "database" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    health-check {
        type "tcp"
        interval-secs 5
        timeout-secs 2
    }
}
```

Simple TCP connection check. Use for non-HTTP services.

### gRPC Health Check

```kdl
upstream "grpc-service" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    health-check {
        type "grpc" {
            service "my.service.Name"
        }
        interval-secs 10
        timeout-secs 5
    }
}
```

Uses the standard [gRPC Health Checking Protocol](https://grpc.io/docs/guides/health-checking/) (`grpc.health.v1.Health`).

#### Service Name

The `service` field specifies which service to check:
- **Empty string `""`**: Checks overall server health
- **Service name**: Checks health of a specific service (e.g., `"my.package.MyService"`)

```kdl
upstream "grpc-backend" {
    target "127.0.0.1:50051"
    health-check {
        // Check overall server health
        type "grpc" {
            service ""
        }
    }
}

upstream "grpc-app" {
    target "127.0.0.1:50052"
    health-check {
        // Check specific service
        type "grpc" {
            service "myapp.UserService"
        }
    }
}
```

#### Response Handling

| Status | Result |
|--------|--------|
| `SERVING` | Healthy |
| `NOT_SERVING` | Unhealthy |
| `UNKNOWN` | Unhealthy |
| `SERVICE_UNKNOWN` | Unhealthy |
| Connection failure | Unhealthy |

#### Example: gRPC Microservices

```kdl
upstream "user-service" {
    target "user-svc-1.internal:50051"
    target "user-svc-2.internal:50051"
    load-balancing "least_connections"
    health-check {
        type "grpc" {
            service "user.UserService"
        }
        interval-secs 5
        timeout-secs 3
        healthy-threshold 2
        unhealthy-threshold 2
    }
}
```

### MCP Health Check

```kdl
upstream "mcp-pool" {
    target "mcp-1:8090"
    target "mcp-2:8090"
    health-check {
        type "mcp" {
            path "/mcp"
            expected-tools "search_docs" "get_weather"
        }
        interval-secs 30
        timeout-secs 5
    }
}
```

Speaks the Model Context Protocol rather than checking that a socket is open.

A TCP check proves something is listening. An HTTP check proves something
answered 200. Neither says the server still speaks MCP — and many MCP servers
expose no `/health` endpoint at all, so for an upstream whose entire purpose is
serving tool calls, the usual checks confirm the least interesting property
available.

| Option | Default | Description |
|--------|---------|-------------|
| `path` | `"/"` | Path to POST the probe to |
| `expected-tools` | *(unset)* | Tools that must be present for the backend to be healthy |

#### What it checks

The probe speaks the MCP revision the server does (from 26.12_19):

- **2026-07-28:** it sends `server/discover`, which every server of that
  revision must answer, and requires a JSON-RPC result.
- **Earlier revisions:** a server that does not answer that with a result is
  sent `initialize`, and the result must carry a `protocolVersion`. The probe
  remembers this and starts with `initialize` from then on, until a check
  fails.

A server of an earlier revision may therefore log one unknown method,
`server/discover`, at startup, after a reload and after a failed check. A
server that accepts connections but never answers can take twice `timeout-secs`
to fail one check.

Zentinel 26.12_18 and earlier announced `2026-07-28` but sent an `initialize`
which that revision does not have, so a server that enforces the revision was
marked unhealthy while it served requests. Use an `http` check with those
releases.

With `expected-tools` set it then asks `tools/list` and requires every named
tool to be present. This is the case worth configuring: a server that is
listening and initialising but has lost the backend behind its tools is
**unhealthy**, and gets taken out of rotation instead of being left to fail
real calls.

A JSON-RPC error is treated as unhealthy even though it arrives with HTTP 200 —
which is precisely the failure a plain HTTP check cannot see.

Both response framings are understood: `application/json` and the
`text/event-stream` of Streamable HTTP.

#### Failover

Health checking only buys you something with somewhere to fail over to. With
two or more targets, a backend that stops satisfying the check is removed from
selection until it satisfies it again, subject to `healthy-threshold` and
`unhealthy-threshold`.

#### Watch the run-together trap

Written on one line, `expected-tools` is swallowed as an argument to `path` and
the check silently degrades to liveness only:

```kdl,fragment
// Wrong — expected-tools is read as an argument to path
type "mcp" { path "/mcp" expected-tools "search_docs" }

// Right
type "mcp" {
    path "/mcp"
    expected-tools "search_docs"
}
```

`zentinel lint` reports this, so run it after editing a health check.

### Health Check Behavior

When a target fails health checks:

1. Target marked **unhealthy** after `unhealthy-threshold` consecutive failures
2. Traffic stops routing to the unhealthy target, under every load-balancing algorithm
3. Health checks continue at `interval-secs`
4. Target marked **healthy** after `healthy-threshold` consecutive successes
5. Traffic resumes to the recovered target

If every target of an upstream is unhealthy, requests routed to it get
**`503 Service Unavailable`**; Zentinel does not fall back to sending traffic
to failing targets. A successful proxied request does not put a target back
into rotation while its check is failing.

Each target is probed once per `interval-secs`, and each upstream on its own
interval. Upstreams that get their targets from [`discovery`](#service-discovery)
are probed at the discovered addresses.

Health checks follow configuration reloads. On `SIGHUP`, a `health-check`
added to an upstream starts probing, a changed one restarts with the new
settings and a clean slate, and a removed one stops and returns every target to
rotation. Upstreams whose check did not change keep their health state.

From 26.10_6, targets given as a host name (`target "backend.internal:80"`)
are health-checked:

- The name is resolved at the start of every probe cycle, and **every**
  resolved address is probed, with the same `Host` as for an IP target.
- The target is healthy while any of its addresses is. If the name fails to
  resolve for `unhealthy-threshold` cycles, the target is marked unhealthy.
- When a request is sent to the target, the proxy dials the first resolved
  address the checker has not marked unhealthy. For `localhost`, which
  often resolves to `::1` first, an IPv4-only backend is therefore reached reliably.

From 26.10_7 a host-name target without a health check also falls back across
its addresses: one that refuses a connection is skipped for 30 seconds, and
the request is retried on the others. See
[Host-name Targets](#host-name-targets).

Before 26.10_6 host-name targets were never probed and stayed in rotation
whatever their state, and the proxy always dialled the first resolved address.

**Before 26.10_5:** probe results were not used for routing (a failing target
kept its share of traffic, and with all targets failing requests still went to
them), a reload did not start, change or stop checks, every target was probed
twice per interval, and discovery-backed upstreams were not probed. Restart
the proxy after changing a health check on those releases.

## Connection Pool

```kdl
system {
    worker-threads 0
}

listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
    }
}

routes {
    route "default" {
        matches { path-prefix "/" }
        upstream "backend"
    }
}

upstreams {
    upstream "backend" {
        target "127.0.0.1:3000"
        connection-pool {
            idle-timeout-secs 60
        }
    }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `idle-timeout-secs` | `60` | Close idle connections after |

`max-connections`, `max-idle` and `max-lifetime-secs` (or `max-lifetime`) are
read but not applied: connections to a target are not capped, the idle
connections kept are a fixed number for the whole proxy (256), not set per
upstream, and connections are not closed because of their age. From 26.11_5
the proxy logs each one when the configuration is loaded, `zentinel lint`
reports it, and `zentinel test --strict` fails on it. Remove the lines.

There is no per-upstream connection cap. To protect a backend that accepts few
connections, bound the requests sent to it with a route
[rate limit](/configuration/filters/).

## Timeouts

```kdl
system {
    worker-threads 0
}

listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
    }
}

routes {
    route "default" {
        matches { path-prefix "/" }
        upstream "backend"
    }
}

upstreams {
    upstream "backend" {
        target "127.0.0.1:3000"
        timeouts {
            connect-secs 10
            request-secs 60
            read-secs 30
            write-secs 30
        }
    }
}
```

| Timeout | Default | Description |
|---------|---------|-------------|
| `connect-secs` | `10` | TCP connection timeout |
| `request-secs` | `60` | Total request timeout |
| `read-secs` | `30` | Read timeout (response) |
| `write-secs` | `30` | Write timeout (request body) |

### Timeout Recommendations

| Service Type | connect | request | read | write |
|--------------|---------|---------|------|-------|
| Fast API | 5 | 30 | 15 | 15 |
| Standard API | 10 | 60 | 30 | 30 |
| Slow/batch | 10 | 300 | 120 | 60 |
| File upload | 10 | 600 | 30 | 300 |

## Circuit Breaker

Every target of an upstream has a circuit breaker of its own. The `circuit-breaker` block sets the thresholds for all targets of the upstream; without one, the defaults below are used. When a target fails `failure-threshold` times in a row, its breaker trips (opens) and the target is taken out of selection while the other targets keep serving. After `timeout-seconds`, up to `half-open-max-requests` are allowed concurrently in half-open mode. When `success-threshold` requests succeed, the breaker recloses and the target gets traffic again. When every target's breaker is open, the upstream answers `503 Service Unavailable` (from 26.12_1). The state of each breaker is exported as [`zentinel_circuit_breaker_state`](/reference/metrics/#zentinel-circuit-breaker-state).

```kdl
upstreams {
    upstream "backend" {
        target "127.0.0.1:8000"
        circuit-breaker {
            failure-threshold 5
            success-threshold 2
            timeout-seconds 30
            half-open-max-requests 1
        }
    }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `failure-threshold` | `5` | Failures before opening circuit |
| `success-threshold` | `2` | Successes to close circuit |
| `timeout-seconds` | `30` | Time before trying half-open |
| `half-open-max-requests` | `1` | Trial requests in flight at once in half-open |

A WebSocket upgrade the target grants (101) counts as a success, however the
session ends later: a reset or an idle timeout of the session does not count
against the target (from 26.12_18). An upgrade the target refuses or fails is
counted like any other request.

`half-open-max-requests` limits the trials in flight, not the trials in a
half-open period: a trial gives its slot back once its result is recorded, so
`success-threshold` may be larger than `half-open-max-requests` (from 26.12_18;
before, a breaker whose `success-threshold` was more than one above
`half-open-max-requests` refused requests to a recovered target until the
half-open period started over).

Circuit breaker states:
- **Closed**: Normal operation, requests flow through
- **Open**: Requests fail immediately (circuit tripped)
- **Half-Open**: Limited requests to test recovery

## HTTP/2 over Cleartext (h2c) {#h2c}

An upstream without `tls` is spoken to over HTTP/1.1. For a trusted internal
backend that speaks HTTP/2 without TLS, set `h2c #true` (from 26.10_11):

```kdl
upstreams {
    upstream "grpc-internal" {
        target "10.0.2.1:50051"
        h2c #true
    }
}
```

- HTTP/2 is used with prior knowledge. There is no negotiation and no
  fallback: a backend that does not speak HTTP/2 fails the request.
- `zentinel test` rejects `h2c` together with a `tls` block, `max-version 1`
  or `min-version 1`.
- `http-version { min-version 2 }` on an upstream without `tls` is a
  configuration error that points to `h2c` (it used to be served over HTTP/1.1
  without a word).
- Gateway API GRPCRoute backends use h2c automatically.

See [Performance Tuning: HTTP/2 to upstreams](/operations/performance-tuning/#http-2-to-upstreams)
for `max-h2-streams` and the other `http-version` settings.

## Upstream TLS

When your backend serves HTTPS (typically on port 443), you **must** add a `tls` block to the upstream. Without it, Zentinel connects with plaintext HTTP, which causes TLS handshake failures, connection resets, or redirect loops.

> **Common pitfall:** Setting a target address to `:443` without a `tls` block is the most frequent cause of 502 errors and redirect loops. If your backend expects HTTPS, you need the `tls` block. See [Troubleshooting: Redirect Loops](../../operations/troubleshooting/#redirect-loops) for details.

### Basic TLS to Upstream

```kdl
system {
    worker-threads 0
}

listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
    }
}

routes {
    route "default" {
        matches { path-prefix "/" }
        upstream "secure-backend"
    }
}

upstreams {
    upstream "secure-backend" {
        target "backend.internal:443"
        tls {
            sni "backend.internal"
        }
    }
}
```

### mTLS to Upstream

```kdl
system {
    worker-threads 0
}

listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
    }
}

routes {
    route "default" {
        matches { path-prefix "/" }
        upstream "mtls-backend"
    }
}

upstreams {
    upstream "mtls-backend" {
        target "secure.internal:443"
        tls {
            sni "secure.internal"
            client-cert "/etc/zentinel/certs/client.crt"
            client-key "/etc/zentinel/certs/client.key"
        }
    }
}
```

### TLS Options

| Option | Description |
|--------|-------------|
| `sni` | Server Name Indication hostname |
| `client-cert` | Client certificate for mTLS |
| `client-key` | Client private key for mTLS |
| `insecure-skip-verify` | Skip certificate verification (testing only) |

**Warning:** Never use `insecure-skip-verify` in production.

An upstream's certificate is verified against the platform's trusted root
certificates. `ca-cert` in an upstream's `tls` block is read but not applied
(the file is not read), and from 26.11_5 the proxy, `zentinel lint` and
`zentinel test --strict` report it. For a backend whose certificate is issued
by a private CA, add that CA to the system trust store of the host or image
that runs Zentinel.

### Complete HTTPS Upstream Example

A full configuration proxying to an HTTPS backend (for example, an external API or a backend behind TLS):

```kdl
system {
    worker-threads 0
}

listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
    }
}

routes {
    route "api" {
        matches {
            path-prefix "/api/"
        }
        upstream "external-api"
    }
}

upstreams {
    upstream "external-api" {
        target "api.example.com:443"
        tls {
            sni "api.example.com"
        }
        health-check {
            type "http" {
                path "/health"
                expected-status 200
            }
            interval-secs 10
        }
    }
}
```

> **Note:** The `sni` value should match the hostname the backend's TLS certificate is issued for. If your backend serves `www.example.com`, set `sni "www.example.com"` even if the target address uses an IP.

## Complete Examples

### Multi-tier Application

```kdl
upstreams {
    // Web tier
    upstream "web" {
        target "web-1.internal:8080" weight=2
        target "web-2.internal:8080" weight=2
        target "web-3.internal:8080" weight=1
        load-balancing "weighted"
        health-check {
            type "http" {
                path "/health"
                expected-status 200
            }
            interval-secs 10
            timeout-secs 5
        }
    }

    // API tier
    upstream "api" {
        target "api-1.internal:8080"
        target "api-2.internal:8080"
        load-balancing "least_connections"
        health-check {
            type "http" {
                path "/api/health"
                expected-status 200
            }
            interval-secs 5
            unhealthy-threshold 2
        }
        timeouts {
            connect-secs 5
            request-secs 30
        }
    }

    // Cache tier
    upstream "cache" {
        target "cache-1.internal:6379"
        target "cache-2.internal:6379"
        target "cache-3.internal:6379"
        load-balancing "consistent_hash"
        health-check {
            type "tcp"
            interval-secs 5
            timeout-secs 2
        }
    }
}
```

### Blue-Green Deployment

```kdl
upstreams {
    // Blue environment (current)
    upstream "api-blue" {
        target "api-blue-1.internal:8080"
        target "api-blue-2.internal:8080"
    }

    // Green environment (new version)
    upstream "api-green" {
        target "api-green-1.internal:8080"
        target "api-green-2.internal:8080"
    }

    // Canary routing (90% blue, 10% green)
    upstream "api-canary" {
        target "api-blue-1.internal:8080" weight=45
        target "api-blue-2.internal:8080" weight=45
        target "api-green-1.internal:8080" weight=5
        target "api-green-2.internal:8080" weight=5
        load-balancing "weighted"
    }
}
```

### Secure Internal Service

```kdl
upstreams {
    upstream "payment-service" {
        target "payment.internal:443"
        tls {
            sni "payment.internal"
            client-cert "/etc/zentinel/certs/zentinel-client.crt"
            client-key "/etc/zentinel/certs/zentinel-client.key"
        }
        health-check {
            type "http" {
                path "/health"
                expected-status 200
                host "payment.internal"
            }
            interval-secs 10
        }
        timeouts {
            connect-secs 5
            request-secs 30
        }
    }
}
```

## Default Values

| Setting | Default |
|---------|---------|
| `load-balancing` | `round_robin` |
| `target.weight` | `1` |
| `health-check.interval-secs` | `10` |
| `health-check.timeout-secs` | `5` |
| `health-check.healthy-threshold` | `2` |
| `health-check.unhealthy-threshold` | `3` |
| `connection-pool.idle-timeout-secs` | `60` |
| `timeouts.connect-secs` | `10` |
| `timeouts.request-secs` | `60` |
| `timeouts.read-secs` | `30` |
| `timeouts.write-secs` | `30` |

## Service Discovery

Instead of static targets, upstreams can discover backends dynamically from external sources.

### How discovery behaves

The same lifecycle applies to every discovery backend:

- **Resolved before serving.** The source is queried once while the proxy
  starts, so an upstream is populated before it takes its first request.
- **Refreshed in the background.** Each source is re-queried on its own
  `refresh-interval` (`watch-interval` for `file`). When the set of backends
  changes, the upstream is rebuilt and swapped in atomically; in-flight requests
  finish against the pool they started on.
- **Circuit breaker state survives a refresh.** A backend that is still present
  after a refresh keeps its circuit breaker, so a failing backend stays ejected
  instead of being treated as healthy again on every interval. Backends that
  disappear have their breaker discarded.
- **Static targets are kept.** A `target` listed alongside a `discovery` block
  is always part of the pool. Discovered backends are added to it, which lets
  you pin a fixed backend next to a discovered set.
- **Failure keeps the last known good set.** If the source cannot be reached,
  the upstream keeps serving the backends it already has and retries on the next
  interval. If it cannot be reached during startup, the upstream begins with
  only its static targets (if any) rather than preventing the proxy from
  starting.
- **An empty result is honoured.** A source that answers with no backends leaves
  the upstream with none, and requests to it fail until backends reappear. This
  is logged at `WARN`.

Two metrics are exported per discovery-backed upstream:

| Metric | Type | Description |
|--------|------|-------------|
| `zentinel_upstream_discovery_refreshes_total` | counter | Refreshes that changed the target set |
| `zentinel_upstream_discovery_targets` | gauge | Targets currently resolved |

<div class="callout callout-note">

Settings are validated against the discovery type you name. Putting a `hostname`
inside a `discovery "consul"` block is a configuration error rather than a
silently ignored key.

</div>

### DNS Discovery

```kdl
upstream "api" {
    discovery "dns" {
        hostname "api.internal.example.com"
        port 8080
        refresh-interval 30
    }
}
```

Resolves A/AAAA records and uses all IPs as targets.

| Option | Default | Description |
|--------|---------|-------------|
| `hostname` | Required | DNS name to resolve |
| `port` | Required | Port for all discovered backends |
| `refresh-interval` | `30` | Seconds between DNS lookups |

### Consul Discovery

```kdl
system {
    worker-threads 0
}

listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
    }
}

routes {
    route "default" {
        matches { path-prefix "/" }
        upstream "backend"
    }
}

upstreams {
    upstream "backend" {
        target "127.0.0.1:3000"
        discovery "consul" {
            address "http://consul.internal:8500"
            service "backend-api"
            datacenter "dc1"
            only-passing #true
            refresh-interval 10
            tag "production"
        }
    }
}

```

Discovers backends from Consul's service catalog.

| Option | Default | Description |
|--------|---------|-------------|
| `address` | Required | Consul HTTP API address |
| `service` | Required | Service name in Consul |
| `datacenter` | None | Consul datacenter |
| `only-passing` | `true` | Only return healthy services |
| `refresh-interval` | `10` | Seconds between queries |
| `tag` | None | Filter by service tag |

### Kubernetes Discovery

Discover backends from Kubernetes Endpoints. Supports both in-cluster and kubeconfig authentication.

#### In-Cluster Configuration

When running inside Kubernetes, Zentinel automatically uses the pod's service account:

```kdl
upstream "k8s-backend" {
    discovery "kubernetes" {
        namespace "production"
        service "api-server"
        port-name "http"
        refresh-interval 10
    }
}
```

#### Kubeconfig File

For running outside the cluster or with custom credentials:

```kdl
upstream "k8s-backend" {
    discovery "kubernetes" {
        namespace "default"
        service "my-service"
        port-name "http"
        refresh-interval 10
        kubeconfig "~/.kube/config"
    }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `namespace` | Required | Kubernetes namespace |
| `service` | Required | Service name |
| `port-name` | None | Named port to use (uses first port if omitted) |
| `refresh-interval` | `10` | Seconds between endpoint queries |
| `kubeconfig` | None | Path to kubeconfig file (uses in-cluster if omitted) |

#### Kubeconfig Authentication Methods

Zentinel supports multiple authentication methods from kubeconfig:

**Token Authentication:**
```yaml
users:
- name: my-user
  user:
    token: eyJhbGciOiJSUzI1NiIs...
```

**Client Certificate:**
```yaml
users:
- name: my-user
  user:
    client-certificate-data: LS0tLS1C...
    client-key-data: LS0tLS1C...
```

**Exec-based (e.g., AWS EKS):**
```yaml
users:
- name: eks-user
  user:
    exec:
      apiVersion: client.authentication.k8s.io/v1beta1
      command: aws
      args:
        - eks
        - get-token
        - --cluster-name
        - my-cluster
```

#### Feature Flag

Kubernetes discovery with kubeconfig requires the `kubernetes` feature:

```bash
cargo build --features kubernetes
```

### File-based Discovery

Discover backends from a simple text file. The file is watched for changes and backends are reloaded automatically.

```kdl
upstream "api" {
    discovery "file" {
        path "/etc/zentinel/backends/api-servers.txt"
        watch-interval 5
    }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `path` | Required | Path to the backends file |
| `watch-interval` | `5` | Seconds between file modification checks |

#### File Format

One backend per line with optional weight parameter:

```text
# Backend servers for API cluster
# Updated: 2026-01-11

10.0.1.1:8080
10.0.1.2:8080 weight=2
10.0.1.3:8080 weight=3

# Standby server (lower weight)
10.0.1.4:8080 weight=1
```

**Format rules:**
- Lines starting with `#` are comments
- Empty lines are ignored
- Format: `host:port` or `host:port weight=N`

### Static Discovery

A fixed list of backends, written as a discovery source rather than as `target`
nodes. Useful when a configuration is generated from a template that switches
between discovery backends, so the shape of the upstream does not change with
it.

```kdl
upstream "api" {
    discovery "static" {
        backends "10.0.1.1:8080" "10.0.1.2:8080"
    }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `backends` | Required | One or more `host:port` addresses |

A static list cannot change, so it is resolved once and never refreshed.

### DNS SRV Discovery

```kdl
upstream "api" {
    discovery "dns-srv" {
        service "_http._tcp.api.internal.example.com"
        refresh-interval 30
    }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `service` | Required | SRV record name |
| `refresh-interval` | `30` | Seconds between lookups |

Resolves SRV records directly: the **port and weight come from the record**,
which is the reason to use SRV rather than `dns` with a fixed port. Each SRV
target is then resolved to its A/AAAA addresses, and both address families are
used.

Selection follows [RFC 2782](https://www.rfc-editor.org/rfc/rfc2782):

- Only the **lowest-numbered priority** present receives traffic. Higher numbers
  are standby targets and are not mixed into the active set.
- Within that priority, the record's **weight** becomes the backend weight, so
  SRV weighting reaches the load balancer. A weight of `0` is treated as `1`,
  since `0` means "no preference" rather than "never select".
- A target of `.` means the service is explicitly unavailable and yields no
  backends rather than being resolved as a hostname.

A target that fails to resolve is skipped with a warning rather than discarding
the rest of the set.
- Hostnames are resolved via DNS
- Default weight is `1` if not specified

#### Use Cases

**External configuration management:**
```kdl
// Backends managed by Ansible/Puppet/Chef
upstream "backend" {
    discovery "file" {
        path "/etc/zentinel/backends/managed-by-ansible.txt"
        watch-interval 10
    }
}
```

**Integration with custom scripts:**
```bash
#!/bin/bash
# update-backends.sh - Run by cron or external system
consul catalog nodes -service=api | \
    awk '{print $2":8080"}' > /etc/zentinel/backends/api.txt
```

```kdl
upstream "api" {
    discovery "file" {
        path "/etc/zentinel/backends/api.txt"
        watch-interval 5
    }
}
```

**Manual failover control:**
```text
# Primary datacenter
10.0.1.1:8080 weight=10
10.0.1.2:8080 weight=10

# DR datacenter (uncomment during failover)
# 10.0.2.1:8080 weight=10
# 10.0.2.2:8080 weight=10
```

#### Hot Reload Behavior

File-based discovery automatically detects changes:

1. **Modification check**: File modification time is checked every `watch-interval` seconds
2. **Reload trigger**: When file is modified, backends are re-read
3. **Graceful update**: New backends are added, removed backends drain connections
4. **Cache fallback**: If file becomes temporarily unavailable, last known backends are used

#### File Permissions

Ensure Zentinel can read the backends file:

```bash
# Create directory
sudo mkdir -p /etc/zentinel/backends
sudo chown zentinel:zentinel /etc/zentinel/backends

# Create backends file
echo "10.0.1.1:8080" | sudo tee /etc/zentinel/backends/api.txt
sudo chmod 644 /etc/zentinel/backends/api.txt
```

### Static Discovery

Explicitly define backends (default behavior when `targets` is used):

```kdl
upstream "backend" {
    discovery "static" {
        backends "10.0.1.1:8080" "10.0.1.2:8080" "10.0.1.3:8080"
    }
}
```

### Discovery with Health Checks

Discovery works with health checks. From 26.10_5, discovered backends are probed and unhealthy ones are taken out of rotation until they pass again (before, discovery-backed upstreams were not probed):

```kdl
upstream "api" {
    discovery "dns" {
        hostname "api.example.com"
        port 8080
        refresh-interval 30
    }
    health-check {
        type "http" {
            path "/health"
            expected-status 200
        }
        interval-secs 10
        unhealthy-threshold 3
    }
}
```

### Discovery Caching

All discovery methods cache results and fall back to cached backends on failure:

- DNS resolution fails → use last known IPs
- Consul unavailable → use last known services
- Kubernetes API error → use last known endpoints
- File unreadable → use last known backends

This ensures resilience during control plane outages.

## Monitoring Upstream Health

Check upstream status via the admin endpoint:

```bash
curl http://localhost:9090/admin/upstreams
```

Response:

```json
{
  "upstreams": {
    "backend": {
      "targets": [
        {"address": "10.0.1.1:8080", "healthy": true, "connections": 45},
        {"address": "10.0.1.2:8080", "healthy": true, "connections": 42},
        {"address": "10.0.1.3:8080", "healthy": false, "connections": 0}
      ]
    }
  }
}
```

## Next Steps

- [Limits](../limits/) - Request limits and performance tuning
- [Routes](../routes/) - Routing to upstreams
