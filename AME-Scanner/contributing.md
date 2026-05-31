# Contributing to AME Scanner

## Development Setup

```bash
git clone https://github.com/Oasis-Company/AME-Scanner.git
cd AME-Scanner
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Debug
cmake --build .
```

## Code Style

- **C++20** standard
- Follow existing patterns in `scanner-core/`
- Use Eigen types for linear algebra operations

## Testing

```bash
cd build
cmake --build . --target tests
ctest --output-on-failure
```

## Areas for Contribution

- 🔍 **New File Format Support** — Add support for additional 3DGS formats
- 📊 **Improved Clustering** — Enhanced DBSCAN or alternative algorithms
- ⚡ **Performance** — GPU acceleration for density analysis
- 📖 **Documentation** — Tutorials and examples

## Questions?

Open an issue on [GitHub](https://github.com/Oasis-Company/AME-Scanner/issues).
