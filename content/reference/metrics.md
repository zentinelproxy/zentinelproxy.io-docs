+++
title = "Metrics Reference"
weight = 4
updated = 2026-12-08
+++

Prometheus metrics exposed by Zentinel for monitoring and alerting.

<div class="callout callout-note">

Before 26.12_10, eleven registered metrics were never recorded: the agent
latency and timeout metrics, the body size histograms, the TLS handshake
histogram, and the system metrics. They were listed in `/metrics` but empty or
at zero. They are recorded from 26.12_10. The connection pool metrics
(`zentinel_connection_pool_size`, `_idle`, `_acquired_total`) were removed in
26.12_10: Pingora keeps the upstream pools and does not expose their size.

</div>

## Metrics Endpoint

Metrics are served by a dedicated metrics server, enabled by default on
`0.0.0.0:9090` at `/metrics`:

```bash
curl http://localhost:9090/metrics
```

Configure it in the `observability` block:

```kdl
observability {
    metrics {
        enabled #true
        address "127.0.0.1:9090"
        path "/metrics"
    }
}
```

Alternatively, serve metrics from a route with the built-in handler, on a
listener whose port differs from the metrics server's (the two cannot share a
port):

```kdl
listeners {
    listener "admin" {
        address "127.0.0.1:9091"
        protocol "http"
    }
}

routes {
    route "metrics" {
        matches {
            path "/metrics"
        }
        service-type "builtin"
        builtin-handler "metrics"
    }
}
```

## Request Metrics

### zentinel_request_duration_seconds

Request latency histogram.

| Type | Labels | Description |
|------|--------|-------------|
| Histogram | `route`, `method` | Request duration in seconds |

**Buckets:** 1ms, 5ms, 10ms, 25ms, 50ms, 100ms, 250ms, 500ms, 1s, 2.5s, 5s, 10s

**Example queries:**
```promql
# Average latency by route
rate(zentinel_request_duration_seconds_sum[5m])
  / rate(zentinel_request_duration_seconds_count[5m])

# P99 latency
histogram_quantile(0.99,
  rate(zentinel_request_duration_seconds_bucket[5m]))

# P95 latency by route
histogram_quantile(0.95,
  sum(rate(zentinel_request_duration_seconds_bucket[5m])) by (le, route))
```

### zentinel_requests_total

Total request counter.

| Type | Labels | Description |
|------|--------|-------------|
| Counter | `route`, `method`, `status` | Total requests |

**Example queries:**
```promql
# Requests per second
rate(zentinel_requests_total[5m])

# Error rate (5xx)
sum(rate(zentinel_requests_total{status=~"5.."}[5m]))
  / sum(rate(zentinel_requests_total[5m]))

# Success rate by route
sum(rate(zentinel_requests_total{status="200"}[5m])) by (route)
  / sum(rate(zentinel_requests_total[5m])) by (route)
```

### zentinel_active_requests

Currently active requests.

| Type | Labels | Description |
|------|--------|-------------|
| Gauge | - | Number of in-flight requests |

**Example queries:**
```promql
# Current active requests
zentinel_active_requests

# Alert if too high
zentinel_active_requests > 1000
```

### zentinel_request_body_size_bytes

Request body size histogram: the body bytes read from the client, once per request (from 26.12_10).

| Type | Labels | Description |
|------|--------|-------------|
| Histogram | `route` | Request body size in bytes |

**Buckets:** 100B, 1KB, 10KB, 100KB, 1MB, 10MB, 100MB

### zentinel_response_body_size_bytes

Response body size histogram: the body bytes written to the client, once per request, including responses the proxy or the cache wrote itself (from 26.12_10).

| Type | Labels | Description |
|------|--------|-------------|
| Histogram | `route` | Response body size in bytes |

## Scoped Metrics

Requests on routes of [namespaces and services](../../configuration/namespaces/)
are also counted in the `zentinel_scoped_*` families, labelled with the
`namespace` and `service` of the route the request matched (both empty for a
global route). They are recorded from 26.11_13; earlier releases registered
them but left them empty.

| Metric | Type | Labels |
|--------|------|--------|
| `zentinel_scoped_requests_total` | Counter | `namespace`, `service`, `route`, `method`, `status` |
| `zentinel_scoped_request_duration_seconds` | Histogram | `namespace`, `service`, `route`, `method` |
| `zentinel_scoped_active_requests` | Gauge | `namespace`, `service` |
| `zentinel_scoped_upstream_attempts_total` | Counter | `namespace`, `service`, `upstream`, `route` |
| `zentinel_scoped_upstream_failures_total` | Counter | `namespace`, `service`, `upstream`, `route`, `reason` |
| `zentinel_scoped_rate_limit_hits_total` | Counter | `namespace`, `service`, `route`, `policy` |
| `zentinel_scoped_circuit_breaker_state` | Gauge | `namespace`, `service`, `upstream`, `target` |

