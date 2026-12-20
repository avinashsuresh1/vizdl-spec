# VizDL TOML Schema Specification (Version 1.1)

The complete declarative TOML specification for VizDL (Visual Design Language) Version 1.1.

---

## 0. Physical Domain Configuration (`visual.toml`)

Defines the global physical scale boundaries for condensed-matter properties within a VizDL workspace.
Material properties are declared in their canonical physical units (`eV`, `m^-1`, or dimensionless). Implementations use `visual.toml` bounds for domain validation and, when needed internally, to map physical values $x$ into dimensionless intervals $[0.0, 1.0]$:

$$u = \frac{x - \min}{\max - \min} \iff x = \min + u \cdot (\max - \min)$$

### 0.1 Schema
```toml
name = "<string>"                 # Optional. Configuration name (default: "VisualWorld").
description = "<string>"          # Optional. Description of physical domain scale.

[properties.plasma_energy]        # Free-electron plasma energy domain (hbar * omega_p)
min = <f64>                       # Minimum plasma energy in eV (default: 0.0 eV, insulators).
max = <f64>                       # Maximum plasma energy in eV (default: 20.0 eV, dense metals).

[properties.electron_damping]     # Electronic collision / Drude damping rate domain (hbar * gamma)
min = <f64>                       # Minimum damping energy in eV (default: 0.0 eV, lossless).
max = <f64>                       # Maximum damping energy in eV (default: 5.0 eV, strongly damped conductors).

[properties.refractive_index]     # High-frequency bound-electron refractive index domain (n = sqrt(eps_inf))
min = <f64>                       # Minimum refractive index (default: 1.0, vacuum).
max = <f64>                       # Maximum refractive index (default: 5.0, high-index media).

[properties.energy_gap]           # Interband / absorption onset energy domain
min = <f64>                       # Minimum energy gap in eV (default: 0.0 eV, gapless).
max = <f64>                       # Maximum energy gap in eV (default: 10.0 eV, deep-UV insulators).

[properties.roughness]            # Microfacet surface roughness domain
min = <f64>                       # Minimum RMS slope alpha (default: 0.0, specular mirror).
max = <f64>                       # Maximum RMS slope alpha (default: 1.0, rough matte surface).

[properties.scattering]           # Bulk volumetric scattering coefficient domain
min = <f64>                       # Minimum scattering coefficient in m^-1 (default: 0.0, clear medium).
max = <f64>                       # Maximum scattering coefficient in m^-1 (default: 1000.0, opaque bulk).

[properties.excitation]           # Resonant electronic excitation domain
min = <f64>                       # Minimum fractional population (default: 0.0, ground state).
max = <f64>                       # Maximum fractional population (default: 1.0, complete population inversion).
```

### 0.2 Standard Physical Defaults
Implementations MUST define clearly labelled code-level defaults. When a `visual.toml` configuration file is present at the workspace root, its values strictly override these defaults:

| Property | Default Min | Default Max | Physical Unit | Physical Scale Meaning |
| :--- | :--- | :--- | :--- | :--- |
| `plasma_energy` | `0.0` | `20.0` | $\text{eV}$ | Free-electron plasma energy $\hbar\omega_p$: insulators ($0\text{ eV}$) to dense metals (Ag/Au $\approx 9\text{ eV}$, Al $\approx 15.8\text{ eV}$) |
| `electron_damping` | `0.0` | `5.0` | $\text{eV}$ | Collision rate $\hbar\gamma$: ideal lossless ($0\text{ eV}$), Ag/Au ($0.02\text{–}0.07\text{ eV}$), lossy metals (Ti/Fe) higher |
| `refractive_index` | `1.0` | `5.0` | dimensionless | Background refractive index $n = \sqrt{\epsilon_\infty}$ (squared internally to $\epsilon_\infty = n^2$): vacuum ($1.0$), glass ($\approx 1.51$), diamond ($\approx 2.417$), noble-metal $d$-bands ($\approx 1.92\text{–}3.13$) |
| `energy_gap` | `0.0` | `10.0` | $\text{eV}$ | Interband / absorption onset $E_g$: gapless ($0\text{ eV}$), Au ($\approx 2.4\text{ eV}$), diamond ($5.5\text{ eV}$), quartz ($\approx 9.0\text{ eV}$) |
| `roughness` | `0.0` | `1.0` | dimensionless | Microfacet RMS slope $\alpha$: specular mirror ($0.0$) to rough diffuse-like surface ($1.0$) |
| `scattering` | `0.0` | `1000.0` | $\text{m}^{-1}$ | Bulk volumetric scattering $\sigma_s$: optically clear ($0.0$) to opaque ceramics and plastics |
| `excitation` | `0.0` | `1.0` | dimensionless | Fractional population $N_{\text{excited}} / N_{\text{total}}$: ground ($0.0$) to inversion ($1.0$) |

