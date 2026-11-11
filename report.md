# Skupper Schema Mapping Report

How the user-facing Skupper configuration (`skupper_user_config`) maps to the internal router management model (`skupper-router`).

## Overview

Skupper presents users with a small, declarative API — Sites, Services, Listeners, Connectors, Links — that hides the complexity of the underlying AMQP router mesh. The Skupper controller translates each user-facing resource into one or more router entities. This report traces those translations.

## Schema Comparison

| User Config | Router Entity | Relationship |
|---|---|---|
| `Site` | `Router` | 1:1 — each site runs exactly one router instance (or an HA pair) |
| `Site.edge` | `Router.mode` | `edge: true` → `mode: edge`; `edge: false` → `mode: interior`; standalone is unused in networked Skupper |
| `Site.link_access` | `Listener` (inter-router role) | Controls whether the controller creates an AMQP listener with `role: inter-router` or `role: edge` for incoming site links |
| `Site.router_logging` | `Log` | Parsed into one or more `Log` entities, one per module (e.g. `ROUTER_CORE:error+` → `Log(module=ROUTER_CORE, enable="error+")`) |
| `Site.router_data_connection_count` | `Router.dataConnectionCount` | Passed through directly to the router's `dataConnectionCount` attribute |
| `Service` | `Address` | Each routing key becomes an address entry. The `Service.protocol` determines whether the address is consumed by AMQP, HTTP, or TCP adaptors |
| `Service.protocol: tcp` | `TcpListener` / `TcpConnector` | TCP services use the router's TCP bridge adaptors |
| `Service.protocol: http` | `HttpListener` / `HttpConnector` | HTTP/1 services use the HTTP bridge with `protocolVersion: HTTP1` |
| `Service.protocol: http2` | `HttpListener` / `HttpConnector` | HTTP/2 services use the HTTP bridge with `protocolVersion: HTTP2` |
| `Listener` | `TcpListener` / `HttpListener` / `Listener` | Depends on protocol. For TCP: a `TcpListener` is created. For HTTP/HTTP2: an `HttpListener`. For raw AMQP (uncommon): a router `Listener` |
| `Listener.host` | `*.address` | Becomes the router address that ties the listener to its matching connector |
| `Listener.port` | `*.port` | Mapped directly to the bridge listener's port |
| `Listener.tls_credentials` | `SslProfile` | An `SslProfile` entity is created with cert/key paths from the referenced Secret |
| `Connector` | `TcpConnector` / `HttpConnector` | Same protocol-based dispatch as listeners, but on the egress side |
| `Connector.host` / `Connector.selector` | `*.host` | Selector is resolved to a pod IP by the controller; the router connector gets a concrete host |
| `Connector.port` | `*.port` | Mapped directly to the bridge connector's port |
| `Connector.tls_credentials` | `SslProfile` | Separate `SslProfile` for connector-side TLS |
| `Link` | `Connector` (inter-router/edge role) | A Skupper link becomes a router `Connector` with `role: inter-router` or `role: edge`, connecting to the remote site's inter-router listener |
| `Link.cost` | `Connector.cost` | Passed directly; influences the routing algorithm's path selection |
| `Link.tls_credentials` | `SslProfile` | `SslProfile` created for the inter-router TLS connection |
| `MultiKeyListener` | Multiple `Address` entries + `TcpListener`/`HttpListener` | Each routing key maps to a separate router address. The router's distribution and the controller's health-checking implement priority/weighted routing |

## Concept Mapping In Depth

### Site → Router

A Skupper `Site` is the deployment boundary. The controller creates a single `Router` entity (singleton) with:

- **`mode`**: Derived from `Site.edge`. Interior routers participate fully in the link-state routing protocol (HELLO, RA exchanges at intervals set by `helloIntervalSeconds`, `raIntervalSeconds`). Edge routers connect to interiors without triggering topology recomputation.
- **`workerThreads`**: Set by the controller based on resource limits; not user-configurable.
- **`saslConfigDir` / `saslConfigName`**: Configured internally by the controller for inter-router authentication.
- **`defaultDistribution`**: Typically `balanced` — the controller does not expose this to users.

The operational counters on the `Router` entity (`connectionCount`, `deliveriesIngress`, `memoryUsage`, etc.) are what the Skupper console reads to display network health. Users never set these.

### Service → Address + Protocol Bridges

The `Service.routing_key` is the central coordination concept. It becomes:

1. An `Address` entity with the routing key as the `prefix`, controlling message distribution (`balanced` for TCP, potentially `multicast` for pub/sub patterns).
2. A protocol-specific bridge pair:

| User Protocol | Router Listener Entity | Router Connector Entity |
|---|---|---|
| `tcp` | `TcpListener` | `TcpConnector` |
| `http` | `HttpListener` (HTTP1) | `HttpConnector` (HTTP1) |
| `http2` | `HttpListener` (HTTP2) | `HttpConnector` (HTTP2) |

The bridge entities carry the `address` attribute set to the routing key, which is how the router ties the ingress bridge (listener-side site) to the egress bridge (connector-side site).

### Listener → TcpListener / HttpListener

A user's `Listener` at site A says "make this service reachable here." The controller creates:

- A `TcpListener` or `HttpListener` with `host` and `port` from the user config.
- The `address` field set to the service's `routing_key`.
- If `tls_credentials` is specified, an `SslProfile` entity referencing the certificate and key files extracted from the Kubernetes Secret.

On Kubernetes, the controller also creates a `Service` resource (outside the router schema) so that pods can reach the listener by DNS name.

### Connector → TcpConnector / HttpConnector

A user's `Connector` at site B says "this workload backs the service." The controller creates:

