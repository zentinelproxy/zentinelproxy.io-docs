+++
title = "Directive Index"
weight = 1
description = "Complete reference for all Zentinel configuration directives"
updated = 2026-12-09
+++

Complete reference for all Zentinel configuration directives, verified against the source code. Each entry includes syntax, context, default values, and usage examples.

---

## Root-Level Blocks
<small class="docs-ref">[File Format](/configuration/file-format/)</small>
<small class="source-ref">[`crates/config/src/lib.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/lib.rs)</small>

### `schema-version`

Configuration schema version for compatibility checking. Zentinel validates that the config matches the expected schema version.

**Context:** root
**Default:** `"1.0"`

```kdl
schema-version "1.0"
```

---

### `system`

Top-level block for server-wide configuration including worker threads, connections, and process management. The older name `server` is deprecated but still supported.

**Context:** root

```kdl
system {
    worker-threads 4
    graceful-shutdown-timeout-secs 30
    auto-reload #true
}
```

---

### `listeners`

Top-level block containing all listener definitions. At least one listener is required for Zentinel to accept traffic.

**Context:** root

```kdl
listeners {
    listener "http" {
        address "0.0.0.0:8080"
    }
}
```

---

### `routes`

Top-level block containing all route definitions. Routes are evaluated in priority order until a match is found. At least one route is required.

**Context:** root

```kdl
routes {
    route "api" {
        matches { path-prefix "/api/" }
        upstream "backend"
    }
}
```

---

### `upstreams`

Top-level block containing all upstream definitions. Upstreams are reusable groups of backend servers.

**Context:** root

```kdl
upstreams {
    upstream "backend" {
        target "10.0.1.1:8080"
    }
}
```

---

### `agents`

Top-level block containing all agent definitions. Agents are external services that process requests at various lifecycle points.

**Context:** root

```kdl
agents {
    agent "auth" {
        type "auth"
        unix-socket "/var/run/auth.sock"
    }
}
```

---

### `filters`

Top-level block containing filter definitions. Filters modify requests/responses and can be applied to routes.

**Context:** root

```kdl
filters {
    filter "rate-limit" {
        type "rate-limit"
        max-rps 100
        burst 200
    }
}
```

---

### `waf`

Top-level block for Web Application Firewall configuration.

**Context:** root

<div class="callout callout-warning">
<strong>Not wired into the runtime</strong>

As of 26.10_3 the top-level `waf` block is parsed but the WAF engine is not
connected to the proxy: configuration validation **rejects** any `mode` other
than `"off"` (`crates/config/src/validation.rs`), so the examples in this
section and under [WAF Directives](#waf-directives) do not load as written.
Inspect traffic with a WAF agent attached to routes through
[filters](#filter) instead.

</div>

```kdl,fragment
waf {
    engine "coraza"
    mode "prevention"
    audit-log #true
    ruleset {
        crs-version "3.3.4"
        paranoia-level 1
    }
}
```

---

### `limits`

Top-level block for global resource limits. Protects against resource exhaustion.

**Context:** root

```kdl
limits {
    max-body-size 10485760    // bytes
    max-header-size 8192      // bytes
    max-header-count 100
}
```

---

### `cache`

Top-level block for global HTTP response caching configuration.

**Context:** root

```kdl
cache {
    enabled #true
    backend "memory"
    max-size 104857600  // bytes
}
```

---

### `observability`

Top-level block for metrics, logging, and tracing configuration.

**Context:** root

```kdl
observability {
    metrics {
        enabled #true
        address "0.0.0.0:9090"
        path "/metrics"
    }
}
```

---

### `rate-limits`

Top-level block for global rate limiting defaults.

**Context:** root

```kdl
rate-limits {
    default-rps 100
    default-burst 200
    key "client-ip"
}
```

---

### `namespace`

Top-level block for namespace-based configuration isolation. Each namespace is
its own top-level `namespace "<id>"` node; there is no `namespaces` wrapper.

**Context:** root

```kdl
namespace "api" {
    routes { }
    upstreams { }
}
```

---

## System Directives
<small class="docs-ref">[Server](/configuration/server/)</small>
<small class="source-ref">[`crates/config/src/server.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/server.rs)</small>

### `worker-threads`

Number of worker threads for request processing. Set to 0 for automatic detection based on CPU cores.

**Context:** `system`
**Default:** `0` (auto-detect)

```kdl
system {
    worker-threads 4
}
```

---

### `max-connections`

Accepted but **not applied**. From 26.10_5, `zentinel test` and `zentinel lint`
report it as not applied. To cap client connections, use
[`limits { max-total-connections }`](#max-total-connections) (enforced from
26.10_6).

**Context:** `system`

---

### `graceful-shutdown-timeout-secs`

Maximum time in seconds to wait for in-flight requests to complete during shutdown.

**Context:** `system`
**Default:** `30`

```kdl
system {
    graceful-shutdown-timeout-secs 60
}
```

---

### `daemon`

When enabled, Zentinel forks to the background after startup, like the
`-d` / `--daemon` flag. Read from the configuration from 26.10_5; before, only
the flag worked.

**Context:** `system`
**Default:** `#false`

```kdl
system {
    daemon #true
    pid-file "/var/run/zentinel.pid"
}
```

---

### `pid-file`

Path to write the process ID file for process management.

**Context:** `system`

```kdl
system {
    pid-file "/var/run/zentinel.pid"
}
```

---

### `user`

Unix user to switch to after binding privileged ports.

**Context:** `system`

```kdl
system {
    user "zentinel"
    group "zentinel"
}
```

---

### `group`

Unix group to switch to after binding privileged ports.

**Context:** `system`

```kdl
system {
    user "zentinel"
    group "zentinel"
}
```

---

### `working-directory`

Directory to change to after startup.

**Context:** `system`

```kdl
system {
    working-directory "/var/lib/zentinel"
}
```

---

### `trace-id-format`

Format for generated trace IDs. Options: `"tinyflake"` (smaller) or `"uuid"` (more compatible).

**Context:** `system`
**Default:** `"tinyflake"`

```kdl
system {
    trace-id-format "uuid"
}
```

---

### `auto-reload`

When enabled, Zentinel watches the configuration file for changes and automatically reloads.
Once a second it also checks every file the configuration reads (included files
too). From 26.10_7 one edit gives one reload, and saving a file without
changing its content does not reload. See
[Hot Reload](/configuration/file-format/#hot-reload).

**Context:** `system`
**Default:** `#false`

```kdl
system {
    auto-reload #true
}
```

---

## Listener Directives
<small class="docs-ref">[Listeners](/configuration/listeners/)</small>
<small class="source-ref">[`crates/config/src/server.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/server.rs)</small>

### `listener`

Defines a network endpoint that accepts incoming connections.

**Context:** `listeners`

```kdl
listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
    }
}
```

---

### `address`

Socket address to bind (listeners) or connect to (upstream targets). Format: `host:port`.

**Context:** `listener`, `target`
**Required**

```kdl
listener "http" {
    address "0.0.0.0:8080"
}
```

---

### `protocol`

Network protocol for the listener. Options: `"http"`, `"https"`, `"h2"`
(HTTP/2 over TLS), `"h2c"` (HTTP/2 over cleartext, prior knowledge, from
26.10_11). `"h3"` is rejected (not implemented). `"https"` and `"h2"` need a
`tls` block; from 26.10_11 a listener without one is a configuration error.
See [Listeners: Protocol](/configuration/listeners/#protocol).

**Context:** `listener`
**Default:** `"http"`

```kdl
listener "secure" {
    address "0.0.0.0:443"
    protocol "https"
    tls {
        cert-file "/etc/zentinel/certs/server.crt"
        key-file "/etc/zentinel/certs/server.key"
    }
}
```

---

### `request-timeout-secs`

Maximum time in seconds to wait for a complete request from the client.

**Context:** `listener`
**Default:** `60`

```kdl
listener "http" {
    address "0.0.0.0:8080"
    request-timeout-secs 30
}
```

---

### `keepalive-timeout-secs`

Maximum time in seconds to keep an idle client connection open.

**Context:** `listener`
**Default:** `75`

```kdl
listener "http" {
    address "0.0.0.0:8080"
    keepalive-timeout-secs 120
}
```

---

### `max-concurrent-streams`

Accepted but **not applied**: the HTTP/2 stream limit of a listener is not set
from it. From 26.11_5 the proxy, `zentinel lint` and `zentinel test --strict`
report it. Remove the line.

**Context:** `listener`

---

### `default-route`

Fallback route ID when no other routes match the request.

**Context:** `listener`

```kdl,fragment
listener "http" {
    address "0.0.0.0:8080"
    default-route "not-found"  // id of a route defined under routes
}
```

---

### `namespace` (listener)

Binds a top-level listener to a namespace. It then serves only that
namespace's routes (and those of its services without a listener of their
own), never the global routes. A listener inside a namespace or service block
is bound to that scope without it.

**Context:** `listener`

```kdl,fragment
listener "internal" {
    address "127.0.0.1:8081"
    protocol "http"
    namespace "admin"
}
```

See [Which listener serves a route](/configuration/namespaces/#which-listener-serves-a-route).

---

## Listener TLS Directives
<small class="docs-ref">[Listeners](/configuration/listeners/)</small>
<small class="source-ref">[`crates/config/src/server.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/server.rs)</small>

