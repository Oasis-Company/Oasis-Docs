# Contributing to statuz

## Development Setup

```bash
git clone https://github.com/Oasis-Company/statuz.git
cd statuz
npm install
```

## Repository Structure

```
statuz/
├── packages/     # Monorepo packages (CLI, SDK, MCP Server, VS Code)
├── docs/         # Documentation
├── examples/     # Usage examples
├── scripts/      # Build utilities
├── skills/       # Agent skills
├── SPEC.md       # Core specification
├── ROADMAP.md    # Development roadmap
└── GOVERNANCE.md # Governance model
```

## Code Style

- TypeScript strict mode
- Follow existing patterns in `packages/`
- JSON Schema for validation rules

## Testing

```bash
npm test
```

## Governance

See [GOVERNANCE.md](https://github.com/Oasis-Company/statuz/blob/main/GOVERNANCE.md) for decision-making processes.

## Questions?

Open an issue on [GitHub](https://github.com/Oasis-Company/statuz/issues).
