# Biosurf

> **A dedicated browser for APIs, crawlers, and AI agents** — Machine-oriented web data acquisition.

[![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)](https://github.com/Oasis-Company/Biosurf)

---

## Overview

Biosurf is a **machine-oriented browser/proxy system** built in Rust, designed specifically for APIs, crawlers, and AI agents rather than human users. It implements HTTP, DNS, and DOM parsing from scratch for maximum control and minimal overhead.

## Key Features

- 🌐 **Custom HTTP Client** — HTTP/1.1 from scratch with TCP sockets, chunked encoding, HTTPS
- 🔍 **DNS Resolver** — Custom UDP DNS queries (A/AAAA/CNAME/NS/MX) with caching
- 🔄 **Connection Pool** — TCP connection reuse with async I/O and semaphore control
- 📄 **DOM Parsing** — Lightweight DOM parser (20KB)
- 🔐 **Session Management** — Session handling (19KB)
- 🎯 **Deterministic Mode** — Reproducible execution for testing

## Tech Stack

- **Language**: Rust (100%)
- **Async**: Tokio runtime
- **TLS**: native-tls
- **License**: Custom

## Architecture

```
Biosurf/
├── src/
│   ├── main.rs              # Entry point
│   ├── http_client.rs       # HTTP/1.1 client
│   ├── dns.rs               # Custom DNS resolver
│   ├── connection_pool.rs   # TCP connection reuse
│   ├── dom.rs               # DOM parser
│   ├── session_manager.rs  # Session management
│   └── deterministic.rs     # Deterministic execution
├── USAGE.md                 # Detailed usage docs (16KB)
└── Cargo.toml
```

## Installation

```bash
git clone https://github.com/Oasis-Company/Biosurf.git
cd Biosurf
cargo build --release
```

## Ecosystem Role

Infrastructure layer — provides the "browser" that AI agents and crawlers in the Oasis ecosystem use to interact with the web.

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/Biosurf)
- 📖 [Usage Guide](https://github.com/Oasis-Company/Biosurf/blob/master/USAGE.md)
