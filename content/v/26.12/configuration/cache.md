+++
title = "Caching"
weight = 7
updated = 2026-12-09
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

<div class="callout callout-note">

Older releases replaced the field instead of adding to it, so a Zentinel placed
in front of another cache erased what that cache had reported. If you see only
one member in a tiered deployment, check your version.

</div>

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

<div class="callout callout-warning">

Set `status-header-name` on every node. Two nodes both defaulting to `zentinel`
produce `Cache-Status: zentinel; hit, zentinel; fwd=miss` — preserved, but with
no way to tell which tier did what.

</div>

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
| `max-age=N` | Cache for N seconds, when the response has no `s-maxage` |
| `s-maxage=N` | Cache for N seconds; takes precedence over `max-age`, shorter or longer |
| `must-revalidate` | Don't serve stale content |

Every `Cache-Control` line of the response is read as one list. Directive names
are matched in any case, and a quoted value (`s-maxage="60"`) is read. A
lifetime that is not a number is ignored. Before 26.12_14, whichever of
`max-age` and `s-maxage` came first on the first line was used, and a
lifetime on a later line, in capitals or quoted was ignored, which left the
route's `default-ttl-secs` to apply.

### Cache Invalidation

A stored response stops being served when its TTL expires or when a purge covers it. A configuration reload does not remove stored responses.

#### Purge route

A route with `builtin-handler "cache-purge"` purges the URL of the request it answers: its path and query as sent. `PURGE /p?x=1` purges the entry of `/p?x=1` only, and `PURGE /p` leaves `/p?x=1`. No prefix is removed, so the route has to match the URL itself, for example `path-prefix "/"` with `method "PURGE"`. With the header `X-Purge-Wildcard: true` the URL is a glob: `*` matches any characters except `/`, `**` any characters, `?` one character.

The handler does not authenticate its clients. Put the route in a namespace whose listener is bound to loopback, never in the top-level `routes` block of a configuration with a public listener. A purge route in such a namespace needs `purge-scope "all"` to reach the cached routes of the rest of the configuration:

```kdl
cache {
    enabled #true
    backend "memory"
}

listeners {
    listener "public" {
        address "0.0.0.0:8080"
        protocol "http"
    }
}

routes {
    route "products" {
        matches {
            path-prefix "/products/"
        }
        upstream "shop"
        cache {
            enabled #true
            default-ttl-secs 300
        }
    }
}

namespace "admin" {
    listeners {
        listener "admin-http" {
            address "127.0.0.1:9091"
            protocol "http"
        }
    }

    routes {
        route "cache-purge" {
            matches {
                path-prefix "/"
                method "PURGE"
            }
            builtin-handler "cache-purge"
            purge-scope "all"   // default "namespace"
        }
    }
}
```

```bash
# Purge one URL of one site
curl -X PURGE -H "Host: shop.example.com" http://127.0.0.1:9091/products/42

# Purge every URL under /products/ of that site
curl -X PURGE -H "Host: shop.example.com" -H "X-Purge-Wildcard: true" \
  "http://127.0.0.1:9091/products/**"

# Purge one URL for every host
curl -X PURGE -H "X-Purge-All-Hosts: true" http://127.0.0.1:9091/products/42
```

#### What a purge covers

From 26.12_11 a purge is limited in two ways.

**By the purge route's place in the configuration.** No request header widens it.

| Purge route | Covers the entries of |
|-------------|-----------------------|
| In the top-level `routes` block | Every route: the top level and every namespace and service |
| In a namespace | That namespace's routes, its services' routes included |
| In a service | That service's routes |
| With `purge-scope "all"`, anywhere | Every route |

`purge-scope` takes `"namespace"` (the default) or `"all"`, and is a configuration error on a route without `builtin-handler "cache-purge"`. A purge route whose scope has no route with a `cache` block with `enabled #true` answers `200` and purges nothing; loading the configuration logs a warning that names the route and its namespace.

