+++
title = "Filters"
weight = 6
updated = 2026-10-20
+++

Filters provide a flexible pipeline for request and response processing. They can be built-in (rate-limit, headers, CORS, compression) or external agents. Filters are defined centrally in the `filters` block with unique IDs, then referenced by name in route configurations.

## Basic Configuration

```kdl
filters {
    filter "api-rate-limit" {
        type "rate-limit"
        max-rps 100
        burst 20
        key "client-ip"
    }

    filter "add-security-headers" {
        type "headers"
        phase "response"
        set {
            "X-Content-Type-Options" "nosniff"
            "X-Frame-Options" "DENY"
        }
    }
}

routes {
    route "api" {
        matches {
            path-prefix "/api/"
        }
        upstream "backend"
        filters "api-rate-limit" "add-security-headers"
    }
}
```

## Filter Types

### Rate Limiting

Rate limiting using a token bucket algorithm. Supports local (single-instance) or distributed (Redis) backends.

```kdl
filter "rate-limiter" {
    type "rate-limit"
    max-rps 100              // Maximum requests per second
    burst 20                 // Token bucket size
    key "client-ip"          // Rate limit key
    on-limit "reject"        // Action when exceeded
    status-code 429          // Response status
    message "Too many requests"  // Response body when limited
}
```

The bucket holds up to `burst` tokens (default `10`) and refills at `max-rps`
tokens per second; each request takes one. A client that has been idle can
send `burst` requests at once, then `max-rps` per second. A filter with
`max-rps 100` and no `burst` therefore admits 10 requests at once, then 100 per
second; set `burst` at least as high as `max-rps` if clients send in bursts.
When a request is limited, `Retry-After` and `X-RateLimit-Reset` point at the
next token, and `delay` waits exactly that long.

Before 26.10_5, `burst` was not applied: the local limiter counted up to
`max-rps` requests per one-second window.

#### Rate Limit Keys

| Key | Description |
|-----|-------------|
| `client-ip` | Rate limit per client IP address (default) |
| `path` | Rate limit per request path |
| `route` | Global rate limit for the route |
| `client-ip-and-path` | Combined client IP and path |
| `header:X-API-Key` | Rate limit by specific header value |
| `mcp-tool` | Rate limit per MCP tool or resource named in the request body |
| `client-ip-and-mcp-tool` | Combined client IP and MCP tool |

`client-ip` is the address of the TCP peer, or, when the peer is in the
listener's [`trusted-proxies`](/configuration/listeners/#trusted-proxies), the
client address taken from `X-Forwarded-For`. Behind a load balancer that is not
listed there, every request counts against the load balancer's address. Before
26.10_5, all clients shared one bucket for the `client-ip` keys, and
`header:<name>` keys did not see the request headers, so they too shared one
bucket.

##### Rate limiting MCP calls per tool

An MCP endpoint otherwise shares one limit across every tool it exposes, so a
client hammering an expensive tool exhausts the quota for the cheap ones.
`mcp-tool` gives each its own bucket:

```kdl
filters {
    filter "per-tool" {
        type "rate-limit"
        max-rps 5
        key "mcp-tool"
    }
}

routes {
    route "mcp" {
        matches {
            path-prefix "/mcp"
        }
        upstream "mcp-server"
        filters "per-tool"
        mcp {
            tools {
                allow "search_docs" "get_weather"
            }
        }
    }
}
```

Two things behave differently from the other keys, both deliberately.

**The tool is read from the request body, not the `Mcp-Name` header.** The
header exists so intermediaries can route without parsing JSON, but a client
can set it to one tool while the body calls another — so a limit keyed on it
would never apply to what the server actually runs. Zentinel resolves the tool
from the body for the same reason its
[MCP policy](@/configuration/agentic.md) does.

**The limit is therefore applied once the body has arrived**, rather than on
headers like every other key. In practice this means it only applies to routes
carrying an `mcp` block, and a request whose body cannot be parsed is counted
against a shared `unknown` bucket rather than escaping the limit.

Refusals appear on `zentinel_mcp_calls_total` with `decision="rate_limited"`,
labelled by tool, so a limit that starts firing is visible per tool rather than
only as a total.

#### Rate Limit Actions

| Action | Description |
|--------|-------------|
| `reject` | Reject with 429 status (default) |
| `delay` | Queue request until tokens available (up to max-delay-ms) |
| `log-only` | Log but allow request through |

#### Distributed Rate Limiting

A `rate-limit` filter can keep its buckets in Redis or memcached, so that every
Zentinel instance draws from the same bucket:

