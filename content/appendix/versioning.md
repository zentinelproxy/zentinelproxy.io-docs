+++
title = "Versioning"
weight = 2
updated = 2026-12-21
+++

How Zentinel versions work, mapping between release and crate versions, and changelogs.

## Dual Versioning Scheme

Zentinel uses two versioning systems for different audiences:

| System | Format | Example | Audience | Used For |
|--------|--------|---------|----------|----------|
| **Release Version** | CalVer (`YY.MM_PATCH`) | `26.01_0` | Operators, enterprise, docs | Downloads, release tags, issues and support requests |
| **Crate Version** | SemVer (`MAJOR.MINOR.PATCH`) | `0.3.0` | Library consumers | Cargo.toml, crates.io, dependency management |

**CalVer is the primary version.** When you deploy Zentinel, report issues, reference documentation, or verify supply chain artifacts, use the CalVer release version. SemVer exists solely for Rust's package ecosystem.

### Release Version (CalVer)

All public-facing releases use [Calendar Versioning](https://calver.org/) in `YY.MM_PATCH` format:

```
YY.MM_PATCH

26.01_0  - January 2026, first release
26.01_1  - January 2026, first patch
26.02_0  - February 2026, first release
```

- **`YY.MM`** identifies the release series (e.g., `26.01` = January 2026)
- **`_PATCH`** increments for bug fixes and security patches within a series

This provides:
- **Age at a glance** — `25.06_3` tells you the release is from June 2025
- **Upgrade urgency** — if you're running `25.06_3` and the current release is `26.01_0`, you're 7 months behind

### Crate Version (SemVer)

Rust crates published to crates.io use [Semantic Versioning](https://semver.org/). This is an implementation detail for library consumers using Zentinel crates as dependencies. Operators do not need to track SemVer.

```
MAJOR.MINOR.PATCH

0.1.0  - Initial development
0.2.0  - New features (pre-1.0, may have breaking changes)
1.0.0  - First stable release
1.1.0  - New features, backwards compatible
1.1.1  - Bug fixes only
2.0.0  - Breaking changes
```

### Which Version Do I Use?

| Context | Use |
|---------|-----|
| Downloading binaries | CalVer (`26.01_0`) |
| Docker image tags | CalVer (`ghcr.io/zentinelproxy/zentinel:26.01_0`) |
| Filing issues / support tickets | CalVer |
| Verifying supply chain signatures | CalVer (matches release tag) |
| Cargo.toml dependencies | SemVer (`zentinel = "0.3"`) |
| crates.io | SemVer |

## Version Mapping

This table maps CalVer release versions to the crate version actually **published to crates.io** — the version to depend on. It is not the version in `Cargo.toml` at the tagged commit; the release pipeline publishes that value plus one. Rows from 26.04_1 onward were reconciled against crates.io on 2026-08-24; rows before 26.04_1 are unverified.

| Release (CalVer) | Crate Version (SemVer) | Protocol | Release Date | Status |
|---------|---------------|----------|--------------|--------|
| **26.12_22** | `0.6.89` | `2` | 2026-12-21 | Current — **The bundle pins Auth 0.3.4**, which refuses SAML responses crafted to be slow to parse, before parsing them; update if you use SAML login |
| **26.12_21** | `0.6.88` | `2` | 2026-12-21 | Previous — **The bundle pins AI Gateway 0.4.0**, which refuses bodies it cannot read and model names that only partly match `allowed-models` (**read the upgrade notes**), and WAF, SOAP, Transform, Audit Logger, WebSocket Inspector 0.5.2 and Auth 0.3.3: the agents release what they hold for requests that end early |
| **26.12_20** | `0.6.87` | `2` | 2026-12-20 | Previous — **`zentinel bundle install mcp-server`** installs zentinel-mcp-server, which serves HTTP APIs and databases as MCP tools; `zentinel bundle update` says to upgrade Zentinel to get newer agents, instead of suggesting a reinstall of the same versions |
| **26.12_19** | `0.6.86` | `2` | 2026-12-19 | Previous — **The `mcp` health check no longer takes conforming MCP servers out of rotation**: it sends a request that is valid for revision 2026-07-28, and the full handshake to servers of earlier revisions, so their routes no longer answer 503 |
| **26.12_18** | `0.6.85` | `2` | 2026-12-18 | Previous — **WebSocket sessions no longer open the circuit breaker of a healthy upstream**: a granted upgrade counts as a success, so ordinary reconnects no longer get every request to the upstream refused with 503; a half-open breaker lets the next trial in as soon as one succeeds |
| **26.12_17** | `0.6.84` | `2` | 2026-12-16 | Previous — **PROXY protocol on listeners** (`proxy-protocol`, v1 and v2): the client behind a TCP load balancer is the connection's client; **upstream hostnames resolved through nameservers of your choice** (`system { resolvers }`); HTTP/2 cookies reach HTTP/1.1 upstreams as one header; a configuration with an agent served over `http`, or a guardrail agent served over `grpc`, no longer loads (**read the upgrade notes**) |
| **26.12_16** | `0.6.83` | `2` | 2026-12-11 | Previous — **Bundle pins agent security fixes:** SPIFFE 0.5.0 authenticates from the certificate the listener verified, never a header; Auth 0.3.2 binds SAML logins to the browser that started them; ZentinelSec 0.11.0 is built on zentinel-modsec 0.19.0 (`@within` as in ModSecurity v3) |
| **26.12_15** | `0.6.82` | `2` | 2026-12-10 | Previous — **Agents are told which client certificate a `client-auth` listener verified** (`RequestMetadata::client_cert_chain`), so an identity agent no longer has to trust a client-set header. See the upgrade notes |
| **26.12_14** | `0.6.81` | `2` | 2026-12-10 | Previous — **The response cache honours `s-maxage`** and reads every `Cache-Control` line; an agent message over the Unix socket limit fails only its own call; a `grpc` agent subscribed to `websocket-frame` is refused at load. See the upgrade notes |
| **26.12_13** | `0.6.80` | `2` | 2026-12-10 | Previous — **Reloads drop the purges of removed namespaces and services**; a namespace or service a reload adds starts with nothing cached from before. The bundle pins ZentinelSec 0.10.0 (JSON bodies that fail to parse are still inspected). See the upgrade notes |
| **26.12_12** | `0.6.79` | `2` | 2026-12-09 | Previous — **Wildcard purges are matched without a regex**: no per-thread search cache (up to about 110 MiB per scope and thread before), about a fifth of the memory for the globs; globs with many wildcards are recorded instead of refused |
| **26.12_11** | `0.6.78` | `2` | 2026-12-09 | Previous — **Cache purges are scoped by namespace and host**: a purge covers only the namespace (or service) of its route and the host of its request; `purge-scope "all"` and `X-Purge-All-Hosts: true` widen it; per-scope purge limits. See the upgrade notes |
| **26.12_10** | `0.6.77` | `2` | 2026-12-08 | Previous — **Eleven metrics that were registered but never recorded are recorded** (agent timeouts and latency, body sizes, TLS handshakes, open connections, process memory and CPU), the connection pool metrics removed; the response cache remembers responses it refused for their size |
| **26.12_9** | `0.6.76` | `2` | 2026-12-08 | Previous — **Gateway API: HTTPS listeners serve the Gateways' certificates** (by SNI) and headless Services work as backends; the conformance suite passes; a reload applies a listener's new certificates; `serde_json` and `wasmtime` updated for RUSTSEC advisories |
| **26.12_8** | `0.6.75` | `2` | 2026-12-07 | Previous — Bundle pins **ZentinelSec 0.9.0** (zentinel-modsec 0.17.0): ModSecurity's unicode map loaded by default, `SecRuleUpdateActionById` takes effect, `@rx` matches per line (**read the upgrade notes**: an unloadable `SecUnicodeMapFile` now fails the load) |
| **26.12_7** | `0.6.74` | `2` | 2026-12-07 | Previous — **Exact-match response cache on inference routes**, off by default; cache `max-size-bytes` applied, purges last the process's life; redirects keep scheme, host and port; bundle pins ZentinelSec 0.8.0 (**read the upgrade notes**: responses over 10 MiB are no longer cached by default, and redirect ports and the purge route changed) |
| **26.12_6** | `0.6.73` | `2` | 2026-12-05 | Previous — **Virtual keys on inference routes**: Zentinel-issued keys mapped to a tenant, a provider credential, a model allowlist and its own limits; bundle pins ZentinelSec 0.7.0 (**read its upgrade notes**: body directives in rule files now take effect) |
| **26.12_5** | `0.6.72` | `2` | 2026-12-04 | Previous — Frames an agent allowed before its WebSocket close are forwarded; an agent's close is sent in a frame clients accept; bundle pins ZentinelSec 0.6.4 |
| **26.12_4** | `0.6.71` | `2` | 2026-12-03 | Previous — **Security fix: requests with `Upgrade: websocket` on WebSocket routes no longer skip body inspection** |
| **26.12_3** | `0.6.70` | `2` | 2026-12-03 | Previous — **The bundle pins agents built on protocol 0.6.69**, with ModSecurity 0.4.5 and ZentinelSec 0.6.3 faster under load; routes with response body agents accept WebSocket upgrades |
| **26.12_2** | `0.6.69` | `2` | 2026-12-02 | Previous — **Agents handle the calls on one connection concurrently** (rebuild agents against this protocol crate to get it); `connections` on agent blocks; agent WebSocket closes reach the client cleanly; config checks in deploy tooling use `zentinel test` |
| **26.12_1** | `0.6.68` | `2` | 2026-12-01 | Previous — **An `api-schema` that cannot be built stops startup; request header and HTTP/2 idle timeouts on by default; body agents' drops and replacements apply in buffered modes** (read the upgrade notes); paused or unhealthy agents are taken out of selection; 503 when every target's breaker is open; route cache and inference limits apply on reload; agent pool idle cleanup; bundle pins ZentinelSec 0.6.2 and Content Scanner 0.6.1 |
| **26.11_13** | `0.6.67` | `2` | 2026-11-30 | Previous — last of the 26.11 series; **MCP authorization: routes as OAuth protected resources, per-caller tool grants, static and client-credentials upstream credentials, caller-bound sessions; fallback on failed attempts and on upstreams with no target to select** (read the upgrade notes); per-call MCP audit trail; MCP transport rules and per-upstream protocol revisions on multiplexed routes; response bodies streamed to agents; idle metric families recorded; budget rollover carries tokens over |
| **26.11_12** | `0.6.66` | `2` | 2026-11-28 | Previous — **Security fix: route agents run for `initialize` and listings on multiplexing MCP routes; circuit breakers and load-balancer state now work for hostname targets** (read the upgrade notes); inference limits and budgets keyed by a header; fallback model mapping and least-tokens balancing take effect; A2A per-method limits, metrics, agent-card handling and health check |
| **26.11_11** | `0.6.65` | `2` | 2026-11-27 | Previous — **Security fix: tool calls on multiplexing MCP routes go through body agents and per-tool rate limits; inference token limits, budgets and cost count real usage; PII `block` works** (read the upgrade notes); MCP routes accept earlier protocol revisions by default; model routing reads the body's `model` |
| **26.11_10** | `0.6.64` | `2` | 2026-11-26 | Previous — **Security fixes in two bundled agents: Content Scanner 0.6.0 scans uploads without a `Content-Type`, MQTT Gateway 0.6.0 checks every packet in a WebSocket frame** (read the upgrade notes); `chunk-timeout-ms` applies and new `body-agent-time-ms` bounds agent time per streamed body; streamed-body metrics; a replacement chunk of another length is refused when the length was declared |
| **26.11_9** | `0.6.63` | `2` | 2026-11-26 | Previous — **Security fixes in two bundled agents: WAF 0.5.0 matches encoded headers and bodies, GraphQL Security 0.6.0 analyzes named fragments** (read the upgrade notes); a streaming request chunk replacement reaches the upstream as its bytes |
| **26.11_8** | `0.6.62` | `2` | 2026-11-25 | Previous — **Requests over the header limits get 431, not 500** (read the upgrade notes); **`bundle install --skip-verify` refuses an archive whose readable checksum does not match**; the ZentinelSec agent is pinned at 0.6.0; geo databases are read off the async workers; the Gateway API controller asks GRPCRoute backends for the whole server's health |
| **26.11_7** | `0.6.61` | `2` | 2026-11-23 | Previous — **A busy agent can hold a request for at most its `timeout-ms`**; **a geo database cut short or failing its trial lookups stops startup** (read the upgrade notes); replaced geo databases are re-read every time |
| **26.11_6** | `0.6.60` | `2` | 2026-11-23 | Previous — Geo filter lookup cache and inference rate limit buckets are bounded; stale `cargo audit` ignores removed |
| **26.11_5** | `0.6.59` | `2` | 2026-11-23 | Previous — **Wrong-typed values, `tls` on an `http` listener, unknown TLS versions, out-of-range integers and unresolvable upstream/agent references are configuration errors** (**read the upgrade notes**); **a TLS listener or geo database that cannot be loaded stops startup**; **non-idempotent requests are not retried after an upstream error, and `max-attempts` bounds every retry**; **compressed request bodies are decoded for agents by default**; **filters on builtin routes apply**; **the inference prompt check runs**; geo filters read every country and follow reloads; ACME issues for `h2` listeners; **an undecodable WebSocket frame on an inspected route closes the connection**; the response cache key includes route and host (the cache starts cold); the access log records the query string and HTTP version; a certificate whose key does not match is refused; the Helm charts pull a published image, their config parses and the probes reach a health listener; systemd restarts back off to 120 s |
| **26.11_4** | `0.6.58` | `2` | 2026-11-22 | Previous — **Security: request bodies whose `Content-Type` has a byte outside visible ASCII are inspected** (they bypassed body agents with the default `waf` allowlist); **duplicate config nodes, wrong-typed values and repeated ids are errors** (**read the upgrade notes**); metrics and health only on the admin listener; bodies over `max-inspection-bytes` hit the filter's failure-mode; IPv6 clients grouped by /64; caching honours `Authorization`, `Set-Cookie` and `Vary`; forwarding headers from untrusted peers stripped; `query-param` route matches work; agents get a proxy-generated correlation id |
| **26.11_3** | `0.6.57` | `2` | 2026-11-14 | Previous — **Agent gRPC TLS options are applied** (`ca-cert`, `client-cert`/`client-key`; TLS options on a non-`https://` agent and `tls-insecure` are now configuration errors, **read the upgrade notes**); agents receive `RequestComplete` at the end of every request; **Hetzner DNS-01 works again** on the Hetzner Cloud API (**needs a new token**); WAF body-inspection content types matched case-insensitively; release binaries no longer report `-dirty`; Gateway API controller on kube 5 / gateway-api 0.23 |
| **26.11_2** | `0.6.56` | `2` | 2026-11-12 | Previous — Pingora fork rebased on upstream Pingora 0.9.1; no behaviour or configuration change |
| **26.11_1** | `0.6.55` | `2` | 2026-11-07 | Previous — security and dependency maintenance (`rustls-webpki` distrusted-intermediate fix); minimum Rust 1.99 |
| **26.10_11** | `0.6.54` | `2` | 2026-10-31 | Previous — last of the 26.10 series; OCSP stapling works; `compress` filter fixed (gzip/zstd, `algorithms` applied); WebSocket frames reach the route's agents, agent-level `failure-mode` deprecated; `request-body-mode "inspect-first"`; h2c; read the upgrade notes |
| **26.10_10** | `0.6.53` | `2` | 2026-10-30 | Previous — shutdown timeouts above 300 s get their full drain; systemd unit `TimeoutStopSec=40`; `bundle install` writes an `agents.kdl` that `--strict` accepts; read the upgrade notes |
| **26.10_9** | `0.6.52` | `2` | 2026-10-28 | Previous — reload loads changed agents; SIGTERM/SIGINT drain; SIGUSR1 reopens logs; tokio 1.54 fix for `cargo install`; read the upgrade notes |
| **26.10_8** | `0.6.51` | `2` | 2026-10-22 | Previous — agents get their `config { }` block and are acted on in every phase; every bundled agent rebuilt and smoke-tested; read the upgrade notes |
| **26.10_7** | `0.6.50` | `2` | 2026-10-20 | Previous — namespaces and services served end to end; error pages for refusals; host-name fallback; read the upgrade notes |
| **26.10_6** | `0.6.49` | `2` | 2026-10-20 | Previous — connection and in-flight limits enforced; error pages; directory configs; read the upgrade notes |
| **26.10_5** | `0.6.48` | `2` | 2026-10-19 | Previous — health checks steer routing; per-client rate limits; forwarded headers with `trusted-proxies` (read the upgrade notes) |
| **26.10_4** | `0.6.47` | `2` | 2026-10-19 | Previous — agents reconnect after a restart; API schema validation fixed |
| **26.10_3** | `0.6.46` | `2` | 2026-10-18 | Previous — security and dependency maintenance; minimum Rust 1.96 |
| **26.10_2** | `0.6.45` | `2` | 2026-10-11 | Previous — ACME Renewal Information (RFC 9773) |
| **26.10_1** | `0.6.44` | `2` | 2026-10-10 | Previous |
| **26.09_6** | `0.6.43` | `2` | 2026-09-15 | Previous — Pingora 0.9.0; last of the 26.09 series |
| **26.09_1** | `0.6.38` | `2` | 2026-09-01 | Previous |
| **26.08_14** | `0.6.37` | `2` | 2026-08-29 | Previous — last of the 26.08 series |
| **26.08_5** | `0.6.28` | `2` | 2026-08-24 | Previous |
| **26.08_4** | `0.6.27` | `2` | 2026-08-23 | Previous |
| **26.08_2** | `0.6.25` | `2` | 2026-08-22 | Previous — breaking TLS config schema |
| **26.08_1** | `0.6.24` | `2` | 2026-08-08 | Previous |
| **26.07_4** | `0.6.23` | `2` | 2026-07-30 | Previous |
| **26.06_3** | `0.6.18` | `2` | 2026-06-23 | Previous |
| **26.05_4** | `0.6.15` | `2` | 2026-05-12 | Previous |
| **26.04_1** | `0.6.4` | `0.2.0` | 2026-04-09 | Previous |
| **26.03_1** | `0.5.12` | `0.2.0` | 2026-03-01 | Previous |
| **26.02_5** | `0.5.11` | `0.2.0` | 2026-02-27 | Previous |
| **26.02_4** | `0.4.10` | `0.2.0` | 2026-02-04 | Previous |
| **26.01_0** | `0.2.0` | `0.2.0` | 2026-01-01 | Previous |
| **25.12_0** | `0.1.0` | `0.1.0` | 2025-12-15 | Archive |
| — | `0.1.0` | `0.1.0` | 2025-11-01 | Internal |

### Finding Your Version

**From the binary:**

```bash
zentinel --version
# zentinel 0.6.89 (release 26.12_22, commit 256f16e)
```

The binary prints the crate SemVer, then the CalVer release and the commit.
Up to and including 26.10_3, release binaries were built from the tagged tree
and printed the SemVer one patch below the crate published for that release
(26.10_3 prints `0.6.45`; crates.io has `0.6.46`). Since 26.10_4,
the build applies the published version first
([zentinel#513](https://github.com/zentinelproxy/zentinel/pull/513)), so the
binary and crates.io agree. Applying it changes the tree, which is why release
binaries show `-dirty` after the commit.

**From Docker:**

```bash
docker inspect ghcr.io/zentinelproxy/zentinel:26.10_3 --format '{{ index .Config.Labels "org.opencontainers.image.version" }}'
# 26.10_3
```

**From the documentation URL:**

- `/` — Current release (26.12)
- `/v/26.11/` — Previous month
- `/v/25.12/` — Oldest archive

---

## Changelogs

For the full changelog with all patch releases, see [Changelog](../changelog/).

### Release 26.09

**Crate version:** `0.6.38` -- `0.6.43`
**Release date:** September 2026

#### Security

- Pingora 0.9.0 — request-target and authority hardening, hop-by-hop request headers stripped before the upstream, no HTTP/1 upstream reuse after an incomplete response, bounded HTTP/2 server limits, `daemonize` replaced by `daemonix`
- `google.golang.org/grpc` 1.83.2 in the conformance suite (GHSA-2v4p-qf9q-27wj)

#### Fixed

- Health checks now probe upstreams; every `health-check` block was inert before 26.09_2
- An agent unreachable at startup is recovered instead of lost until restart (26.09_4)
- Agents in the container images can create their sockets (26.09_3); `zentinel bundle install` works for non-root users (26.09_5)

#### Changed

- Hop-by-hop request headers and non-WebSocket HTTP/1 upgrades are no longer forwarded to upstreams (Pingora 0.9.0)
- MCP gateway: per-tool metrics and rate limiting, tool-list filtering, MCP-native health check, several MCP servers behind one route (26.09_2, 26.09_3)

---

### Release 26.08

**Crate version:** `0.6.24`
**Release date:** August 2026

#### Security

- `rustls` 0.23.43 — session-ticket age and PSK binder arithmetic hardening (defense in depth; no CVE assigned)

#### Changed

- Dependency maintenance: `pem` 4.0, `base64` 0.23.1, `jsonschema` 0.49.5, `validator` 0.21, `async-memcached` 0.7, `http` 1.5, `redis` 1.5

---

### Release 26.07

**Crate version:** `0.6.20` -- `0.6.23`
**Release date:** July 2026

#### Security

- `serde_with` 3.21 — fixes GHSA-7gcf-g7xr-8hxj, a serialization panic (DoS) in `KeyValueMap`

#### Changed

- Dependency maintenance across four patch releases: wasmtime 46 → 47, `quinn-proto` 0.11.16, `maxminddb` 0.30, `tokio-tungstenite` 0.30, `jsonschema` 0.48, `quick-xml` 0.41

---

### Release 26.06

**Crate version:** `0.6.16` -- `0.6.18`
**Release date:** June 2026

#### Added

- Standalone Prometheus metrics server on a dedicated listener
- Per-listener route sets via a `namespace "<id>"` field
- Route-level `retry-policy` parsing (`max-attempts` honored; remaining keys parsed but not yet applied)
- Duplicate top-level KDL blocks now merge across `include`d files instead of last-file-wins
- Agent body limits enforced and per-key limiter state bounded

#### Fixed

- Upstream circuit breaker now recovers from the open state
- Default Docker image starts cleanly as a non-root user
- Upstream `target` syntax unified across single-file and multi-file configs

#### Security

- Pingora 0.8.1 — bounded default HTTP/2 server limits; resolves RUSTSEC-2026-0098 / RUSTSEC-2026-0099

---

### Release 26.05

**Crate version:** `0.6.12` -- `0.6.15`
**Release date:** May 2026

#### Added

- Per-SNI ACME certificates for multi-tenant TLS
- Systemd service bootstrap in the install script (unit, system user, starter config)

#### Fixed

- Embedded default configuration no longer emits a deprecation warning on first run
- ACME DNS propagation checker restored against the `hickory-resolver` 0.26 API

#### Changed

- OpenTelemetry 0.32 coordinated stack bump; Rust toolchain 1.95.0

---

### Release 26.04

**Crate version:** `0.6.4`
**Release date:** April 2026

#### Changed

- Numeric route priorities (priority accepts integers and named aliases)
- Route matcher host extraction fix (HTTP/2 and relative-URI support)
- Docker image GLIBC fix (pinned to ubuntu-22.04)
- Gateway API conformance CI restored (42/235 baseline)
- Dependency updates (sha2 0.11, hmac 0.13, tokio 1.51, hyper 1.9, wasmtime 43)

---

### Release 26.03

**Crate version:** `0.5.12`
**Release date:** March 2026

#### Changed

- Image optimization agent v0.2.0 with Content-Type fix and improved defaults

---

### Release 26.02

**Crate version:** `0.5.11`
**Release date:** January -- February 2026

#### Added

- **`include` directive in single-file config** — `include "routes/*.kdl"` works directly in config files loaded via `zentinel --config`, with glob patterns, recursive expansion, and circular include detection
- **Supply chain security for release pipeline**
  - SBOM generation in CycloneDX 1.5 and SPDX 2.3 formats
  - Binary signing with Sigstore cosign (keyless, GitHub Actions OIDC)
  - Container image signing with cosign and SBOM attestation
  - SLSA v1.0 provenance (Build Level 3)
- Per-request allocation reduction in hot path
- DNS-01 ACME challenge support for wildcard certificates
- Agent Protocol v2 connection pooling, load balancing, reverse connections
- Sticky load balancing algorithm
- CI workflow (formatting, clippy, tests, docs checks)
- Weekly `cargo audit` workflow with automatic issue creation
- First-time user smoke tests (WAF, Lua)
- `protocol-version` KDL config for agent blocks

#### Changed

- Major dependency updates (opentelemetry, prost, tonic, tungstenite, sysinfo, reqwest, jsonschema, and more)
- Pingora switched to `raskell-io/pingora` fork to remove protobuf vulnerability (RUSTSEC-2024-0437)

#### Fixed

- Prevent single connection failure from permanently marking upstream target unhealthy
- 16 rustdoc warnings across 10 files
- Example configs now pass `zentinel test` validation

---

### Release 26.01

**Crate version:** `0.2.0` -- `0.3.0`
**Release date:** January 2026

#### Added

- **Traffic Mirroring / Shadow Traffic**
  - Fire-and-forget async request duplication to shadow upstreams
  - Percentage-based sampling (0-100%) for controlled traffic mirroring

- **API Schema Validation**
  - JSON Schema validation for API routes (requests and responses)
  - OpenAPI 3.0 and Swagger 2.0 specification support

- WebSocket frame inspection support in agent protocol
- Graceful shutdown improvements
- Connection draining during rolling updates

#### Changed

- Improved upstream health check reliability
- Reduced memory usage for idle connections

#### Security

- Removed archived agents with unsafe FFI code (Lua, WAF, auth, denylist, ratelimit)
- Replaced `unreachable!()` panics with proper error handling in agent-protocol

---

### Release 25.12

**Crate version:** `0.2.0`
**Protocol version:** `0.1.0`
**Release date:** December 2025

#### Added

- **Core Proxy**
  - HTTP/1.1 and HTTP/2 support
  - HTTPS with TLS 1.2/1.3
  - Configurable listeners (multiple ports, protocols)
  - Request/response header manipulation

- **Routing**
  - Path-based routing with prefix, exact, and regex matching
  - Host-based virtual hosting
  - Method-based routing
  - Header-based routing conditions

- **Upstreams**
  - Multiple backend targets with load balancing
  - Round-robin and random load balancing strategies
  - Active health checks (HTTP, TCP)
  - Passive health monitoring with circuit breaker
  - Connection pooling

- **Agent System**
  - Unix socket transport for local agents
  - gRPC transport for remote agents
  - Request/response lifecycle hooks
  - WebSocket frame inspection hooks
  - Fail-open mode for agent failures
  - Agent timeout configuration

- **Observability**
  - Prometheus metrics endpoint
  - Structured JSON logging
  - Request tracing with correlation IDs
  - OpenTelemetry integration

- **Configuration**
  - KDL configuration format
  - Environment variable substitution
  - Configuration validation
  - Hot reload via SIGHUP

---

## Upgrade Guides

### From 26.01 to 26.02

No breaking changes. Direct upgrade supported.

```bash
# Stop current version
systemctl stop zentinel

# Install new version
VERSION="26.04_1"
curl -Lo /usr/local/bin/zentinel \
    "https://github.com/zentinelproxy/zentinel/releases/download/${VERSION}/zentinel-${VERSION}-linux-amd64.tar.gz"
tar -xzf "zentinel-${VERSION}-linux-amd64.tar.gz"
chmod +x zentinel && sudo mv zentinel /usr/local/bin/

# Validate configuration
zentinel validate -c /etc/zentinel/zentinel.kdl

# Start new version
systemctl start zentinel
```

**New features to consider:**

- [Supply Chain Security](/operations/supply-chain/) -- verify binary and container authenticity
- DNS-01 ACME challenges for wildcard certificates
- Agent Protocol v2 connection pooling

### From 25.12 to 26.01

No breaking changes. Direct upgrade supported.

**New features to consider:**

- [Traffic Mirroring](/configuration/routes/#traffic-mirroring-shadow-traffic) for canary deployments
- [Schema Validation](/configuration/routes/#api-schema-validation) for API routes

---

## Compatibility Matrix

### Agent Compatibility

| Zentinel Release | Protocol | Compatible Agent Versions |
|------------------|----------|---------------------------|
| 26.04 | `0.2.0` | Agents built with protocol `0.2.x` |
| 26.03 | `0.2.0` | Agents built with protocol `0.2.x` |
| 26.02 | `0.2.0` | Agents built with protocol `0.2.x` |
| 26.01 | `0.2.0` | Agents built with protocol `0.2.x` |
| 25.12 | `0.1.0` | Agents built with protocol `0.1.x` |

### Rust Toolchain

| Zentinel Release | Minimum Rust Version | Recommended |
|------------------|----------------------|-------------|
| 26.04 | 1.85.0 | 1.92.0+ |
| 26.03 | 1.85.0 | 1.92.0+ |
| 26.02 | 1.85.0 | 1.85.0+ |
| 26.01 | 1.75.0 | 1.83.0+ |
| 25.12 | 1.70.0 | 1.75.0+ |

---

## Release Schedule

Zentinel follows a monthly release cadence:

- **A new series** starts with the first release of each month (e.g., `26.12_1`).
- **Further releases** in the same month (`26.12_2`, `26.12_3`, ...) ship fixes
  and features as they are ready, security fixes included.

### Community Support

| Release | Supported |
|---------|-----------|
| Latest release | Yes |
| Any earlier release | No |

Only the latest release receives security fixes, which ship as a new release;
earlier releases and series do not receive backports. If you run an older
release, upgrade to the latest one and read the
[upgrade notes](/operations/upgrade-guide/) for each release you skip. The
project's [security policy](https://github.com/zentinelproxy/zentinel/blob/main/SECURITY.md)
says the same.

---

## See Also

- [Release Process](/development/releases/) — How releases are made
- [GitHub Releases](https://github.com/zentinelproxy/zentinel/releases) — Download binaries
- [crates.io](https://crates.io/crates/zentinel-proxy) — Rust crate registry