---

## 1. Profiles (`profiles/*.toml`)

Defines 2D cross-sections, 3D trajectory paths, or 1D/2D timing curves via intrinsic curvature polynomials:
$$\kappa(s) = \sum_{k=0}^n a_k s^k$$

### 1.1 Single-Curve Schema
```toml
name = "<string>"                 # Required. Unique profile identifier.
description = "<string>"          # Optional.
start_point = [<f64>, <f64>, <f64>] # Required. 3D start coordinate [x, y, z].
end_point = [<f64>, <f64>, <f64>]   # Optional. 3D end coordinate [x, y, z]. If omitted, curve is closed.

# Curvature specification. One of the following three formats:
# Format A: Constant curvature scalar (0.0 = straight line, c != 0 = circle of radius 1/|c|)
curvature = <f64>

# Format B: Polynomial coefficient array [a0, a1, a2, ...] where kappa(s) = a0 + a1*s + a2*s^2 + ...
# curvature = [<f64>, <f64>, ...]

# Format C: Explicit power-coefficient terms
# curvature = [
#   { power = <u32>, coeff = <f64> },
#   ...
# ]
```

### 1.2 Multi-Curve Composite Schema
```toml
name = "<string>"                 # Required. Unique profile identifier.
description = "<string>"          # Optional.

[[curves]]
name = "<string>"                 # Optional. Curve segment identifier.
start_point = [<f64>, <f64>, <f64>] # Required. Segment start coordinate [x, y, z].
end_point = [<f64>, <f64>, <f64>]   # Optional. Segment end coordinate [x, y, z].
curvature = <f64> | [<f64>, ...] | [{ power = <u32>, coeff = <f64> }, ...] # Required.

[[curves]]
name = "<string>"                 # Optional.
start_point = [<f64>, <f64>, <f64>] # Required.
end_point = [<f64>, <f64>, <f64>]   # Optional.
curvature = <f64> | [<f64>, ...] | [{ power = <u32>, coeff = <f64> }, ...] # Required.
```

---

## 2. Materials (`materials/*.toml`)

Defines optical and condensed-matter physical properties using a minimal 7-parameter analytic model that unifies conductors, semiconductors, clear dielectrics, opaque polymers, and emissive matter without arbitrary material-type flags.

All values are declared directly in their canonical physical units (no implicit `<= 1.0` normalization heuristic, which avoids ambiguity for parameters such as `refractive_index >= 1.0` or `electron_damping` in `0.02–0.5 eV`).

### 2.1 Unified Analytic Optical Model
The complex relative permittivity $\tilde{\epsilon}(\omega)$ combines bound-electron screening ($\epsilon_\infty = n^2$ from `refractive_index`), free-electron Drude response, and interband onset absorption:

$$\tilde{\epsilon}(\omega) = \epsilon_\infty - \frac{\omega_p^2}{\omega^2 + i\gamma\omega} + \tilde{\epsilon}_{\text{interband}}(\omega; E_g)$$

