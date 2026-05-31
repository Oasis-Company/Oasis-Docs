# Getting Started with AMAR Engine

## Prerequisites

- **Node.js** 18+
- **npm** 9+

## Installation

```bash
# Clone the repository
git clone https://github.com/Oasis-Company/AMAR-Engine.git
cd AMAR-Engine

# Install dependencies
npm install

# (Optional) Link CLI globally
npm link
```

## Quick Start

### 1. Initialize a Project

```bash
ame init my-virtual-world
cd my-virtual-world
```

### 2. Register a Metaclass

```bash
# Register a "Container" metaclass that allows holding liquid
ame metaclass register Container --properties "volume,capacity,contents"

# Register a "Liquid" metaclass
ame metaclass register Liquid --properties "viscosity,temperature,color"
```

### 3. Compose Metaclasses

```bash
# Create a "Glass" by composing Container + Liquid
ame metaclass compose Container Liquid --name Glass
```

### 4. Generate an AEID

```bash
ame aeid generate
# Output: aeid:oasis:7f3a2b1c-4d5e-6f7a-8b9c-0d1e2f3a4b5c
```

### 5. Run the UI Dev Server

```bash
npm run ui:dev
```

## Build for Production

```bash
npm run build
```

## Development

### Project Structure

| Path | Description |
|------|-------------|
| `src/core/` | Core engine modules — Metaclass, Skills, AEID |
| `src/scanner/` | Integration with AME-Scanner |
| `docs/` | Extended documentation |
| `DESIGN_SYSTEM.md` | UI design system specification |

### Testing

```bash
npm test
```

## Next Steps

- 📖 Read the [full architecture overview](README.md#architecture)
- 🔧 Explore [Metaclass](../Metaclass/) for the ontological framework
- 👁️ Set up [AME-Scanner](../AME-Scanner/) for 3DGS input
- 🧠 Configure [Tahoe](../Tahoe/) for semantic understanding
