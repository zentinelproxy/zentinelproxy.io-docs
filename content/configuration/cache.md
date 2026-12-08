+++
title = "Caching"
weight = 7
updated = 2026-10-20
+++

Zentinel provides HTTP response caching to reduce upstream load and improve response times. Caching is configured at two levels: global storage settings and per-route caching policies.

## Global Cache Storage

Configure the cache storage backend at the server level:

```kdl
cache {
    enabled #true
    backend "memory"           // Storage backend
    max-size 104857600         // 100MB total cache size
    eviction-limit 104857600   // When to start evicting
    lock-timeout 10            // Seconds (thundering herd protection)
}
```

### Storage Backends

| Backend | Description | Use Case |
|---------|-------------|----------|
| `memory` | In-memory LRU cache (default) | Single instance, low latency |
| `disk` | Disk-based cache | Large cache, persistence across restarts |
| `hybrid` | Memory + disk tiered cache | Hot data in memory, cold on disk |

#### Memory Backend

Fast, in-memory caching using LRU eviction:

```kdl
cache {
    enabled #true
    backend "memory"
    max-size 209715200         // 200MB
    eviction-limit 104857600   // Start evicting at 100MB
    lock-timeout 10
}
```

#### Disk Backend

Persistent disk-based caching that survives proxy restarts. Cache entries are stored as files on disk using a sharded directory layout for performance:

```kdl
cache {
    enabled #true
    backend "disk"
    max-size 1073741824        // 1GB
    disk-path "/var/cache/zentinel"
    disk-shards 16             // Parallelism
    lock-timeout 10
}
```

**Directory layout:**

```
/var/cache/zentinel/
├── shard-00/
│   ├── 00/
│   │   ├── <key>.meta       // Response metadata (headers, freshness)
│   │   └── <key>.body       // Response body
│   ├── 01/
│   │   └── ...
│   ├── ...
│   ├── ff/
│   └── tmp/                  // Temporary files during writes
├── shard-01/
│   └── ...
├── ...
├── shard-0f/
└── eviction/                 // LRU eviction state (persisted)
```

Each shard contains 256 hex-prefix subdirectories to prevent too many files in a single directory. The number of shards is configurable via `disk-shards` (default: 16).

**Crash safety:** All writes use atomic temp-file-then-rename, so a crash during a write never leaves a corrupted cache entry. Orphaned temporary files from previous crashes are cleaned up automatically on startup.

**Eviction state:** The LRU eviction manager's state is saved to `<disk-path>/eviction/` on shutdown and restored on startup, so the proxy knows which entries to evict first without scanning access patterns from scratch.

> **Note:** `disk-path` is required when using the `disk` backend. The proxy will fail to start if it is not set.

#### Hybrid Backend

Two-tier caching with memory for hot data:

```kdl
cache {
    enabled #true
    backend "hybrid"
    max-size 1073741824        // 1GB total
    disk-path "/var/cache/zentinel"
    disk-shards 16
    lock-timeout 15
}
```

