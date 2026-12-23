+++
title = "MCP Server"
weight = 13
updated = 2026-12-20
+++

`zentinel-mcp-server` gives models access to systems that do not speak MCP. It
serves HTTP APIs and SQL databases as MCP tools, from configuration alone, and
runs behind a Zentinel [MCP route](@/configuration/agentic.md), which decides
who may call which tool.

It is a program of its own, not a part of the proxy and not an agent: to
Zentinel it is an ordinary MCP upstream.

```
MCP client ──▶ Zentinel (MCP route) ──▶ zentinel-mcp-server ──▶ HTTP API
               policy, OAuth, audit,     declared tools,    └──▶ PostgreSQL, SQLite
               rate limits               argument checks
```

Every tool is declared by hand, with its name, description and arguments.
Nothing is generated from an API specification or a database schema, so a model
sees exactly the tools you wrote.

## Install

From Zentinel 26.12_20 the proxy's own [bundle command](@/deployment/bundle.md)
downloads the server, verifies its checksum and installs it:

```bash
sudo zentinel bundle install mcp-server --systemd
```

It is installed by name only: `zentinel bundle install` without a name installs
the agents. Its configuration file is `/etc/zentinel-mcp-server/config.kdl`,
which you write yourself; the command creates the directory and prints how to
check the file and start the server. `--systemd` adds a unit, which reads the
secrets your configuration names with `env=` from
`/etc/zentinel-mcp-server/env`. Make that file readable by root only
(`chmod 600`).

Keep the server's configuration out of `/etc/zentinel`: a proxy started with a
directory as its configuration reads every `*.kdl` file below it.

