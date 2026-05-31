# Getting Started with OasisBio

## Prerequisites

- **Node.js** 18+
- **npm** 9+
- A **Supabase** project
- A **Cloudflare R2** bucket

## Installation

```bash
git clone https://github.com/Oasis-Company/OasisBio.git
cd OasisBio
npm install
```

## Configuration

```bash
cp .env.example .env
```

Edit `.env` with your Supabase and Cloudflare credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
CLOUDFLARE_R2_ACCOUNT_ID=your-account-id
CLOUDFLARE_R2_ACCESS_KEY=your-access-key
CLOUDFLARE_R2_SECRET_KEY=your-secret-key
CLOUDFLARE_R2_BUCKET=your-bucket-name
```

## Database Setup

```bash
# Push schema to Supabase
npx prisma db push
npx prisma generate

# Run SQL setup scripts in Supabase SQL Editor
# (7 scripts in scripts/db/)
```

## Run Development Server

```bash
npm run dev
```

Access at `http://localhost:3000`.

## API Usage

### Machine-Readable Identity Context

```bash
curl https://oasisbio.oasiscompany.org/api/context/:slug
```

Returns structured JSON identity profile.

### OAuth 2.0 "Continue with Oasis"

```javascript
// Authorization URL
const authUrl = `https://oasisbio.oasiscompany.org/api/oauth/authorize?client_id=YOUR_ID&redirect_uri=YOUR_URI&response_type=code&scope=context:read&code_challenge=YOUR_CHALLENGE&code_challenge_method=S256`;
```

## Next Steps

- 📖 Read the [technical reference](https://github.com/Oasis-Company/OasisBio/tree/main/docs)
- 🔌 Integrate with [Oermos](../Oermos/) for type-safe API access
- 🌐 Contribute cloud resources via [OasisWaker](../OasisWaker/)
