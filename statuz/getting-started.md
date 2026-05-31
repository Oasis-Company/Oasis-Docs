# Getting Started with statuz

## Installation

```bash
npm install -g @statuz/statuz
```

## Quick Start

### 1. Initialize

```bash
statuz init --agent my-agent --project my-project
```

This creates a `.statuz/statuz.yaml` file in your project.

### 2. Edit Your Status

```yaml
# .statuz/statuz.yaml
identity:
  name: my-agent
  version: "1.0"
role: research-assistant
goal: analyze market trends for Q3
progress:
  completed: 2
  total: 8
  percentage: 25
relations:
  - agent: data-collector
    type: depends-on
next_action: fetch Q2 earnings reports
```

### 3. Validate

```bash
statuz validate .statuz/statuz.yaml
```

### 4. Resume

```bash
statuz resume .statuz/statuz.yaml
```

## SDK Usage

```typescript
import { StatuzSDK } from "@statuz/sdk-ts";

const sdk = new StatuzSDK();
const status = sdk.load(".statuz/statuz.yaml");
console.log(status.identity.name);
console.log(status.progress.percentage);
```

## MCP Integration

```json
{
  "mcpServers": {
    "statuz": {
      "command": "npx",
      "args": ["@statuz/mcp-server"]
    }
  }
}
```

## VS Code Extension

Search "Statuz" in the VS Code Extensions marketplace for in-editor validation and tree view.

## Next Steps

- 📖 Read the [full specification](https://github.com/Oasis-Company/statuz/blob/main/SPEC.md)
- 🗺️ Check the [roadmap](https://github.com/Oasis-Company/statuz/blob/main/ROADMAP.md)
- 🤝 Read [governance](https://github.com/Oasis-Company/statuz/blob/main/GOVERNANCE.md) guidelines
