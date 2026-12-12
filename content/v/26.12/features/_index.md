+++
in_search_index = false
title = "Features"
weight = 4
sort_by = "weight"
template = "section.html"
description = "Complete feature list for Zentinel reverse proxy"
+++

Zentinel is a security-first reverse proxy built on [Cloudflare's Pingora](https://github.com/cloudflare/pingora). This page lists what it does, with a link to the source that implements each feature.

<div class="feature-version-notice">

**Version:** Where this list and the linked source disagree, the source is right. Settings that are accepted but not yet applied are listed in [Known Limitations](@/reference/known-limitations.md); earlier release series are in the [Version Archive](@/v/_index.md).

</div>

---

## Core Architecture

### Built on Pingora
<small class="source-ref">[`crates/proxy/src/main.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/main.rs)</small>

- Battle-tested foundation from Cloudflare
- Async Rust with Tokio runtime
- Memory-safe architecture with zero-copy operations
- Work-stealing thread pool for optimal CPU utilization

### Performance Optimizations
<small class="source-ref">[`crates/proxy/src/memory_cache.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/memory_cache.rs)</small>

- **jemalloc allocator** for improved memory allocation
- **Lock-free data structures** (DashMap) for concurrent access
- **Connection pooling** with configurable keepalive (default: 256 connections)
- **Memory-mapped file serving** for large files (>10MB)
- **Route match caching** with atomic operations

---

## Configuration

### Multiple Formats
<small class="docs-ref">[File Format](/configuration/file-format/)</small>
<small class="source-ref">[`crates/config/src/lib.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/lib.rs)</small>

- **KDL** — Human-friendly primary format
- **JSON** — Machine-readable alternative
- **TOML** — Familiar to Rust developers

### Hot Reload
<small class="docs-ref">[Server Config](/configuration/server/)</small>
<small class="source-ref">[`crates/proxy/src/reload/`](https://github.com/zentinelproxy/zentinel/tree/main/crates/proxy/src/reload)</small>

- SIGHUP signal triggers reload
- File watcher for automatic reload
- Atomic configuration swap
- Full validation before applying
- Rollback on error
- Zero request drops during reload

### Validation & Linting
<small class="source-ref">[`crates/proxy/src/main.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/main.rs)</small>

- `zentinel test` — Syntax validation
- `zentinel validate` — Full validation with connectivity checks
- `zentinel lint` — Best practice recommendations
- Schema versioning (current: 1.0)
- Network connectivity checks (optional)
- Certificate validation
- Agent endpoint reachability checks

### Environment Variables

- `ZENTINEL_CONFIG` for configuration path
- Embedded default configuration fallback
- No variable substitution in config files: `${VAR}` is taken literally. From 26.10_5, `zentinel test` and startup reject a `${` in a listener address, an upstream target or the metrics address (before, a listener address passed `test` and then crashed the proxy at startup, [#520](https://github.com/zentinelproxy/zentinel/issues/520)). Generate the file from a template before starting the proxy instead

---

## Routing

### Path Matching
<small class="docs-ref">[Routes](/configuration/routes/)</small>
<small class="source-ref">[`crates/proxy/src/routing.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/routing.rs)</small>

- **Prefix matching** — `/api/` matches `/api/users`
- **Exact matching** — `/health` matches only `/health`
- **Regex matching** — Full regular expression support
- **Path variables** — Extract dynamic segments

### Host Matching

- Exact host matching
- Wildcard subdomains (`*.example.com`)
- Multiple hosts per route

### Advanced Matching

- **Header matching** — Presence and value checks
- **Method filtering** — GET, POST, PUT, DELETE, etc.
- **Query parameter matching**
- **Priority-based evaluation** — Highest priority wins
- **Default route fallback**

### Scope-Aware Routing
<small class="source-ref">[`crates/config/src/scopes.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/scopes.rs)</small>

- Hierarchical routing (global → namespace → service)
- Each route served on the listeners of its nearest scope that has one
- Qualified ID resolution (`ns:name`, `ns:svc:name`)

---

## Load Balancing

### Algorithms
<small class="docs-ref">[Upstreams](/configuration/upstreams/)</small>
<small class="source-ref">[`crates/proxy/src/upstream/`](https://github.com/zentinelproxy/zentinel/tree/main/crates/proxy/src/upstream)</small>

- **Round Robin** — Default, simple rotation
- **Power of Two Choices (P2C)** — Random selection with load comparison
- **Consistent Hash** — Session persistence via request attributes
- **Least Tokens Queued** — Optimized for inference/LLM workloads
- **Adaptive** — Based on response times
- **Weighted** — Per-target weight configuration

### Health Checking
<small class="source-ref">[`crates/proxy/src/health.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/health.rs)</small>

- **Active checks** — HTTP, TCP, gRPC probes
- **Passive checks** — Circuit breaker based
- Configurable check intervals
- Consecutive success/failure thresholds
- Response time averaging
- Automatic target ejection: failing targets leave rotation, and an upstream with none left answers `503` (from 26.10_5)
- Health checks follow configuration reloads (from 26.10_5)

### Connection Management

- Configurable pool size per upstream
- Keep-alive connection reuse
- HTTP/2 stream multiplexing (default: 100 streams)
- H2 ping intervals for connection health

### Timeouts

- Connection timeout
- Read/write timeouts
- Request header timeout
- Request body timeout
- Per-upstream configuration

---

## Service Discovery

### Backend Sources
<small class="docs-ref">[Upstreams](/configuration/upstreams/)</small>
<small class="source-ref">[`crates/proxy/src/discovery.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/discovery.rs)</small>

- **Static** — Fixed list of backends (default)
- **DNS** — A/AAAA record resolution with refresh
- **DNS SRV** — Service records with port discovery
- **Consul** — HashiCorp Consul catalog integration
- **Kubernetes** — Native endpoints discovery
- **File-based** — Watch configuration files for changes

---

## Service Types

### Web Applications

- HTML error pages
- Session handling support
- SPA routing with fallback

### REST APIs

- JSON error responses
- JSON Schema validation
- OpenAPI specification support
- Request/response validation

### Static Files

- Direct file serving without upstream
- Automatic MIME type detection
- Configurable caching headers

### Inference / LLM
<small class="docs-ref">[Inference](/examples/inference-routing/)</small>
<small class="source-ref">[`crates/proxy/src/inference/`](https://github.com/zentinelproxy/zentinel/tree/main/crates/proxy/src/inference)</small>

- **Token-based rate limiting** — Limit by tokens per minute, not just requests
- **Multi-provider support** — OpenAI, Anthropic, and generic API adapters
- **Token counting** — Tiktoken for accurate estimation, streaming SSE support
- **Model-based routing** — Route to different upstreams based on model name
- **Fallback routing** — Automatic failover with cross-provider model mapping
- **Token budget tracking** — Cumulative usage limits with alerts (hourly/daily/monthly)
- **Cost attribution** — Per-model pricing and spending metrics
- **Semantic guardrails** — Prompt injection detection and PII scanning via agents
- **Inference load balancing** — Least-tokens-queued algorithm for optimal distribution
- **Inference health checks** — Verify model availability on backends

### Built-in Handlers
<small class="source-ref">[`crates/proxy/src/builtin_handlers.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/builtin_handlers.rs)</small>

- `/status` — Service status
- `/health` — Health check endpoint
- `/metrics` — Prometheus metrics
- `/upstreams` — Upstream health status
- `/cache-purge` — Cache management

---

## Static File Serving

### Core Features
<small class="source-ref">[`crates/proxy/src/static_files/mod.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/static_files/mod.rs)</small>

- High-performance file serving
- Memory-mapped serving for large files (>10MB threshold)
- In-memory caching for small files (<1MB)
- Directory listing (configurable)
- Index file support
- Configurable root directory

### Range Requests

- HTTP 206 Partial Content support
- Resumable downloads
- Video seeking support

### Compression

- On-the-fly gzip and zstd compression (Brotli is not produced)
- Content negotiation (Accept-Encoding)
- Pre-computed compression variants in cache

### SPA Support

- Fallback routing for client-side routing
- Configurable fallback path

---

## Caching

### HTTP Response Cache
<small class="docs-ref">[Cache](/configuration/cache/)</small>
<small class="source-ref">[`crates/proxy/src/cache.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/cache.rs)</small>

- Pingora-based cache infrastructure
- Per-route cache configuration
- Cache-Control header parsing
- TTL calculation from upstream headers
- In-memory storage (default)
- LRU eviction strategy
- Configurable size (default: 100MB)
- Thundering herd prevention (cache locks)

### Memory Cache
<small class="source-ref">[`crates/proxy/src/memory_cache.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/memory_cache.rs)</small>

- S3-FIFO + TinyLFU eviction algorithm
- Route matching result caching
- Configuration fragment caching
- Compiled regex pattern caching
- Configurable max items (default: 10,000)
- Hit/miss rate tracking

---

## Protocol Support

### HTTP Versions

- **HTTP/1.1** — Full support
- **HTTP/2** — Over TLS, configurable max streams
- **HTTP/3 / QUIC** — Not implemented. A listener configured with `protocol "h3"` is rejected at validation.

### WebSocket
<small class="source-ref">[`crates/proxy/src/websocket/`](https://github.com/zentinelproxy/zentinel/tree/main/crates/proxy/src/websocket)</small>

- RFC 6455 compliant
- HTTP 101 Upgrade handling
- Frame parsing and encoding
- Frame masking/unmasking
- Configurable max frame size
- **Frame inspection** — Individual frames sent to agents for security analysis
- Per-route WebSocket enablement

---

## Security

### TLS / SSL
<small class="docs-ref">[Listeners](/configuration/listeners/)</small>
<small class="source-ref">[`crates/proxy/src/tls.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/tls.rs)</small>

- SNI-based certificate selection
- Multiple certificates per listener
- Wildcard certificate support (`*.api.example.com`)
- Default certificate fallback
- Certificate hot-reload on configuration reload
- OCSP stapling
- Modern cipher suites

### Mutual TLS (mTLS)

- Client certificate verification
- Custom CA certificate loading
- Per-listener client auth configuration

### Rate Limiting
<small class="docs-ref">[Limits](/configuration/limits/)</small>
<small class="source-ref">[`crates/proxy/src/rate_limit.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/rate_limit.rs)</small>

- **Local rate limiting** — Per-instance, lock-free
- **Distributed rate limiting** — Redis or memcached backend, shared across instances (from 26.10_6; compile-time feature, not in the release binaries)
- Token bucket algorithm on every backend
- Configurable burst size (from 26.10_5)
- Multiple key types: client IP, path, route, header value, MCP tool
- Actions: Reject, Delay, Log only
- Per-route filters, a default for routes without one, and a server-wide limit
- Client IP from `X-Forwarded-For` behind listed `trusted-proxies` (from 26.10_5)

### GeoIP Filtering
<small class="source-ref">[`crates/proxy/src/geo_filter.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/geo_filter.rs)</small>

- MaxMind GeoLite2/GeoIP2 support (.mmdb)
- IP2Location support (.bin)
- Blocklist and allowlist modes
- Log-only mode for monitoring
- IP→Country caching with TTL
- Fail-open/fail-closed configuration
- X-GeoIP-Country header injection
- Database auto-reload on file change

### Decompression Protection
<small class="source-ref">[`crates/proxy/src/decompression.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/decompression.rs)</small>

- Zip bomb prevention via ratio limiting
- Supported: gzip, deflate, brotli
- Configurable max compression ratio (default: 100x)
- Configurable max output size (default: 10MB)
- Incremental checking during decompression

### Request Validation
<small class="source-ref">[`crates/proxy/src/validation.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/validation.rs)</small>

- JSON Schema validation for API routes
- OpenAPI specification support
- Request and response validation
- Schema compilation and caching

---

## Circuit Breakers

### Per-Upstream Breakers
<small class="source-ref">[`crates/common/src/circuit_breaker.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/common/src/circuit_breaker.rs)</small>

- Configurable failure threshold
- Configurable success threshold
- Timeout before half-open state
- Half-open max requests
- State tracking: Closed → Open → Half-Open → Closed

### Scope-Aware Breakers
<small class="source-ref">[`crates/proxy/src/scoped_circuit_breaker.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/scoped_circuit_breaker.rs)</small>

- Per-namespace circuit breakers
- Per-service circuit breakers
- Independent failure tracking
- Metrics per breaker

---

## Observability

### Access Logging
<small class="docs-ref">[Observability](/configuration/observability/)</small>
<small class="source-ref">[`crates/proxy/src/logging.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/logging.rs)</small>

- **JSON format** — Structured, machine-readable
- **Combined Log Format** — Apache-compatible
- Trace ID correlation
- Fields: timestamp, method, path, status, latency, client IP, user-agent, upstream, instance ID

### Metrics
<small class="source-ref">[`crates/config/src/observability.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/observability.rs)</small>

- Prometheus-compatible endpoint
- Configurable address and path
- Per-route latency histograms
- Status code distributions
- Upstream health metrics
- Retry metrics
- Agent latency metrics
- Circuit breaker state metrics
- Cache hit/miss rates
- Optional high-cardinality metrics

### Distributed Tracing
<small class="source-ref">[`crates/proxy/src/otel.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/otel.rs)</small>

- **OpenTelemetry (OTLP)** integration
- W3C Trace Context propagation (traceparent/tracestate)
- Export to Jaeger, Tempo, or any OTLP backend
- Configurable sampling rates (default: 10%)
- Request lifecycle spans
- Semantic conventions compliance

### Request Correlation

- Trace ID generation (TinyFlake or UUID)
- Request ID propagation
- X-Request-Id header injection
- Cross-service correlation

---

## Traffic Management

### Traffic Mirroring / Shadowing
<small class="source-ref">[`crates/proxy/src/shadow.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/shadow.rs)</small>

- Fire-and-forget request duplication
- Sampling-based mirroring (0-100%)
- Header-based selective mirroring
- Optional request body buffering
- Async execution (non-blocking to primary)
- Per-route shadow configuration
- Comprehensive shadow traffic metrics

### Retry Policies

- Configurable max retries
- Backoff strategies
- Idempotency key support
- Per-route retry configuration

### Header Manipulation
<small class="source-ref">[`crates/config/src/filters.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/filters.rs)</small>

- Request header add/modify/remove
- Response header add/modify/remove
- Custom header injection (X-Request-Id, X-Trace-Id)
- Header-based routing conditions

---

## External Agents

### Agent Protocol
<small class="docs-ref">[Agents](/configuration/agents/)</small>
<small class="source-ref">[`crates/agent-protocol/src/`](https://github.com/zentinelproxy/zentinel/tree/main/crates/agent-protocol/src)</small>

- SPOE-inspired external agent system
- **Unix Domain Sockets** — Default transport
- **gRPC** — Alternative transport
- Protocol Buffers with auto-generated bindings

### Agent Events

- `on_request_headers` — Request phase inspection
- `on_request_body_chunk` — Streaming request bodies
- `on_response_headers` — Response phase inspection
- `on_response_body_chunk` — Streaming response bodies
- `on_log` — Final audit logging
- WebSocket frame inspection events

### Agent Decisions

- **ALLOW** — Pass request through
- **BLOCK** — Return custom status code
- **REDIRECT** — Send redirect response
- **CHALLENGE** — Authentication challenge

### Agent Mutations

- Add/modify/remove request headers
- Add/modify/remove response headers
- Set routing metadata
- Audit tags and metadata

### Per-Agent Configuration
<small class="source-ref">[`crates/proxy/src/agents/`](https://github.com/zentinelproxy/zentinel/tree/main/crates/proxy/src/agents)</small>

- Individual circuit breakers
- Concurrency limits (queue isolation)
- Configurable timeouts
- Failure mode: fail-open or fail-closed
- Body streaming modes: Buffer, Stream, Hybrid
- Max body size limits

### Reference Agents

- **Echo agent** — Request debugging
- **Denylist agent** — IP blocking

---

## Multi-Tenancy

### Namespace Support
<small class="docs-ref">[Namespaces](/configuration/namespaces/)</small>
<small class="source-ref">[`crates/config/src/namespace.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/namespace.rs)</small>

- Hierarchical organization (global → namespace → service)
- Resource scoping and visibility
- Per-namespace rate-limit filters
- Per-namespace circuit breakers
- Per-namespace policies
- Resource export for inter-namespace access

---

## Error Handling

### Error Responses
<small class="docs-ref">[Error Pages](/configuration/routes/#error-pages)</small>
<small class="source-ref">[`crates/proxy/src/errors/mod.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/proxy/src/errors/mod.rs)</small>

- Errors the proxy generates (unreachable upstream, timeout, no route, body too large) are JSON: `{"error":"503 Service Unavailable","trace_id":"..."}`, with the trace ID also in `X-Correlation-Id`
- Request schema validation failures return a JSON body with `status`, `title`, `message`, `request_id`, `timestamp` and `details`
- Upstream `4xx`/`5xx` responses are passed through unchanged (from 26.10_5; before, `Content-Type` was replaced)
- Per-route `error-pages` for chosen statuses, generated or from a template, replacing both upstream and proxy errors (from 26.10_6)

---

## Resource Limits

### Global Limits
<small class="docs-ref">[Limits](/configuration/limits/)</small>
<small class="source-ref">[`crates/common/src/limits.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/common/src/limits.rs)</small>

- Max header size
- Max header count
- Max request body size (`413` when exceeded, from 26.10_5)
- No client connection limit

### Per-Route Limits

- Body size limits
- Timeout overrides
- Rate limit policies

---

## Operational Features

### Graceful Shutdown

- Connection draining on SIGTERM/SIGINT
- Configurable timeout (default: 30s)
- Request completion before shutdown
- Agent queue draining

### CLI Commands

- `zentinel run` — Start the proxy
- `zentinel test` — Validate configuration syntax
- `zentinel validate` — Full validation with checks
- `zentinel lint` — Best practice recommendations

### Feature Flags (Compile-time)

- `distributed-rate-limit` — Redis and memcached rate limiting (both backends)
- `distributed-rate-limit-redis`, `distributed-rate-limit-memcached` — one backend each
- `kubernetes` — Kubernetes service discovery
- `validation` — Extended configuration validation

---

## Filters & Pipelines

### Filter System
<small class="docs-ref">[Filters](/configuration/filters/)</small>
<small class="source-ref">[`crates/config/src/filters.rs`](https://github.com/zentinelproxy/zentinel/blob/main/crates/config/src/filters.rs)</small>

- Named filter instances (reusable)
- Execution phases: Request, Response, Both
- Chain execution order
- Per-filter failure modes

### Built-in Filters

- Rate limit filters
- Header manipulation filters
- Agent filters
- Compression filters

---

<div class="feature-footer">

## Feature Requests

Have a feature idea? We'd love to hear it!

- [Start a Discussion](https://github.com/zentinelproxy/zentinel/discussions)
- [Open an Issue](https://github.com/zentinelproxy/zentinel/issues)

</div>