> **Not yet implemented.** Configuring `backend "hybrid"` currently falls back to the memory backend with a warning logged at startup. `disk-path` is still required in the config so that switching to hybrid in a future release requires no config changes. Track progress in [#90](https://github.com/zentinelproxy/zentinel/issues/90).

### Global Cache Options

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `true` | Enable caching globally |
| `backend` | `memory` | Storage backend |
| `max-size` | `104857600` (100MB) | Maximum cache size in bytes |
| `eviction-limit` | None | Size at which to start evicting entries |
| `lock-timeout` | `10` | Cache lock timeout in seconds |
| `disk-path` | None | Path for disk cache (required for disk/hybrid) |
| `disk-shards` | `16` | Number of disk cache shards |
| `status-header` | `false` | Add `Cache-Status` response header ([RFC 9211](https://www.rfc-editor.org/rfc/rfc9211)) |
| `status-header-name` | `"zentinel"` | Custom cache identifier in the `Cache-Status` header |

From 26.10_7, `max-size-bytes` is accepted in this block as another name for
`max-size`, and `lock-timeout-secs` for `lock-timeout`, in the same units
(bytes and seconds). If a block writes both names, the original
(`max-size`, `lock-timeout`) wins and `zentinel test` reports the other as
ignored. Before 26.10_7 both spellings were dropped silently and the defaults
applied.

## Per-Route Caching

Enable and configure caching for specific routes:

```kdl
route "api" {
    matches {
        path-prefix "/api/v1/"
    }
    upstream "backend"

    cache {
        enabled #true
        default-ttl-secs 3600
        max-size-bytes 10485760
        stale-while-revalidate-secs 60
        stale-if-error-secs 300
        cacheable-methods "GET" "HEAD"
    }
}
```

### Route Cache Options

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `false` | Enable caching for this route |
| `default-ttl-secs` | `3600` | Default TTL if no Cache-Control header |
| `max-size-bytes` | `10485760` (10MB) | Maximum cacheable response size |
| `cache-private` | `false` | Cache responses with `Cache-Control: private` |
| `stale-while-revalidate-secs` | `60` | Serve stale while revalidating in background |
| `stale-if-error-secs` | `300` | Serve stale on upstream error |
| `exclude-extensions` | `[]` | File extensions to skip caching (without dot) |
| `exclude-paths` | `[]` | Path glob patterns to skip caching |

### Responses over `max-size-bytes`

A response whose `Content-Length` is over the route's `max-size-bytes` is sent
to the client and not stored. From 26.12_10 the proxy remembers its key (at
most 16384 keys per process, least recently used dropped first, emptied by a
restart). Later requests for it skip the cache and go to the upstream as the
client sent them, so a `HEAD`, `Range` or conditional request no longer
fetches the whole body. These requests show `fwd=bypass; detail=too-large` in
`Cache-Status` and are counted in `zentinel_cache_too_large_predicted_total`.

- A reload that raises `max-size-bytes` above the value a key was refused
  under makes it cacheable again at once.
- When a response that skipped the cache turns out to be within the limit,
  the key is dropped.
- A response with a `Vary` field is not remembered, and neither is a refusal
  for another reason, such as `no-store`.

### Cacheable Methods

Specify which HTTP methods are cacheable:

```kdl
route "cached" {
    matches { path-prefix "/" }
    upstream "backend"
    cache {
        enabled #true
        cacheable-methods "GET" "HEAD"
    }
}
```

Default: `GET`, `HEAD`

### Cacheable Status Codes

Specify which response status codes are cacheable:

```kdl
route "cached" {
    matches { path-prefix "/" }
    upstream "backend"
    cache {
        enabled #true
        cacheable-status-codes 200 203 204 206 300 301 308 404 405 410 414 501
    }
}
```

Default: `200`, `203`, `204`, `206`, `300`, `301`, `308`, `404`, `405`, `410`, `414`, `501`

### Vary Headers and Query Parameters

Which request headers keep cached responses apart is decided by the response's
own `Vary` header: send `Vary: Accept-Encoding` from the upstream to cache one
entry per encoding. The query string is part of the cache key as written, so
`/a?x=1` and `/a?x=2` are two entries.

`vary-headers` and `ignore-query-params` in a route's `cache` block are read
but not applied. From 26.11_5 the proxy, `zentinel lint` and
`zentinel test --strict` report them; remove the lines.

### Excluding Extensions

Exclude specific file extensions from caching. This is useful for broad routes (e.g., `path-prefix "/"`) where most content should be cached but dynamic file types should not:

```kdl
route "cached" {
    matches { path-prefix "/" }
    upstream "backend"
    cache {
        enabled #true
        default-ttl-secs 3600
        exclude-extensions "php" "html" "asp"
    }
}
```

Extensions are specified without the leading dot. The check is case-insensitive.

### Excluding Paths

Exclude specific paths from caching using glob patterns (`*`, `**`, `?`):

```kdl
route "cached" {
    matches { path-prefix "/" }
    upstream "backend"
    cache {
        enabled #true
        default-ttl-secs 3600
        exclude-paths "/wp-admin/**" "/login" "/api/auth/**"
    }
}
```

| Pattern | Matches |
|---------|---------|
| `/login` | Exact path `/login` |
| `/admin/*` | One level under `/admin/` (e.g., `/admin/users`) |
| `/api/auth/**` | Any depth under `/api/auth/` (e.g., `/api/auth/oauth/callback`) |
| `/files/*.tmp` | `.tmp` files directly under `/files/` |

Requests matching an excluded extension or path are bypassed from caching and forwarded directly to the upstream. The cache status for these requests is reported as `BYPASS`.

## Stale Content Handling

### Stale-While-Revalidate

Serve stale content while fetching fresh content in the background:

```kdl
route "cached" {
    matches { path-prefix "/" }
    upstream "backend"
    cache {
        enabled #true
        default-ttl-secs 3600
        stale-while-revalidate-secs 60
    }
}
```

When a cached response expires:
1. Immediately serve the stale response
2. Trigger background revalidation
3. Update cache when fresh response arrives

### Stale-If-Error

Serve stale content when upstream returns an error:

```kdl
route "cached" {
    matches { path-prefix "/" }
    upstream "backend"
    cache {
        enabled #true
        stale-if-error-secs 300
    }
}
```

When upstream returns 5xx or times out:
1. Check if stale content exists within grace period
2. Serve stale if available
3. Return error if no stale content

## Cache Lock (Thundering Herd Protection)

The `lock-timeout` prevents multiple requests from simultaneously fetching the same uncached resource:

```kdl
cache {
    lock-timeout 10    // Seconds to wait for cache lock
}
```

When a cache miss occurs:
1. First request acquires the lock and fetches from upstream
2. Subsequent requests wait for the lock (up to timeout)
3. All waiting requests receive the cached response
4. If lock times out, request proceeds to upstream

## Cache-Status Header (RFC 9211)

Enable the `Cache-Status` response header to expose cache hit/miss information to clients and debugging tools:

```kdl
cache {
    enabled #true
    backend "memory"
    max-size 104857600
    status-header #true
}
```

This produces headers like:

```
Cache-Status: zentinel; hit; detail=memory
Cache-Status: zentinel; fwd=miss
Cache-Status: zentinel; fwd=bypass; detail=method
```

### Custom Cache Name

By default the cache identifier is `zentinel`. Use `status-header-name` to set a custom name:

```kdl
cache {
    enabled #true
    status-header #true
    status-header-name "my-cdn"
}
```

Produces: `Cache-Status: my-cdn; hit; detail=memory`

### Multiple Caches on the Path

`Cache-Status` is a List: every cache that handles a request adds its own member
and preserves the ones already there, so one response shows the whole path. The
**first** member is the cache closest to the origin, the last is the one closest
to the client.

```
Cache-Status: origin-shield; hit, edge; fwd=miss
```

Read right to left in request order: the edge missed and forwarded, the shield
had it. Give each node a distinct `status-header-name` or the members are
indistinguishable — see [Tiered Caching](#tiered-caching-origin-shield).

{% callout(type="note") %}
Older releases replaced the field instead of adding to it, so a Zentinel placed
in front of another cache erased what that cache had reported. If you see only
one member in a tiered deployment, check your version.
{% end %}

### Status Values

| Value | Meaning |
|-------|---------|
| `hit` | Response served from cache |
| `hit; detail=memory` | Hit from memory tier |
| `hit; detail=disk` | Hit from disk tier |
| `fwd=stale` | Stale response served, revalidation pending |
| `fwd=miss` | Cache miss, fetched from upstream |
| `fwd=bypass` | Caching bypassed |
| `fwd=bypass; detail=method` | Bypassed due to non-cacheable method |
| `fwd=bypass; detail=disabled` | Bypassed because caching is disabled |
| `fwd=bypass; detail=too-large` | Skipped the cache because the key is remembered as too large for `max-size-bytes` (from 26.12_10) |

## Tiered Caching (Origin Shield)

The backends above describe storage *inside one node*. `hybrid` is two tiers of
storage on a single machine — it is not the same thing as putting one Zentinel
in front of another.

A tiered deployment puts a shared cache between your edge nodes and the origin:

```
client → edge cache → origin shield → origin
```

This needs no special configuration. A shield is a Zentinel whose upstream is
the origin; an edge is a Zentinel whose upstream is the shield. Both simply have
caching enabled.

### Why add a shield

The shield collapses requests. Zentinel takes a cache lock per key, so
concurrent misses for the same object become **one** upstream fetch rather than
one per request. With several edge nodes that turns `edges × concurrent misses`
into a single origin request — the shield absorbs the herd instead of the origin.

It also raises the hit rate: edges each hold their own slice of traffic, while
the shield sees the union of all of them.

### Shield node

Nearest the origin. Larger cache, longer `lock-timeout` because it is the one
absorbing concurrency:

```kdl
cache {
    enabled #true
    backend "disk"
    disk-path "/var/cache/zentinel"
    max-size 10737418240
    lock-timeout 15
    status-header #true
    status-header-name "origin-shield"
}

upstreams {
    upstream "origin" {
        target "10.0.0.10:8080"
    }
}

routes {
    route "app" {
        matches { path-prefix "/" }
        upstream "origin"
        cache {
            enabled #true
            default-ttl-secs 86400
            stale-while-revalidate-secs 60
            stale-if-error-secs 300
        }
    }
}
```

### Edge node

Nearest the client. Its upstream is the shield, not the origin:

```kdl
cache {
    enabled #true
    backend "disk"
    disk-path "/var/cache/zentinel"
    max-size 1073741824
    status-header #true
    status-header-name "edge"
}

upstreams {
    upstream "shield" {
        target "10.0.0.20:8080"
    }
}

routes {
    route "app" {
        matches { path-prefix "/" }
        upstream "shield"
        cache {
            enabled #true
            default-ttl-secs 86400
            stale-while-revalidate-secs 60
            stale-if-error-secs 300
        }
    }
}
```

### Name each tier

{% callout(type="warning") %}
Set `status-header-name` on every node. Two nodes both defaulting to `zentinel`
produce `Cache-Status: zentinel; hit, zentinel; fwd=miss` — preserved, but with
no way to tell which tier did what.
{% end %}

With distinct names a single response tells you where it came from:

| Response | Meaning |
|----------|---------|
| `origin-shield; fwd=miss, edge; fwd=miss` | Cold at both tiers; the origin was hit |
| `origin-shield; hit, edge; fwd=miss` | Edge cold, shield warm — the origin was spared |
| `edge; hit` | Served at the edge; the shield was never consulted |

The third case has only one member because the request never reached the shield.

### What a shield does not do

It is still a cache: entries are bounded by `max-size` and evicted under
pressure. If you need files that outlive the proxy and are served or copied by
something else, that is a mirror rather than a cache, and it belongs outside the
dataplane — see [external agents](https://github.com/zentinelproxy/zentinel/blob/main/doc/design/why-external-agents.md).

## Complete Examples

### API Caching

```kdl
// Global cache storage
cache {
    enabled #true
    backend "memory"
    max-size 536870912     // 512MB
    lock-timeout 5
}

routes {
    // Cache API responses
    route "api" {
        matches {
            path-prefix "/api/v1/"
            method "GET"
        }
        upstream "api-backend"

        cache {
            enabled #true
            default-ttl-secs 60
            max-size-bytes 1048576      // 1MB per response
            stale-while-revalidate-secs 30
            stale-if-error-secs 120
        }
    }

    // Don't cache mutations
    route "api-mutations" {
        matches {
            path-prefix "/api/v1/"
            method "POST"
        }
        upstream "api-backend"
        // No cache block = caching disabled
    }
}
```

### Static Asset Caching

```kdl
cache {
    enabled #true
    backend "disk"
    max-size 10737418240   // 10GB
    disk-path "/var/cache/zentinel/static"
    disk-shards 32
}

routes {
    route "static-assets" {
        matches {
            path-prefix "/assets/"
        }
        upstream "cdn-origin"

        cache {
            enabled #true
            default-ttl-secs 86400      // 24 hours
            max-size-bytes 52428800     // 50MB per file
            stale-if-error-secs 86400   // Serve stale for 24h on error
            cacheable-methods "GET" "HEAD"
        }
    }
}
```

### Multi-Tenant Caching

```kdl
cache {
    enabled #true
    backend "memory"
    max-size 1073741824    // 1GB
}

routes {
    route "tenant-api" {
        matches {
            path-prefix "/api/"
        }
        upstream "backend"

        // Entries are kept apart by host. For tenants on one host, have the
        // upstream send Vary: X-Tenant-ID so each tenant gets its own entry.
        cache {
            enabled #true
            default-ttl-secs 300
        }
    }
}
```

## Cache Behavior

### Cache Key Generation

The cache key is generated from (route, method and host from 26.11_5):
1. The route
2. Request method
3. Host (normalised)
4. Request path and query string, as written

Within one key, the response's `Vary` header keeps entries apart by the
request headers it names.

### Cache-Control Directives

Zentinel respects Cache-Control headers from upstream:

| Directive | Behavior |
|-----------|----------|
| `no-store` | Never cache response |
| `no-cache` | Cache but revalidate before use |
| `private` | Don't cache (unless `cache-private` enabled) |
| `max-age=N` | Cache for N seconds |
| `s-maxage=N` | Override max-age for shared caches |
| `must-revalidate` | Don't serve stale content |

### Cache Invalidation

Caches are automatically invalidated:
- When TTL expires
- On configuration reload (optional)
- Via admin endpoint (if enabled)

```bash
# Purge all cached content
curl -X POST http://localhost:9090/admin/cache/purge

# Purge specific path
curl -X POST http://localhost:9090/admin/cache/purge?path=/api/v1/users
```

## Metrics

Cache-related metrics:

| Metric | Description |
|--------|-------------|
| `zentinel_cache_hits_total` | Total cache hits |
| `zentinel_cache_misses_total` | Total cache misses |
| `zentinel_cache_stores_total` | Responses stored |
| `zentinel_cache_hit_ratio` | Hit ratio (0.0 to 1.0) |
| `zentinel_cache_memory_hits_total` | Hits served from the memory tier |
| `zentinel_cache_disk_hits_total` | Hits served from the disk tier |
| `zentinel_cache_not_stored_total` | Responses not stored, by `route` and `reason` |
| `zentinel_cache_too_large_predicted_total` | Requests that skipped the cache because their key is remembered as too large, by `route` (from 26.12_10) |
| `zentinel_cache_purges_recorded_total` | Purges recorded, by `kind` |
| `zentinel_cache_purges_dropped_total` | Purges dropped at the limit, by `kind` |
| `zentinel_cache_hits_invalidated_total` | Hits treated as misses because of a purge, by `reason` |

## Best Practices

1. **Set appropriate TTLs**: Match TTL to data freshness requirements
2. **Use stale-while-revalidate**: Improve perceived performance
3. **Configure vary headers carefully**: Too many = cache fragmentation
4. **Monitor cache hit rate**: Low hit rate indicates misconfiguration
5. **Size cache appropriately**: Undersized cache = frequent evictions
6. **Use disk cache for large content**: Keep memory for small, hot data

## Next Steps

- [Routes](../routes/) - Configuring route-level caching
- [Upstreams](../upstreams/) - Upstream configuration
- [Observability](../observability/) - Monitoring cache performance
