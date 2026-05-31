# 🏗️ Oasis Company — System Architecture

This document provides a comprehensive overview of the Oasis ecosystem architecture, including data flows, component interactions, and design patterns.

---

## 🎯 High-Level Architecture

```mermaid
graph TB
    subgraph "Input Layer"
        A[3DGS Scans<br/>AME-Scanner]
        B[Media Files<br/>Images/Videos]
        C[Text Prompts<br/>LLM API]
    end

    subgraph "Processing Layer"
        D[AME Admin<br/>Normalization Center]
        E[Tahoe<br/>3D LLM]
        F[SpatialLM<br/>Scene Understanding]
    end

    subgraph "Core Engine"
        G[AMAR-Engine<br/>Metaclass System]
        H[AEID Registry<br/>Global Identity]
        I[Skills API<br/>Scene Construction]
    end

    subgraph "Simulation Layer"
        J[AMAR-GENIS<br/>Physics Engine]
        K[OasisSDF<br/>WebGPU Rendering]
    end

    subgraph "Identity Layer"
        L[OasisBio<br/>User Identity]
        M[Oermos<br/>Communication]
        N[OasisWaker<br/>Decentralization]
    end

    A --> D
    B --> D
    C --> E
    E --> D
    F --> D
    D --> G
    G --> H
    G --> I
    G --> J
    G --> K
    L --> M
    M --> G
    N --> L
```

---

## 🔄 Data Flow: 3D World Creation

```mermaid
sequenceDiagram
    participant User
    participant Scanner as AME-Scanner
    participant Tahoe
    participant Admin as AME Admin
    participant Engine as AMAR-Engine
    participant Physics as AMAR-GENIS
    participant Render as OasisSDF

    User->>Scanner: Upload 3DGS file (.ply)
    Scanner->>Scanner: DBSCAN Clustering
    Scanner->>Scanner: Surface Extraction
    Scanner->>Tahoe: SpatialStructurePackage
    Tahoe->>Tahoe: SAM3 Segmentation
    Tahoe->>Tahoe: SpatialLM Layout
    Tahoe->>Admin: Structured JSON + Semantics
    Admin->>Admin: SAP-01 Normalization
    Admin->>Engine: Physical Entity Definition
    Engine->>Engine: Metaclass Composition
    Engine->>Engine: AEID Generation
    Engine->>Physics: Physics Constants
    Engine->>Render: SDF Parameters
    Physics-->>Engine: Simulation Ready
    Render-->>Engine: Render Ready
    Engine-->>User: Interactive 3D World
```

---

## 🧬 Metaclass System Architecture

```mermaid
graph LR
    subgraph "Ground Continuum"
        A[Undifferentiated Field]
    end

    subgraph "Distinction Operators"
        B[Liquid Distinction]
        C[Solid Distinction]
        D[Container Distinction]
    end

    subgraph "Composed Objects"
        E[Glass<br/>Liquid + Container]
        F[Ice<br/>Liquid + Solid]
        G[Bucket<br/>Container + Solid]
    end

    subgraph "Physical Properties"
        H[Volume]
        I[Density]
        J[Temperature]
    end

    A --> B
    A --> C
    A --> D
    B --> E
    C --> F
    D --> E
    C --> G
    D --> G
    E --> H
    E --> I
    F --> I
    F --> J
```

---

## 🆔 Identity Flow

```mermaid
sequenceDiagram
    participant App as Third-Party App
    participant OAuth as OasisBio OAuth
    participant Bio as OasisBio API
    participant Oermos as Oermos SDK
    participant User as User Identity

    App->>OAuth: Authorization Request<br/>scope: context:read
    OAuth->>User: User Consent
    User-->>OAuth: Approve
    OAuth-->>App: Authorization Code
    App->>OAuth: Token Exchange
    OAuth-->>App: Access Token
    App->>Oermos: Initialize Client
    Oermos->>Bio: GET /api/context/:slug
    Bio-->>Oermos: Identity Context JSON
    Oermos-->>App: Typed Identity Object
    App->>App: Personalize Experience
```

---

## 📦 Component Communication

### REST API Pattern