```kdl
filter "distributed-limiter" {
    type "rate-limit"
    max-rps 1000
    burst 100
    key "client-ip"

    backend "redis"
    redis-url "redis://127.0.0.1:6379"
    redis-prefix "zentinel:ratelimit:"
    redis-timeout-ms 50
    redis-fallback-local #true
}
```

The backend settings are keys of the filter, not a nested block:

| Key | Default | Description |
|-----|---------|-------------|
| `backend` | `"local"` | `"local"`, `"redis"` or `"memcached"` |
| `redis-url` | `redis://127.0.0.1:6379` | Redis server |
| `redis-prefix` | `zentinel:ratelimit:` | Prefix of the stored keys |
| `redis-timeout-ms` | `50` | Timeout of one check |
| `redis-fallback-local` | `#true` | When Redis cannot be reached, limit locally (per instance) instead of allowing the request |
| `memcached-url` | `memcache://127.0.0.1:11211` | memcached server (1.6 or later); `memcache://`, `memcached://`, `tcp://` or `unix://` |
| `memcached-prefix` | `zentinel:ratelimit:` | Prefix of the stored keys |
| `memcached-timeout-ms` | `50` | Timeout of one check |
| `memcached-fallback-local` | `#true` | As `redis-fallback-local` |

Every backend runs the same token bucket as the local limiter: `burst` is the
bucket size and `max-rps` the refill rate, so the same configuration admits the
same sequence of requests and sends the same `X-RateLimit-*` and `Retry-After`
headers on every backend. Stored keys include the route ID, so two routes
limiting the same client do not share a bucket.

- **Redis** advances the bucket with one Lua script per check, using the Redis
  server's clock. A key expires once its bucket would be full again.
- **memcached** uses compare-and-swap over the meta protocol, so it needs
  memcached 1.6 or later. Each proxy uses its own clock; clock skew between
  instances can only make the limit stricter. After 16 lost races in a row the
  check counts as a backend failure.

When the backend cannot be reached, the check falls back to a local bucket with
`*-fallback-local #true` (the default), or lets the request through with
`#false`.

<div class="callout callout-warning">
<strong>Release binaries limit per instance</strong>

The official release binaries and container images are built **without** the
distributed rate-limit features. With them, `backend "redis"` and
`backend "memcached"` are enforced per instance, like `backend "local"`, and
the proxy logs a warning saying so when it builds the limiter. To share limits
across instances, build from source with the feature enabled:

```bash
cargo build --release -p zentinel-proxy --features distributed-rate-limit
```

`distributed-rate-limit` enables both backends;
`distributed-rate-limit-redis` and `distributed-rate-limit-memcached` enable
one each. See [Building from Source](/development/building/).

</div>

**Before 26.10_6** the Redis and memcached backends were never used, in any
build: every limiter was built in memory, so a "shared" limit was enforced
separately on each instance. The backend implementations counted requests per
fixed one-second window and ignored `burst`, and a memcached URL with an IP
address (`memcache://127.0.0.1:11211`) could not connect.

### Global Rate Limits

Set a default limit for routes that have none, and a server-wide limit checked
before route-specific limits:

```kdl
rate-limits {
    default-rps 100        // Default for routes without explicit limits
    default-burst 20
    key "client-ip"

    global {
        max-rps 10000      // Server-wide limit
        burst 1000
        key "client-ip"
    }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `default-rps` | none | Limit for every route without a limit of its own (no `rate-limit` filter, no route policy limit). Each route gets its own buckets |
| `default-burst` | `default-rps` | Bucket size for the default limit |
| `key` | `client-ip` | Key for the default limit |
| `global { max-rps }` | required | Server-wide limit |
| `global { burst }` | `10` | Bucket size for the server-wide limit |
| `global { key }` | `client-ip` | Key for the server-wide limit: `client-ip`, `path`, `route`, `client-ip-and-path` or `header:<name>` |

A route's own limit replaces the default; the two do not stack. Limited
requests get the same `429`, `X-RateLimit-*` and `Retry-After` headers as a
route filter.

Before 26.10_5, `default-rps` and `default-burst` were not applied, and
`global` always keyed on the client IP whatever `key` said.

From 26.10_6 rate limiters are rebuilt on reload (`SIGHUP` or auto-reload): a
changed, added or removed `rate-limit` filter, `rate-limits { default-rps }` or
`global` limit takes effect on the next request. Limiters whose settings did
not change keep their buckets. Before 26.10_6 a reload did not rebuild them,
and a changed limit needed a restart.

### Headers Filter

Manipulate request or response headers:

```kdl
filter "security-headers" {
    type "headers"
    phase "response"       // "request", "response", or "both"

    // Set headers (overwrites existing)
    set {
        "X-Content-Type-Options" "nosniff"
        "X-Frame-Options" "DENY"
        "X-XSS-Protection" "1; mode=block"
        "Strict-Transport-Security" "max-age=31536000; includeSubDomains"
    }

    // Add headers (preserves existing)
    add {
        "X-Request-ID" "zentinel-generated"
    }

    // Remove headers
    remove "Server" "X-Powered-By"
}
```

### CORS Filter

Handle Cross-Origin Resource Sharing:

```kdl
filter "cors" {
    type "cors"
    allowed-origins "https://example.com" "https://app.example.com"
    allowed-methods "GET" "POST" "PUT" "DELETE" "OPTIONS"
    allowed-headers "Content-Type" "Authorization" "X-Request-ID"
    exposed-headers "X-Request-ID" "X-RateLimit-Remaining"
    allow-credentials #true
    max-age-secs 86400    // Preflight cache duration
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `allowed-origins` | `*` | Origins allowed to access (use `*` for any) |
| `allowed-methods` | Common methods | HTTP methods allowed |
| `allowed-headers` | None | Request headers client can send |
| `exposed-headers` | None | Response headers client can read |
| `allow-credentials` | `false` | Allow cookies/auth headers |
| `max-age-secs` | `86400` | Preflight cache duration |

### Compression Filter

Compress response bodies:

```kdl
filter "compress" {
    type "compress"
    algorithms "zstd" "gzip"   // In order of preference
    min-size 1024              // Minimum size to compress (bytes)
    level 6                    // Compression level (1-9)
    content-types "text/html" "text/css" "application/json" "application/javascript"
}
```

| Algorithm | Produced | Notes |
|-----------|----------|-------|
| `gzip` | Yes | Universal client support. The default |
| `zstd` | Yes | Stronger and faster than gzip; supported by current browsers |
| `br` / `brotli` | **No** | Accepted, but skipped with a warning from `zentinel test` and `lint`: Pingora's Brotli encoder does not finish its stream, so its output cannot be decoded |
| `deflate` | **No** | A configuration error. Use `gzip`: it is the same DEFLATE compression, and every client that accepts deflate accepts gzip |

| Key | Default | Meaning |
|-----|---------|---------|
| `algorithms` | `"gzip"` | The codings the filter may produce, in order of preference. The first one listed that the client accepts (`q` above 0) is used; a client that accepts none of them gets the response uncompressed. Also accepted comma-separated in one string. An unknown name is an error |
| `content-types` | `text/html`, `text/css`, `application/json`, `application/javascript` | MIME type prefixes to compress |
| `min-size` | `1024` | Responses smaller than this are sent uncompressed |
| `level` | `6` | Compression level, 1-9. Anything else is an error |

A response the upstream already encoded in a coding the client accepts is
passed through unchanged; the filter does not transcode.

Before 26.10_11 the compress filter broke every response it applied to
(clients got an empty reply or a truncated body, since 26.02_10), only the
first entry of `algorithms` was kept and not applied, and `content-types` and
`level` were not read.

### GeoIP Filter

Filter requests based on geographic location:

```kdl
// Block mode - block specific countries
filter "block-countries" {
    type "geo"
    database-path "/etc/zentinel/GeoLite2-Country.mmdb"
    action "block"
    countries "RU" "CN" "KP" "IR"
    on-failure "closed"    // Block if lookup fails
    status-code 403
    block-message "Access denied from your region"
}

// Allow mode - allow only specific countries
filter "us-only" {
    type "geo"
    database-path "/etc/zentinel/GeoLite2-Country.mmdb"
    action "allow"
    countries "US" "CA"
    status-code 451        // Unavailable for legal reasons
}

// Log-only mode - tag requests with country
filter "geo-tagging" {
    type "geo"
    database-path "/etc/zentinel/GeoLite2-Country.mmdb"
    action "log-only"
    add-country-header #true
}
```

#### Geo Filter Options

| Option | Default | Description |
|--------|---------|-------------|
| `database-path` | Required | Path to GeoIP database (.mmdb or .bin) |
| `database-type` | Auto-detect | `maxmind` or `ip2location` |
| `action` | `block` | `block`, `allow`, or `log-only` |
| `countries` | Empty | ISO 3166-1 alpha-2 codes (e.g., `US`, `CN`) |
| `on-failure` | `open` | `open` (allow) or `closed` (block) on lookup failure |
| `status-code` | `403` | HTTP status for blocked requests |
| `block-message` | None | Custom message for blocked requests |
| `add-country-header` | `true` | Add `X-Country-Code` header |
| `cache-ttl-secs` | `3600` | Cache TTL for lookups |

### Timeout Filter

Override timeouts for specific routes:

```kdl
filter "long-timeout" {
    type "timeout"
    request-timeout-secs 300       // Total request timeout
    upstream-timeout-secs 120      // Backend timeout
    connect-timeout-secs 30        // Connection timeout
}
```

### Log Filter

Add detailed logging for specific routes:

```kdl
filter "debug-logging" {
    type "log"
    log-request #true
    log-response #true
    log-body #true
    max-body-log-size 4096
    level "debug"
    fields "user-agent" "content-type" "x-request-id"
}
```

### Agent Filter

Delegate processing to an external agent:

```kdl
filter "waf" {
    type "agent"
    agent "waf-agent"      // Reference to agent defined in agents block
    timeout-ms 200
    failure-mode "open"    // "open" or "closed"
}
```

| Key | Meaning |
|-----|---------|
| `agent` | ID of an agent in the `agents` block |
| `timeout-ms` | Timeout of each call to the agent on the routes that use this filter, in milliseconds: request headers, request body, response headers, response body and WebSocket frames. It can only shorten the agent's own `timeout-ms`: the shorter of the two applies |
| `failure-mode` | What happens when a call fails or times out: `"open"` lets the request (or frame) through, `"closed"` refuses it. Unset, the route's `policies { failure-mode }` applies, and without that, `"closed"` |
| `inspect-body` | From 26.10_7. `#false` sends no request body to the agent on the routes that use this filter. Left out or `#true`, the agent's `events` decide |
| `max-body-bytes` | From 26.10_7. Largest request body sent to the agent on these routes, in bytes. It can only lower the agent's `max-request-body-bytes`: the smaller of the two applies |

From 26.10_6, an agent filter's `timeout-ms` is applied to the
`request_headers` call; from 26.10_11 it applies to every event path,
including request and response bodies and WebSocket frames (before 26.10_11
those waited for the agent's own `timeout-ms`). The agent's
`timeout-ms` (default `1000`) is also the request timeout of the agent's
connection pool, so a larger filter value cannot take effect: `zentinel lint`
reports it as ignored beyond the agent's value. A value of `0` or less is
reported and ignored. Before 26.10_6 the filter's `timeout-ms` was not read,
and every call used the agent's.

`phase` is not read on an agent filter and is reported as ignored. Which events
an agent receives is decided by the agent's `events`; applying
`phase "response"` would stop a security agent from seeing request headers.

Agent filters automatically process both request-phase and response-phase events based on the agent's `events` subscription. An agent subscribed to `response_headers` and `response_body` will be called during the response phase to inspect and modify the upstream response:

```kdl
// Agent that transforms response content (e.g. image optimization).
// The agent block sets timeout-ms 5000; the filter does not need its own.
filter "image-optimization" {
    type "agent"
    agent "image-optimizer"
    failure-mode "open"
}
```

#### Request bodies per route

From 26.10_7 an agent filter can narrow what request body its agent gets on
the routes that use it. It cannot widen it: the agent receives request bodies
only if its `events` include `"request_body"`, and only up to its own
`max-request-body-bytes`. Request bodies are buffered for agents only when the
configuration has a top-level `waf` block (with `mode "off"`); its
[`body-inspection`](/configuration/waf/#body-inspection) settings decide
whether and for which content types.

```kdl
waf {
    mode "off"
    body-inspection {
        inspect-request-body #true
    }
}

agents {
    agent "waf-agent" type="waf" {
        unix-socket "/var/run/zentinel/waf.sock"
        events "request_headers" "request_body"
        max-request-body-bytes 1048576
    }
}

filters {
    // Bodies up to 64 KiB on /api/; larger ones are refused with 413,
    // because the agent fails closed.
    filter "waf-api" {
        type "agent"
        agent "waf-agent"
        failure-mode "closed"
        max-body-bytes 65536
    }
    // Headers only on uploads.
    filter "waf-headers-only" {
        type "agent"
        agent "waf-agent"
        failure-mode "closed"
        inspect-body #false
    }
}

routes {
    route "api" {
        matches { path-prefix "/api/" }
        upstream "backend"
        filters "waf-api"
    }
    route "uploads" {
        matches { path-prefix "/upload/" }
        upstream "backend"
        filters "waf-headers-only"
    }
}

upstreams {
    upstream "backend" {
        target "127.0.0.1:3000"
    }
}
```

A body over the effective limit is handled as one over the agent's own limit:
it is not sent and the request goes on if the agent fails open, and the request
is refused with `413` if the agent fails closed. Neither setting affects
response bodies.

`zentinel test` and `lint` report a value that cannot apply as "is being
ignored": `inspect-body #true` or `max-body-bytes` for an agent without
`request_body` events, `max-body-bytes` together with `inspect-body #false`, a
`max-body-bytes` above the agent's limit (ignored beyond it), and a value that
is not a boolean or a positive number of bytes. Before 26.10_7 both settings
were parsed and not read.

## Filter Phases

Filters execute at different phases of the request lifecycle:

| Phase | Description |
|-------|-------------|
| `request` | Before forwarding to upstream |
| `response` | After receiving from upstream |
| `both` | Both request and response phases |

Filter phase mapping:

| Filter Type | Default Phase |
|-------------|---------------|
| `rate-limit` | Request |
| `headers` | Configurable |
| `cors` | Both |
| `compress` | Response |
| `geo` | Request |
| `timeout` | Request |
| `log` | Configurable |
| `agent` | Set by the agent's `events`; `phase` is ignored |

## Filter Ordering

Filters execute in the order specified in the route:

```kdl
route "api" {
    matches { path-prefix "/api/" }
    upstream "backend"
    filters "rate-limit" "auth" "cors" "logging"
    //       ^^^^^^^^^    ^^^^   ^^^^   ^^^^^^^
    //       1st          2nd    3rd    4th
}
```

For request phase:
1. Rate limit check
2. Auth validation
3. CORS headers (preflight)
4. Logging

For response phase (reverse order of declaration):
1. Logging
2. CORS headers
3. (Auth typically doesn't run on response)
4. (Rate limit doesn't run on response)

## Complete Example

```kdl
filters {
    // Rate limiting with Redis backend
    filter "api-limiter" {
        type "rate-limit"
        max-rps 100
        burst 20
        key "header:X-API-Key"
        on-limit "reject"
        backend "redis" {
            url "redis://redis:6379"
            fallback-local #true
        }
    }

    // Geo-blocking
    filter "geo-block" {
        type "geo"
        database-path "/etc/zentinel/GeoLite2-Country.mmdb"
        action "block"
        countries "RU" "CN"
        on-failure "open"
    }

    // CORS for API
    filter "api-cors" {
        type "cors"
        allowed-origins "https://app.example.com"
        allowed-methods "GET" "POST" "PUT" "DELETE"
        allowed-headers "Content-Type" "Authorization"
        allow-credentials #true
    }

    // Security headers
    filter "security" {
        type "headers"
        phase "response"
        set {
            "X-Content-Type-Options" "nosniff"
            "X-Frame-Options" "DENY"
        }
        remove "Server"
    }

    // Response compression
    filter "compress" {
        type "compress"
        algorithms "gzip" "zstd"
        min-size 1024
    }

    // WAF agent
    filter "waf" {
        type "agent"
        agent "waf-agent"
        timeout-ms 100
        failure-mode "closed"
    }
}

routes {
    route "public-api" {
        matches {
            path-prefix "/api/v1/"
        }
        upstream "api-backend"
        filters "geo-block" "api-limiter" "api-cors" "security" "compress"
    }

    route "secure-api" {
        matches {
            path-prefix "/api/admin/"
        }
        upstream "admin-backend"
        filters "geo-block" "waf" "api-limiter" "security"
    }
}
```

## Default Values

| Filter | Setting | Default |
|--------|---------|---------|
| Rate Limit | `burst` | `10` |
| Rate Limit | `key` | `client-ip` |
| Rate Limit | `on-limit` | `reject` |
| Rate Limit | `status-code` | `429` |
| Rate Limit | `max-delay-ms` | `5000` |
| Headers | `phase` | `request` |
| Compress | `algorithms` | `gzip` |
| Compress | `min-size` | `1024` |
| Compress | `level` | `6` |
| CORS | `allowed-origins` | `*` |
| CORS | `max-age-secs` | `86400` |
| Geo | `action` | `block` |
| Geo | `on-failure` | `open` |
| Geo | `status-code` | `403` |
| Log | `level` | `info` |
| Log | `max-body-log-size` | `4096` |

## Next Steps

- [Agents](../../agents/) - External processing agents
- [Routes](../routes/) - Applying filters to routes
- [Observability](../observability/) - Logging and metrics
