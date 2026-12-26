# VizDL Specification (Version 1.2)

VizDL (Visual Design Language) is a declarative format for describing 3D shapes, physical materials, and animations using structured TOML files.

This repository shares the Version 1.2 specification of the file schemas and the ideas behind the model. Version 1.1 is preserved on the `v1.1` branch and tag.

---

## What is VizDL?

VizDL describes 3D scenes using a few foundational concepts:

1. **Curves Defined by Curvature**: Instead of placing control points, curves are described by how much they bend along their length. A straight line has zero curvature, a circle has constant curvature, and a spiral bends progressively.
2. **Surfaces from Curves**: 3D shapes are created either by sweeping a 2D profile along a curve or by revolving it around an axis.
3. **Materials as Oscillator Modes**: Rather than picking arbitrary RGB colors or `is_metal` flags, a material is defined as a short list of damped harmonic oscillator modes (`natural_energy`, `damping`, `strength`) — the same second-order transfer function used in vibrations and analog filters — plus optional `temperature` and `[scattering]`, and surface `roughness`. Every passive mode bank stays causal and conserves energy ($R + T + A = 1$).
4. **Light as Hot Matter**: Light is emitted by objects whose `temperature` is high enough to radiate visible energy via Planck's law, weighted by each material's spectral emissivity, rather than through standalone light entities.
5. **Animation Through Four Core Motions**: Movement is organized into four basic types: sweeping along a path, revolving around an axis, morphing between shapes, and changing a material's temperature.
6. **Clear Identifiers**: Every curve, material, mesh, object, and animation has a mandatory `name` so parts can reference one another reliably.

---

## Repository Structure

- **[`SPECIFICATION.md`](SPECIFICATION.md)**: The full TOML schema specification with all fields, types, and defaults.
- **[`PRINCIPLES.md`](PRINCIPLES.md)**: An explanation of the mathematical and physical ideas behind the model.
- **[`docs/`](docs/)**: Guides covering each part of a VizDL project:
  - [`docs/profiles.md`](docs/profiles.md): Defining curves and cross-sections.
  - [`docs/materials.md`](docs/materials.md): Defining oscillator modes, temperature, scattering, and roughness.
  - [`docs/meshes.md`](docs/meshes.md): Creating 3D shapes by sweep or revolution.
  - [`docs/objects.md`](docs/objects.md): Assembling meshes into composite objects.
  - [`docs/animations.md`](docs/animations.md): Setting up motion, morphing, and temperature changes.
  - [`docs/scenes.md`](docs/scenes.md): Putting objects, cameras, and timelines into a scene.
- **[`examples/`](examples/)**: Sample project files showing how everything connects together.

---

## Project Layout

A standard VizDL project organizes files with a global physical configuration and modular subdirectories:

```
project/
├── visual.toml   # Global physical domain bounds for modes, roughness, temperature, and scattering
├── profiles/     # 2D cross-sections and 3D paths
├── materials/    # Oscillator-mode physical material definitions
├── meshes/       # 3D shapes made by sweep or revolve
├── objects/      # Assemblies of meshes with positions and scales
├── animations/   # Motion paths, rotations, morphs, and temperature changes
└── scenes/       # Timelines, cameras, and placed objects
```

---

## Quick Example: A Glowing Orb in Orbit

Here is how a simple project looks across the files:

### 1. `profiles/circle.toml`
A closed circle with curvature 1.0 (radius 1.0):
```toml
name = "circle"
start_point = [1.0, 0.0, 0.0]
curvature = 1.0
```

### 2. `materials/hot_beacon.toml`
A broadband damped plasma glowing at 5778 K:
```toml
name = "hot_beacon"
roughness = 0.25
temperature = 5778.0      # Thermal radiation spectrum in Kelvin

[[modes]]
natural_energy = 0.0           # Free electrons (no restoring spring)
damping = 2.0             # Broadband absorption / emission (eV)
strength = 4.0            # Coupling strength (eV^2)
```

### 3. `meshes/sphere.toml`
Revolves the circle around the Z axis to form a sphere:
```toml
name = "sphere"
surface = "circle"
material = "hot_beacon"

[path]
mode = "revolve"
axis = "z"
angle = 360.0
```

### 4. `objects/beacon.toml`
Creates an object from the sphere mesh:
```toml
name = "beacon"

[[components]]
name = "core"
mesh = "sphere"
scale = 1.5
```

### 5. `animations/orbital_spin.toml`
Spins the object in a circle around the Y axis:
```toml
name = "orbital_spin"
duration = 8.0
loop = true

[motion]
mode = "revolve"
axis = "y"
angle = 360.0
offset = 4.0
```

### 6. `scenes/main.toml`
Places the beacon in the scene with a camera. Because the beacon's material has `temperature = 5778.0`, it acts as its own light source:
```toml
name = "main"
duration = 8.0
fps = 60.0
loop = true

[camera]
position = [0.0, 5.0, 10.0]
target = [0.0, 0.0, 0.0]
fov = 45.0

[[objects]]
name = "beacon_instance"
object = "beacon"
animation = "orbital_spin"
```

---

## License

VizDL Specification Version 1.2 is shared under the [MIT License](LICENSE).
