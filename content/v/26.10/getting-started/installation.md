+++
title = "Installation"
weight = 1
updated = 2026-10-19
+++

Zentinel can be installed via the install script, from pre-built binaries, built from source, or run as an OCI container.

## Install Script (Recommended)

The install script detects your OS and architecture and installs the binary. On Linux hosts running systemd it also drops a managed-service layout: unit file, sysusers snippet, and a starter config at `/etc/zentinel/zentinel.kdl`.

```bash
# Binary + service files (service is installed but NOT started)
curl -fsSL https://get.zentinelproxy.io | sh

# Install and start the service in one shot
curl -fsSL https://get.zentinelproxy.io | sh -s -- --enable-service

# Binary only, even on systemd hosts
curl -fsSL https://get.zentinelproxy.io | sh -s -- --skip-service
```

When run as root or via sudo on a systemd host, the script creates:

| Path | Purpose |
|------|---------|
| `/usr/local/bin/zentinel` | Binary |
| `/etc/systemd/system/zentinel.service` | Unit file with `CAP_NET_BIND_SERVICE` and sandboxing |
| `/usr/lib/sysusers.d/zentinel.conf` | System user declaration (applied via `systemd-sysusers`) |
| `/etc/zentinel/zentinel.kdl` | Starter config (preserved across re-installs) |

When run as a regular user, when systemd is unavailable, or with `--skip-service`, only the binary is installed. The fallback location is `~/.local/bin`. Add it to your `PATH` if needed:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Add this line to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.) to make it permanent.

### Verify Installation

```bash
zentinel --version
```

### Service flow

On systemd hosts the script does not enable or start the service by default. After the install completes:

```bash
sudoedit /etc/zentinel/zentinel.kdl   # edit listeners and routes
zentinel test --config /etc/zentinel/zentinel.kdl
sudo systemctl enable --now zentinel
journalctl -u zentinel -f
```

To bind ports below 1024 (such as 80 and 443), edit the listener address in the config. The shipped unit grants `AmbientCapabilities=CAP_NET_BIND_SERVICE`, so this works without running the proxy as root.

For details on the unit, file layout, capabilities, and uninstall, see [systemd Deployment](/deployment/systemd/).

## Install with Bundled Agents

For production deployments, you'll likely want the proxy plus agents (WAF, rate limiting, denylist). The bundle command installs everything together:

```bash
# First install Zentinel
curl -fsSL https://get.zentinelproxy.io | sh

# Then install bundled agents
sudo zentinel bundle install
```

This downloads and installs:
- **WAF agent** - ModSecurity-based web application firewall
- **Ratelimit agent** - Token bucket rate limiting
- **Denylist agent** - IP and path blocking

Check installation status:

```bash
zentinel bundle status
```

For detailed bundle documentation, see [Deploying with Agents](/deployment/zentinel-stack/).

## Pre-built Binaries