To install it without Zentinel, take a binary. Those for Linux (x86_64 and aarch64, glibc 2.34 or newer) and macOS (Apple
silicon) are on the
[releases page](https://github.com/zentinelproxy/zentinel-mcp-server/releases):

```bash
name=zentinel-mcp-server-0.1.0-linux-x86_64.tar.gz
url=https://github.com/zentinelproxy/zentinel-mcp-server/releases/download/v0.1.0
curl -fsSLO "$url/$name" -O "$url/$name.sha256"
shasum -a 256 -c "$name.sha256"
tar -xzf "$name"
```

## A complete setup

The server has a configuration file of its own. This one serves two tools, one
from each kind of source:

```kdl,fragment
// zentinel-mcp-server.kdl
server {
    listen "127.0.0.1:8090"
}

source "inventory-api" type="http" {
    base-url "https://inventory.internal.example/api/v2"
    header "Authorization" env="INVENTORY_TOKEN" prefix="Bearer "
}

tool "get_item" source="inventory-api" {
    description "Look up one inventory item by its SKU. Returns stock per warehouse."
    method "GET"
    path "/items/{sku}"
    argument "sku" type="string" in="path" required=#true description="Such as AB-1234."
}

source "orders" type="sql" {
    postgres env="ORDERS_DATABASE_URL"
}

tool "customer_orders" source="orders" {
    description "A customer's orders, newest first."
    query "SELECT id, placed, total FROM orders WHERE customer = :customer ORDER BY placed DESC"
    argument "customer" type="integer" required=#true
}
```

Check it, then start it:

```bash
zentinel-mcp-server --config zentinel-mcp-server.kdl check
zentinel-mcp-server --config zentinel-mcp-server.kdl
```

`check` resolves the secrets and has each database check its queries. It fails
on anything the server would refuse at startup. An unknown or misspelt setting
is an error, never ignored.

In Zentinel, point an MCP route at it:

```kdl
upstreams {
    upstream "company-tools" {
        target "127.0.0.1:8090"
        health-check {
            type "http" {
                path "/healthz"
                expected-status 200
            }
        }
    }
}

routes {
    route "mcp" {
        matches {
            path "/mcp"
        }
        upstream "company-tools"

        mcp {
            tools {
                allow "get_item" "customer_orders"
            }
        }
    }
}
```

The path is forwarded unchanged, so the route's path and the server's `path`
(default `/mcp`) must be the same.

From Zentinel 26.12_19 the
[`mcp` health check](@/configuration/upstreams.md#mcp-health-check) works too,
and with `expected-tools` it also checks that the server offers the tools you
name. Earlier releases take this server for unhealthy with that check, and the
route then answers `503`; use the `http` check with them, as above.

### Keep the server private

**The server does not authenticate its callers.** Anyone who can reach its port
can call every tool, without any of the route's policy. Listen on a loopback
address, as above, or on a network that only Zentinel can reach.

Who may call is the route's decision. Everything on the
[Agentic Protocols](@/configuration/agentic.md) page applies: OAuth and
[grants per client](@/configuration/agentic.md#who-may-call-authorization-and-grants),
the [audit trail](@/configuration/agentic.md#audit-trail),
[rate limits per tool](@/configuration/filters.md#rate-limiting-mcp-calls-per-tool)
and [several servers behind one endpoint](@/configuration/agentic.md#several-servers-behind-one-endpoint).

## Server settings

| Setting | Default | Meaning |
|---------|---------|---------|
| `listen` | *(required)* | Address and port |
| `path` | `"/mcp"` | The MCP endpoint |
| `name` | `"zentinel-mcp-server"` | The name given to clients |
| `max-request-bytes` | `1048576` | Largest request body read |

`GET /healthz` answers `200` while the server runs. It does not
notice that an API or database behind the server is down: the tools stay listed,
and calls to them fail.

## HTTP sources

A tool is one request.

| Source setting | Default | Meaning |
|---------|---------|---------|
| `base-url` | *(required)* | Every request stays under this URL |
| `header` | *(none)* | Sent with every request; repeatable. See [Credentials](#credentials) |
| `timeout-ms` | `10000` | For one call, waiting for a slot included |
| `max-response-bytes` | `1048576` | A larger response fails the call |
| `max-concurrent` | `16` | Calls in flight at once |

| Tool setting | Meaning |
|---------|---------|
| `description` | Required. What the model reads to decide whether to call the tool |
| `method` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| `path` | Under `base-url`, with a `{name}` slot for each path argument |
| `argument "name"` | `type` is `string`, `integer`, `number` or `boolean`; `in` is `path`, `query` or `body`; `required` and `description` are optional |

```kdl,fragment
tool "reserve_item" source="inventory-api" {
    description "Reserve stock of one item for an order."
    method "POST"
    path "/items/{sku}/reservations"
    argument "sku" type="string" in="path" required=#true
    argument "quantity" type="integer" in="body" required=#true
    argument "dry_run" type="boolean" in="query"
}
```

A path argument fills exactly one segment, with `/` sent as `%2F`, so it cannot
lead to another path. Body arguments form a JSON object. Redirects are not
followed.

The model gets the response body as text. A status other than 2xx is an error
it can read.

## SQL sources

A tool is one `SELECT`, `WITH` or `VALUES` statement.

| Source setting | Default | Meaning |
|---------|---------|---------|
| `postgres` | | A connection URL, from `env="VAR"` or `file="/path"` |
| `sqlite` | | Path of a database file. Give this or `postgres` |
| `timeout-ms` | `10000` | For one call, waiting for a slot included. The query is stopped, not only given up on |
| `max-rows` | `100` | A longer result is cut off and marked `truncated` |
| `max-response-bytes` | `1048576` | A larger result fails the call |
| `max-concurrent` | `8` | Calls in flight, and PostgreSQL connections open |
| `ca-file` | *(public authorities)* | PEM file of the only certificate authorities to trust |

Write parameters as `:name`. They must match the declared arguments exactly, and
take no `in`. Values are bound, never put into the query's text.

```kdl,fragment
tool "orders_since" source="orders" {
    description "A customer's orders, newest first, all or those since a day."
    query """
        SELECT id, placed, total FROM orders
        WHERE customer = :customer AND (:since::date IS NULL OR placed >= :since)
        ORDER BY placed DESC
        """
    argument "customer" type="integer" required=#true
    argument "since" type="string" description="As YYYY-MM-DD."
}
```

**An argument left out is `NULL`**, and `column = NULL` matches nothing, so an
optional argument needs a condition like the one above. PostgreSQL needs the
cast, because `:since IS NULL` alone does not tell it a type.

The model gets rows as JSON objects, in the order of the query:

```json
{"rows":[{"id":7,"placed":"2026-02-01","total":12.50}],"truncated":false}
```

### What read-only covers

The database enforces it: PostgreSQL queries run in a `READ ONLY` transaction,
and SQLite files are opened read-only. It does not limit what a query can
*read*, nor functions that act outside the transaction. Connect as a role that
can read only what the tools need:

```sql
CREATE ROLE mcp_reader LOGIN PASSWORD '...';
GRANT SELECT ON orders TO mcp_reader;
```

### TLS

A PostgreSQL connection to another machine is encrypted and the server's
certificate is checked, unless the URL says `sslmode=disable`. Connections to
the same machine are not encrypted unless the URL says `sslmode=require`.

### When the database is down

The databases check the queries at startup, and a query they refuse stops the
server. A PostgreSQL that cannot be reached does not: the server logs a warning
and starts, and calls fail until the database is back.

## Credentials

A connection URL comes only from the environment or a file. So does the value of
`Authorization`, `Proxy-Authorization`, `Cookie` and any header whose name
contains `token`, `key`, `secret`, `password` or `auth`; written in the
configuration, it is refused.

```kdl,fragment
header "Accept" value="application/json"
header "Authorization" env="INVENTORY_TOKEN" prefix="Bearer "
header "X-Api-Key" file="/run/secrets/inventory-key"
```

Credentials are read at startup, so a missing one stops the server. They are
never logged. To use a new one, restart the server.

## What the model is told

Arguments are checked against the declaration before anything is sent. A missing,
mistyped or undeclared argument, a timeout and a failed request or query are all
tool errors (`isError: true`) with a reason the model can act on. An unreachable
database is reported without details, which go to the server's log.

## Protocol support

Streamable HTTP, on `2026-07-28` and on `2025-03-26`, `2025-06-18` and
`2025-11-25`. There are no sessions, so several instances can run behind one
upstream. Replies are plain JSON, never streams. Only tools are served:
resources and prompts are not.
