# AME Scanner

> **The kinetic sensory organ of AMAR Engine** — Converts Gaussian Splatting radiance fields into structured geometric primitives.

[![C++](https://img.shields.io/badge/C++-00599C?logo=c%2B%2B&logoColor=white)](https://github.com/Oasis-Company/AME-Scanner)
[![CMake](https://img.shields.io/badge/CMake-064F8C?logo=cmake&logoColor=white)](https://github.com/Oasis-Company/AME-Scanner)
[![MIT](https://img.shields.io/badge/License-MIT-green)](https://github.com/Oasis-Company/AME-Scanner)

---

## Overview

AME Scanner is the **autonomous sensory component** of the AMAR Engine ecosystem. It converts raw Gaussian Splatting (3DGS) radiance fields into structured spatial data, serving as the critical input layer for the AME Admin's normalization pipeline.

## Architecture

```
3DGS File (.ply/.splat)
        │
        ▼
┌───────────────────┐
│   FieldLoader      │  Load & parse 3DGS data
└─────────┬─────────┘
          ▼
┌───────────────────┐
│ DensityAnalyzer    │  Spatial density analysis
└─────────┬─────────┘
          ▼
┌───────────────────┐
│   DBSCAN          │  Clustering into structural blocks
└─────────┬─────────┘
          ▼
┌───────────────────┐
│SurfaceExtractor   │  PCA-based curvature & surface extraction
└─────────┬─────────┘
          ▼
┌───────────────────┐
│ SpatialGraph      │  Topology: adjacency, containment, position
└─────────┬─────────┘
          ▼
  SpatialStructurePackage (.ssp)
```

### Core Functions

| Function | Description |
|----------|-------------|
| **3DGS Data Loading** | Supports `.ply` and `.splat` formats; extracts position, color, opacity, scale, rotation |
| **Spatial Density Analysis** | Continuous density approximation, thresholding, statistics |
| **DBSCAN Clustering** | Segments continuous fields into candidate structural blocks |
| **Surface Candidate Extraction** | PCA-based curvature analysis, normal estimation, connected region grouping |
| **Spatial Relationship Graph** | Generates topology (adjacency, containment, relative position) in DOT format |

### Tech Stack

- **Language**: C++20
- **Math**: Eigen (linear algebra)
- **Build**: CMake
- **License**: MIT

## Output Format

The scanner produces a **SpatialStructurePackage (SSP)** containing:

- Scene bounding box (OBB)
- Entities with unique IDs
- Relationships with confidence scores
- Metadata

## Ecosystem Integration

| Repository | Relationship |
|------------|-------------|
| [AMAR-Engine](../AMAR-Engine/) | Central orchestrator — receives SSP data |
| [AME-rector](../AME-rector/) | Scene reconstruction — uses Scanner output |
| [Tahoe](../Tahoe/) | Semantic understanding — processes Scanner's spatial data |

## Repository Structure

```
AME-Scanner/
├── scanner-core/     # Core algorithms
├── scanner-cli/      # Offline CLI tool
├── include/          # C++ headers
├── src/              # Implementation
├── tests/            # Test suite
├── CMakeLists.txt     # Build configuration
└── scanner.md         # Detailed documentation
```

## Links

- 🔗 [GitHub Repository](https://github.com/Oasis-Company/AME-Scanner)
- 📖 [Scanner Documentation](https://github.com/Oasis-Company/AME-Scanner/blob/main/scanner.md)