Alternatively, download binaries manually from [GitHub Releases](https://github.com/zentinelproxy/zentinel/releases).

**Supported platforms:**
- Linux x86_64 (amd64)
- Linux ARM64 (aarch64)
- macOS Apple Silicon (arm64)
- macOS Intel (amd64)

Download the archive for your platform from the [latest release](https://github.com/zentinelproxy/zentinel/releases), extract, and install:

```bash
# Resolve the latest release, then download for your platform.
# Replace linux-amd64 with linux-arm64, darwin-arm64 or darwin-amd64 as needed.
VERSION=$(curl -fsSL https://api.github.com/repos/zentinelproxy/zentinel/releases/latest \
  | grep '"tag_name"' | cut -d'"' -f4)
PLATFORM=linux-amd64

curl -LO "https://github.com/zentinelproxy/zentinel/releases/download/${VERSION}/zentinel-${VERSION}-${PLATFORM}.tar.gz"
curl -LO "https://github.com/zentinelproxy/zentinel/releases/download/${VERSION}/zentinel-${VERSION}-${PLATFORM}.tar.gz.sha256"
shasum -a 256 -c "zentinel-${VERSION}-${PLATFORM}.tar.gz.sha256"

tar xzf "zentinel-${VERSION}-${PLATFORM}.tar.gz"
chmod +x zentinel
sudo mv zentinel /usr/local/bin/
```

Archives before 26.10_4 stored the binaries without the executable bit ([#519](https://github.com/zentinelproxy/zentinel/issues/519)); the `chmod` is harmless on newer ones. It also contains `zentinel-gateway`, the Kubernetes Gateway API controller, and `zentinel-echo-agent`, a minimal agent that adds `X-Echo-*` headers, useful for trying agents out. Neither is needed to run the proxy.

<div class="callout callout-note">

Releases before the project was renamed ship archives named `sentinel-*` rather
than `zentinel-*`. The command above resolves the current release, so this only
matters if you pin an old version by hand.

</div>

## Build from Source

Building from source requires Rust 1.96 or later.

### Prerequisites

```bash
# Install Rust via rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Ensure you have Rust 1.96+
rustup update stable
```

### Clone and Build

```bash
git clone https://github.com/zentinelproxy/zentinel.git
cd zentinel
cargo build --release
```

The binary will be at `target/release/zentinel`.

### Install System-wide

```bash
sudo cp target/release/zentinel /usr/local/bin/
```

## OCI Container

Zentinel provides official OCI container images.

### Pull the Image

```bash
# Using Docker
docker pull ghcr.io/zentinelproxy/zentinel:latest

# Using Podman
podman pull ghcr.io/zentinelproxy/zentinel:latest
```

### Run the Container

```bash
# Using Docker
docker run -d \
  --name zentinel \
  -p 8080:8080 \
  -p 9090:9090 \
  -v $(pwd)/zentinel.kdl:/etc/zentinel/zentinel.kdl:ro \
  ghcr.io/zentinelproxy/zentinel:latest

# Using Podman
podman run -d \
  --name zentinel \
  -p 8080:8080 \
  -p 9090:9090 \
  -v $(pwd)/zentinel.kdl:/etc/zentinel/zentinel.kdl:ro \
  ghcr.io/zentinelproxy/zentinel:latest
```

### Compose File

Works with both Docker Compose and Podman Compose:

```yaml
version: '3.8'

services:
  zentinel:
    image: ghcr.io/zentinelproxy/zentinel:latest
    ports:
      - "8080:8080"   # HTTP proxy
      - "9090:9090"   # Metrics
    volumes:
      - ./zentinel.kdl:/etc/zentinel/zentinel.kdl:ro
      - ./certs:/etc/zentinel/certs:ro
    restart: unless-stopped
```

Run with:

```bash
# Docker Compose
docker compose up -d

# Podman Compose
podman-compose up -d
```

## Configuration File Location

Zentinel reads its configuration from:

1. the file given with `-c` / `--config`, or else
2. the file named by the `ZENTINEL_CONFIG` environment variable.

With neither, it starts with a **built-in default configuration**: a status page on port 8080 and metrics on port 9090. It does not look for `zentinel.kdl` in the current directory or in `/etc/zentinel/`, so always pass `-c` (the systemd unit below does).

### Create a Basic Config

```bash
sudo mkdir -p /etc/zentinel
sudo tee /etc/zentinel/zentinel.kdl > /dev/null << 'EOF'
system {
    worker-threads 0
}

listeners {
    listener "http" {
        address "0.0.0.0:8080"
        protocol "http"
    }
}

routes {
    route "default" {
        matches {
            path-prefix "/"
        }
        upstream "backend"
    }
}

upstreams {
    upstream "backend" {
        target "127.0.0.1:3000"
    }
}
EOF
```

## Running Zentinel

### Basic Usage

```bash
# Run with a configuration file
zentinel -c /path/to/zentinel.kdl

# Check a configuration without running it
zentinel test -c zentinel.kdl   # fails on anything that stops the proxy starting; warns about ignored settings
zentinel test --strict -c zentinel.kdl   # also fails on ignored settings (for CI)
zentinel lint -c zentinel.kdl   # ignored settings plus best-practice advice

# Run with debug logging
zentinel -c zentinel.kdl --verbose
```

A misspelled optional setting is not an error, so `test` passes and the proxy uses the default. From 26.10_5 `test` prints a warning for it and `test --strict` fails; before 26.10_5 only `lint` reported it. See [Quick Start](../quick-start/#4-check-the-configuration).

### Commands

| Command | Description |
|---------|-------------|
| `run` | Run the proxy (the default when no command is given) |
| `test` | Validate the configuration file, print settings that are being ignored, and exit |
| `test --strict` | As `test`, but exit `1` if any setting is being ignored (from 26.10_5) |
| `lint` | Report ignored settings and best-practice issues |
| `validate` | Validate the configuration with connectivity checks (upstreams, agents, certificates) |
| `bundle` | Install, check and update the bundled agents |

### Options

| Option | Description |
|--------|-------------|
| `-c, --config <FILE>` | Configuration file path (also `ZENTINEL_CONFIG`) |
| `-t, --test` | Test the configuration and exit (same as `test`) |
| `--verbose` | Debug-level logging. For finer control, set `RUST_LOG` |
| `-d, --daemon` | Run in the background (same as `system { daemon #true }` from 26.10_5) |
| `-u, --upgrade` | Take over listening sockets from a running instance (zero-downtime upgrade) |
| `-V, --version` | Print version information |
| `-h, --help` | Print help |

## Systemd Service

The install script provisions the unit, sysusers, and starter config automatically. The block below is the equivalent manual setup, useful when installing from source or behind air-gapped networks.

```bash
# Create zentinel user
sudo useradd --system --shell /usr/sbin/nologin --home-dir /var/lib/zentinel zentinel

# Drop the unit file
sudo cat > /etc/systemd/system/zentinel.service << 'EOF'
[Unit]
Description=Zentinel Security-First Reverse Proxy
Documentation=https://docs.zentinelproxy.io
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=zentinel
Group=zentinel
ExecStart=/usr/local/bin/zentinel --config /etc/zentinel/zentinel.kdl
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5
LimitNOFILE=65535
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
StateDirectory=zentinel
LogsDirectory=zentinel
RuntimeDirectory=zentinel
ConfigurationDirectory=zentinel

[Install]
WantedBy=multi-user.target
EOF

# Permissions
sudo chown -R zentinel:zentinel /etc/zentinel

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable --now zentinel
```

The shipped unit also includes a stricter sandboxing block (`Protect{Kernel,Tunables,Modules}=true`, `RestrictAddressFamilies=`, `SystemCallFilter=@system-service`, etc.). See [systemd Deployment](/deployment/systemd/) for the complete reference.

### Managing the Service

```bash
# Check status
sudo systemctl status zentinel

# View logs
sudo journalctl -u zentinel -f

# Reload configuration (graceful)
sudo systemctl reload zentinel

# Restart
sudo systemctl restart zentinel
```

## Verifying the Installation

After starting Zentinel, verify it's running:

```bash
# Check if listening
curl -I http://localhost:8080/

# Check metrics endpoint
curl http://localhost:9090/metrics
```

> **Production deployments:** Before deploying to production, verify binary authenticity using cosign signatures and SLSA provenance. See [Supply Chain Security](/operations/supply-chain/).

## Next Steps

- [Quick Start](../quick-start/) - Get up and running in 5 minutes
- [Basic Configuration](../basic-configuration/) - Learn the configuration format
- [First Route](../first-route/) - Create your first routing rule
