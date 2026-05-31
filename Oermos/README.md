# Oermos

> **Unified communication layer** for the Oasis ecosystem — Connect any place, in any way.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/Oermos)
[![Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue)](https://github.com/Oasis-Company/Oermos)

---

## Overview

Oermos is the communication infrastructure layer for the Oasis ecosystem. It provides type-safe access to OasisBio identity data and communication preferences, serving as the bridge between OasisBio's identity layer and application communication needs.

## Key Features

- 🔒 **Type-Safe API Client** — Full TypeScript types for OasisBio REST API
- 🆔 **Identity Resolution** — With TTL caching for performance
- 🔄 **Retry Logic** — Automatic retry for transient failures
- 🪝 **Webhook Support** — Event handling with signature verification
- 📊 **Cache Invalidation** — Automatic cache updates via webhooks

## Installation

```bash
npm install oermos
```

## Quick Start

```typescript
import { IdentityService, OasisBioClient } from 'oermos';

const client = new OasisBioClient({
  apiUrl: process.env.OASIS_BIO_API_URL
});

const identity = await IdentityService.resolve('my-identity');
console.log(identity);
```

## Ecosystem Integration

| Repository | Relationship |
|------------|-------------|
| [OasisBio](../OasisBio/) | Primary data source |
| [OasisWaker](../OasisWaker/) | Decentralization partner |

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/Oermos)
