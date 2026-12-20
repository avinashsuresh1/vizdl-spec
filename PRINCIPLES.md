# Principles of VizDL (Version 1.1)

This document explains the core ideas behind VizDL (Visual Design Language). It covers how curves, 3D shapes, materials, light, and motion are modeled.

---

## 1. Overview

VizDL is built around a simple premise: describing 3D scenes using consistent physical and geometric ideas.

Rather than treating shapes as arbitrary meshes, colors as arbitrary paints, and lights as invisible points in space, VizDL connects these concepts:
- **Curves** are described by how much they bend (curvature).
- **Surfaces** are made by sweeping or revolving curves.
- **Rotations** happen in 2D planes, avoiding alignment problems like gimbal lock.
- **Materials** are defined by a minimal 7-parameter physical model (`plasma_energy`, `electron_damping`, `refractive_index`, `energy_gap`, `roughness`, `scattering`, `excitation`) that unifies metals and dielectrics and conserves energy ($R + T + A = 1$).
- **Light** is emitted by excited matter rather than separate light bulbs.
- **Motion** is organized into four basic transformations.

---

## 2. Curves Defined by Curvature

When describing a curve, computer graphics often uses control points (such as in Bézier curves). VizDL takes an intrinsic approach: describing how much the curve bends at each step along its length.

### The Driving Analogy
Imagine driving a car down a road at a steady speed:
- If you hold the steering wheel perfectly straight, you drive in a **straight line** (curvature = 0).
- If you hold the steering wheel turned at a constant angle, you drive in a **circle** (constant curvature $c$, radius $R = 1/|c|$).
- If you smoothly turn the steering wheel from straight into a curve, you drive along an **Euler spiral (clothoid)**, where the curve bends progressively without sudden jerks.

### Curvature Polynomials
In VizDL, curvature $\kappa(s)$ along arc length $s$ is defined by a polynomial:

$$\kappa(s) = a_0 + a_1 s + a_2 s^2 + \dots$$

- **Straight line**: $a_0 = 0.0$
- **Circle**: $a_0 \neq 0.0$ (and if no end point is specified, it loops into a full circle)
- **Transition spiral**: $a_1 \neq 0.0$ (curvature changes steadily along the path)

Because curvature is intrinsic to the path itself, shapes do not depend on external coordinate grids and have smooth curvature transitions everywhere.

---

## 3. Rotations in Planes

When an object turns in 3D space, standard Euler angles (yaw, pitch, roll) can suffer from *gimbal lock*, where two rotation axes line up and you lose a degree of freedom.

VizDL describes orientations as rotations within flat 2D planes:
$$\text{rotation} = [\theta_{xy}, \theta_{yz}, \theta_{xz}]$$

- $\theta_{xy}$: Rotation in the horizontal $xy$-plane (around the $z$-axis)
- $\theta_{yz}$: Rotation in the vertical $yz$-plane (around the $x$-axis)
- $\theta_{xz}$: Rotation in the lateral $xz$-plane (around the $y$-axis)

Behind the scenes, these planar rotations map to **rotors** in 3D Geometric Algebra ($Cl(3,0)$). When combined with translation, they form a **motor** ($M = T R$) that moves and turns objects cleanly in any direction without coordinate singularities.

---

## 4. Materials and the 7-Parameter Physical Model

In VizDL, materials do not use arbitrary RGB color pickers or binary `is_metal` switches. Instead, material appearance comes from seven irreducible physical parameters representing real condensed-matter quantities:

```toml
plasma_energy = <f64>   # Free-electron plasma energy (hbar * omega_p, eV)
electron_damping = <f64> # Electronic collision rate (hbar * gamma, eV)
refractive_index = <f64> # High-frequency bound-electron refractive index (dimensionless, >= 1.0; squared internally to eps_inf = n^2)
energy_gap = <f64>      # Interband / absorption onset energy (E_g, eV)
roughness = <f64>       # Microfacet RMS slope alpha (dimensionless, [0.0, 1.0])
scattering = <f64>      # Bulk volumetric scattering coefficient (sigma_s, m^-1)
excitation = <f64>      # Optional: fractional electronic pumping for emission ([0.0, 1.0])
```

### 4.1 Why Seven Parameters?
Fewer parameters force hidden heuristics — such as guessing whether a material is a metal, hardcoding collision damping, fixing a dielectric background permittivity, or inferring bulk opacity from electron density. Each of the seven parameters controls a distinct physical degree of freedom:

1. **`plasma_energy` ($\hbar\omega_p$, eV)**: Measures free conduction electrons. Setting it to `0.0` removes the Drude term completely (insulator/dielectric), while `8–16 eV` produces conductors (metals) naturally without an `is_metal` threshold.
2. **`electron_damping` ($\hbar\gamma$, eV)**: Controls how quickly free electrons scatter inside the bulk. Distinguishes mirror-bright silver and gold (`0.02–0.07 eV`) from duller metals like titanium or iron without hardcoding damping constants.
3. **`refractive_index` ($n \ge 1.0$)**: Sets the bound-electron background refractive index (squared internally to $\epsilon_\infty = n^2$). For dielectrics, it directly gives $n$ (glass $\approx 1.51$, diamond $\approx 2.417$); for noble metals like gold and copper, it captures $d$-band polarization screening.
4. **`energy_gap` ($E_g$, eV)**: Sets the onset of interband electronic absorption. Determines why quartz ($9\text{ eV}$) is clear, amber/crimson pigments absorb blue/green, and gold ($2.4\text{ eV}$) reflects warm yellow instead of neutral silver.
5. **`roughness` ($\alpha \in [0.0, 1.0]$)**: Sets surface microfacet RMS slope for GGX specular reflection and Smith masking-shadowing.
6. **`scattering` ($\sigma_s$, $\text{m}^{-1}$)**: Controls bulk volumetric scattering inside the medium, cleanly separating clear glass and resin ($\sigma_s = 0$) from translucent polymers and opaque ceramics or plastics (high $\sigma_s$) without density cutoffs.
7. **`excitation` ($\epsilon \in [0.0, 1.0]$)**: Controls non-thermal electronic pumping that turns matter into a physical light emitter.

