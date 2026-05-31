# AMAR Engine CLI Reference

The `ame` CLI is the primary interface for interacting with the AMAR Engine.

## Installation

```bash
cd AMAR-Engine
npm install && npm link
```

## Commands

### System Commands

| Command | Description |
|---------|-------------|
| `ame init [name]` | Initialize a new AME project |
| `ame status` | Display current engine status |

### Metaclass Commands

| Command | Description |
|---------|-------------|
| `ame metaclass register <name>` | Register a new metaclass definition |
| `ame metaclass list` | List all registered metaclasses |
| `ame metaclass compose <a> <b>` | Compose two metaclasses into a new one |

#### Example: Register and Compose

```bash
# Define a "Solid" metaclass
ame metaclass register Solid --properties "mass,density,hardness"

# Define a "Container" metaclass
ame metaclass register Container --properties "volume,capacity"

# Compose them into "Box"
ame metaclass compose Solid Container --name Box
```

### AEID Commands

| Command | Description |
|---------|-------------|
| `ame aeid generate` | Generate a new globally unique AEID |
| `ame aeid validate <id>` | Validate an AEID format and existence |
| `ame aeid register <id>` | Register an AEID to the global registry |
| `ame aeid query <id>` | Query metadata for a registered AEID |

#### Example: AEID Workflow

```bash
# Generate
ame aeid generate
# → aeid:oasis:7f3a2b1c-4d5e-6f7a-8b9c-0d1e2f3a4b5c

# Validate
ame aeid validate aeid:oasis:7f3a2b1c-4d5e-6f7a-8b9c-0d1e2f3a4b5c
# → ✓ Valid

# Register
ame aeid register aeid:oasis:7f3a2b1c-4d5e-6f7a-8b9c-0d1e2f3a4b5c

# Query
ame aeid query aeid:oasis:7f3a2b1c-4d5e-6f7a-8b9c-0d1e2f3a4b5c
```

### Skill Commands

| Command | Description |
|---------|-------------|
| `ame skill register <skill>` | Register a new skill specification |
| `ame skill execute <skill> <context>` | Execute a skill with given context |
| `ame skill list` | List all available skills |

## Global Flags

| Flag | Description |
|------|-------------|
| `--verbose` | Enable detailed output |
| `--config <path>` | Use custom configuration file |
| `--help` | Display help information |
