# VizDL TOML Schema Specification (Version 1.2)

The complete declarative TOML specification for VizDL (Visual Design Language) Version 1.2.

---

## 0. Physical Domain Configuration (`visual.toml`)

Defines the global physical scale boundaries for material properties within a VizDL workspace.
Material properties are declared in their canonical physical units (`eV`, `eV^2`, `K`, `m^-1`, or dimensionless). Implementations use `visual.toml` bounds for domain validation and, when needed internally, to map physical values $x$ into dimensionless intervals $[0.0, 1.0]$:

$$u = \frac{x - \min}{\max - \min} \iff x = \min + u \cdot (\max - \min)$$

### 0.1 Schema
```toml
name = "<string>"                 # Optional. Configuration name (default: "VisualWorld").
description = "<string>"          # Optional. Description of physical domain scale.

[properties.mode_natural_energy]       # Undamped natural oscillator energy domain (hbar * omega_0)
min = <f64>                       # Minimum energy in eV (default: 0.0 eV, free electrons).
max = <f64>                       # Maximum energy in eV (default: 30.0 eV, deep-UV modes).

[properties.mode_damping]         # Oscillator decay / collision energy domain (hbar * gamma)
min = <f64>                       # Minimum damping energy in eV (default: 0.0 eV, lossless).
max = <f64>                       # Maximum damping energy in eV (default: 10.0 eV, broad bands).

[properties.mode_strength]        # Oscillator coupling strength domain (S_k)
min = <f64>                       # Minimum strength in eV^2 (default: 0.0).
max = <f64>                       # Maximum strength in eV^2 (default: 500.0).

[properties.roughness]            # Microfacet surface roughness domain
min = <f64>                       # Minimum RMS slope alpha (default: 0.0, specular mirror).
max = <f64>                       # Maximum RMS slope alpha (default: 1.0, rough matte surface).

[properties.temperature]          # Absolute temperature domain (T)
min = <f64>                       # Minimum temperature in K (default: 0.0 K).
max = <f64>                       # Maximum temperature in K (default: 50000.0 K).

[properties.scattering_coefficient] # Reference bulk volumetric scattering at 550 nm
min = <f64>                       # Minimum scattering coefficient in m^-1 (default: 0.0, clear medium).
max = <f64>                       # Maximum scattering coefficient in m^-1 (default: 1000.0, opaque bulk).

[properties.scattering_exponent]  # Scattering wavelength exponent p in (lambda_0 / lambda)^p
min = <f64>                       # Minimum exponent (default: 0.0, Mie / wavelength-independent).
max = <f64>                       # Maximum exponent (default: 4.0, Rayleigh).

[properties.scattering_anisotropy] # Henyey-Greenstein scattering asymmetry g
min = <f64>                       # Minimum asymmetry (default: -1.0, back-scattering).
max = <f64>                       # Maximum asymmetry (default: 1.0, forward-scattering).
```

### 0.2 Standard Physical Defaults
Implementations MUST define clearly labelled code-level defaults. When a `visual.toml` configuration file is present at the workspace root, its values strictly override these defaults:

| Property | Default Min | Default Max | Physical Unit | Physical Scale Meaning |
| :--- | :--- | :--- | :--- | :--- |
| `mode_natural_energy` | `0.0` | `30.0` | $\text{eV}$ | Undamped natural energy $\hbar\omega_0$: free electrons (`0.0`), visible bands (`1.5–3.5`), UV modes (`4–15`) |
| `mode_damping` | `0.0` | `10.0` | $\text{eV}$ | Decay / collision energy $\hbar\gamma$: lossless (`0.0`), noble metals (`0.02–0.07`), broad bands (`0.3–2.0`) |
| `mode_strength` | `0.0` | `500.0` | $\text{eV}^2$ | Coupling strength $S_k$ (proportional to electron density times oscillator probability) |
| `roughness` | `0.0` | `1.0` | dimensionless | Microfacet RMS slope $\alpha$: mirror (`0.0`) to rough matte surface (`1.0`) |
| `temperature` | `0.0` | `50000.0` | $\text{K}$ | Absolute temperature $T$: room temp (`300`), red-hot metal (`1273`), sun (`5778`) |
| `scattering_coefficient` | `0.0` | `1000.0` | $\text{m}^{-1}$ | Bulk scattering $\sigma_{s0}$ at $\lambda_0 = 550\text{ nm}$ |
| `scattering_exponent` | `0.0` | `4.0` | dimensionless | Wavelength power $p$: Mie/white (`0.0`) to Rayleigh/blue sky (`4.0`) |
| `scattering_anisotropy` | `-1.0` | `1.0` | dimensionless | Henyey-Greenstein asymmetry $g$ |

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