### `tls`

Configures TLS settings for secure connections.

**Context:** `listener`, `upstream`

```kdl
listener "https" {
    address "0.0.0.0:8443"
    protocol "https"
    tls {
        cert-file "/etc/zentinel/server.crt"
        key-file "/etc/zentinel/server.key"
    }
}
```

---

### `cert-file`

Path to the TLS certificate file in PEM format.

**Context:** `tls` (listener)
**Required for HTTPS**

```kdl,fragment
tls {
    cert-file "/etc/zentinel/server.crt"
    key-file "/etc/zentinel/server.key"
}
```

---

### `key-file`

Path to the TLS private key file in PEM format.

**Context:** `tls` (listener)
**Required for HTTPS**

```kdl,fragment
tls {
    cert-file "/etc/zentinel/server.crt"
    key-file "/etc/zentinel/server.key"
}
```

---

### `ca-file`

Path to CA certificate file for verifying client certificates (mTLS).

**Context:** `tls` (listener)

```kdl,fragment
tls {
    ca-file "/etc/zentinel/client-ca.pem"
    client-auth #true
}
```

---

### `min-version`

Minimum TLS version to accept. Options: `"TLS1.2"`, `"TLS1.3"`.

**Context:** `tls` (listener)
**Default:** `"TLS1.2"`

```kdl,fragment
tls {
    min-version "TLS1.2"
}
```

---

### `max-version`

Maximum TLS version to accept.

**Context:** `tls` (listener)

```kdl,fragment
tls {
    min-version "TLS1.2"
    max-version "TLS1.3"
}
```

---

### `client-auth`

Enables mutual TLS (mTLS) requiring client certificates.

**Context:** `tls` (listener)
**Default:** `#false`

```kdl,fragment
tls {
    ca-file "/etc/zentinel/client-ca.pem"
    client-auth #true
}
```

---

### `ocsp-stapling`

Staples an OCSP response into the TLS handshake for every served certificate.
Applied from 26.10_11 (before, it was parsed and nothing was stapled). The
proxy fetches responses from each certificate's OCSP responder, so `cert-file`
must contain the issuer (leaf, then intermediate). A failing responder never
fails a handshake. See [Listeners: OCSP Stapling](/configuration/listeners/#ocsp-stapling).

**Context:** `tls` (listener)
**Default:** `#true`

```kdl,fragment
tls {
    ocsp-stapling #true
}
```

---

### `session-resumption`

Enables TLS session tickets for faster subsequent connections.

**Context:** `tls` (listener)
**Default:** `#true`

```kdl,fragment
tls {
    session-resumption #true
}
```

---

### `cipher-suite`

Restricts allowed TLS cipher suites. Empty uses secure defaults.

**Context:** `tls` (listener)

```kdl,fragment
tls {
    cipher-suite "TLS_AES_256_GCM_SHA384"
    cipher-suite "TLS_CHACHA20_POLY1305_SHA256"
}
```

---

### `sni`

SNI-based certificate selection block within TLS configuration.

**Context:** `tls` (listener)

```kdl,fragment
tls {
    cert-file "/etc/certs/default.crt"
    key-file "/etc/certs/default.key"
    sni {
        hostnames "example.com" "*.example.com"
        cert-file "/etc/certs/example.crt"
        key-file "/etc/certs/example.key"
    }
}
```

---

## Route Directives
<small class="docs-ref">[Routes](/configuration/routes/)</small>
<small class="source-ref">[`crates/config/src/routes.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/routes.rs)</small>

### `route`

Defines a routing rule that matches requests and directs them to an upstream or handler.

**Context:** `routes`

```kdl
routes {
    route "api" {
        matches { path-prefix "/api/" }
        upstream "backend"
    }
}
```

---

### `priority`

Route evaluation priority. Options: `"high"`, `"normal"`, `"low"`.

**Context:** `route`
**Default:** `"normal"`

```kdl
route "specific" {
    priority "high"
    matches { path "/api/special" }
}
```

---

### `service-type`

Categorizes the route for specialized handling. Options: `"web"`, `"api"`, `"static"`, `"builtin"`, `"inference"`.

**Context:** `route`
**Default:** `"web"`

```kdl,fragment
route "files" {
    service-type "static"
    static-files { root "/var/www" }
}

route "llm-api" {
    service-type "inference"
    inference { provider "openai" }
}
```

---

### `upstream`

Target upstream pool ID for proxied requests.

**Context:** `route`

```kdl,fragment
route "api" {
    upstream "backend"
}
```

---

### `builtin-handler`

Built-in handler instead of proxying. Options: `"status"`, `"health"`, `"metrics"`, `"config"`, `"upstreams"`, `"cache-purge"`, `"cache-stats"`, `"not-found"`.

**Context:** `route`

```kdl
route "health" {
    matches { path "/health" }
    service-type "builtin"
    builtin-handler "health"
}
```

---

### `purge-scope`

What the purges of a `cache-purge` route cover. `"namespace"`: the entries of
the namespace or service the route is in (every entry for a route in the
top-level `routes` block). `"all"`: every entry. A purge route in a namespace of
its own, such as an `admin` namespace on a loopback listener, needs `"all"` to
purge what the rest of the configuration caches. A configuration error on a
route without `builtin-handler "cache-purge"`. From 26.12_11; see
[Cache Invalidation](/configuration/cache/#cache-invalidation).

**Context:** `route`
**Default:** `"namespace"`

```kdl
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
            purge-scope "all"
        }
    }
}
```

---

### `waf-enabled`

Accepted but **not applied**: it does not change how the route's requests are
handled. A route's traffic is inspected by the agents its `filters` list. From
26.11_5 the proxy, `zentinel lint` and `zentinel test --strict` report it.

**Context:** `route`

---

### `websocket`

Enables WebSocket upgrade support.

**Context:** `route`
**Default:** `#false`

```kdl,fragment
route "ws" {
    websocket #true
}
```

---

### `websocket-inspection`

Enables WebSocket frame inspection.

**Context:** `route`
**Default:** `#false`

```kdl,fragment
route "ws" {
    websocket #true
    websocket-inspection #true
}
```

---

### `filters`

List of filter IDs to apply to the route in order.

**Context:** `route`

```kdl,fragment
route "api" {
    filters "rate-limit" "cors" "logging"
}
```

---

