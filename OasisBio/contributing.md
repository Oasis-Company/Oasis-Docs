# Contributing to OasisBio

## Development Setup

```bash
git clone https://github.com/Oasis-Company/OasisBio.git
cd OasisBio
npm install
cp .env.example .env
npx prisma db push && npx prisma generate
npm run dev
```

## Code Style

- TypeScript 5.4 strict mode
- Next.js App Router patterns
- Prisma ORM for database access
- Tailwind CSS for styling

## Testing

```bash
npm test
```

Uses Jest with fast-check for property-based testing.

## Areas for Contribution

- 🧠 **Nuwa AI** — Improved distillation algorithms
- 🔐 **OAuth** — Additional grant types and scopes
- 🎨 **UI** — Character editor improvements
- 📖 **Documentation** — Guides and tutorials
- 🧪 **Testing** — Test coverage expansion

## Questions?

Open an issue on [GitHub](https://github.com/Oasis-Company/OasisBio/issues).
