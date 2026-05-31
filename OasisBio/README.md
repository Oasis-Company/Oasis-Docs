# OasisBio

> **A Trans-Era Identity Agreement** — Open identity context infrastructure for the AI era.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/OasisBio)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js&logoColor=white)](https://github.com/Oasis-Company/OasisBio)
[![MIT](https://img.shields.io/badge/License-MIT-green)](https://github.com/Oasis-Company/OasisBio)
[![Commits](https://img.shields.io/badge/Commits-353+-blue)](https://github.com/Oasis-Company/OasisBio/commits/main)

🌐 **Live**: [oasisbio.oasiscompany.org](https://oasisbio.oasiscompany.org)

---

## Overview

**The AI era needs a new identity layer.** Every time you use a new AI assistant, you re-explain who you are. OasisBio fixes this — create your structured identity once, let machines understand you everywhere.

OasisBio is an **open identity context infrastructure for the AI era**. Users create their identity context once and use it everywhere — eliminating the need to reintroduce themselves to every new AI system. It provides structured, machine-readable identity profiles that AI assistants and applications can instantly understand.

---

## 📊 Repository Stats

| Metric | Value |
|--------|-------|
| **Source Code** | ~71K lines across 222 files |
| **API Endpoints** | 53 REST routes |
| **Database Models** | 23 Prisma models |
| **Commits** | 353+ |
| **License** | MIT |

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    OasisBio Platform                  │
├──────────────┬──────────────┬───────────────────────┤
│  Identity    │  OAuth 2.0   │  Nuwa AI              │
│  Profiles    │  Provider    │  Distillation          │
│  (REST API)  │  (PKCE/OIDC) │  Pipeline              │
├──────────────┴──────────────┴───────────────────────┤
│  Character Editor (8 tabs)                           │
│  Identity | Eras | Abilities | Worlds | DCOS |        │
│  References | Relationships | Nuwa                    │
├─────────────────────────────────────────────────────┤
│  Data Layer: Supabase (PostgreSQL + RLS + Auth)      │
│  Storage: Cloudflare R2 (3D models)                  │
│  Rendering: Three.js (GLTFLoader)                  │
└─────────────────────────────────────────────────────┘
```

## Key Features

- 🆔 **Machine-Readable Identity** — Structured JSON profiles via `GET /api/context/:slug`
- 🔐 **OAuth 2.0 Provider** — "Continue with Oasis" with PKCE + OIDC + `context:read` scope
- 🎯 **Ability Pool** — Machine-consumable skill profiles with proficiency levels
- 📜 **DCOS Repository** — Core operating scripts defining decision-making frameworks
- 🧠 **Nuwa AI** — Cognitive framework distillation for AI understanding
- 🌍 **World Context** — Environments and settings influencing identity
- 🏷️ **Tag System** — Polymorphic tags across entities
- 🔗 **Relationships** — Connections between identities
- 📊 **Version Tracking** — Identity evolution over time
- 🎮 **3D Model Viewing** — Via Three.js GLTFLoader

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | TypeScript 5.4 (strict) |
| Framework | Next.js 16 (App Router) |
| Styling | Tailwind CSS 3.4 (OKLCH) |
| ORM | Prisma 6.19 |
| Database | PostgreSQL via Supabase (RLS) |
| Auth | Supabase Auth (OTP/passwordless) |
| Storage | Cloudflare R2 |
| 3D | Three.js |
| Testing | Jest + fast-check |

## API Overview

53 REST API routes including:

| Category | Endpoints |
|----------|-----------|
| OAuth | `/api/oauth/authorize`, `/api/oauth/token`, `/api/oauth/userinfo`, `/api/oauth/jwks` |
| Bio CRUD | `/api/bios/[id]`, `/api/bios` |
| Nuwa AI | `/api/nuwa/*` (5 endpoints) |
| Worlds | `/api/worlds/*` |
| Abilities | `/api/abilities/*` |
| DCOS | `/api/dcos/*` |
| Context | `/api/context/:slug` (machine-readable) |

## Ecosystem Integration

| Repository | Relationship |
|------------|-------------|
| [Oermos](../Oermos/) | Type-safe API client and webhook layer |
| [OasisWaker](../OasisWaker/) | Decentralized network contributor |
| [oasisbio-models](../oasisbio-models/) | AI model storage |

## Repository Structure

```
OasisBio/
├── src/
│   ├── app/                  # Next.js App Router (53 API routes)
│   │   ├── api/oauth/        # OAuth 2.0 + PKCE + OIDC
│   │   ├── api/nuwa/         # AI distillation pipeline
│   │   └── dashboard/        # Character editor UI
│   ├── lib/
│   │   ├── nuwa/             # AI distillation core
│   │   ├── oauth/            # OAuth provider
│   │   └── supabase/         # Database clients
│   └── services/             # Import/Export service
├── prisma/schema.prisma      # 23 database models
├── scripts/db/               # SQL setup scripts
└── docs/                     # Technical reference, design system, specs
```

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/OasisBio)
- 🌐 [Live Site](https://oasisbio.oasiscompany.org)
- 📖 [Technical Reference](https://github.com/Oasis-Company/OasisBio/tree/main/docs)