## Route Matching Directives
<small class="docs-ref">[Routes](/configuration/routes/)</small>
<small class="source-ref">[`crates/config/src/routes.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/routes.rs)</small>

### `matches`

Defines conditions for routing requests. Multiple conditions use AND logic.

**Context:** `route`

```kdl
route "api-v2" {
    matches {
        path-prefix "/api/"
        header "X-API-Version" "v2"
    }
}
```

---

### `path-prefix`

Matches requests where the path starts with the specified prefix.

**Context:** `matches`

```kdl,fragment
matches {
    path-prefix "/api/v1/"
}
```

---

### `path`

Matches requests with an exact path.

**Context:** `matches`

```kdl,fragment
matches {
    path "/api/v1/status"
}
```

---

### `host`

Matches requests with a specific Host header. Supports wildcards.

**Context:** `matches`

```kdl,fragment
matches {
    host "api.example.com"
}

matches {
    host "*.example.com"
}
```

---

### `method`

Matches requests using an HTTP method.

**Context:** `matches`

```kdl,fragment
matches {
    method "GET"
}
```

From 26.10_5, `method "GET" "POST"` matches either method. Before 26.10_5 only
the first argument was read (`GET` only); use one route per method there.

---

### `header`

Matches requests containing a specific header with optional value.

**Context:** `matches`

```kdl,fragment
matches {
    header "X-API-Version" "v2"
    header "Authorization"
}
```

---

### `query-param`

Matches requests containing a specific query parameter with optional value.

**Context:** `matches`

```kdl,fragment
matches {
    query-param "format" "json"
    query-param "debug"
}
```

---

## Route Policies Directives
<small class="docs-ref">[Routes](/configuration/routes/)</small>
<small class="source-ref">[`crates/config/src/routes.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/routes.rs)</small>

### `policies`

Container for route-level policies including timeouts, headers, and rate limiting.

**Context:** `route`

```kdl,fragment
route "api" {
    policies {
        timeout-secs 30
        max-body-size "5MB"
    }
}
```

---

### `timeout-secs`

Request timeout in seconds.

**Context:** `policies`, `health-check`

```kdl,fragment
policies {
    timeout-secs 30
}
```

---

### `max-body-size`

Maximum allowed request body size for this route.

**Context:** `policies`

```kdl,fragment
policies {
    max-body-size "10MB"
}
```

---

### `failure-mode`

Behavior when agent/upstream fails. Options: `"open"` (allow), `"closed"` (reject).

**Context:** `policies`, `filter` (agent); deprecated on `agent`
**Default:** `"closed"`

What decides a request whose agent fails is the agent **filter's**
`failure-mode`, then the route's `policies { failure-mode }`, then `"closed"`,
on every path: headers, bodies, responses (from 26.10_8) and WebSocket frames
(from 26.10_11). On an `agent` block the setting is deprecated and has no
effect from 26.10_11; `zentinel test` reports it.

```kdl,fragment
policies {
    failure-mode "open"
}
```

---

### `request-headers`

Container for request header manipulation rules.

**Context:** `policies`

```kdl,fragment
policies {
    request-headers {
        set { "X-Forwarded-Proto" "https" }
        add { "X-Request-ID" "abc123" }
        remove "Cookie"
    }
}
```

---

### `response-headers`

Container for response header manipulation rules.

**Context:** `policies`

```kdl,fragment
policies {
    response-headers {
        set { "X-Frame-Options" "DENY" }
        remove "Server"
    }
}
```

---

### `set`

Sets a header value, replacing any existing value.

**Context:** `request-headers`, `response-headers`

```kdl,fragment
request-headers {
    set { "Host" "backend.internal" }
}
```

---

### `add`

Adds a header value without removing existing values.

**Context:** `request-headers`, `response-headers`

```kdl,fragment
response-headers {
    add { "X-Served-By" "zentinel" }
}
```

---

### `remove`

Removes a header.

**Context:** `request-headers`, `response-headers`

```kdl,fragment
request-headers {
    remove "X-Internal-Token"
}
```

---

### `rate-limit`

Configures rate limiting for the route.

**Context:** `policies`

```kdl,fragment
policies {
    rate-limit {
        requests-per-second 100
        burst 200
        key "client_ip"
    }
}
```

---

### `requests-per-second`

Number of requests allowed per second.

**Context:** `rate-limit`

```kdl,fragment
rate-limit {
    requests-per-second 100
}
```

---

### `burst`

Maximum requests allowed to exceed the rate limit temporarily.

**Context:** `rate-limit`
**Default:** equal to `requests-per-second`

```kdl,fragment
rate-limit {
    requests-per-second 100
    burst 500
}
```

---

### `key`

Determines how rate limits are applied. Options: `"client-ip"` (or `"client_ip"`), `"path"`, `"route"`, `"client-ip-and-path"`, `"header:<name>"`.

**Context:** `rate-limit`
**Default:** `"client-ip"`

```kdl,fragment
rate-limit {
    key "header:X-API-Key"
}
```

---