A request is counted in `zentinel_scoped_active_requests` under the global
scope until its route is matched, so the scoped series add up to
`zentinel_active_requests`. `zentinel_scoped_circuit_breaker_state` is the
state as last seen by a request in that scope.

`zentinel_scoped_rate_limit_hits_total` counts requests a rate limit refused:
`policy` is `global` (the global limit), `route` (a route's own limit) or
`inference` (a token rate limit). It has no unscoped counterpart of its own:
the same refusals are `zentinel_blocked_requests_total{reason="rate_limited"}`
and `{reason="inference_rate_limited"}`. A limit with `action "log-only"` or
`"delay"` refuses nothing and is not counted.

```promql
# Request rate per service of namespace "api"
sum(rate(zentinel_scoped_requests_total{namespace="api"}[5m])) by (service)
```

Routes and upstreams of [namespaces and services](../../configuration/namespaces/)
appear in the metrics on this page under their qualified ids, from 26.10_7:
`route="ns:route"` or `route="ns:svc:route"`, and `upstream="ns:name"`. Select
a scope by prefix:

```promql
# Request rate per route of namespace "api"
sum(rate(zentinel_requests_total{route=~"api:.*"}[5m])) by (route)
```

## Upstream Metrics

### zentinel_upstream_attempts_total

Attempts at sending a request to an upstream: one per selection of a target,
so the first try at a request and each retry.

| Type | Labels | Description |
|------|--------|-------------|
| Counter | `upstream`, `route` | Total attempts |

### zentinel_upstream_failures_total

Attempts that failed at the upstream, counted once, where the failure is
counted against the target's circuit breaker: an upstream error while
proxying, or a request that ended with an upstream error or a 5xx status. An
error the client caused and a request an agent refused are not counted.

| Type | Labels | Description |
|------|--------|-------------|
| Counter | `upstream`, `route`, `reason` | Total failures |

**Reason values:** `connect_timeout`, `connect_refused`, `connect_error`,
`tls_error`, `read_timeout`, `write_timeout`, `read_error`, `write_error`,
`connection_closed`, `h2_error`, `status_5xx`, `no_response`, `other`

**Example queries:**
```promql
# Failure rate by upstream
sum(rate(zentinel_upstream_failures_total[5m])) by (upstream)
  / sum(rate(zentinel_upstream_attempts_total[5m])) by (upstream)

# Connection refused errors
sum(rate(zentinel_upstream_failures_total{reason="connect_refused"}[5m])) by (upstream)
```

### zentinel_circuit_breaker_state

Circuit breaker state of each upstream target. Every target of an upstream
has a breaker of its own.

| Type | Labels | Description |
|------|--------|-------------|
| Gauge | `upstream`, `target` | State: 0=closed, 1=open, 2=half-open |

`target` is the target as configured (or discovered). The proxy updates the
gauge whenever it uses the target's breaker: after selecting the target (where
an open breaker whose timeout has passed turns half-open) and after reporting
an attempt's result (where it opens or closes). A target has a series once a
request has been sent to it. Before 26.11_13 the gauge was labelled
`component` and `route` and was never set.

**Example queries:**
```promql
# Open circuit breakers
zentinel_circuit_breaker_state == 1

# Targets of upstream "backend" that are not closed
zentinel_circuit_breaker_state{upstream="backend"} > 0
```

## Agent Metrics

### zentinel_agent_latency_seconds

Agent call latency histogram, observed for every agent call that returned, with an answer or an error (from 26.12_10).

| Type | Labels | Description |
|------|--------|-------------|
| Histogram | `agent`, `event` | Agent call duration |

**Event values:** `request-headers`, `request-body`, `response-headers`,
`response-body`, `websocket-frame`, `guardrail`. The `agent` label is the
agent's id.

**Example queries:**
```promql
# P99 agent latency
histogram_quantile(0.99,
  rate(zentinel_agent_latency_seconds_bucket[5m]))

# Average latency by agent
rate(zentinel_agent_latency_seconds_sum[5m])
  / rate(zentinel_agent_latency_seconds_count[5m])
```

### zentinel_agent_timeouts_total

Agent calls cut off by their timeout, with the same labels as `zentinel_agent_latency_seconds` (from 26.12_10). A call that gave up waiting for a free call slot is not counted here.

| Type | Labels | Description |
|------|--------|-------------|
| Counter | `agent`, `event` | Total timeouts |

**Example queries:**
```promql
# Timeout rate by agent
rate(zentinel_agent_timeouts_total[5m])

# Alert on high timeout rate
rate(zentinel_agent_timeouts_total[5m]) > 0.1
```

### zentinel_blocked_requests_total

Requests the proxy refused before or instead of proxying them, by reason.

| Type | Labels | Description |
|------|--------|-------------|
| Counter | `reason` | Total blocked requests |

