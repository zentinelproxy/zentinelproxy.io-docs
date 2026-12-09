+++
title = "HTTP Caching"
weight = 16
updated = 2026-12-09
+++

Configure HTTP response caching with different storage backends and per-route cache policies. This example demonstrates memory caching, stale-while-revalidate, and cache control handling.

## Use Case

- Cache API responses to reduce backend load
- Long-lived caching for static assets
- Short-lived caching for dynamic content
- Stale-while-revalidate for improved availability
- Per-route cache configuration
- Cache bypass for authenticated requests

## Architecture

```
                    ┌─────────────────┐
                    │    Clients      │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │    Zentinel     │
                    │   ┌─────────┐   │
                    │   │  Cache  │   │
                    │   │ mem/disk│   │
                    │   └─────────┘   │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
         ┌─────────┐   ┌─────────┐   ┌─────────┐
         │   API   │   │ Static  │   │  Slow   │
         │ Backend │   │ Backend │   │ Backend │
         └─────────┘   └─────────┘   └─────────┘
```

## Configuration

Create `zentinel.kdl`:

```kdl
// HTTP Caching Configuration
// Response caching with memory backend

system {
    worker-threads 4
}

listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
        request-timeout-secs 60
    }
}

upstreams {
    upstream "api-backend" {
        target "10.0.1.10:8080" weight=1
        target "10.0.1.11:8080" weight=1

        load-balancing "round_robin"

        health-check {
            type "http" {
                path "/health"
                expected-status 200
            }
            interval-secs 10
        }
    }

    upstream "static-backend" {
        target "10.0.2.10:8080" weight=1

        load-balancing "round_robin"
    }

    upstream "slow-backend" {
        target "10.0.3.10:8080" weight=1

        load-balancing "round_robin"

        timeouts {
            request-secs 120
        }
    }
}

// =============================================================================
// Global cache storage configuration
// =============================================================================
cache {
    enabled #true

    // Storage backend: "memory", "disk", or "hybrid"
    backend "memory"
    max-size 536870912         // 512MB

    // Lock timeout to prevent thundering herd
    lock-timeout 10
}

routes {
    // API with caching enabled
    route "api-cached" {
        priority "high"

        matches {
            path-prefix "/api/v1"
            method "GET"
        }

        upstream "api-backend"

        policies {
            timeout-secs 30
        }

        cache {
            enabled #true

            // Cache TTL
            default-ttl-secs 300  // 5 minutes

            // Entries are kept apart by the headers the upstream's
            // Vary response header names (e.g. Vary: Accept-Encoding)

            // Stale-while-revalidate: serve stale while refreshing
            stale-while-revalidate-secs 60

            // Stale-if-error: serve stale on upstream error
            stale-if-error-secs 300
        }
    }

    // Static assets with aggressive caching
    route "static-assets" {
        priority "normal"

        matches {
            path-prefix "/static"
            method "GET"
        }

        upstream "static-backend"

        policies {
            timeout-secs 10

            response-headers {
                set {
                    "Cache-Control" "public, max-age=86400, immutable"
                }
            }
        }

        cache {
            enabled #true

            // Long TTL for static assets
            default-ttl-secs 86400  // 24 hours

            // Long stale times for availability
            stale-while-revalidate-secs 3600
            stale-if-error-secs 86400
        }
    }

    // Short-lived cache for dynamic content
    route "dynamic-cached" {
        priority "normal"

        matches {
            path-prefix "/api/feed"
            method "GET"
        }

        upstream "api-backend"

        policies {
            timeout-secs 30
        }

        cache {
            enabled #true
            default-ttl-secs 30  // Short TTL
        }
    }

    // API key-based cache variation
    route "api-key-cached" {
        priority "high"

        matches {
            path-prefix "/api/user"
            method "GET"
            header "X-API-Key"
        }

        upstream "api-backend"

        policies {
            timeout-secs 30
        }

        cache {
            enabled #true
            default-ttl-secs 60
            // Per-user entries: have the upstream send Vary: X-API-Key
        }
    }

    // Slow endpoint with long cache
    route "slow-endpoint" {
        priority "normal"

        matches {
            path-prefix "/api/reports"
            method "GET"
        }

        upstream "slow-backend"

        policies {
            timeout-secs 120
        }

        cache {
            enabled #true
            // Long cache for expensive computations
            default-ttl-secs 3600  // 1 hour
            stale-while-revalidate-secs 600
            stale-if-error-secs 3600
        }
    }

    // Cache bypass for authenticated requests
    route "no-cache-auth" {
        priority "high"

        matches {
            path-prefix "/api/private"
            method "GET"
            header "Authorization"
        }

        upstream "api-backend"

        policies {
            timeout-secs 30
        }

        // Disable caching for authenticated requests
        cache {
            enabled #false
        }
    }

    // POST requests are not cached
    route "api-write" {
        priority "high"

        matches {
            path-prefix "/api"
            method "POST"
        }

        upstream "api-backend"

        policies {
            timeout-secs 30
            // No cache block - mutations are not cached
        }
    }

    // The cache purge and cache stats routes are not here: a route written in
    // this block is served on every listener, including the public one above.
    // They are in the "admin" namespace below.

    // Health check
    route "health" {
        priority "critical"

        matches {
            path "/health"
        }

        builtin-handler "health"
    }
}

// Cache administration. A namespace with a listener of its own is served only
// on that listener, and that listener serves only the namespace's routes, so
// these two routes answer on 127.0.0.1:9091 and nowhere else (the metrics
// server below binds 9090).
namespace "admin" {
    listeners {
        listener "admin-http" {
            address "127.0.0.1:9091"
            protocol "http"
            request-timeout-secs 5
        }
    }

    routes {
        // A purge names the URL of its own request, path and query as sent.
        // No prefix is removed, so the route matches every path.
        //
        // A purge route covers the routes of its own namespace, and this one
        // has none with a cache: `purge-scope "all"` makes it cover every
        // namespace and the top level, where the cached routes are. Clients
        // are not authenticated, so keep this route on a loopback listener.
        route "cache-purge" {
            priority "critical"

            matches {
                path-prefix "/"
                method "PURGE"
            }

            builtin-handler "cache-purge"
            purge-scope "all"

            policies {
                failure-mode "closed"
            }
        }

        route "cache-stats" {
            priority "critical"

            matches {
                path "/_cache/stats"
                method "GET"
            }

            builtin-handler "cache-stats"
        }
    }
}

observability {
    metrics {
        enabled #true
        address "0.0.0.0:9090"
        path "/metrics"
        // Cache metrics:
        // - zentinel_cache_hits_total
        // - zentinel_cache_misses_total
        // - zentinel_cache_stores_total
        // - zentinel_cache_hit_ratio
        // - zentinel_cache_not_stored_total
    }

    logging {
        access-log {
            enabled #true
            file "/var/log/zentinel/access.log"
            // Cache status in logs: HIT, MISS, STALE, BYPASS
        }
    }
}

limits {
    max-header-size 8192
    max-header-count 100
    max-body-size 10485760
}
```

