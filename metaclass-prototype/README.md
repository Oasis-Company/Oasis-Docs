# metaclass-prototype

> **Cross-language reference implementation** of the Metaclass concept — Standardized object definitions for the Metaverse.

[![C++](https://img.shields.io/badge/C++-00599C?logo=c%2B%2B&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)
[![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)
[![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)
[![Swift](https://img.shields.io/badge/Swift-FA7343?logo=swift&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)
[![MIT](https://img.shields.io/badge/License-MIT-green)](https://github.com/Oasis-Company/metaclass-prototype)

---

## Overview

A cross-language reference implementation demonstrating the Metaclass concept. Each implementation defines a Metaclass template with sample objects (Grass, Water) with distinct attributes and behaviors, proving that standardized object definitions enable consistent interaction across virtual environments and programming languages.

## Supported Languages

| Language | Path | Status |
|----------|------|--------|
| C++ | `cpp/` | ✅ |
| Java | `java/` | ✅ |
| Python | `Python/` | ✅ |
| Rust | `rust/` | ✅ |
| Swift | `Swift/` | ✅ |
| TypeScript | `typescript/` | ✅ |

## Sample Objects

### Grass
| Property | Type | Description |
|----------|------|-------------|
| height | float | Current growth height |
| color | string | Visual color |
| density | int | Blades per unit area |
| growth | float | Growth rate |
| interactions | list | Interactions with other objects |

### Water
| Property | Type | Description |
|----------|------|-------------|
| state | enum | liquid/solid/gas |
| temperature | float | Current temperature |
| flow | vector | Flow direction and speed |
| evaporation | float | Evaporation rate |
| freezing | float | Freezing point |

## Quick Start

```bash
# C++
cd cpp/ && g++ main.cpp grass.cpp water.cpp -o metaclass && ./metaclass

# Python
cd Python/ && python main.py

# Rust
cd rust/ && cargo run
```

## Ecosystem Integration

| Repository | Relationship |
|------------|-------------|
| [Metaclass](../Metaclass/) | Theoretical protocol specification |
| [AMAR-Engine](../AMAR-Engine/) | Engine implementing Metaclass |
| [OasisSDF](../OasisSDF/) | Rendering Metaclass objects |

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/metaclass-prototype)
