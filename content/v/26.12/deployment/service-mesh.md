+++
title = "Service Mesh Integration"
weight = 7
updated = 2026-10-18
+++

Zentinel integrates with service mesh environments through dynamic service discovery and mTLS support. While not a service mesh itself, Zentinel can serve as an ingress gateway or edge proxy in mesh deployments.

## Integration Patterns

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SERVICE MESH INTEGRATION                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Pattern 1: Ingress Gateway                                         │
│  ┌──────────┐      ┌──────────┐      ┌──────────┐                   │
│  │ Internet │─────▶│ Zentinel │─────▶│ Mesh     │                   │
│  │          │      │ (edge)   │      │ Services │                   │
│  └──────────┘      └─────┬────┘      └──────────┘                   │
│                          │                                          │
│                    Service Discovery                                │
│                    (DNS/Consul/K8s)                                 │
│                                                                     │
│  Pattern 2: Sidecar-Adjacent                                        │
│  ┌──────────┐      ┌──────────────────────────┐                     │
│  │ Internet │─────▶│ Pod                      │                     │
│  │          │      │ ┌────────┐  ┌──────────┐ │                     │
│  └──────────┘      │ │Zentinel│─▶│ Sidecar  │ │                     │
│                    │ │        │  │(Envoy/   │ │                     │
│                    │ └────────┘  │ Linkerd) │ │                     │
│                    │             └──────────┘ │                     │
│                    └──────────────────────────┘                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Service Discovery Methods

Zentinel supports multiple discovery backends that integrate with service mesh control planes:

| Method | Mesh Compatibility | Use Case |
|--------|-------------------|----------|
| DNS | All (Istio, Linkerd, Consul) | Simple, universal |
| Consul | Consul Connect | Native Consul integration |
| Kubernetes | Istio, Linkerd | K8s-native endpoint discovery |

### DNS Discovery

Works with any service mesh that provides DNS-based service discovery (all major meshes do).

```kdl
upstreams {
    upstream "api-service" {
        discovery "dns" {
            hostname "api.default.svc.cluster.local"
            port 8080
            refresh-interval 30
        }
    }
}
```

**Mesh DNS patterns:**

| Mesh | DNS Format |
|------|------------|
| Kubernetes | `<service>.<namespace>.svc.cluster.local` |
| Consul | `<service>.service.consul` |
| Istio | Standard K8s DNS (with VirtualService routing) |
| Linkerd | Standard K8s DNS |

### Consul Discovery

Native integration with Consul's service catalog and health checking.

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

upstreams {
    upstream "backend" {
        discovery "consul" {
            address "http://consul.service.consul:8500"
            service "backend-api"
            datacenter "dc1"
            only-passing #true
            tag "production"
            refresh-interval 10
        }
    }
}

