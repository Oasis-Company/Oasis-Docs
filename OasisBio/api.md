# OasisBio API Reference

## Base URL

```
https://oasisbio.oasiscompany.org
```

## Authentication

OasisBio supports two authentication methods:

### 1. Supabase Auth (User sessions)

```bash
curl -H "Authorization: Bearer <supabase_token>" \
  https://oasisbio.oasiscompany.org/api/bios
```

### 2. OAuth 2.0 + PKCE (Third-party apps)

```
GET /api/oauth/authorize
GET /api/oauth/token
GET /api/oauth/userinfo
GET /api/oauth/jwks
```

## Endpoints

### Identity Context (Machine-Readable)

```bash
# Get identity context by slug
GET /api/context/:slug

# Response
{
  "identity": { "name": "...", "slug": "..." },
  "abilities": [...],
  "worlds": [...],
  "relationships": [...]
}
```

### Bio CRUD

```bash
GET    /api/bios          # List all bios
GET    /api/bios/:id      # Get a bio
POST   /api/bios          # Create a bio
PUT    /api/bios/:id      # Update a bio
DELETE /api/bios/:id      # Delete a bio
```

### Nuwa AI Pipeline

```bash
POST /api/nuwa/distill    # Run AI distillation
GET  /api/nuwa/status/:id # Check distillation status
```

### OAuth Provider

```bash
GET  /api/oauth/authorize  # Authorization endpoint
POST /api/oauth/token      # Token exchange
GET  /api/oauth/userinfo   # User info
GET  /api/oauth/jwks       # JSON Web Key Set
```

## Scopes

| Scope | Description |
|-------|-------------|
| `context:read` | Read identity context data |
| `context:write` | Modify identity context |
| `profile:read` | Read profile information |

## Rate Limiting

Standard rate limits apply. See [contributing guide](contributing.md) for details.
