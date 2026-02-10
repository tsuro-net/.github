# Tsūro

**A high-performance HTTP server and proxy framework built in Rust.**

Tsūro is an open source framework for building mission-critical HTTP
infrastructure. It can be consumed as a library crate for embedding into your
own services or run as a standalone binary for production deployments — with
memory safety, predictable latency, and a programmable request lifecycle.

## Why Tsūro

Modern infrastructure demands more from its proxies and servers than existing
options provide:

- **Heavyweight C-based proxies** like NGINX and HAProxy carry decades of CVE
  history, manual memory management risks, and monolithic architectures that
  resist embedding into other systems.

- **Opinionated service meshes** like Envoy introduce complex control plane
  protocols (xDS) and configuration models that add operational overhead when
  all you need is a fast, reliable proxy.

- **Neither approach is embeddable.** Teams building managed services, gateways,
  or edge infrastructure need a proxy they can import as a library, extend
  through code, and deploy as part of their own binary — not a separate process
  to orchestrate.

Tsūro addresses these gaps. Written in Rust, it provides compile-time memory
safety, zero-cost abstractions for high-throughput networking, and a modular
architecture that works equally well as a standalone deployment or an embedded
library. Its programmable filter chain gives developers full control over the
request lifecycle without forking or patching upstream code.

## Architecture

Tsūro is in its early architecture phase. The following repositories are part of
the project:

| Repository | Purpose |
|---|---|
| [architecture](https://github.com/tsuro-net/architecture) | Architectural proposals (ADRs and RFCs) |

Server, proxy, and SDK repositories will follow once the architectural
foundations are established.

## Current status

Tsūro is in the **early architecture phase**. The project is defining its
architectural foundations through architecture decision records and requests for
comments before implementation begins. This deliberate approach ensures that
core design choices — connection management, filter chain semantics, TLS
integration, and deployment models — are well-reasoned and documented before
code is written.

Browse the [architecture repository](https://github.com/tsuro-net/architecture)
to see proposals in progress and join the discussion.

## Key features (planned)

- **HTTP/1.1 and HTTP/2 server and reverse proxy** — high-throughput request
  processing with full protocol support
- **Connection pooling** — configurable strategies for upstream connection reuse
  and management
- **TLS termination** — modern cipher suites via rustls, with certificate
  management and rotation
- **Zero-downtime upgrades** — graceful shutdown and socket handoff for seamless
  binary replacements
- **Programmable request lifecycle** — filter chains for request and response
  transformation, authentication, rate limiting, and custom logic
- **Load balancing** — multiple algorithms with active and passive health checks
- **gRPC proxying** — native support for gRPC traffic, including streaming
- **WebSocket support** — transparent proxying of WebSocket connections
- **Structured logging, metrics, and OpenTelemetry** — production-grade
  observability built in

## Designed to be embedded

Tsūro is built as a framework first. While it ships a standalone binary for
direct deployment, its primary design goal is to be consumed as a library crate
by other projects. Gateways, API platforms, managed services, and custom
proxies can import Tsūro and build on its connection management, TLS handling,
and filter chain infrastructure — without inheriting an opinionated deployment
model.

## Contributing

Tsūro is a Rust project and contributions are welcome. During the current
architecture phase, the best way to contribute is through the
[architecture repository](https://github.com/tsuro-net/architecture) — review
open proposals, comment on pull requests, or submit your own ADR or RFC.

Once implementation begins, contribution guidelines for code, testing, and
documentation will be published in each repository.

## Licensing

- **Framework code** — dual-licensed under LGPL 3.0 and MPL 2.0. This
  combination ensures strong copyleft protections for the core framework while
  allowing integration into a broad range of projects through MPL 2.0's
  file-level copyleft.
- **Architecture proposals** — CC BY-SA 4.0. Design documents and architectural
  decisions are shared knowledge.

## Governance

Tsūro is governed by the [Omnifi Foundation](https://omnifi.foundation), a
community-driven organisation that stewards open source projects. The
architecture decision process — how proposals are written, reviewed, and
decided — is defined in the
[Omnifi Foundation handbook](https://handbook.omnifi.foundation/engineering/architecture/)
and applies equally to all contributors.

[Eolian Ab](https://eolian.group) is a contributing organisation that develops
Tsūro. All code is contributed to the foundation and governed through this open
process.