- When `plasma_energy = 0.0`, the Drude term vanishes and the material behaves as a dielectric with refractive index $n = \text{refractive\_index}$ ($\epsilon_\infty = n^2$) below `energy_gap`.
- When `plasma_energy > 0.0`, the Drude term drives metallic reflection, with `electron_damping` controlling specular efficiency and `refractive_index` ($\epsilon_\infty = n^2$) + `energy_gap` capturing interband color (e.g., gold, copper vs. silver, aluminum).
- Complex refractive index $\tilde{n}(\omega) = n(\omega) + i\kappa(\omega) = \sqrt{\tilde{\epsilon}(\omega)}$ ($\kappa \ge 0$) drives exact unpolarized complex Fresnel reflectance $R(\theta, \omega)$ and Beer–Lambert extinction $T(\lambda) = \exp(-4\pi\kappa(\lambda) d / \lambda)$.
- Bulk volumetric scattering is governed by `scattering` ($\sigma_s$), while surface microfacet distribution and masking-shadowing are governed by `roughness` ($\alpha$).
- Light emission is defined by electronic excitation (`excitation > 0.0`); no external light entities exist.

### 2.2 Separation of Concerns
Material definitions describe **intrinsic matter only**:
- Physical **optical path thickness** $d$ ($\text{m}$) belongs to object geometry.
- **Lighting / environment radiance** belongs to the scene.
- **Exposure / display tone mapping** belongs to the camera.

*(Implementations may optionally support tabulated $(n(\lambda), \kappa(\lambda))$ spectral datasets as a future extension when measured laboratory curves are required beyond the 7-parameter analytic model.)*

### 2.3 Schema
```toml
name = "<string>"                 # Required. Unique material identifier.
description = "<string>"          # Optional.
plasma_energy = <f64>             # Required. Free-electron plasma energy (hbar * omega_p) in eV (>= 0.0; 0.0 for insulators).
electron_damping = <f64>          # Required. Electronic collision rate (hbar * gamma) in eV (>= 0.0).
refractive_index = <f64>          # Required. High-frequency bound-electron refractive index (>= 1.0; squared internally to eps_inf = n^2).
energy_gap = <f64>                # Required. Interband / absorption onset energy (E_g) in eV (>= 0.0).
roughness = <f64>                 # Required. Microfacet roughness RMS slope alpha in [0.0, 1.0].
scattering = <f64>                # Required. Bulk volumetric scattering coefficient (sigma_s) in m^-1 (>= 0.0).
excitation = <f64>                # Optional. Default: 0.0. Fractional electronic excitation (emission) in [0.0, 1.0].
```

---

## 3. Meshes (`meshes/*.toml`)

Defines 3D parametric surfaces generated by sweeping a profile along a trajectory curve or revolving a profile around an axis.

### 3.1 Sweep Mode Schema
```toml
name = "<string>"                 # Required. Unique mesh identifier.
description = "<string>"          # Optional.
surface = "<string>"              # Required. Identifier referencing cross-section profile in profiles/*.toml.
material = "<string>"             # Optional. Identifier referencing material in materials/*.toml. If omitted, inherits from parent object component.

[path]
mode = "sweep"                    # Required.
curve = "<string>"                # Required. Identifier referencing 3D trajectory curve profile in profiles/*.toml.

scale_profile = <f64> | [<f64>, ...] | [{ power = <u32>, coeff = <f64> }, ...] | "<string>"
                                  # Optional. Polynomial scaling or identifier referencing profile in profiles/*.toml.

caps = "none" | "start" | "end" | "both" # Optional. Default: "both". End-cap closure mode.
```