```mermaid
graph LR
    A[Client] -->|HTTP/JSON| B[API Gateway]
    B -->|Route| C[Service A]
    B -->|Route| D[Service B]
    C -->|Query| E[(Database)]
    D -->|Query| E
```

### WebSocket Pattern (Real-time)

```mermaid
graph LR
    A[Client] <-->|WebSocket| B[Server]
    B -->|Publish| C[Redis]
    C -->|Subscribe| D[Worker]
```

---

## 🗄️ Data Models

### AMAR Engine Entity

```typescript
interface PhysicalEntity {
  aeid: string;           // Global unique ID
  metaclass: string[];    // Composed metaclasses
  geometry: {
    type: 'mesh' | 'sdf' | 'pointcloud';
    data: Buffer;
    bounds: BoundingBox;
  };
  physics: {
    mass: number;
    density: number;
    friction: number;
    restitution: number;
  };
  semantics: {
    category: string;
    attributes: Record<string, any>;
  };
}
```

### OasisBio Identity Context

```typescript
interface IdentityContext {
  identity: {
    name: string;
    slug: string;
    version: string;
  };
  abilities: Ability[];
  worlds: WorldContext[];
  relationships: Relationship[];
  dcos: DCOScript[];
}

interface Ability {
  name: string;
  proficiency: number;  // 0-100
  category: string;
  verified: boolean;
}
```

---

## 🔐 Security Architecture

### OAuth 2.0 + PKCE Flow

```mermaid
sequenceDiagram
    participant Client
    participant Auth as Authorization Server
    participant Token as Token Endpoint
    participant Resource as Resource Server

    Client->>Client: Generate code_verifier<br/>Generate code_challenge
    Client->>Auth: /authorize?code_challenge=...
    Auth->>Client: authorization_code
    Client->>Token: /token<br/>code + code_verifier
    Token->>Token: Verify code_challenge
    Token-->>Client: access_token
    Client->>Resource: API Request + access_token
    Resource-->>Client: Protected Resource
```

---

## 📊 Scalability Patterns

### Horizontal Scaling

```mermaid
graph TB
    LB[Load Balancer]
    subgraph "API Cluster"
        A[API Instance 1]
        B[API Instance 2]
        C[API Instance N]
    end
    subgraph "Data Layer"
        D[(Primary DB)]
        E[(Read Replica 1)]
        F[(Read Replica 2)]
    end
    G[Redis Cache]

    LB --> A
    LB --> B
    LB --> C
    A --> D
    A --> E
    B --> E
    C --> F
    A --> G
    B --> G
    C --> G
```

---

## 🔗 Integration Points

| Component | Integration Method | Protocol |
|-----------|-------------------|----------|
| AMAR-Engine ↔ AME-Scanner | CLI + Library | C++ ABI / Node-API |
| AMAR-Engine ↔ Tahoe | HTTP API | REST + JSON |
| AMAR-Engine ↔ AMAR-GENIS | Python Bindings | PyBind11 |
| OasisBio ↔ Oermos | NPM Package | TypeScript SDK |
| OasisBio ↔ OasisWaker | WebSocket | Real-time sync |
| OasisSDF ↔ Browser | WebGPU | WGSL Shaders |

---

## 🛠️ Technology Stack Summary

| Layer | Technologies |
|-------|-------------|
| **Frontend** | Next.js, React, TypeScript, Tailwind CSS, Three.js |
| **Backend** | Node.js, Python, Go, C++ |
| **Database** | PostgreSQL (Supabase), Redis |
| **AI/ML** | PyTorch, Transformers, OpenAI API |
| **3D/Graphics** | WebGPU, WebGL, Godot, OpenUSD |
| **Infrastructure** | Docker, Vercel, Cloudflare, Supabase |
| **Protocols** | OAuth 2.0, PKCE, OIDC, REST, WebSocket |

---

## 📚 Related Documentation

- [AMAR-Engine Architecture](./AMAR-Engine/README.md#architecture)
- [OasisBio API Reference](./OasisBio/api.md)
- [Metaclass Protocol](./Metaclass/README.md)
- [statuz Specification](https://github.com/Oasis-Company/statuz/blob/main/SPEC.md)