## Route Cache Directives
<small class="docs-ref">[Cache](/configuration/cache/)</small>
<small class="source-ref">[`crates/config/src/routes.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/routes.rs)</small>

### `cache`

Configures response caching for the route. It is a direct child of the
route, not of `policies`; the storage backend is the separate top-level
[`cache`](#cache) block. The other entries in this section go inside the
route's `cache` block.

**Context:** `route`

```kdl
route "api" {
    matches { path-prefix "/api/" }
    upstream "backend"
    cache {
        enabled #true
        default-ttl-secs 3600
    }
}
```

---

### `enabled`

Enables or disables caching.

**Context:** `cache`
**Default:** `#false`

```kdl
cache {
    enabled #true
}
```

---

### `default-ttl-secs`

Default cache TTL in seconds when not specified by response headers.

**Context:** `cache`
**Default:** `3600`

```kdl,fragment
cache {
    default-ttl-secs 7200
}
```

---

### `max-size-bytes`

Maximum size of a cached response.

**Context:** `cache`

```kdl,fragment
cache {
    max-size-bytes 10485760
}
```

---

### `cache-private`

Whether to cache responses with Cache-Control: private.

**Context:** `cache`
**Default:** `#false`

```kdl,fragment
cache {
    cache-private #true
}
```

---

### `stale-while-revalidate-secs`

Serve stale content while revalidating in background.

**Context:** `cache`

```kdl,fragment
cache {
    stale-while-revalidate-secs 60
}
```

---

### `stale-if-error-secs`

Serve stale content if upstream returns error.

**Context:** `cache`

```kdl,fragment
cache {
    stale-if-error-secs 300
}
```

---

### `cacheable-methods`

HTTP methods eligible for caching.

**Context:** `cache`

```kdl,fragment
cache {
    cacheable-methods "GET" "HEAD"
}
```

---

### `cacheable-status-codes`

HTTP status codes eligible for caching.

**Context:** `cache`

```kdl,fragment
cache {
    cacheable-status-codes 200 203 204 206 300 301 308 404 410
}
```

---

### `vary-headers`

Accepted but **not applied**: the response's own `Vary` header decides which
request headers keep cached responses apart. From 26.11_5 the proxy,
`zentinel lint` and `zentinel test --strict` report it.

**Context:** `cache`

---

### `ignore-query-params`

Accepted but **not applied**: the query string is part of the cache key as
written. From 26.11_5 the proxy, `zentinel lint` and `zentinel test --strict`
report it.

**Context:** `cache`

---

## Static Files Directives
<small class="docs-ref">[Routes](/configuration/routes/)</small>
<small class="source-ref">[`crates/config/src/routes.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/routes.rs)</small>

### `static-files`

Configures static file serving for the route. A static route has no
`upstream`.

**Context:** `route`

```kdl
route "assets" {
    matches { path-prefix "/assets/" }
    service-type "static"
    static-files {
        root "/var/www/public"
        index "index.html"
    }
}
```

---

### `root`

Filesystem path to the static files directory.

**Context:** `static-files`
**Required**

```kdl,fragment
static-files {
    root "/var/www/public"
}
```

---

### `index`

Filename to serve for directory requests.

**Context:** `static-files`
**Default:** `"index.html"`

```kdl,fragment
static-files {
    index "index.html"
}
```

---

### `directory-listing`

Enable HTML directory listing.

**Context:** `static-files`
**Default:** `#false`

```kdl,fragment
static-files {
    directory-listing #true
}
```

---

### `cache-control`

Cache-Control header for static responses.

**Context:** `static-files`

```kdl,fragment
static-files {
    cache-control "public, max-age=86400"
}
```

---

### `compress`

Enable automatic compression (gzip, brotli).

**Context:** `static-files`
**Default:** `#true`

```kdl,fragment
static-files {
    compress #true
}
```

---

### `fallback`

File to serve when requested file doesn't exist (SPA support).

**Context:** `static-files`

```kdl,fragment
static-files {
    root "/var/www/app"
    fallback "index.html"
}
```

---

### `mime-types`

Not configurable: no KDL parser reads `mime-types` as of 26.10_3 (the static
files parser always uses the built-in MIME table).

---

## Circuit Breaker Directives
<small class="docs-ref">[Upstreams](/configuration/upstreams/)</small>
<small class="source-ref">[`crates/config/src/kdl/circuitbreaker_helper.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/kdl/circuitbreaker_helper.rs)</small>

### `circuit-breaker`

Configures circuit breaker to prevent cascading failures. Valid inside an
`upstream` or an `agent`; a route has no `circuit-breaker`.

**Context:** `upstream`, `agent`

```kdl
upstream "backend" {
    target "127.0.0.1:3000"
    circuit-breaker {
        failure-threshold 5
        success-threshold 2
        timeout-seconds 30
    }
}
```

---

### `failure-threshold`

Consecutive failures before circuit opens.

**Context:** `circuit-breaker`
**Default:** `5`

```kdl,fragment
circuit-breaker {
    failure-threshold 10
}
```

---

### `success-threshold`

Consecutive successes to close circuit.

**Context:** `circuit-breaker`
**Default:** `2`

```kdl,fragment
circuit-breaker {
    success-threshold 3
}
```

---

### `timeout-seconds`

Time circuit remains open before half-open test.

**Context:** `circuit-breaker`
**Default:** `30`

```kdl,fragment
circuit-breaker {
    timeout-seconds 60
}
```

---

### `half-open-max-requests`

Requests allowed in half-open state.

**Context:** `circuit-breaker`
**Default:** `3`

```kdl,fragment
circuit-breaker {
    half-open-max-requests 5
}
```

---

## Retry Policy Directives
<small class="docs-ref">[Routes](/configuration/routes/)</small>
<small class="source-ref">[`crates/config/src/routes.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/routes.rs)</small>

### `retry-policy`

Configures automatic retry behavior for failed requests.

`max-attempts` is the only supported key; it bounds upstream peer-selection
attempts. Per-attempt timeouts, backoff tuning and status-code retries are not
implemented, and any other key is rejected at parse time. Tracked in
[zentinel#279](https://github.com/zentinelproxy/zentinel/issues/279).

**Context:** `route`

```kdl,fragment
retry-policy {
    max-attempts 3
}
```

---

### `max-attempts`

Maximum retry attempts including initial try.

**Context:** `retry-policy`
**Default:** `3`

```kdl,fragment
retry-policy {
    max-attempts 5
}
```

---

## Shadow/Traffic Mirroring Directives
<small class="docs-ref">[Routes](/configuration/routes/)</small>
<small class="source-ref">[`crates/config/src/routes.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/routes.rs)</small>

### `shadow`

Configures traffic mirroring to a shadow upstream.

**Context:** `route`

```kdl
route "api" {
    matches { path-prefix "/api/" }
    upstream "backend"
    shadow {
        upstream "shadow-backend"
        percentage 10.0
    }
}
```

---

### `percentage`

Percentage of traffic to mirror (0.0 to 100.0).

**Context:** `shadow`
**Default:** `100.0`

```kdl,fragment
shadow {
    percentage 50.0
}
```

---

### `sample-header`

Only mirror requests with this header/value.

**Context:** `shadow`

```kdl,fragment
shadow {
    sample-header "X-Canary" "true"
}
```

---

### `buffer-body`

Buffer request body for mirroring, up to `max-body-bytes` (default `1048576`).

**Context:** `shadow`
**Default:** `#false`

```kdl,fragment
shadow {
    buffer-body #true
    max-body-bytes 1048576
}
```

---

## Error Pages Directives
<small class="docs-ref">[Routes](/configuration/routes/)</small>
<small class="source-ref">[`crates/config/src/kdl/routes.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/kdl/routes.rs)</small>

### `error-pages`

Custom pages for chosen error statuses on a route. Read from 26.10_6; before
that no parser read the block and it was reported as ignored.

**Context:** `route`

```kdl,fragment
error-pages {
    default-format "json"
    template-dir "/etc/zentinel/errors"
    pages {
        "404" {
            message "Resource not found"
        }
        "503" {
            format "html"
            template "503.html"
            message "Back in a minute"
            headers {
                Retry-After "30"
            }
        }
    }
}
```

| Key | Description |
|-----|-------------|
| `default-format` | `html`, `json`, `text` or `xml`. Default: `json` for `api`, `builtin` and `inference` routes, `html` for `web` and `static` |
| `template-dir` | Base directory for relative `template` paths |
| `pages` | One child per status (`"400"` to `"599"`) with `format`, `message`, `template` and `headers` |

A page replaces an upstream error and the proxy's own error for its status,
and from 26.10_7 the proxy's own refusals on the route too (rate limits,
`max-in-flight-requests`, geo, prompt injection, WebSocket not enabled, no
usable upstream, agent blocks without a body of their own). A refusal's
`Retry-After` and `X-RateLimit-*` headers are kept and override a page header
of the same name; a page without `message` shows the refusal's message. An
agent block with its own body is sent as `text/plain` and never replaced.
Templates take `{{status}}`, `{{title}}`, `{{message}}`, `{{request_id}}` and
`{{timestamp}}`. Invalid values are reported as ignored and the generated page
is used; `include-stack-trace` is reported as ignored. See
[Error Pages](/configuration/routes/#error-pages).

---

## Upstream Directives
<small class="docs-ref">[Upstreams](/configuration/upstreams/)</small>
<small class="source-ref">[`crates/config/src/upstreams.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/upstreams.rs)</small>

### `upstream`

Defines a group of backend servers.

**Context:** `upstreams`

```kdl
upstreams {
    upstream "backend" {
        target "127.0.0.1:8080"
        load-balancing "round_robin"
    }
}
```

---

### `load-balancing`

Algorithm for distributing requests across upstream targets.

**Context:** `upstream`
**Default:** `"round_robin"`

**Options:**

| Algorithm | Description |
|-----------|-------------|
| `round_robin` | Sequential rotation (default) |
| `least_connections` | Fewest active connections |
| `weighted_least_conn` | Connection/weight ratio |
| `random` | Random selection |
| `ip_hash` | Client IP based routing |
| `weighted` | Weight-proportional selection |
| `consistent_hash` | Ring-based consistent hashing |
| `maglev` | Google's Maglev consistent hashing |
| `power_of_two_choices` | Best of two random targets |
| `adaptive` | Response time based |
| `peak_ewma` | EWMA latency tracking |
| `locality_aware` | Zone-aware with fallback |
| `deterministic_subset` | Subset per proxy (large clusters) |
| `least_tokens_queued` | LLM/inference workloads |

```kdl
upstream "backend" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
    load-balancing "least_connections"
}
```

See [Upstreams - Load Balancing](/configuration/upstreams/#load-balancing) for detailed algorithm documentation.

---

### `targets`

Optional container for upstream target definitions; `target` nodes may also be
written directly in the `upstream` block, as below.

**Context:** `upstream`

```kdl
upstream "backend" {
    target "10.0.1.1:8080"
    target "10.0.1.2:8080"
}
```

---

### `target`

Defines an individual backend server. The address is the first argument (or
an `address` property/child); `weight` is the only other setting.

**Context:** `upstream`, `targets`

```kdl,fragment
target "10.0.1.1:8080" weight=1
```

---

### `weight`

Relative weight for load balancing.

**Context:** `target`
**Default:** `1`

```kdl,fragment
target "10.0.1.1:8080" weight=3
```

---

### `max-requests`, `metadata`

Not configurable from KDL: the target parser reads only the address and
`weight` (`RECOGNIZED_TARGET_KEYS` in `crates/config/src/kdl/upstreams.rs`), so
`max-requests` and `metadata` on a target are ignored.

---

## Health Check Directives
<small class="docs-ref">[Upstreams](/configuration/upstreams/)</small>
<small class="source-ref">[`crates/config/src/upstreams.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/upstreams.rs)</small>

### `health-check`

Configures active health checking for upstream targets. Check-specific
settings (`path`, `expected-status`, `host`) go in a block on the `type` node.

**Context:** `upstream`

```kdl
upstream "backend" {
    target "10.0.1.1:8080"
    health-check {
        type "http" {
            path "/health"
        }
        interval-secs 10
    }
}
```

---

### `type`

Health check protocol. Options: `"http"`, `"tcp"`, `"grpc"`, `"inference"`, `"mcp"`.

**Context:** `health-check`
**Default:** `"tcp"` (when no `type` is given)

```kdl,fragment
health-check {
    type "tcp"
}
```

---

### `interval-secs`

Time between health check probes.

**Context:** `health-check`
**Default:** `10`

```kdl,fragment
health-check {
    interval-secs 5
}
```

---

### `healthy-threshold`

Successful checks to mark target healthy.

**Context:** `health-check`
**Default:** `2`

```kdl,fragment
health-check {
    healthy-threshold 3
}
```

---

### `unhealthy-threshold`

Failed checks to mark target unhealthy.

**Context:** `health-check`
**Default:** `3`

```kdl,fragment
health-check {
    unhealthy-threshold 2
}
```

---

### `expected-status`

HTTP status indicating healthy (for HTTP checks).

**Context:** `type "http"` (inside `health-check`)
**Default:** `200`

```kdl,fragment
health-check {
    type "http" {
        path "/health"
        expected-status 200
    }
}
```

---

## Connection Pool Directives
<small class="docs-ref">[Upstreams](/configuration/upstreams/)</small>
<small class="source-ref">[`crates/config/src/upstreams.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/upstreams.rs)</small>

### `connection-pool`

Configures connection pooling to upstream targets.

**Context:** `upstream`

```kdl,fragment
connection-pool {
    idle-timeout-secs 60
}
```

`idle-timeout-secs` is the only setting of this block that is applied.

---

### `max-idle`

Accepted but **not applied**: the number of idle connections kept is a fixed
value for the whole proxy (256), not set per upstream. From 26.11_5 the proxy,
`zentinel lint` and `zentinel test --strict` report it. `max-connections` in
this block is not applied either: connections to a target are not capped.

**Context:** `connection-pool`

---

### `idle-timeout-secs`

Time before idle connection is closed.

**Context:** `connection-pool`
**Default:** `60`

```kdl,fragment
connection-pool {
    idle-timeout-secs 120
}
```

---

### `max-lifetime-secs`

Accepted but **not applied**: connections are not closed because of their age.
`max-lifetime` is the same setting. From 26.11_5 the proxy, `zentinel lint` and
`zentinel test --strict` report it.

**Context:** `connection-pool`

---

## Upstream Timeouts Directives
<small class="docs-ref">[Upstreams](/configuration/upstreams/)</small>
<small class="source-ref">[`crates/config/src/upstreams.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/upstreams.rs)</small>

### `timeouts`

Container for upstream timeout configuration.

**Context:** `upstream`

```kdl,fragment
timeouts {
    connect-secs 10
    request-secs 60
    read-secs 30
    write-secs 30
}
```

---

### `connect-secs`

Maximum time to establish connection.

**Context:** `timeouts`
**Default:** `10`

```kdl,fragment
timeouts {
    connect-secs 5
}
```

---

### `request-secs`

Maximum time for complete request-response cycle.

**Context:** `timeouts`
**Default:** `60`

```kdl,fragment
timeouts {
    request-secs 120
}
```

---

### `read-secs`

Maximum time waiting for response data.

**Context:** `timeouts`
**Default:** `30`

```kdl,fragment
timeouts {
    read-secs 60
}
```

---

### `write-secs`

Maximum time writing request data.

**Context:** `timeouts`
**Default:** `30`

```kdl,fragment
timeouts {
    write-secs 60
}
```

---

## Upstream TLS Directives
<small class="docs-ref">[Upstreams](/configuration/upstreams/)</small>
<small class="source-ref">[`crates/config/src/upstreams.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/upstreams.rs)</small>

### `sni`

SNI hostname for upstream TLS connections.

**Context:** `tls` (upstream)

```kdl
upstream "backend" {
    target "10.0.1.1:443"
    tls {
        sni "api.backend.internal"
    }
}
```

---

### `insecure-skip-verify`

Disables TLS certificate verification. **Security risk**.

**Context:** `tls` (upstream)
**Default:** `#false`

```kdl,fragment
tls {
    insecure-skip-verify #true
}
```

---

### `client-cert`

Path to client certificate for mTLS to upstream.

**Context:** `tls` (upstream)

```kdl,fragment
tls {
    client-cert "/etc/zentinel/client.crt"
    client-key "/etc/zentinel/client.key"
}
```

---

### `client-key`

Path to client private key for mTLS.

**Context:** `tls` (upstream)

```kdl,fragment
tls {
    client-cert "/etc/zentinel/client.crt"
    client-key "/etc/zentinel/client.key"
}
```

---

### `ca-cert`

Accepted but **not applied** in an upstream's `tls`: the file is not read, and
the upstream's certificate is verified against the platform's trusted root
certificates. Add a private CA to the system trust store instead. From 26.11_5
the proxy, `zentinel lint` and `zentinel test --strict` report it. (An
agent's `ca-cert` is applied, and a listener verifies client certificates
against its `ca-file`.)

**Context:** `tls` (upstream)

---

## HTTP Version Directives
<small class="docs-ref">[Upstreams](/configuration/upstreams/)</small>
<small class="source-ref">[`crates/config/src/upstreams.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/upstreams.rs)</small>

### `http-version`

Configures HTTP version settings for upstream connections.

**Context:** `upstream`

```kdl,fragment
http-version {
    min-version 1
    max-version 2
}
```

---

### `min-version`

Minimum HTTP version (1 or 2).

**Context:** `http-version`
**Default:** `1`

```kdl,fragment
http-version {
    min-version 2
}
```

---

### `max-version`

Maximum HTTP version.

**Context:** `http-version`
**Default:** `2`

```kdl,fragment
http-version {
    max-version 2
}
```

---

### `h2-ping-interval`

HTTP/2 ping interval in seconds (0 to disable). The key has no `-secs` suffix.

**Context:** `http-version`
**Default:** `0`

```kdl,fragment
http-version {
    h2-ping-interval 30
}
```

---

### `max-h2-streams`

Maximum HTTP/2 streams per connection.

**Context:** `http-version`
**Default:** `100`

```kdl,fragment
http-version {
    max-h2-streams 200
}
```

---

## Agent Directives
<small class="docs-ref">[Agents](/configuration/agents/)</small>
<small class="source-ref">[`crates/config/src/agents.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/agents.rs)</small>

### `agent`

Defines an external processing agent.

**Context:** `agents`

```kdl
agents {
    agent "auth" {
        type "auth"
        unix-socket "/var/run/zentinel/auth.sock"
        timeout-ms 1000
    }
}
```

Every agent needs exactly one transport: `unix-socket`, `grpc` or `http` (see
[Transport Directives](#transport-directives)). The single-setting examples
below omit it.

---

### `type` (agent)

Agent type. Common: `"waf"`, `"auth"`, `"rate_limit"`, or custom string.

**Context:** `agent`
**Required**

```kdl,fragment
agent "auth" {
    type "auth"
}
```

---

### `timeout-ms`

Maximum time to wait for agent response.

**Context:** `agent`, `filter` (agent)
**Default:** `1000`

On an agent filter it sets the timeout of the filter's `request_headers` call
and can only shorten the agent's value; the shorter applies (from 26.10_6).

```kdl,fragment
agent "auth" {
    timeout-ms 50
}
```

---

### `connect-timeout-ms`

Time allowed for connecting to the agent and completing the handshake
(including the delivery of its `config { }` block), per connection. From
26.10_8.

**Context:** `agent`
**Default:** `5000`

Startup waits at most the longest `connect-timeout-ms` plus 5 seconds for
the agents; one that has not answered by then is not used until it does, and
its filters follow their `failure-mode`.

```kdl,fragment
agent "auth" {
    connect-timeout-ms 2000
}
```

---

### `max-request-body-bytes`

Maximum request body to send to agent.

**Context:** `agent`

```kdl,fragment
agent "waf" {
    max-request-body-bytes 1048576
}
```

---

### `max-response-body-bytes`

Maximum response body to send to agent.

**Context:** `agent`

```kdl,fragment
agent "logger" {
    max-response-body-bytes 4096
}
```

---

### `request-body-mode`

How to handle request body. Options: `"buffer"`, `"stream"`, `"hybrid:<bytes>"`.

**Context:** `agent`
**Default:** `"buffer"`

Applied from 26.10_8; before, every request body was buffered whole. When a
route's body agents disagree, the most conservative mode applies: `buffer`
over `hybrid` (largest threshold) over `stream`. See
[Body Streaming Modes](/configuration/agents/#body-streaming-modes).

```kdl,fragment
agent "waf" {
    request-body-mode "buffer"
}
```

---

### `response-body-mode`

How to handle response body. Options: `"buffer"`, `"stream"`, `"hybrid"`.

**Context:** `agent`
**Default:** `"buffer"`

```kdl,fragment
agent "logger" {
    response-body-mode "stream"
}
```

---

### `chunk-timeout-ms`

Timeout per body chunk when streaming.

**Context:** `agent`
**Default:** `5000`

```kdl,fragment
agent "waf" {
    chunk-timeout-ms 2000
}
```

---

### `max-concurrent-calls`

Maximum concurrent calls to agent.

**Context:** `agent`
**Default:** `100`

```kdl,fragment
agent "auth" {
    max-concurrent-calls 200
}
```

---

### `events`

Request lifecycle events the agent receives.

**Context:** `agent`

Available: `"request_headers"`, `"request_body"`, `"response_headers"`, `"response_body"`, `"log"`, `"websocket_frame"`

```kdl,fragment
agent "logger" {
    events "request_headers" "response_headers"
}
```

---

### `config`

Agent-specific configuration passed as JSON.

**Context:** `agent`

```kdl,fragment
agent "custom" {
    config {
        custom-field "value"
    }
}
```

---

## Transport Directives
<small class="docs-ref">[Agents](/configuration/agents/)</small>
<small class="source-ref">[`crates/config/src/kdl/mod.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/kdl/mod.rs)</small>

An agent's transport is one of three child nodes. Each takes its address as
the first argument or as a property. There is no `transport` block.

### `unix-socket`

Unix domain socket path (argument or `path=`).

**Context:** `agent`

```kdl
agent "auth" {
    unix-socket "/var/run/zentinel/auth.sock"
}
```

---

### `grpc`

gRPC endpoint (argument or `address=`). May contain a `tls` block.

**Context:** `agent`

```kdl
agent "waf" {
    grpc "http://127.0.0.1:50051"
}
```

---

### `http`

Not a transport: the agent protocol has none over HTTP. From 26.12_17 an agent
with `http` is a configuration error; use [`unix-socket`](#unix-socket) or
[`grpc`](#grpc).

**Context:** `agent`

---

## Filter Directives
<small class="docs-ref">[Filters](/configuration/filters/)</small>
<small class="source-ref">[`crates/config/src/filters.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/filters.rs)</small>

### `filter`

Defines a reusable filter.

**Context:** `filters`

```kdl
filters {
    filter "rate-limit" {
        type "rate-limit"
        max-rps 100
    }
}
```

---

### `type` (filter)

Filter type. Options: `"rate-limit"`, `"agent"`, `"headers"`, `"compress"`, `"cors"`, `"timeout"`, `"log"`, `"geo"`, `"redirect"`, `"url-rewrite"`.

**Context:** `filter`
**Required**

```kdl
filter "cors" {
    type "cors"
}
```

---

### `max-rps`

Maximum requests per second (rate-limit filter).

**Context:** `filter` (rate-limit)

```kdl
filter "rate-limit" {
    type "rate-limit"
    max-rps 100
    burst 200
}
```

---

### `on-limit`

Action when rate limit exceeded. Options: `"reject"`, `"delay"`, `"log-only"`.

**Context:** `filter` (rate-limit)
**Default:** `"reject"`

```kdl
filter "rate-limit" {
    type "rate-limit"
    on-limit "delay"
    max-delay-ms 5000
}
```

---

### `status-code`

HTTP status code for rate limit rejection.

**Context:** `filter` (rate-limit)
**Default:** `429`

```kdl
filter "rate-limit" {
    type "rate-limit"
    status-code 503
}
```

---

### `backend`

Rate limit storage backend. Options: `"local"`, `"redis"`, `"memcached"`.
Backend settings are flat keys on the filter (`redis-url`, `redis-prefix`,
`redis-pool-size`, `redis-timeout-ms`, `redis-fallback-local`, and the
`memcached-*` equivalents), not a nested block.

**Context:** `filter` (rate-limit)
**Default:** `"local"`

```kdl
filter "rate-limit" {
    type "rate-limit"
    max-rps 100
    backend "redis"
    redis-url "redis://127.0.0.1:6379"
}
```

---

### `phase`

When filter runs. Options: `"request"`, `"response"`, `"both"`.

**Context:** `filter` (headers)

On an agent filter `phase` is not read and is reported as ignored; the agent's
`events` decide which calls it receives.

```kdl
filter "headers" {
    type "headers"
    phase "response"
}
```

---

### `inspect-body`, `max-body-bytes` (agent filter)

Narrow the request body an agent filter's agent receives on the routes that use
the filter. Applied from 26.10_7; before that both were parsed and not read.

**Context:** `filter` (agent)

```kdl,fragment
filter "waf-api" {
    type "agent"
    agent "waf-agent"
    max-body-bytes 65536    // lowers the agent's max-request-body-bytes
}
filter "waf-headers-only" {
    type "agent"
    agent "waf-agent"
    inspect-body #false     // no request body to this agent on these routes
}
```

`inspect-body #false` withholds the request body; left out or `#true`, the
agent's `events` decide. `max-body-bytes` can only lower the agent's
`max-request-body-bytes`; a larger body is skipped if the agent fails open and
refused with `413` if it fails closed. Neither affects response bodies, and
request bodies reach agents only with a top-level `waf` block. Values that
cannot apply are reported as ignored. See
[Agent Filter](/configuration/filters/#request-bodies-per-route).

---

### `algorithms`

Compression algorithms the filter may produce, in order of preference: the
first one the client accepts is used. Produced: `gzip`, `zstd`. `br` (or
`brotli`) is accepted but skipped with a warning (Pingora's Brotli output
cannot be decoded); `deflate` and unknown names are configuration errors.
Several arguments or one comma-separated string. Applied from 26.10_11.

**Context:** `filter` (compress)
**Default:** `"gzip"`

```kdl
filter "compress" {
    type "compress"
    algorithms "zstd" "gzip"
}
```

---

### `min-size`

Minimum size for compression.

**Context:** `filter` (compress)
**Default:** `1024`

```kdl
filter "compress" {
    type "compress"
    min-size 512
}
```

---

### `content-types`

MIME type prefixes the compress filter compresses. Applied from 26.10_11
(before, a fixed list was used).

**Context:** `filter` (compress)
**Default:** `"text/html" "text/css" "application/json" "application/javascript"`

```kdl
filter "compress" {
    type "compress"
    content-types "text/html" "application/json" "image/svg+xml"
}
```

---

### `level`

Compression level, 1-9; anything else is a configuration error. Applied
from 26.10_11 (before, the level was fixed at 6).

**Context:** `filter` (compress)
**Default:** `6`

```kdl
filter "compress" {
    type "compress"
    level 9
}
```

---

### CORS settings (`allowed-origins`, `allowed-methods`, `allowed-headers`, `allow-credentials`, `max-age-secs`)

Not configurable from KDL as of 26.10_3: a `type "cors"` filter is built with
default settings and the parser reads none of these keys
(`crates/config/src/kdl/filters.rs`). Set CORS headers with a `headers`
filter or the route's `policies { response-headers { ... } }` instead.

---

### `database-path`

GeoIP database path.

**Context:** `filter` (geo)

```kdl
filter "geo" {
    type "geo"
    database-path "/etc/zentinel/GeoLite2-Country.mmdb"
}
```

---

### `database-type`

GeoIP database type. Options: `"maxmind"`, `"ip2location"`.

**Context:** `filter` (geo)
**Default:** `"maxmind"`

```kdl
filter "geo" {
    type "geo"
    database-path "/etc/zentinel/GeoLite2-Country.mmdb"
    database-type "maxmind"
}
```

---

### `action`

Geo filter action. Options: `"block"`, `"allow"`, `"log-only"`.

**Context:** `filter` (geo)

```kdl
filter "geo" {
    type "geo"
    database-path "/etc/zentinel/GeoLite2-Country.mmdb"
    action "block"
    countries "RU,CN"
}
```

---

### `countries`

Country codes for geo filter (ISO 3166-1 alpha-2), as one comma-separated
string.

**Context:** `filter` (geo)

```kdl
filter "geo" {
    type "geo"
    database-path "/etc/zentinel/GeoLite2-Country.mmdb"
    action "allow"
    countries "US,CA,GB"
}
```

---

## WAF Directives
<small class="source-ref">[`crates/config/src/waf.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/waf.rs)</small>

<div class="callout callout-warning">
<strong>Not wired into the runtime</strong>

The top-level `waf` block is parsed but not connected to the proxy as of
26.10_3. Validation rejects every `mode` except `"off"`, and the mode defaults
to `"prevention"`, so a `waf` block without `mode "off"` stops the
configuration from loading. The settings below are listed for reference only;
the examples are fragments. Use a WAF agent attached to routes through
[filters](#filter) to inspect traffic.

</div>

### `engine`

WAF engine. Options: `"modsecurity"`, `"coraza"`, or custom.

**Context:** `waf`
**Required**

```kdl,fragment
waf {
    engine "coraza"
}
```

---

### `mode`

WAF mode. Options: `"off"`, `"detection"`, `"prevention"`.

**Context:** `waf`
**Default:** `"prevention"` — which validation rejects (see below)

```kdl,fragment
waf {
    mode "detection"
}
```

---

### `audit-log`

Enable WAF audit logging.

**Context:** `waf`
**Default:** `#true`

```kdl,fragment
waf {
    audit-log #true
}
```

---

### `ruleset`

WAF ruleset configuration.

**Context:** `waf`

```kdl,fragment
waf {
    ruleset {
        crs-version "3.3.4"
        paranoia-level 1
        anomaly-threshold 5
    }
}
```

---

### `crs-version`

OWASP Core Rule Set version.

**Context:** `ruleset`

```kdl,fragment
ruleset {
    crs-version "3.3.4"
}
```

---

### `paranoia-level`

CRS paranoia level (1-4).

**Context:** `ruleset`
**Default:** `1`

```kdl,fragment
ruleset {
    paranoia-level 2
}
```

---

### `anomaly-threshold`

Anomaly score threshold for blocking.

**Context:** `ruleset`
**Default:** `5`

```kdl,fragment
ruleset {
    anomaly-threshold 10
}
```

---

### `exclusions`

WAF rule exclusions. They belong to the `ruleset` block (an `exclusions`
wrapper or `exclusion` nodes listed directly).

**Context:** `ruleset`

```kdl,fragment
waf {
    ruleset {
        exclusions {
            exclusion {
                rule-ids "920350" "920420"
                scope "global"
            }
        }
    }
}
```

---

### `body-inspection`

WAF body inspection policy.

**Context:** `waf`

```kdl,fragment
waf {
    body-inspection {
        inspect-request-body #true
        max-inspection-bytes 1048576
    }
}
```

---

## Inference Directives
<small class="docs-ref">[Inference](/examples/inference-routing/)</small>
<small class="source-ref">[`crates/config/src/routes.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/routes.rs)</small>

### `inference`

Configures inference/LLM-specific settings for a route, including token-based rate limiting, budget tracking, cost attribution, model routing, and semantic guardrails.

**Context:** `route`

```kdl
route "openai-proxy" {
    matches { path-prefix "/v1/" }
    upstream "openai"
    inference {
        provider "openai"
        rate-limit {
            tokens-per-minute 100000
        }
    }
}
```

---

### `provider`

LLM provider type for token counting and API parsing. Options: `"openai"`, `"anthropic"`, `"generic"`.

**Context:** `inference`
**Default:** `"generic"`

```kdl,fragment
inference {
    provider "openai"
}
```

---

### `rate-limit` (inference)

Token-based rate limiting for inference routes. Settings: `tokens-per-minute`
(required), `requests-per-minute`, `burst-tokens` (default `10000`) and
`estimation-method` (`"chars"` (default), `"words"`, `"tiktoken"`). There is no
`key` setting here.

**Context:** `inference`

```kdl,fragment
inference {
    rate-limit {
        tokens-per-minute 100000
        requests-per-minute 1000
        burst-tokens 20000
    }
}
```

---

### `tokens-per-minute`

Maximum tokens per minute for inference rate limiting.

**Context:** `rate-limit` (inference)

```kdl,fragment
rate-limit {
    tokens-per-minute 50000
}
```

---

### `requests-per-minute`

Maximum requests per minute (in addition to token limits).

**Context:** `rate-limit` (inference)

```kdl,fragment
rate-limit {
    tokens-per-minute 50000
    requests-per-minute 500
}
```

---

### `budget`

Token budget tracking over one period, with alert thresholds. One `budget`
block per route sets one `limit` for one `period`.

**Context:** `inference`

```kdl,fragment
inference {
    provider "openai"
    budget {
        period "monthly"          // hourly, daily (default), monthly, or seconds
        limit 100000000           // tokens per period (required)
        alert-thresholds 0.8 0.9  // default 0.80 0.90 0.95
        enforce #true             // reject when exhausted (default #true)
        rollover #false
    }
}
```

The `hourly-limit`, `daily-limit`, `monthly-limit` and `alert-threshold` keys
listed here before are not read by any parser; use `period` plus `limit`, and
`alert-thresholds`.

---

### `period`

Budget period. Options: `"hourly"`, `"daily"`, `"monthly"`, or a number of seconds.

**Context:** `budget`
**Default:** `"daily"`

---

### `limit`

Tokens allowed per period.

**Context:** `budget`
**Required**

---

### `alert-thresholds`

Fractions of the budget (0.0–1.0) at which alerts are emitted.

**Context:** `budget`
**Default:** `0.80 0.90 0.95`

---

### `cost-attribution`

Per-model pricing for cost tracking and metrics. Prices are per **million**
tokens, in a `pricing` block.

**Context:** `inference`

```kdl,fragment
inference {
    provider "openai"
    cost-attribution {
        enabled #true
        currency "USD"
        default-input-cost 1.0     // per million tokens, for unmatched models
        default-output-cost 2.0
        pricing {
            model "gpt-4*" {
                input-cost-per-million 30.0
                output-cost-per-million 60.0
            }
            model "gpt-3.5*" {
                input-cost-per-million 1.5
                output-cost-per-million 2.0
            }
        }
    }
}
```

---

### `input-cost-per-million`, `output-cost-per-million`

Cost per million input/output tokens for a `model` pattern in
`cost-attribution { pricing { ... } }`. Both are required on each `model`
entry; an optional `currency` overrides the block's currency. (There is no
`input-cost-per-1k` / `output-cost-per-1k`.)

**Context:** `model` (`pricing`)

---

### `model-routing`

Route requests to different upstreams based on model name, with `model`
entries (glob pattern, `upstream=`, optional `provider=`).

**Context:** `inference`

```kdl,fragment
inference {
    provider "openai"
    model-routing {
        model "gpt-4*" upstream="openai-primary"
        model "claude*" upstream="anthropic" provider="anthropic"
        default-upstream "openai-fallback"
    }
}
```

---

### `default-upstream`

Fallback upstream when no model route matches.

**Context:** `model-routing`

```kdl,fragment
model-routing {
    default-upstream "generic-backend"
}
```

---

### `fallback`

Automatic failover to other upstreams. A route-level block (a direct child of
the route, not of `inference`).

**Context:** `route`

```kdl,fragment
fallback {
    max-attempts 2
    triggers {
        on-health-failure #true
        on-budget-exhausted #true
        on-error-codes 429 500 502 503 504
        on-connection-error #true
    }
    fallback-upstream "anthropic" {
        skip-if-unhealthy #true
        model-mapping {
            "gpt-4" "claude-3-opus-20240229"
            "gpt-3.5-turbo" "claude-3-haiku-20240307"
        }
    }
}
```

---

### `model-mapping`

Maps models between providers for cross-provider failover.

**Context:** `fallback-upstream`

```kdl,fragment
fallback-upstream "anthropic" {
    model-mapping {
        "gpt-4" "claude-3-opus-20240229"
    }
}
```

---

### `guardrails`

Semantic guardrails for prompt injection detection and PII scanning.

**Context:** `inference`

```kdl,fragment
inference {
    guardrails {
        prompt-injection {
            enabled #true
            agent "prompt-guard"
            action "block"
        }
        pii-detection {
            enabled #true
            agent "pii-scanner"
            categories "ssn" "credit-card" "email"
        }
    }
}
```

---

### `prompt-injection`

Prompt injection detection configuration for request-phase inspection.

**Context:** `guardrails`

```kdl,fragment
prompt-injection {
    enabled #true
    agent "prompt-guard"
    action "block"
    block-status 400
    block-message "Request blocked: potential prompt injection"
    timeout-ms 500
    failure-mode "open"
}
```

---

### `action` (prompt-injection)

Action when prompt injection is detected. Options: `"block"`, `"log"`, `"warn"`.

**Context:** `prompt-injection`
**Default:** `"log"`

```kdl,fragment
prompt-injection {
    action "warn"
}
```

---

### `block-status`

HTTP status code returned when blocking.

**Context:** `prompt-injection`
**Default:** `400`

```kdl,fragment
prompt-injection {
    action "block"
    block-status 403
}
```

---

### `block-message`

Message returned in response body when blocking.

**Context:** `prompt-injection`

```kdl,fragment
prompt-injection {
    block-message "Your request was blocked for security reasons"
}
```

---

### `pii-detection`

PII detection configuration for response-phase inspection.

**Context:** `guardrails`

```kdl,fragment
pii-detection {
    enabled #true
    agent "pii-scanner"
    action "log"
    categories "ssn" "credit-card" "email" "phone"
    timeout-ms 1000
    failure-mode "open"
}
```

---

### `action` (pii-detection)

Action when PII is detected. Options: `"log"`, `"redact"`, `"block"`.

**Context:** `pii-detection`
**Default:** `"log"`

```kdl,fragment
pii-detection {
    action "redact"
}
```

---

### `categories`

PII categories to detect. Options: `"ssn"`, `"credit-card"`, `"email"`, `"phone"`, `"address"`, `"name"`, `"dob"`, `"passport"`, `"driver-license"`, `"bank-account"`, `"ip-address"`, `"medical-record"`.

**Context:** `pii-detection`

```kdl,fragment
pii-detection {
    categories "ssn" "credit-card" "email"
}
```

---

## Limits Directives
<small class="docs-ref">[Limits](/configuration/limits/)</small>
<small class="source-ref">[`crates/common/src/limits.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/common/src/limits.rs)</small>

A `limits` block reads exactly the six keys below, in a single file and in a
directory configuration alike. The `-bytes` spellings
(`max-header-size-bytes`, `max-body-size-bytes`) and the other keys earlier
versions of this index listed (`max-connections-per-route`,
`max-queued-requests`, `max-requests-per-second-*`, `max-memory-bytes`, ...)
are not read anywhere. From 26.10_5, `zentinel test` and `zentinel lint`
report them as ignored. Before 26.10_6 a separate directory loader read some of
them, but the `zentinel` command could not load a directory.

### `max-header-size`

Maximum total size of the request headers (names and values), in bytes. `1048576` or more disables the check.

**Context:** `limits`
**Default:** `8192`

```kdl
limits {
    max-header-size 16384
}
```

---

### `max-header-count`

Maximum number of request headers. `1048576` or more disables the check.

**Context:** `limits`
**Default:** `100`

```kdl
limits {
    max-header-count 200
}
```

---

### `max-body-size`

Maximum request body size, in bytes. A route's `policies { max-body-size }` can lower it for that route; the smaller of the two applies. A body over it gets `413` (from 26.10_5; `500` before).

**Context:** `limits`
**Default:** `10485760`

```kdl
limits {
    max-body-size 10485760
}
```

---

### `max-connections-per-client`

Maximum open connections from one client address (the TCP peer). A connection
over it is closed before anything is read. Peers in the listener's
`trusted-proxies` are exempt. Enforced from 26.10_6; parsed and not applied
before. `0` means unlimited and is reported as ignored.

**Context:** `limits`, namespace `limits`
**Default:** unlimited

```kdl
limits {
    max-connections-per-client 50
}
```

---

### `max-total-connections`

Maximum open client connections. A connection over it is closed before
anything is read. Enforced from 26.10_6; parsed and not applied before. `0`
means unlimited and is reported as ignored.

**Context:** `limits`, namespace `limits`
**Default:** unlimited

```kdl
limits {
    max-total-connections 10000
}
```

---

### `max-in-flight-requests`

Maximum requests being processed at once. A request over it gets `503` with
`Retry-After: 1`; builtin handlers are never refused. Enforced from 26.10_6;
parsed and not applied before. `0` means unlimited and is reported as ignored.

**Context:** `limits`, namespace `limits`
**Default:** unlimited

```kdl
limits {
    max-in-flight-requests 10000
}
```

---

## Observability Directives
<small class="docs-ref">[Observability](/configuration/observability/)</small>
<small class="source-ref">[`crates/config/src/observability.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/observability.rs)</small>

### `metrics`

Prometheus metrics configuration.

**Context:** `observability`

```kdl
observability {
    metrics {
        enabled #true
        address "0.0.0.0:9090"
        path "/metrics"
    }
}
```

---

### `high-cardinality`

Enable high-cardinality metrics labels.

**Context:** `metrics`
**Default:** `#false`

```kdl,fragment
metrics {
    high-cardinality #true
}
```

---

### `logging`

Logging configuration: the access, error and audit logs. The proxy's own log
goes to stdout/stderr; it takes its level from the `RUST_LOG` environment
variable (`info`, or `debug` with `--verbose`) and is written as text.

**Context:** `observability`

```kdl
observability {
    logging {
        access-log {
            file "/var/log/zentinel/access.log"
            format "json"
        }
    }
}
```

---

### `level` and `format` (logging)

Accepted but **not applied** directly in `logging`: the proxy's own log takes
its level from `RUST_LOG` (`info`, or `debug` with `--verbose`) and is written
as text. From 26.11_5 the proxy, `zentinel lint` and `zentinel test --strict`
report them whatever their value. The `level` of `error-log` and the `format`
of `access-log` are applied.

**Context:** `logging`

---

### `timestamps`

Include timestamps in logs.

**Context:** `logging`
**Default:** `#true`

```kdl,fragment
logging {
    timestamps #true
}
```

---

### `file`

Not a `logging` setting: application logs always go to stdout/stderr (redirect
them with the service manager). `file` is a setting of `access-log`,
`error-log` and `audit-log`, below.

---

### `access-log`

Access log configuration.

**Context:** `logging`

```kdl,fragment
logging {
    access-log {
        enabled #true
        file "/var/log/zentinel/access.log"
        format "json"
    }
}
```

---

### `error-log`

Error log configuration. **Enabled by default** — writes to `/var/log/zentinel/error.log` at `warn` level without explicit configuration.

**Context:** `logging`

```kdl,fragment
logging {
    error-log {
        enabled #true
        file "/var/log/zentinel/error.log"
        level "warn"
    }
}
```

---

### `audit-log`

Audit log configuration.

**Context:** `logging`

```kdl,fragment
logging {
    audit-log {
        enabled #true
        file "/var/log/zentinel/audit.log"
        log-blocked #true
    }
}
```

---

### `tracing`

Distributed tracing configuration.

**Context:** `observability`

```kdl
observability {
    tracing {
        backend "otlp" {
            endpoint "http://localhost:4317"
        }
        sampling-rate 0.01
        service-name "zentinel"
    }
}
```

---

### `sampling-rate`

Tracing sampling rate (0.0 to 1.0).

**Context:** `tracing`
**Default:** `0.01`

```kdl,fragment
tracing {
    sampling-rate 0.1
}
```

---

### `service-name`

Service name for tracing spans.

**Context:** `tracing`
**Default:** `"zentinel"`

```kdl,fragment
tracing {
    service-name "api-gateway"
}
```

---

## See Also

- [Configuration Schema](@/reference/config-schema.md) — Full configuration examples
- [CLI Reference](@/reference/cli.md) — Command-line options
- [Environment Variables](@/reference/env-vars.md) — Environment configuration