routes {
    route "default" {
        matches { path-prefix "/" }
        upstream "backend"
    }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `address` | Required | Consul HTTP API address |
| `service` | Required | Service name in catalog |
| `datacenter` | None | Target datacenter |
| `only-passing` | `true` | Only healthy instances |
| `tag` | None | Filter by service tag |
| `refresh-interval` | `10` | Seconds between refreshes |

#### Consul Connect Integration

When using Consul Connect (service mesh), Zentinel can discover services but connects directly (not through Connect proxies). For full Connect mTLS:

```kdl
system {
    worker-threads 0
}

listeners {
    listener "https" {
        address "0.0.0.0:8443"
        protocol "https"
        tls {
            // Use Consul-provisioned certificates
            cert-file "/etc/consul/certs/client.crt"
            key-file "/etc/consul/certs/client.key"
            ca-file "/etc/consul/certs/ca.crt"
            client-auth #true
        }
    }
}

upstreams {
    upstream "secure-backend" {
        discovery "consul" {
            address "http://consul:8500"
            service "backend"
            only-passing #true
        }
    }
}

routes {
    route "default" {
        matches { path-prefix "/" }
        upstream "secure-backend"
    }
}
```

### Kubernetes Endpoint Discovery

Direct integration with Kubernetes Endpoints API for real-time pod discovery.

```kdl
upstreams {
    upstream "k8s-backend" {
        discovery "kubernetes" {
            namespace "production"
            service "api-server"
            port-name "http"
            refresh-interval 10
        }
    }
}
```

#### Authentication Methods

**In-cluster (recommended for K8s deployments):**

```kdl
upstreams {
    upstream "backend" {
        discovery "kubernetes" {
            namespace "default"
            service "my-service"
            // Uses service account token automatically
        }
    }
}
```

**Kubeconfig file (for external access):**

```kdl
upstreams {
    upstream "backend" {
        discovery "kubernetes" {
            namespace "production"
            service "api"
            kubeconfig "~/.kube/config"
        }
    }
}
```

| Auth Method | Source | Use Case |
|-------------|--------|----------|
| Service Account | In-cluster token | Pods running in K8s |
| Kubeconfig | File on disk | External access, dev |
| Token | Bearer token in kubeconfig | CI/CD pipelines |
| Client Cert | mTLS in kubeconfig | High security |
| Exec | External command (e.g., `aws eks`) | Cloud provider auth |

## Istio Integration

Zentinel works alongside Istio as an ingress gateway or within the mesh.

### As Istio Ingress Gateway

Deploy Zentinel outside the mesh to handle external traffic:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zentinel-gateway
  namespace: istio-system
spec:
  template:
    metadata:
      annotations:
        sidecar.istio.io/inject: "false"  # No Istio sidecar
    spec:
      containers:
      - name: zentinel
        image: ghcr.io/zentinelproxy/zentinel:latest
```

Configure Zentinel to discover Istio services:

```kdl
upstreams {
    upstream "frontend" {
        discovery "kubernetes" {
            namespace "default"
            service "frontend"
            port-name "http"
        }
        // Connect directly to pods, bypassing Istio sidecar
    }
}
```

### Within Istio Mesh

Deploy Zentinel with Istio sidecar injection:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zentinel
spec:
  template:
    metadata:
      annotations:
        sidecar.istio.io/inject: "true"
    spec:
      containers:
      - name: zentinel
        # Traffic flows through Envoy sidecar
```

In this mode, Zentinel routes to `localhost` and Istio handles service discovery:

```kdl
upstreams {
    upstream "backend" {
        target "127.0.0.1:15001"  // Istio outbound
        // Istio sidecar handles discovery and mTLS
    }
}
```

## Linkerd Integration

Linkerd uses a transparent proxy model. Zentinel works naturally within Linkerd-meshed namespaces.

### Meshed Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zentinel
  annotations:
    linkerd.io/inject: enabled
spec:
  template:
    spec:
      containers:
      - name: zentinel
```

Zentinel discovers services normally; Linkerd handles mTLS:

```kdl
upstreams {
    upstream "api" {
        discovery "kubernetes" {
            namespace "default"
            service "api"
            port-name "http"
        }
        // Linkerd proxy handles connection security
    }
}
```

### Unmeshed (Ingress) Deployment

For ingress, deploy without Linkerd injection:

```yaml
metadata:
  annotations:
    linkerd.io/inject: disabled
```

Use Kubernetes discovery to find meshed services:

```kdl
upstreams {
    upstream "meshed-service" {
        discovery "kubernetes" {
            namespace "production"
            service "api"
        }
        // Direct connection to pod IPs
    }
}
```

## mTLS Configuration

For direct mTLS (without mesh sidecar), configure upstream TLS:

```kdl
upstreams {
    upstream "secure-backend" {
        discovery "kubernetes" {
            namespace "production"
            service "secure-api"
        }
        tls {
            sni "secure-api.production.svc.cluster.local"
            client-cert "/etc/zentinel/certs/client.crt"
            client-key "/etc/zentinel/certs/client.key"
        }
    }
}
```

The backend's certificate is verified against the system trust store, so the
mesh or internal CA that issued it must be in that store (for example, in the
container image's CA bundle). `ca-cert` in an upstream's `tls` block is not
applied.

### Certificate Sources

| Source | Configuration |
|--------|--------------|
| Kubernetes Secret | Mount as volume |
| Consul PKI | Use Consul CA endpoints |
| cert-manager | Automatic certificate provisioning |
| Vault | Dynamic secrets |

Example with cert-manager:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: zentinel-client-cert
spec:
  secretName: zentinel-client-tls
  issuerRef:
    name: mesh-ca
    kind: ClusterIssuer
  dnsNames:
  - zentinel.default.svc.cluster.local
---
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      volumes:
      - name: client-certs
        secret:
          secretName: zentinel-client-tls
      containers:
      - name: zentinel
        volumeMounts:
        - name: client-certs
          mountPath: /etc/zentinel/certs
```

## Health Checks

Configure health checks that work with mesh health reporting:

```kdl
upstreams {
    upstream "backend" {
        discovery "kubernetes" {
            namespace "default"
            service "api"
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
}
```

Zentinel health checks run independently of mesh health checks, providing defense in depth.

## Load Balancing

Zentinel performs client-side load balancing across discovered endpoints:

```kdl
upstreams {
    upstream "api" {
        discovery "kubernetes" {
            namespace "default"
            service "api"
        }
        load-balancing "least_connections"
    }
}
```

| Algorithm | Mesh Compatibility |
|-----------|-------------------|
| `round_robin` | All |
| `least_connections` | All |
| `consistent_hash` | All (good for caching) |
| `random` | All |
| `power_of_two_choices` | All |

**Note:** When running inside a mesh with sidecar, the sidecar may also perform load balancing. Consider using `round_robin` in Zentinel to avoid double load balancing.

## Observability

Zentinel exposes metrics compatible with mesh observability:

```kdl
observability {
    metrics {
        enabled #true
        address "0.0.0.0:9090"
        path "/metrics"
    }
}
```

### Key Metrics for Mesh Deployments

| Metric | Description |
|--------|-------------|
| `zentinel_circuit_breaker_state` | Breaker state per upstream target (0 closed, 1 open, 2 half-open) |
| `zentinel_upstream_attempts_total` | Attempts per upstream and route |
| `zentinel_upstream_failures_total` | Failed attempts by reason |
| `zentinel_requests_total` | Request count by route/status |

Integrate with mesh observability:
- **Prometheus**: Scrape `/metrics` endpoint
- **Jaeger/Tempo**: Configure OpenTelemetry export
- **Grafana**: Use provided dashboard template

## Limitations

Current service mesh integration limitations:

| Feature | Status | Notes |
|---------|--------|-------|
| xDS API (Envoy config) | Not supported | No Istio control plane integration |
| Automatic mTLS rotation | Manual | Use cert-manager or Vault |
| Traffic policies from mesh | Not supported | Configure in Zentinel directly |
| SPIFFE identity | Not supported | Use standard X.509 certs |
| Canary/subset routing | Manual | Configure via route weights |

### Workarounds

**For automatic mTLS rotation:**
- Use cert-manager with short-lived certificates
- Mount certificates from Kubernetes secrets
- Use SIGHUP to reload certificates

**For traffic policies:**
- Configure timeouts, retries, and circuit breakers in Zentinel
- Use Zentinel's rate limiting instead of mesh rate limiting

## Complete Example

Full Kubernetes deployment with Consul discovery:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: zentinel-config
data:
  zentinel.kdl: |
    system {
        worker-threads 0
    }

    listeners {
        listener "http" {
            address "0.0.0.0:8080"
            protocol "http"
        }
    }

    upstreams {
        upstream "api" {
            discovery "consul" {
                address "http://consul.consul:8500"
                service "api"
                only-passing #true
                refresh-interval 10
            }
            health-check {
                type "http" { path "/health" }
                interval-secs 10
            }
            load-balancing "least_connections"
        }
    }

    routes {
        route "api" {
            matches { path-prefix "/api/" }
            upstream "api"
        }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zentinel
spec:
  replicas: 2
  selector:
    matchLabels:
      app: zentinel
  template:
    metadata:
      labels:
        app: zentinel
    spec:
      containers:
      - name: zentinel
        image: ghcr.io/zentinelproxy/zentinel:latest
        ports:
        - containerPort: 8080
        volumeMounts:
        - name: config
          mountPath: /etc/zentinel
        readinessProbe:
          httpGet:
            path: /_/health
            port: 8080
      volumes:
      - name: config
        configMap:
          name: zentinel-config
---
apiVersion: v1
kind: Service
metadata:
  name: zentinel
spec:
  ports:
  - port: 80
    targetPort: 8080
  selector:
    app: zentinel
```

## Next Steps

- [Kubernetes Deployment](../kubernetes/) - Detailed K8s deployment guide
- [Monitoring](../monitoring/) - Observability setup
- [Upstreams Configuration](/configuration/upstreams/) - Discovery options