### 3.2 Revolve Mode Schema
```toml
name = "<string>"                 # Required. Unique mesh identifier.
description = "<string>"          # Optional.
surface = "<string>"              # Required. Identifier referencing cross-section profile in profiles/*.toml.
material = "<string>"             # Optional. Identifier referencing material in materials/*.toml. If omitted, inherits from parent object component.

[path]
mode = "revolve"                  # Required.
axis = "x" | "y" | "z" | [<f64>, <f64>, <f64>]
                                  # Optional. Default: "z". Revolution axis direction vector.
angle = <f64>                     # Optional. Default: 360.0. Revolution angle in degrees.
tilt_angle = <f64>                # Optional. Default: 90.0. Profile tilt angle relative to axis in degrees.
offset = <f64>                    # Optional. Default: 0.0. Radial offset distance from revolution axis.

scale_profile = <f64> | [<f64>, ...] | [{ power = <u32>, coeff = <f64> }, ...] | "<string>"
                                  # Optional. Polynomial scaling or identifier referencing profile in profiles/*.toml.

caps = "none" | "start" | "end" | "both" # Optional. Default: "none" for 360.0 deg, "both" otherwise.
```

---

## 4. Objects (`objects/*.toml`)

Defines hierarchical 3D assemblies composed of positioned and oriented mesh components.

```toml
name = "<string>"                 # Required. Unique assembly identifier.
description = "<string>"          # Optional.
material = "<string>"             # Optional. Fallback material identifier referencing materials/*.toml for components omitting material.

[[components]]
name = "<string>"                 # Required. Unique component identifier within the assembly.
mesh = "<string>"                 # Required. Identifier referencing mesh in meshes/*.toml.
material = "<string>"             # Optional. Material override identifier referencing materials/*.toml.
position = [<f64>, <f64>, <f64>]  # Optional. Default: [0.0, 0.0, 0.0]. 3D offset [x, y, z].
rotation = [<f64>, <f64>, <f64>]  # Optional. Default: [0.0, 0.0, 0.0]. Planar rotations [xy, yz, xz] in degrees.
scale = <f64> | [<f64>, <f64>, <f64>] # Optional. Default: 1.0. Uniform scale factor <f64> or per-axis scale factors [sx, sy, sz].

[[components]]
name = "<string>"                 # Required.
mesh = "<string>"                 # Required.
material = "<string>"             # Optional.
position = [<f64>, <f64>, <f64>]  # Optional. Default: [0.0, 0.0, 0.0].
rotation = [<f64>, <f64>, <f64>]  # Optional. Default: [0.0, 0.0, 0.0].
scale = <f64> | [<f64>, <f64>, <f64>] # Optional. Default: 1.0.
```

---

## 5. Animations (`animations/*.toml`)

Defines the 4 pillars of animation: trajectory sweep, axis revolution, shape morphing, and excitation glow modulation.

