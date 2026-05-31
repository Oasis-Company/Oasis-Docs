# 📖 Oasis Company — Glossary

A comprehensive glossary of terms, acronyms, and concepts used across the Oasis ecosystem.

---

## A

### AEID (Aether Entity Identifier)
A globally unique identifier assigned to every scene and asset in the AMAR Engine ecosystem. Enables worldwide registration and tracking of virtual entities.

### AME (AMAR Engine)
The central orchestrating engine of the Oasis ecosystem. A next-generation 3D engine that generates virtual worlds from natural language and real-world captures.

### AME-Admin
The AI agent that orchestrates and manages the AMAR Engine. Acts as the "Normalization Center" in the Triple-Path Architecture.

### AME-Scanner
The "kinetic sensory organ" of AMAR Engine. Converts Gaussian Splatting (3DGS) radiance fields into structured geometric primitives.

### AME-Rector
The scene understanding and reconstruction component. Uses SAM3 and SpatialLM to generate structured scene layouts.

### ASI-Evolve
An autonomous research framework that closes the loop between knowledge, hypothesis, experiment, and analysis.

---

## B

### Biosurf
A machine-oriented browser/proxy system built in Rust for automated web data acquisition by APIs, crawlers, and AI agents.

---

## C

### COLMAP
Structure-from-Motion and Multi-View Stereo pipeline for 3D reconstruction from photographs.

### Compression Compatibility
A concept in the Metaclass system where reality is determined by the compatibility of compression models (measured via Minimum Description Length).

---

## D

### DBSCAN
Density-Based Spatial Clustering of Applications with Noise. Used by AME-Scanner to segment continuous 3DGS fields into structural blocks.

### DCOS (Decision Core Operating Scripts)
Core operating scripts in OasisBio that define decision-making frameworks and cognitive patterns.

### Distinction Operator
In the Metaclass system, an operator that partitions the Ground Continuum to create objects. Objects emerge when compression models partition the field.

---

## E

### EME World (.emewd)
A binary format for exporting AMAR Engine worlds, optimized for AI training and simulation.

---

## G

### Genesis
A universal physics platform for robotics and embodied AI. AMAR-GENIS is a fork of Genesis customized for the AME ecosystem.

### Godot
An open-source 2D/3D game engine. NeoGodot is a fork customized for the Oasisverse.

### Ground Continuum
In the Metaclass system, the undifferentiated continuous field that serves as the base state of reality.

---

## H

### Heya
A multi-agent AI playground where ideas collide, roles debate, and conversations evolve into decisions.

### HY-World-2.0
Tencent's multi-modal world model for reconstructing, generating, and simulating 3D worlds.

---

## M

### Metaclass
A protocol for ontological evolution where properties are composed rather than inherited. Objects are defined by what they can do, not by class hierarchy.

### MPM (Material Point Method)
A physics solver in Genesis/AMAR-GENIS for simulating deformable materials and fluids.

---

## N

### NeoGodot
A fork of the Godot Engine customized by Oasis Company for the Oasisverse metaverse.

### Normalization Center
The AME Admin component that collapses data from three heterogeneous paths (3DGS, Media, LLM) into a single physical entity.

### Nuwa AI
The cognitive framework distillation system in OasisBio that helps AI understand user identity context.

---

## O

### OasisBio
An open identity context infrastructure for the AI era. Users create identity profiles once and use them everywhere.

### OasisDGM (Darwin Gödel Machine)
A self-improving system that iteratively modifies its own code and validates changes using coding benchmarks.

### OasisPCS (Point Cloud Segmentation)
A fork of SAM 3 for segmenting anything with concepts in images and videos.

### OasisSDF
A WebGPU library for Signed Distance Fields, enabling massive dynamic 3D scenes with zero draw call overhead.

### Oasisverse
The decentralized metaverse ecosystem being built by Oasis Company.

### OasisWaker
A CLI tool for contributing cloud resources to the OasisBio decentralized network.

### Oermos
The unified communication layer for the Oasis ecosystem, providing type-safe access to OasisBio identity data.

### OpenUSD
Universal Scene Description — Pixar's open-source framework for 3D scene interchange.

---

## P

### PCA (Principal Component Analysis)
Used by AME-Scanner for curvature analysis and normal estimation in surface extraction.

### PKCE (Proof Key for Code Exchange)
An OAuth 2.0 extension used by OasisBio for secure authorization flows.

---

## S

### SAM 3 (Segment Anything with Concepts)
Meta's unified foundation model for promptable segmentation handling 270K+ unique concepts.

### SDF (Signed Distance Field)
A mathematical representation of shapes where each point stores the distance to the nearest surface. Used by OasisSDF for procedural 3D rendering.

### Skills API
A RESTful-style specification in AMAR Engine allowing AI to guide scene and asset construction.

### SpatialLM
A 3D large language model for structured indoor modeling from point clouds.

### SSP (SpatialStructurePackage)
The output format from AME-Scanner containing structured spatial data (bounding boxes, entities, relationships).

### statuz
An AI Agent Runtime Status Protocol providing situated alignment between agents and human principals.

---

## T

### Tahoe
A fork of SpatialLM customized for the AMAR Engine ecosystem with AME-specific JSON output and semantic domain mapping.

### Thoth
An AI-powered dream journal that analyzes dream imagery and emotions.

### Triple-Path Architecture
The AMAR Engine architecture that converges 3DGS spatial data, multimodal media input, and LLM semantic coding into a single physical entity.

---

## W

### Wallfacer
An autonomous engineering platform that works across chat, specs, tasks, and code levels with configurable agent autonomy.

### WebGPU
A modern web graphics API providing low-level access to GPU capabilities. Used by OasisSDF for high-performance rendering.

### WGSL (WebGPU Shading Language)
The shading language used by WebGPU and OasisSDF for GPU compute and rendering.

---

## 3

### 3DGS (3D Gaussian Splatting)
A rendering technique representing 3D scenes as a collection of 3D Gaussians. AME-Scanner converts 3DGS data into structured geometric primitives.

---

## Related Documentation

- [System Architecture](./ARCHITECTURE.md)
- [AMAR-Engine Documentation](./AMAR-Engine/)
- [OasisBio Documentation](./OasisBio/)
- [Metaclass Protocol](./Metaclass/)
