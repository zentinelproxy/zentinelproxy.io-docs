+++
title = "Inference Routing"
weight = 18
updated = 2026-12-05
+++

Configure Zentinel for LLM/AI inference endpoints with token-based rate limiting, model routing, cost tracking, and intelligent load balancing. This example demonstrates how to build a production-ready AI gateway.

## Use Case

- Route requests to multiple LLM providers (OpenAI, Anthropic, local models)
- Token-based rate limiting (tokens per minute instead of requests)
- Cost attribution and budget tracking
- Model-based routing to appropriate backends
- Automatic fallback on provider failures
- GPU-aware load balancing for self-hosted models

## Architecture

```
                    ┌─────────────────┐
                    │    Clients      │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │    Zentinel     │
                    │  AI Gateway     │
                    │                 │
                    │ - Token counting│
                    │ - Rate limiting │
                    │ - Cost tracking │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
    ┌─────────┐        ┌─────────┐        ┌─────────┐
    │ OpenAI  │        │Anthropic│        │Local LLM│
    │   API   │        │   API   │        │ (vLLM)  │
    └─────────┘        └─────────┘        └─────────┘
```

## Configuration

Create `zentinel.kdl`:

```kdl
// Inference Routing Configuration
// AI Gateway with token-based rate limiting

system {
    worker-threads 4
    graceful-shutdown-timeout-secs 30
}

listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
        request-timeout-secs 300  // Long timeout for inference
    }
}

// =============================================================================
// Upstreams for different inference providers
// =============================================================================
upstreams {
    // OpenAI-compatible endpoint
    upstream "openai" {
        target "api.openai.com:443" weight=1

        load-balancing "round_robin"

        tls {
            sni "api.openai.com"
        }

        health-check {
            type "tcp"
            interval-secs 30
            timeout-secs 5
            healthy-threshold 1
            unhealthy-threshold 3
        }

        timeouts {
            connect-secs 10
            request-secs 300
            read-secs 300
        }
    }

    // Anthropic endpoint
    upstream "anthropic" {
        target "api.anthropic.com:443" weight=1

        load-balancing "round_robin"

        tls {
            sni "api.anthropic.com"
        }

        timeouts {
            connect-secs 10
            request-secs 300
            read-secs 300
        }
    }

    // Self-hosted vLLM or similar
    upstream "local-llm" {
        target "10.0.1.10:8000" weight=3
        target "10.0.1.11:8000" weight=3
        target "10.0.1.12:8000" weight=2

        // Use least-tokens-queued for optimal GPU utilization
        load-balancing "least_tokens_queued"

        health-check {
            type "http" {
                path "/health"
                expected-status 200
            }
            interval-secs 10
            timeout-secs 5
            healthy-threshold 2
            unhealthy-threshold 3
        }

        connection-pool {
            idle-timeout-secs 60
        }

        circuit-breaker {
            failure-threshold 5
            success-threshold 2
            timeout-seconds 60
            half-open-max-requests 3
        }
    }

    // Fallback provider (cheaper, lower quality)
    upstream "fallback-llm" {
        target "inference-fallback.internal:8080" weight=1

        load-balancing "round_robin"
    }
}

// =============================================================================
// Routes with inference configuration
// =============================================================================
routes {
    // OpenAI API proxy with token rate limiting
    route "openai-chat" {
        priority "high"

        matches {
            path-prefix "/v1/chat/completions"
            method "POST"
        }

        upstream "openai"
        service-type "inference"

        inference {
            // Provider determines token extraction strategy
            provider "openai"

            // Token-based rate limiting (per-minute)
            rate-limit {
                tokens-per-minute 100000
                burst-tokens 20000
            }

            // Token budget for cumulative tracking
            budget {
                limit 10000000  // 10M tokens per period
                period "monthly"
            }

            // Cost attribution for billing (prices per million tokens)
            cost-attribution {
                enabled #true
                currency "USD"
                pricing {
                    model "gpt-4" {
                        input-cost-per-million 30.0
                        output-cost-per-million 60.0
                    }
                    model "gpt-4-turbo" {
                        input-cost-per-million 10.0
                        output-cost-per-million 30.0
                    }
                    model "gpt-3.5-turbo" {
                        input-cost-per-million 0.5
                        output-cost-per-million 1.5
                    }
                }
            }
            // Which target serves a request is the upstream's
            // load-balancing setting (least_tokens_queued above), not a
            // setting of this block
        }

        policies {
            timeout-secs 300
            max-body-size "1MB"
            failure-mode "closed"
        }
    }

    // Anthropic API proxy
    route "anthropic-messages" {
        priority "high"

        matches {
            path-prefix "/v1/messages"
            method "POST"
        }

        upstream "anthropic"
        service-type "inference"

        inference {
            provider "anthropic"

            rate-limit {
                tokens-per-minute 50000
                burst-tokens 10000
            }

            // Model routing: model name pattern -> upstream
            model-routing {
                model "claude-3-opus*" upstream="anthropic"
                model "claude-3-sonnet*" upstream="anthropic"
                // Unknown models go to the local cluster
                default-upstream "local-llm"
            }
        }

        policies {
            timeout-secs 300
            max-body-size "1MB"
            failure-mode "closed"
        }
    }

    // Local LLM with model-based routing
    route "local-inference" {
        priority "normal"

        matches {
            path-prefix "/inference"
            method "POST"
        }

        upstream "local-llm"
        service-type "inference"

        inference {
            provider "generic"

            // The model name is read from the x-model or x-model-id
            // request header, else from the body's "model" field
            rate-limit {
                tokens-per-minute 500000
                burst-tokens 100000
                // Token estimation when the provider doesn't report tokens
                estimation-method "chars"  // chars, words, or tiktoken
            }

            // Model routing for multi-model deployments
            model-routing {
                model "llama-70b*" upstream="local-llm"
                model "llama-7b*" upstream="local-llm"
                model "mistral*" upstream="local-llm"
            }
        }

        // Automatic fallback on errors
        fallback {
            triggers {
                on-health-failure #true
                on-budget-exhausted #true
                on-error-codes 502 503 504 429
            }

            fallback-upstream "fallback-llm" {
                // Model mapping for the fallback provider
                model-mapping {
                    "llama-70b" "llama-7b"  // Fall back to smaller model
                }
            }
        }

        policies {
            timeout-secs 120
            max-body-size "10MB"
            failure-mode "open"
        }

        retry-policy {
            max-attempts 2
        }
    }

    // Health check
    route "health" {
        priority "critical"

        matches {
            path "/health"
        }

        builtin-handler "health"
    }
}

// =============================================================================
// Observability for inference metrics
// =============================================================================
observability {
    metrics {
        enabled #true
        address "0.0.0.0:9090"
        path "/metrics"
        // Inference-specific metrics:
        // - zentinel_inference_input_tokens_total (by route, model)
        // - zentinel_inference_output_tokens_total (by route, model)
        // - zentinel_inference_cost_total (by route, model, currency)
        // - zentinel_inference_budget_remaining
    }

    logging {
        access-log {
            enabled #true
            file "/var/log/zentinel/inference-access.log"
            include-trace-id #true
            // Token counts included in access logs
        }
    }
}

limits {
    max-header-size 8192
    max-header-count 100
    max-body-size 10485760  // 10MB for large prompts
}
```

