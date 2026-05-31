# Getting Started with AME Scanner

## Prerequisites

- **C++20** compatible compiler (GCC 10+, Clang 12+, MSVC 2019+)
- **CMake** 3.16+
- **Eigen** 3.4+

## Installation

```bash
# Clone the repository
git clone https://github.com/Oasis-Company/AME-Scanner.git
cd AME-Scanner

# Build
mkdir build && cd build
cmake ..
cmake --build . --config Release
```

## Quick Start

### Process a 3DGS File

```bash
# Basic usage
scanner-cli input_file.ply output.ssp

# With custom parameters
scanner-cli --epsilon 0.15 --min-pts 10 input_file.splat output.ssp

# Verbose mode
scanner-cli --verbose input_file.ply output.ssp
```

### Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--epsilon` | 0.1 | DBSCAN neighborhood radius |
| `--min-pts` | 5 | DBSCAN minimum points per cluster |
| `--verbose` | false | Enable detailed logging |

## Input Formats

| Format | Extension | Description |
|--------|-----------|-------------|
| PLY | `.ply` | Point cloud with splat attributes |
| Splat | `.splat` | Compact Gaussian splat format |

## Output

The scanner produces a **SpatialStructurePackage (.ssp)** file containing structured spatial data ready for the AME Admin pipeline.

## Next Steps

- 📖 Read the [full scanner documentation](https://github.com/Oasis-Company/AME-Scanner/blob/main/scanner.md)
- 🔧 Integrate with [AMAR-Engine](../AMAR-Engine/) for the full pipeline
- 🧠 Feed output to [Tahoe](../Tahoe/) for semantic understanding