## Setup

### 1. Start Zentinel

```bash
zentinel -c zentinel.kdl
```

### 2. Start Backend Services

```bash
# Start API backend
node api/server.js --port 8080 &

# Start static file server
python -m http.server 8080 --directory /var/www/static &
```

## Testing

### Cache Hit/Miss

```bash
# First request - MISS
curl -I http://localhost:8080/api/v1/users
# X-Cache-Status: MISS

# Second request - HIT
curl -I http://localhost:8080/api/v1/users
# X-Cache-Status: HIT
```

### Stale-While-Revalidate

```bash
# Request after TTL but within stale window
curl -I http://localhost:8080/api/v1/users
# X-Cache-Status: STALE
# Response served immediately while background refresh happens
```

### Cache Stats

```bash
curl http://127.0.0.1:9091/_cache/stats
```

Response:
```json
{
  "hits": 12345,
  "misses": 1234,
  "stores": 1180,
  "evictions": 23,
  "hit_ratio": 0.909,
  "memory_hits": 12345,
  "disk_hits": 0,
  "request_id": "...",
  "timestamp": "..."
}
```

### Cache Purge

Send `PURGE` with the URL to purge, path and query as the clients request it, to the admin listener. A purge covers the host in its `Host` header, compared without the port and in lower case, so `Host: localhost` purges what was cached for `http://localhost:8080/...`:

