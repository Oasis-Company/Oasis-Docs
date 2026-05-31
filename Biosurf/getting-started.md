# Getting Started with Biosurf

## Prerequisites

- **Rust** 1.56+

## Installation

```bash
git clone https://github.com/Oasis-Company/Biosurf.git
cd Biosurf
cargo build --release
```

## Usage

```bash
cargo run -- <url>
```

## Features

### HTTP Client

- HTTP/1.1 compliant
- TCP socket connections
- Chunked transfer encoding
- HTTPS support via native-tls

### DNS Resolver

- UDP DNS queries
- Record types: A, AAAA, CNAME, NS, MX
- Response caching

### Connection Pool

- TCP connection reuse
- Async I/O with Tokio
- Semaphore-based concurrency control

## Next Steps

- 📖 Read the [detailed usage guide](https://github.com/Oasis-Company/Biosurf/blob/master/USAGE.md)
- 🤖 Integrate with AI agent workflows