```toml
name = "<string>"                 # Required. Unique animation identifier.
description = "<string>"          # Optional.
duration = <f64>                  # Required. Cycle duration in seconds. Range: > 0.0.
loop = <bool>                     # Optional. Default: false. Repeat animation cycle.
loop_start = <f64>                # Optional. Default: 0.0. Start timestamp of loop region in seconds.
loop_end = <f64>                  # Optional. Default: duration. End timestamp of loop region in seconds.

# --- Pillar 1: Curve Sweep OR Pillar 2: Axis Revolution ---
[motion]                          # Optional.
mode = "sweep" | "revolve"        # Optional. Default: "sweep".

# When mode = "sweep":
path = "<string>"                 # Required (for sweep mode). Identifier referencing trajectory profile in profiles/*.toml.
timing = "<string>"               # Optional. Default: "linear". Pacing curve in profiles/*.toml or easing ("linear" | "ease_in" | "ease_out" | "ease_in_out").

# When mode = "revolve":
axis = "x" | "y" | "z" | [<f64>, <f64>, <f64>] # Optional. Default: "z". Revolution axis direction vector.
angle = <f64>                     # Optional. Default: 360.0. Total revolution angle in degrees.
offset = <f64>                    # Optional. Default: 0.0. Orbital radius from revolution axis.
timing = "<string>"               # Optional. Default: "linear". Pacing curve in profiles/*.toml or easing.

# --- Pillar 3: Shape Morphing ---
[morph]                           # Optional.
target_object = "<string>"        # Required (if morph block present). Identifier referencing target object in objects/*.toml.
timing = "<string>"               # Optional. Default: "linear". Pacing curve in profiles/*.toml or easing.

# --- Pillar 4: Excitation Glow Modulation ---
[excitation]                      # Optional.
start = <f64>                     # Required (if excitation block present). Excitation at start (u = 0.0). Range: [0.0, 1.0].
end = <f64>                       # Required (if excitation block present). Excitation at end (u = 1.0). Range: [0.0, 1.0].
timing = "<string>"               # Optional. Default: "linear". Pacing curve in profiles/*.toml or easing.

# --- Director Camera Track ---
[camera]                          # Optional.
mode = "sweep" | "revolve"        # Optional. Default: "sweep".

# When mode = "sweep":
path = "<string>"                 # Optional. Camera position trajectory profile identifier in profiles/*.toml.
target_path = "<string>"          # Optional. Camera look-at trajectory profile identifier in profiles/*.toml.
target = [<f64>, <f64>, <f64>]    # Optional. Static look-at target position [x, y, z].

# When mode = "revolve":
axis = "x" | "y" | "z" | [<f64>, <f64>, <f64>] # Optional. Default: "z". Orbit axis direction vector.
target = [<f64>, <f64>, <f64>]    # Optional. Orbit center / look-at target [x, y, z].
angle = <f64>                     # Optional. Default: 360.0. Total orbit angle in degrees.
offset = <f64>                    # Optional. Default: 0.0. Orbit radius from target.

fov_start = <f64>                 # Optional. Initial field of view in degrees. Range: (0.0, 180.0).
fov_end = <f64>                   # Optional. Final field of view in degrees. Range: (0.0, 180.0).
timing = "<string>"               # Optional. Default: "linear". Pacing curve in profiles/*.toml or easing.
```

---

## 6. Scenes (`scenes/*.toml`)

Defines master timeline, camera placement, and placed object instances.
Light is emitted physically by objects whose materials have excitation > 0.0 (no external light primitives).

```toml
name = "<string>"                 # Required. Unique scene identifier.
description = "<string>"          # Optional.
duration = <f64>                  # Required. Scene duration in seconds. Range: > 0.0.
fps = <f64>                       # Optional. Default: 60.0. Frame evaluation rate.
loop = <bool>                     # Optional. Default: false. Repeat scene timeline.
loop_start = <f64>                # Optional. Default: 0.0. Start timestamp of scene loop region in seconds.
loop_end = <f64>                  # Optional. Default: duration. End timestamp of scene loop region in seconds.

[camera]                          # Optional. Scene camera.
position = [<f64>, <f64>, <f64>]  # Optional. Default: [0.0, 0.0, 5.0]. Camera position [x, y, z].
target = "<string>" | [<f64>, <f64>, <f64>] # Optional. Tracked object instance identifier or static [x, y, z] target.
fov = <f64>                       # Optional. Default: 50.0. Field of view in degrees. Range: (0.0, 180.0).
animation = "<string>"            # Optional. Identifier referencing camera track animation in animations/*.toml.

[[objects]]                       # Required (at least one). Placed object instances.
name = "<string>"                 # Required. Unique instance identifier within the scene.
object = "<string>"               # Required. Identifier referencing object in objects/*.toml.
position = [<f64>, <f64>, <f64>]  # Optional. Default: [0.0, 0.0, 0.0]. Placement offset [x, y, z].
rotation = [<f64>, <f64>, <f64>]  # Optional. Default: [0.0, 0.0, 0.0]. Planar rotations [xy, yz, xz] in degrees.
scale = <f64> | [<f64>, <f64>, <f64>] # Optional. Default: 1.0. Uniform scale factor <f64> or per-axis scale factors [sx, sy, sz].
animation = "<string>"            # Optional. Identifier referencing animation in animations/*.toml.
start_time = <f64>                # Optional. Default: 0.0. Start timestamp on scene timeline in seconds.
```