**Common reason values:**
- `agent_blocked` - an agent refused the request at the request headers
- `agent_response_blocked`, `agent_response_body_blocked` - an agent refused the response
- `rate_limited` - a global or route rate limit refused the request
- `inference_rate_limited`, `budget_exhausted` - inference token limits
- `geo_blocked` - the GeoIP filter refused the request
- `body_size_exceeded`, `header_count_exceeded`, `header_size_exceeded` - request limits
- `in_flight_limit_exceeded` - the in-flight request limit was reached
- `mcp_auth`, `mcp_policy`, `mcp_scope` - MCP route authorization and policy

The counter has no `agent` label.

## TLS Metrics

### zentinel_tls_handshake_duration_seconds

TLS handshake duration for every TLS connection the listeners accept (from 26.12_10). It runs from the accepted connection to the finished handshake, so it includes the wait for the client's ClientHello. Failed handshakes are not recorded.

| Type | Labels | Description |
|------|--------|-------------|
| Histogram | `version` | Handshake duration |

**Version values:** `TLSv1_2`, `TLSv1_3`

### zentinel_tls_ocsp_fetch_total

OCSP response fetches for stapling, by outcome (from 26.10_11). See
[Listeners: OCSP Stapling](/configuration/listeners/#ocsp-stapling).

| Type | Labels | Description |
|------|--------|-------------|
| Counter | `listener`, `result` | OCSP fetch attempts |

**Result values:** `success`, `failure` (responder unreachable or HTTP error),
`invalid` (unusable response), `revoked` (status not `good`), `no_issuer`
(`cert-file` has no issuer certificate)

### zentinel_tls_ocsp_stapled_certificates

Certificates on a listener currently served with a valid OCSP staple (from
26.10_11).

| Type | Labels | Description |
|------|--------|-------------|
| Gauge | `listener` | Stapled certificates |

## System Metrics

### zentinel_memory_usage_bytes

Resident memory of the Zentinel process, read every 5 seconds (from 26.12_10).

| Type | Labels | Description |
|------|--------|-------------|
| Gauge | - | Memory usage in bytes |

### zentinel_cpu_usage_percent

CPU usage of the Zentinel process, read every 5 seconds (from 26.12_10).

| Type | Labels | Description |
|------|--------|-------------|
| Gauge | - | Percent of one core; above 100 when the process uses more than one |

### zentinel_open_connections

Client connections the proxy is serving, read every 5 seconds (from 26.12_10).

| Type | Labels | Description |
|------|--------|-------------|
| Gauge | - | Number of open connections |

## Prometheus Configuration

### Basic Scrape Config

```yaml
scrape_configs:
  - job_name: 'zentinel'
    static_configs:
      - targets: ['localhost:9090']
    scrape_interval: 15s
    metrics_path: /metrics
```

### With Service Discovery

```yaml
scrape_configs:
  - job_name: 'zentinel'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        regex: zentinel
        action: keep
      - source_labels: [__meta_kubernetes_pod_container_port_name]
        regex: metrics
        action: keep
```

## Alerting Rules

### Example Alerts

```yaml
groups:
  - name: zentinel
    rules:
      # High error rate
      - alert: ZentinelHighErrorRate
        expr: |
          sum(rate(zentinel_requests_total{status=~"5.."}[5m]))
          / sum(rate(zentinel_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate on Zentinel"
          description: "Error rate is {{ $value | humanizePercentage }}"

      # Circuit breaker open
      - alert: ZentinelCircuitBreakerOpen
        expr: zentinel_circuit_breaker_state == 1
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "Circuit breaker open"
          description: "Circuit breaker open for {{ $labels.upstream }} target {{ $labels.target }}"

      # High latency
      - alert: ZentinelHighLatency
        expr: |
          histogram_quantile(0.99,
            rate(zentinel_request_duration_seconds_bucket[5m])) > 1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High P99 latency"
          description: "P99 latency is {{ $value }}s"

      # Agent timeouts
      - alert: ZentinelAgentTimeouts
        expr: rate(zentinel_agent_timeouts_total[5m]) > 0.1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Agent timeouts detected"
          description: "Agent {{ $labels.agent }} timing out"

      # Every target of an upstream has an open breaker
      - alert: ZentinelNoHealthyUpstreams
        expr: |
          count by (upstream) (zentinel_circuit_breaker_state == 1)
          == count by (upstream) (zentinel_circuit_breaker_state)
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "No healthy upstreams"
```

## Grafana Dashboard

Key panels for a Zentinel dashboard:

1. **Request Rate** - `rate(zentinel_requests_total[5m])`
2. **Error Rate** - 5xx / total
3. **Latency P50/P95/P99** - histogram_quantile
4. **Active Requests** - `zentinel_active_requests`
5. **Upstream Health** - circuit breaker states
6. **Agent Latency** - agent_latency histogram
7. **Connection Pool** - size vs idle
8. **Memory/CPU** - system metrics

## See Also

- [Observability](/configuration/observability/) - Logging and tracing
- [Error Codes](../error-codes/) - Error types and codes