Defines passive and self-radiant hot matter as a parallel bank of passive second-order damped harmonic oscillator modes (`[[modes]]`), surface `roughness`, optional `temperature`, and optional `[scattering]`.

All values are declared directly in canonical physical units (`eV`, `eV^2`, `K`, `m^-1`, or dimensionless).

### 2.1 Unified Oscillator-Mode Model
Each mode is a second-order Laplace transfer function $H_k(s) = S_k / (s^2 + \Gamma_k s + E_{0,k}^2)$. Summing all modes in parallel and evaluating along the Fourier axis ($s = -iE$, photon energy $E = \hbar\omega$ in eV) gives the complex relative permittivity:

$$\tilde{\epsilon}(E) = 1 + \sum_k \frac{S_k}{E_{0,k}^2 - E^2 - i\,\Gamma_k E}$$

- **`natural_energy = 0.0`** yields free conduction electrons (Drude metallic response) automatically with no separate metal formula or `is_metal` flag.
- **`natural_energy > 0.0`** in the UV yields clear dielectrics with natural chromatic dispersion; in the visible band it yields selective absorption color.
- With $E_{0,k} \ge 0$, $\Gamma_k \ge 0$, and $S_k \ge 0$, all poles lie in the left half of the s-plane, guaranteeing passivity, stability, and Kramers–Kronig consistency.
- Complex refractive index $\tilde{n}(E) = n(E) + i\kappa(E) = \sqrt{\tilde{\epsilon}(E)}$ ($\kappa \ge 0$) drives exact unpolarized complex Fresnel reflectance $R(\theta, E)$ and Beer–Lambert extinction $T(\lambda) = \exp(-4\pi\kappa(\lambda) d / \lambda)$, conserving energy ($R + T + A = 1$).
- Optional `[scattering]` applies $\sigma_s(\lambda) = \sigma_{s0}(\lambda_0 / \lambda)^p$ ($\lambda_0 = 550\text{ nm}$) with Henyey-Greenstein asymmetry $g$.
- Optional `temperature` ($T$ in K, default `300.0`) drives thermal radiation via Planck's law weighted by spectral emissivity $\varepsilon(E)$ ($\varepsilon(E) = 1 - R(E)$ for opaque bodies by Kirchhoff's law).

### 2.2 Separation of Concerns
Material definitions describe **intrinsic matter only**:
- Physical **optical path thickness** $d$ ($\text{m}$) belongs to object geometry.
- **Environment / sky** belongs to the scene.
- **Exposure / display tone mapping** belongs to the camera.

*(Fluorescence, non-thermal cold emission such as LEDs/lasers via chemical potential $\mu$, anisotropic crystals, and tabulated $(n(\lambda), \kappa(\lambda))$ measurements are deferred beyond Version 1.2.)*

### 2.3 Schema
```toml
name = "<string>"                 # Required. Unique material identifier.
description = "<string>"          # Optional.
roughness = <f64>                 # Required. Microfacet roughness RMS slope alpha in [0.0, 1.0].
temperature = <f64>               # Optional. Default: 300.0. Absolute temperature T in Kelvin (>= 0.0).

# Required (at least one). Passive second-order oscillator modes.
[[modes]]
natural_energy = <f64>                 # Required. Undamped natural energy (hbar * omega_0) in eV (>= 0.0; 0.0 for free electrons).
damping = <f64>                   # Required. Decay / collision energy (hbar * gamma) in eV (>= 0.0).
strength = <f64>                  # Required. Coupling strength S_k in eV^2 (>= 0.0).

# Optional bulk volumetric scattering (omitted = zero scattering / clear medium).
[scattering]
coefficient = <f64>               # Required (if block present). Reference scattering sigma_s0 at 550 nm in m^-1 (>= 0.0).
exponent = <f64>                  # Optional. Default: 0.0. Wavelength power p (0.0 = Mie/white, 4.0 = Rayleigh/blue sky).
anisotropy = <f64>                # Optional. Default: 0.0. Henyey-Greenstein asymmetry g in [-1.0, 1.0].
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

Defines the 4 pillars of animation: trajectory sweep, axis revolution, shape morphing, and temperature modulation.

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

# --- Pillar 4: Temperature Modulation ---
[temperature]                     # Optional.
start = <f64>                     # Required (if temperature block present). Temperature at start (u = 0.0) in K (>= 0.0).
end = <f64>                       # Required (if temperature block present). Temperature at end (u = 1.0) in K (>= 0.0).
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
Light is emitted physically by hot objects via Planck's law weighted by spectral emissivity (no external light primitives).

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
