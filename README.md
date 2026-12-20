# VizDL Specification (Version 1.1)

VizDL (Visual Design Language) is a declarative format for describing 3D shapes, physical materials, and animations using structured TOML files.

This repository shares the Version 1.1 specification of the file schemas and the ideas behind the model.

---

## What is VizDL?

VizDL describes 3D scenes using a few foundational concepts:

1. **Curves Defined by Curvature**: Instead of placing control points, curves are described by how much they bend along their length. A straight line has zero curvature, a circle has constant curvature, and a spiral bends progressively.
2. **Surfaces from Curves**: 3D shapes are created either by sweeping a 2D profile along a curve or by revolving it around an axis.
3. **Materials from a 7-Parameter Physical Model**: Rather than picking arbitrary RGB colors or `is_metal` flags, materials are defined in physical units by seven parameters (`plasma_energy`, `electron_damping`, `refractive_index`, `energy_gap`, `roughness`, `scattering`, and optional `excitation`) bounded by `visual.toml`. A single complex dielectric function unifies conductors and dielectrics while conserving energy ($R + T + A = 1$).
4. **Light as Glowing Matter**: Light is emitted directly by objects whose materials have an excitation value greater than zero, rather than through standalone light entities.
5. **Animation Through Four Core Motions**: Movement is organized into four basic types: sweeping along a path, revolving around an axis, morphing between shapes, and changing a material's glow.
6. **Clear Identifiers**: Every curve, material, mesh, object, and animation has a mandatory `name` so parts can reference one another reliably.

---

## Repository Structure

- **[`SPECIFICATION.md`](SPECIFICATION.md)**: The full TOML schema specification with all fields, types, and defaults.
- **[`PRINCIPLES.md`](PRINCIPLES.md)**: An explanation of the mathematical and physical ideas behind the model.
- **[`docs/`](docs/)**: Guides covering each part of a VizDL project:
  - [`docs/profiles.md`](docs/profiles.md): Defining curves and cross-sections.
  - [`docs/materials.md`](docs/materials.md): Defining materials and physical properties.
  - [`docs/meshes.md`](docs/meshes.md): Creating 3D shapes by sweep or revolution.
  - [`docs/objects.md`](docs/objects.md): Assembling meshes into composite objects.
  - [`docs/animations.md`](docs/animations.md): Setting up motion, morphing, and glow effects.
  - [`docs/scenes.md`](docs/scenes.md): Putting objects, cameras, and timelines into a scene.
- **[`examples/`](examples/)**: Sample project files showing how everything connects together.

---

## Project Layout

A standard VizDL project organizes files with a global physical configuration and modular subdirectories:

```
project/
├── visual.toml   # Global physical domain bounds (plasma_energy, electron_damping, refractive_index, energy_gap, roughness, scattering, excitation)
├── profiles/     # 2D cross-sections and 3D paths
├── materials/    # Physical material definitions
├── meshes/       # 3D shapes made by sweep or revolve
├── objects/      # Assemblies of meshes with positions and scales
├── animations/   # Motion paths, rotations, and glow changes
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

### 2. `materials/luminescent_crystal.toml`
A clear, smooth dielectric with a glowing excitation value:
```toml
name = "luminescent_crystal"
plasma_energy = 0.0       # Insulator (no free-electron plasma)
electron_damping = 0.0    # No free-electron Drude damping
refractive_index = 1.51   # Optical glass refractive index (eps_inf = n^2 ~ 2.28)
energy_gap = 9.0          # Wide gap in eV (transparent across visible spectrum)
roughness = 0.05          # Smooth surface
scattering = 0.0          # Clear bulk medium (no volumetric scattering)
excitation = 0.80         # Emits light
```

### 3. `meshes/sphere.toml`
Revolves the circle around the Z axis to form a sphere:
```toml
name = "sphere"
surface = "circle"
material = "luminescent_crystal"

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
Places the beacon in the scene with a camera. Because the beacon's material has `excitation = 0.80`, it acts as its own light source:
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

VizDL Specification Version 1.1 is shared under the [MIT License](LICENSE).
