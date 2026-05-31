# Getting Started with OasisSDF

## Prerequisites

- A **WebGPU-capable** browser (Chrome 113+, Edge 113+, Firefox Nightly)
- **Node.js** 18+

## Installation

```bash
npm install oasissdf
```

## Quick Start

```html
<!DOCTYPE html>
<html>
<head>
  <title>OasisSDF Demo</title>
</head>
<body>
  <canvas id="gl"></canvas>
  <script type="module">
    import { Engine, SDFObject } from 'oasissdf';

    const engine = new Engine({
      canvas: document.getElementById('gl')
    });

    // Add a sphere
    const sphere = new SDFObject({
      type: 1,
      pos: [0, 0, -5],
      radius: 1.0
    });
    engine.addObject(sphere);

    // Animate
    function frame() {
      sphere.pos[0] = Math.sin(Date.now() * 0.001) * 2;
      engine.render();
      requestAnimationFrame(frame);
    }
    frame();
  </script>
</body>
</html>
```

## Object Types

| Type | ID | Parameters |
|------|----|------------|
| Sphere | 1 | `radius` |
| Box | 2 | `size` [w, h, d] |
| Torus | 3 | `radius`, `tube` |
| Cylinder | 4 | `radius`, `height` |
| Cone | 5 | `radius`, `height` |

## Boolean Operations

```typescript
// Union (default)
engine.addObject(a);
engine.addObject(b);

// Intersection
const obj = new SDFObject({ type: 'intersection', children: [a, b] });

// Subtraction
const obj = new SDFObject({ type: 'subtraction', children: [a, b] });
```

## Next Steps

- 📖 Explore the [examples](https://github.com/Oasis-Company/OasisSDF/tree/main/examples)
- 🧬 Define objects with [Metaclass](../Metaclass/) properties
- 🏗️ Integrate with [AMAR-Engine](../AMAR-Engine/)
