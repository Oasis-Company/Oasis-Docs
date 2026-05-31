# OasisWaker

> **Your cloud, the network** — Contribute cloud resources to the OasisBio decentralized network.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/OasisWaker)
[![npm](https://img.shields.io/badge/npm-@oasisbio/oasiswaker-CB3837?logo=npm&logoColor=white)](https://www.npmjs.com/package/@oasisbio/oasiswaker)
[![Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue)](https://github.com/Oasis-Company/OasisWaker)

---

## Overview

OasisWaker is an open-source CLI tool that lets users contribute cloud resources (Cloudflare, Vercel, Supabase) to the OasisBio decentralized network. It handles authentication, credential encryption, and adapter deployment.

## Key Features

- ☁️ **Multi-Platform** — Cloudflare, Vercel, Supabase
- 🔐 **AES-256-GCM Encryption** — Secure credential storage
- 🔑 **PKCE OAuth 2.0** — Safe authentication flow
- 🔄 **Auto Token Refresh** — Seamless session management
- 📊 **Real-Time Monitoring** — Connection status tracking

## Installation

```bash
npm install -g @oasisbio/oasiswaker
```

## CLI Reference

```bash
oasiswaker init                    # Initialize configuration
oasiswaker login [platform]        # Connect cloud platform
oasiswaker deploy [platform]       # Deploy adapters
oasiswaker status                  # View connection status
oasiswaker revoke [platform]       # Revoke access
```

## Ecosystem Integration

| Repository | Relationship |
|------------|-------------|
| [OasisBio](../OasisBio/) | Decentralization infrastructure |
| [Oermos](../Oermos/) | Communication layer |

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/OasisWaker)
- 📦 [npm Package](https://www.npmjs.com/package/@oasisbio/oasiswaker)