- A `TcpConnector` or `HttpConnector` with `host` resolved from the selector (or used directly) and `port` from the user config.
- The `address` field set to the same `routing_key`.
- `SslProfile` if TLS credentials are specified.
- For `HttpConnector`, `verifyHostname` is set based on whether the backing workload has a valid certificate for its hostname.

### Link → Connector (inter-router)

A Skupper `Link` is an inter-site connection. Under the hood, it becomes a router `Connector` with:

- **`role: inter-router`** (interior-to-interior) or **`role: edge`** (edge-to-interior).
- **`host` / `port`**: The remote site's router access endpoint (derived from the AccessToken/AccessGrant workflow).
- **`cost`**: From `Link.cost`, default 1.
- **`sslProfile`**: Always present for inter-site links (mutual TLS).
- **`saslMechanisms`**: Typically `EXTERNAL` for certificate-based auth.
- **`verifyHostname`**: `true` by default for inter-site security.

The corresponding ingress side — the `Listener` with `role: inter-router` on the remote site — is created when the remote site's `link_access` is set to something other than `none`.

### MultiKeyListener → Multiple Addresses

A `MultiKeyListener` maps to a single ingress bridge (TCP or HTTP listener) but references multiple routing keys. The controller:

1. Creates an `Address` for each routing key.
2. Creates a single `TcpListener` or `HttpListener` bound to the primary address.
3. Implements the routing strategy (priority or weighted) at the controller level by monitoring `RouterAddress` operational status (subscriber counts, delivery counts) and adjusting which addresses are active.

### Site.link_access → Inter-Router Listener

The `link_access` attribute controls the router's external accessibility:

| `link_access` | Router Entity Created |
|---|---|
| `none` | No inter-router listener — site cannot accept incoming links |
| `default` | `Listener` with `role: inter-router`, exposure method chosen by platform |
| `loadbalancer` | `Listener` with `role: inter-router`, backed by a Kubernetes LoadBalancer Service |
| `route` | `Listener` with `role: inter-router`, backed by an OpenShift Route with TLS passthrough |

All inter-router listeners are configured with mutual TLS (`sslProfile`, `authenticatePeer: true`, `requireSsl: true`).

## Entities Without User-Facing Equivalents

These router entities exist but are entirely managed by the controller — users never configure them:

| Router Entity | Purpose |
|---|---|
| `SslProfile` | Created automatically from TLS credential references |
| `Policy`, `Vhost`, `VhostUserGroupSettings` | Connection limits and access control — configured by the controller or via annotations, not as standalone user resources |
| `AutoLink` | Used internally for management address auto-linking |
| `RouterLink` | Operational: represents individual AMQP links; read by monitoring tools |
| `RouterAddress` | Operational: per-address delivery statistics |
| `RouterNode` | Operational: peer router topology information |
| `Connection` | Operational: active AMQP connections |
| `TcpConnection` | Operational: active TCP bridge connections |
| `HttpRequestInfo` | Operational: HTTP bridge request statistics |
| `LogStats` | Operational: log event histograms |
| `VhostStats` | Operational: per-vhost access statistics |
| `Allocator` | Operational: memory pool diagnostics |

## Data Flow Example

A user deploys a TCP service across two sites:

```
Site A (frontend)                    Site B (backend)
  Listener:                           Connector:
    routing_key: "payments"             routing_key: "payments"
    host: "payments"                    selector: "app=payments-api"
    port: 8080                          port: 8080
  Link:
    remote_site: site-b
```

The controller generates:

**Site A router config:**
```
Router(mode=interior, id=site-a)
Listener(host=0.0.0.0, port=45672, role=inter-router, sslProfile=inter-router-tls)
SslProfile(name=inter-router-tls, caCertFile=..., certFile=..., privateKeyFile=...)
TcpListener(host=0.0.0.0, port=8080, address=payments)
Address(prefix=payments, distribution=balanced)
Connector(host=site-b.example.com, port=45672, role=inter-router, cost=1, sslProfile=link-tls)
SslProfile(name=link-tls, caCertFile=..., certFile=..., privateKeyFile=...)
```

**Site B router config:**
```
Router(mode=interior, id=site-b)
Listener(host=0.0.0.0, port=45672, role=inter-router, sslProfile=inter-router-tls)
SslProfile(name=inter-router-tls, caCertFile=..., certFile=..., privateKeyFile=...)
TcpConnector(host=10.244.0.15, port=8080, address=payments)
Address(prefix=payments, distribution=balanced)
```

Traffic flow: Pod → `payments:8080` (K8s Service) → Site A `TcpListener` → AMQP over inter-router link → Site B `TcpConnector` → `10.244.0.15:8080` (backend pod).

## Key Design Observations

1. **The routing key is the join point.** It appears as `Service.routing_key` in the user schema and as `Address.prefix` + bridge `address` attributes in the router schema. Everything else follows from this mapping.

2. **Protocol selection is a compile-time decision.** The user picks `tcp`, `http`, or `http2`; the controller selects the corresponding bridge entity type. The router has separate entity types for each protocol — there is no runtime protocol negotiation at the bridge level.

3. **Links are just inter-router connectors.** The user-facing `Link` abstraction hides that it is simply a router `Connector` with a special role and mutual TLS. The AccessGrant/AccessToken workflow is a credential-exchange mechanism, not a router concept.

4. **The router schema is flat; the user schema is hierarchical.** The router has no concept of "site" or "service" — it has a bag of listeners, connectors, addresses, and links. The controller imposes the site/service structure.

5. **Operational entities are read-only telemetry.** Half of the router schema (`RouterLink`, `RouterAddress`, `Connection`, etc.) exists only for monitoring. The user schema has no equivalent — these are consumed by the Skupper console and CLI, not configured by users.