```bash
# Purge one URL for one host
curl -X PURGE -H "Host: localhost" http://127.0.0.1:9091/api/v1/users

# Purge a glob: * matches within a path segment, ** across segments
curl -X PURGE -H "Host: localhost" -H "X-Purge-Wildcard: true" \
  "http://127.0.0.1:9091/api/v1/**"

# Purge the URL for every host
curl -X PURGE -H "X-Purge-All-Hosts: true" http://127.0.0.1:9091/api/v1/users
```

`X-Purge-Wildcard` and `X-Purge-All-Hosts` take only the value `true`. Without a `Host` header naming a site or `X-Purge-All-Hosts: true`, a purge sent to `127.0.0.1` covers the host `127.0.0.1` and purges no site. Before 26.12_11 a purge covered every host. The answer names what the purge covers:

```json
{
  "status": "ok",
  "pattern": "/api/v1/users",
  "wildcard": false,
  "scope": "global",
  "host": "localhost",
  "all_hosts": false,
  "purged_entries": 1,
  "active_purges": 1,
  ...
}
```

`scope` is `global` because the route has `purge-scope "all"`. Without it, the route would cover only the `admin` namespace, which caches nothing, and every purge would answer 200 and purge nothing. See [Cache Invalidation](/configuration/cache/#cache-invalidation) for the scope rules and the limits.

### Monitor Cache Metrics

```bash
curl http://localhost:9090/metrics | grep cache
```

## Customizations

### Disk-Based Cache

Persist cached responses to disk so they survive proxy restarts. Ideal for large caches (multi-GB) or static asset caching:

```kdl
cache {
    enabled #true
    backend "disk"
    max-size 10737418240       // 10GB
    disk-path "/var/cache/zentinel"
    disk-shards 16
    lock-timeout 10
}
```

The disk backend stores entries in a sharded directory layout under `disk-path`. All writes are atomic (temp file + rename), so a crash never corrupts the cache. Orphaned temp files from previous crashes are cleaned up on startup.

### Hybrid Cache (Memory + Disk)

> **Not yet implemented.** Configuring `backend "hybrid"` currently falls back to the memory backend with a warning. Specify `disk-path` now so no config changes are needed when hybrid support lands.

```kdl
cache {
    enabled #true
    backend "hybrid"
    max-size 10737418240       // 10GB total
    disk-path "/var/cache/zentinel"
    disk-shards 16
    lock-timeout 10
}
```

### Cache Key

The per-route cache policy is a `cache` block directly inside the route (a
`cache` block inside `policies` is not read). The cache key is the route,
method, host, and the path and query string as written; the response's `Vary`
header keeps entries apart by the request headers it names. There is no
setting to drop query parameters from the key or add request headers to it:
`ignore-query-params` and `vary-headers` are read but not applied, and from
26.11_5 the proxy, `zentinel lint` and `zentinel test --strict` report them.
There is also no setting to ignore or override the upstream's `Cache-Control`
headers.

### Conditional Caching

```kdl
route "conditional-cache" {
    matches { path-prefix "/api/catalog" }
    upstream "api-backend"
    cache {
        enabled #true
        default-ttl-secs 300
        // Only cache successful responses
        cacheable-status-codes 200 301 302
        // Don't cache responses larger than 10MB
        max-size-bytes 10485760
        // Only GET and HEAD responses are cached (the default)
        cacheable-methods "GET" "HEAD"
    }
}
```

### Cache Exclusion Rules

For broad routes that cache most content but need to skip certain paths or file types, use `exclude-extensions` and `exclude-paths`:

```kdl
route "site-with-exclusions" {
    matches {
        path-prefix "/"
    }
    upstream "origin"

    cache {
        enabled #true
        default-ttl-secs 3600

        // Don't cache dynamic file types
        exclude-extensions "php" "html" "asp"

        // Don't cache admin or login paths (glob patterns)
        exclude-paths "/wp-admin/**" "/login" "/api/auth/**"

    }
}
```

This avoids splitting a single route into multiple routes just to control caching. Excluded requests are forwarded directly to the upstream with a `BYPASS` cache status.

## Next Steps

- [Distributed Rate Limiting](../distributed-rate-limit/) - Add rate limiting
- [Static Site](../static-site/) - Serve static files
- [API Gateway](../api-gateway/) - Complete API management