**By the host of the request.** A purge covers the entries stored for its `Host` (`:authority` in HTTP/2), compared as the cache key compares it: without the port and a trailing dot, in lower case. With `X-Purge-All-Hosts: true` it covers every host within its scope. A purge sent to `127.0.0.1` without a `Host` naming a site covers the host `127.0.0.1` and purges no site. A host over 255 bytes is refused with `400`.

`X-Purge-Wildcard` and `X-Purge-All-Hosts` take only the value `true`, in lower case. With any other value, such as `1` or `True`, the purge is made as if the header had not been sent.

Before 26.12_11 every purge covered every entry of the proxy, for every host. See the [upgrade guide](/operations/upgrade-guide/#breaking-and-behaviour-changing-releases).

#### How a purge applies

A purge deletes nothing when it is made. It records its time, and an entry it covers that was created at or before that time is fetched again in full from the upstream when it is next requested; the stale body is not served. Purges are kept in the memory of the proxy process: a restart loses them, and each proxy of a group needs its own `PURGE`. A URL or glob over 4 KiB is refused with `414`.

The answer is JSON. `purged_entries` is the number of purges registered (1), not the number of entries removed. `scope` is what the purge covers (`global` for a top-level route or `purge-scope "all"`, `namespace:<id>` or `service:<namespace>:<id>`), `host` the host it covers, or `null` with `all_hosts` `true`. `active_purges` is the number of purges that scope keeps.

#### Limits and memory

Each scope (the top level, a namespace, a service) keeps at most 10,000 exact and 256 wildcard purges of its own, whatever their hosts. The purges of a route with `purge-scope "all"` count as the top level's. Purging a URL or glob again for the same host, or again for every host, replaces its earlier purge. When one more is made beyond the limit, the oldest is dropped, and every entry the scope covers that was created before the newest dropped purge is fetched again when next requested, whatever its URL. Entries of other scopes are not affected. A sweep of more than 10,000 URLs therefore refetches every entry of the scope; use a wildcard purge for a sweep that size. A warning with the scope and the number dropped is logged at most once a minute for each scope, and `zentinel_cache_purges_dropped_total` counts the drops.

The memory purges can take is bounded for each scope, not for the proxy as a whole. A scope at both limits, with every URL, host and glob as long as allowed, takes about 60 MiB (45 MiB for the exact purges, 13 MiB for the globs). The most the proxy can take is that times the number of scopes purges are made in (the top level and each namespace or service with a purge route of its own), so roughly 1.2 GiB for 20. Matching a glob keeps no memory between requests. Ordinary purges take far less: 10,000 URLs of 60 bytes and 256 globs such as `/products/7/*` take about 5 MiB for each scope.

A cache hit on an entry created before a wildcard purge is checked against every wildcard purge of its scopes that is newer than the entry, in time proportional to the length of the URL times the length of the glob. A glob such as `/products/7/*` takes about 50 ns for a short URL; the longest glob, 4 KiB, takes about 0.26 ms for each 4 KiB of URL. 256 such globs that each run to the end of a 64 KiB URL take about 0.7 s for one hit, so keep wildcard purges short.

When a reload takes a namespace or service out of the configuration, its purges are dropped once its routes are no longer selected. A request matched to one of those routes before the reload that reaches the cache after it has its entry fetched again if any purge, or a reload that added a namespace or service, is newer than the entry. A namespace or service that a reload adds, compared with the configuration before it, starts with nothing served from before: an entry stored for its routes earlier, for example when an earlier configuration had it, counts as purged, and the reload logs the namespaces and services it adds. The configuration the proxy starts with adds nothing, so a `disk` or `hybrid` cache still serves what it kept over a restart.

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
| `zentinel_cache_purges_dropped_total` | Purges dropped at the limit of their scope, by `kind` |
| `zentinel_cache_hits_invalidated_total` | Hits treated as misses because of a purge, by `reason`: `exact`, `wildcard`, `dropped_purges` (older than purges dropped at the limit), `scope_added` (older than the reload that added the namespace or service), `scope_removed` (its namespace or service was taken out) |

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
