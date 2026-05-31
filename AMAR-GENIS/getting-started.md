# Getting Started with AMAR-GENIS

## Prerequisites

- **Python** >=3.10, <3.14
- **CUDA** (for GPU acceleration)

## Installation

### Via pip

```bash
pip install genesis-world
```

### From Source

```bash
git clone https://github.com/Oasis-Company/AMAR-GENIS.git
cd AMAR-GENIS
pip install -e ".[dev]"
```

### Via uv

```bash
git clone https://github.com/Oasis-Company/AMAR-GENIS.git
cd AMAR-GENIS
uv sync
uv pip install torch --index-url https://download.pytorch.org/whl/cu126
```

### Docker

```bash
docker pull ghcr.io/Genesis-Embodied-AI/genesis:latest
```

## Quick Start

```python
import genesis as gs

# Initialize with GPU backend
gs.init(backend=gs.gpu)

# Create a scene
scene = gs.Scene()

# Add a rigid body
body = scene.add_entity(
    gs.morphs.Plane(),
    surface=gs.surfaces.Rough(color=(0.5, 0.5, 0.5))
)

# Build and run
scene.build()
```

## Supported Formats

| Format | Type | Description |
|--------|------|-------------|
| MJCF | Robot | MuJoCo XML format |
| URDF | Robot | Unified Robot Description Format |
| .obj | Mesh | Wavefront OBJ |
| .glb | Mesh | glTF Binary |
| .ply | Mesh | Polygon File Format |
| .stl | Mesh | Stereolithography |

## Next Steps

- 📖 Read the [Genesis documentation](https://genesis-world.readthedocs.io)
- 🧬 Explore [Metaclass](../Metaclass/) for physical property definitions
- 🏗️ Connect with [AMAR-Engine](../AMAR-Engine/) for the full pipeline