## Key Features

### Token-Based Rate Limiting

Instead of request-based limits, inference routes can use token-based limits:

```fragment,kdl
// inside a route's inference { } block
rate-limit {
    tokens-per-minute 100000  // Total tokens (input + output)
    burst-tokens 20000        // Allow burst above limit
}
```

### Budget Tracking

Track cumulative token usage, per client address by default or per tenant
with `key "header:<name>"` (the header's value is hashed before it is used):

```fragment,kdl
// inside a route's inference { } block
budget {
    limit 10000000       // 10M tokens
    period "monthly"     // hourly, daily, monthly, or seconds
    alert-thresholds 0.8 0.9 0.95
    key "header:x-tenant-id"
    missing-key "reject" // no header: 401 (default: count by client address)
}
```

`rate-limit` takes the same `key` and `missing-key`.

### Cost Attribution

Track costs per model for billing:

```fragment,kdl
// inside a route's inference { } block
cost-attribution {
    enabled #true
    pricing {
        model "gpt-4" {
            input-cost-per-million 30.0
            output-cost-per-million 60.0
        }
    }
}
```

### Virtual Keys

From 26.12_6, Zentinel can issue its own keys for an inference route, so
clients never hold a provider key. Each key maps to a tenant, the provider
credential the proxy sends on the client's behalf, and what the tenant may
do:

```fragment,kdl
// inside a route's inference { } block
keys {
    key "team-search" hash="sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08" {
        credential { bearer-env "OPENAI_KEY_SEARCH" }  // or bearer-file "/path"
        models "gpt-4o-mini" "gpt-4o"                 // optional allowlist
        rate-limit { tokens-per-minute 50000 }         // optional, replaces the route's
        budget { limit 5000000; period "monthly" }     // optional, replaces the route's
    }
}
unknown-key "reject"  // default
```

- Only the SHA-256 of each key is configured; generate it with
  `printf %s "$KEY" | shasum -a 256` and write `hash="sha256:<hex>"`.
- A client presents its key in `Authorization: Bearer`, `x-api-key` or
  `api-key`. A missing or unknown key gets `401` before any upstream is
  contacted; a model outside the key's `models` gets `403`.
- The client's credential headers are removed as soon as the key is found, so
  neither agents nor the provider see them. The key's credential is sent in
  the provider's form: `Authorization: Bearer` for OpenAI, `x-api-key` for
  Anthropic, or the header `credential { header "<name>" }` names, such as
  `api-key` for Azure OpenAI. It is read at startup and on every reload; one
  that cannot be read stops startup or rejects the reload.
- The key's name is the tenant: token limits, budgets and cost
  (`zentinel_inference_key_cost_total`, `zentinel_inference_key_tokens_total`)
  are counted per key, and the response cache never shares an entry between
  keys.
- If the provider refuses the key's credential with `401`, the client gets
  `502`: its own key was fine, the credential the proxy holds is not.
- `unknown-key "pass"` forwards requests without a known key with their own
  credential. It is meant only for moving clients to virtual keys.

A route with `keys` whose fallback or model routing names another provider is
refused at load, since a key holds one provider credential.

### Model Routing

Route requests to different backends based on model name:

```fragment,kdl
// inside a route's inference { } block
model-routing {
    model "gpt-4*" upstream="openai"
    model "claude*" upstream="anthropic" provider="anthropic"
    default-upstream "local-llm"
}
```

## Setup

### 1. Start Zentinel

```bash
zentinel -c zentinel.kdl
```

### 2. Set Up API Keys

Create an environment file with provider API keys:

```bash
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
```

### 3. Configure Header Injection (Optional)

Use an agent to inject provider API keys:

```kdl
agents {
    agent "api-key-inject" {
        type "header-inject"
        unix-socket path="/var/run/zentinel/api-key.sock"
        events "request_headers"
    }
}
```

## Testing

### OpenAI Proxy

```bash
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-API-Key: user-key-123" \
  -H "X-Org-Id: org-456" \
  -d '{
    "model": "gpt-4",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### Check Token Usage

```bash
curl http://localhost:9090/metrics | grep -E "inference_(input|output)_tokens"
```

Output:
```
zentinel_inference_input_tokens_total{model="gpt-4",namespace="",route="openai-chat",service=""} 15
zentinel_inference_output_tokens_total{model="gpt-4",namespace="",route="openai-chat",service=""} 42
```

### Check Budget

```bash
curl http://localhost:9090/metrics | grep budget
```

Output (the route's `budget` has no `key`, so the tenant is the client
address):
```
zentinel_inference_budget_remaining{namespace="",route="openai-chat",service="",tenant="203.0.113.7"} 9999943
```

### Local Inference

```bash
curl -X POST http://localhost:8080/inference \
  -H "Content-Type: application/json" \
  -H "x-model: llama-7b" \
  -d '{
    "prompt": "Explain quantum computing in simple terms."
  }'
```

## Customizations

### Streaming and Priority

Streaming-specific token counting and per-request priority queuing are not
configurable in the `inference` block. Route priority (`priority "high"`)
only affects route matching order.

### GPU-Aware Load Balancing

```kdl
upstream "gpu-cluster" {
    target "gpu-1:8000" weight=8   // 8x A100
    target "gpu-2:8000" weight=4   // 4x A100
    target "gpu-3:8000" weight=2   // 2x A100

    load-balancing "least_tokens_queued"

    health-check {
        type "http" {
            path "/health"
        }
    }
}
```

## Next Steps

- [Distributed Rate Limiting](../distributed-rate-limit/) - Advanced rate limiting
- [API Gateway](../api-gateway/) - Complete API management
- [Tracing](../tracing/) - Distributed tracing for debugging