### 4.2 Direct Physical Units and `visual.toml` Bounds
Material properties are declared directly in their physical units so there is no ambiguity around values near or below `1.0` (such as `refractive_index = 1.0` or `electron_damping = 0.04 eV`).

Workspace domain boundaries are declared in `visual.toml` for validation and optional internal normalization:

| Property | Default Domain | Physical Unit | Physical Scale Rationale |
| :--- | :--- | :--- | :--- |
| **`plasma_energy`** | $[0.0, \mathbf{20.0}]$ | $\text{eV}$ | Insulators ($0.0$), Ag/Au ($\approx 9.0$), Cu ($\approx 10.8$), up to dense conductors like Al ($\approx 15.8$). |
| **`electron_damping`** | $[0.0, \mathbf{5.0}]$ | $\text{eV}$ | Lossless ($0.0$), noble metals ($0.02\text{–}0.07$), up to heavily damped conductors. |
| **`refractive_index`** | $[1.0, \mathbf{5.0}]$ | dimensionless | Vacuum ($1.0$), fused silica ($\approx 1.456$), glass ($\approx 1.51$), diamond ($\approx 2.417$), $d$-band metals ($\approx 1.92\text{–}3.13$). |
| **`energy_gap`** | $[0.0, \mathbf{10.0}]$ | $\text{eV}$ | Gapless ($0.0$), visible absorption edges ($1.6\text{–}3.1$), diamond ($5.5$), fused quartz ($\approx 9.0$). |
| **`roughness`** | $[0.0, \mathbf{1.0}]$ | dimensionless | Microfacet RMS slope $\alpha$: mirror ($0.0$) to rough diffuse-like surface ($1.0$). |
| **`scattering`** | $[0.0, \mathbf{1000.0}]$ | $\text{m}^{-1}$ | Clear optical media ($0.0$) through translucent resins to opaque ceramics and plastics. |
| **`excitation`** | $[0.0, \mathbf{1.0}]$ | dimensionless | Fractional population inversion $N_{\text{excited}} / N_{\text{total}}$: ground state ($0.0$) to inversion ($1.0$). |

### 4.3 Unified Optical Response and Separation of Concerns
The complex dielectric function unifies conductors and dielectrics in a single equation:

$$\tilde{\epsilon}(\omega) = \epsilon_\infty - \frac{\omega_p^2}{\omega^2 + i\gamma\omega} + \tilde{\epsilon}_{\text{interband}}(\omega; E_g)$$

From $\tilde{n}(\omega) = \sqrt{\tilde{\epsilon}(\omega)} = n(\omega) + i\kappa(\omega)$, exact unpolarized complex Fresnel reflectance and Beer–Lambert extinction emerge directly, conserving energy everywhere:

$$\text{Reflected} + \text{Transmitted} + \text{Absorbed} = 1.0$$

To keep materials strictly intrinsic, **thickness** $d$ belongs to object geometry, **lighting/environment** belongs to the scene, and **exposure/tone mapping** belongs to the camera. When exact laboratory optical curves are required beyond the 7-parameter analytic model, tabulated $(n(\lambda), \kappa(\lambda))$ spectra can be layered as a future extension.

---

## 5. Light as Glowing Matter

In nature, light is not an invisible mathematical point floating in empty space; it comes from physical objects whose atoms are excited—such as a hot filament, an LED diode, or the sun.

In VizDL, **there are no standalone light entities**. Instead, light is produced by any regular object whose material has an `excitation` value greater than zero ($\epsilon > 0$):

- $\epsilon = 0.0$: Regular passive material.
- $\epsilon > 0.0$: The material glows, emitting light into the scene at its characteristic wavelength.

To create a lamp, laser, or star in VizDL, you simply place an object in the scene and assign it a material with non-zero excitation.

---

## 6. The Four Pillars of Animation

All movement and changes over time fit into four basic categories:

1. **Sweep**: Moving an object along a 3D curve path.
2. **Revolve**: Spinning or orbiting an object around a directional axis.
3. **Morph**: Smoothly blending the shape of one mesh into another.
4. **Excitation**: Changing how brightly a material glows over time (e.g. pulsing or fading).

### Timing and Pacing
Every animation has a `duration` and a `timing` parameter. Timing controls how the motion progresses over time:
- Standard easings like `"linear"`, `"ease_in"`, `"ease_out"`, or `"ease_in_out"`.
- Or any custom 2D curve profile from `profiles/`, allowing fine-grained control over acceleration and deceleration.

Animations can also define loop ranges (`loop`, `loop_start`, `loop_end`) so that repeating sections can be controlled directly inside the animation file.

---

## 7. Composition and Clean Identifiers

In VizDL, every profile, material, mesh, object, animation, and scene has a mandatory `name`:

```toml
name = "<string>" # Required on every entity
```

This makes project composition straightforward and explicit:
- A **Mesh** references a profile by name (`surface = "circle"`).
- An **Object Component** references a mesh by name (`mesh = "cylinder"`).
- An **Animation** references a curve by name (`path = "flight_path"`).
- A **Scene** references objects and animations by name (`object = "satellite"`, `animation = "orbit"`).

Each piece can be inspected, tested, and reused independently.
