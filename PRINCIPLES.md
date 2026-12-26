# Principles of VizDL (Version 1.2)

This document explains the core ideas behind VizDL (Visual Design Language). It covers how curves, 3D shapes, materials, light, and motion are modeled.

---

## 1. Overview

VizDL is built around a simple premise: describing 3D scenes using a small set of consistent physical and geometric ideas.

Rather than treating shapes as arbitrary meshes, colors as arbitrary paints, and lights as invisible points in space, VizDL connects these concepts:
- **Curves** are described by how much they bend (curvature).
- **Surfaces** are made by sweeping or revolving curves.
- **Rotations** happen in 2D planes, avoiding alignment problems like gimbal lock.
- **Materials** are modeled as a small bank of damped harmonic oscillator modes (`natural_energy`, `damping`, `strength`) — the same second-order transfer function used in vibrations and analog filters — plus `roughness`, optional `temperature`, and optional `[scattering]`.
- **Light** is emitted by hot matter via Planck's law rather than separate light bulbs.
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

## 4. Materials as a Unified Filter Bank

### 4.1 One Equation Across Domains
In mechanical vibrations, analog RLC circuits, acoustics, and optics, a linear resonant system obeys the same second-order differential equation:

$$m\ddot{x} + c\dot{x} + kx = F(t)$$

Its Laplace transfer function is:

$$H(s) = \frac{S}{s^2 + \gamma s + \omega_0^2}$$

| Role | Mechanics | Electronics (RLC) | Optics (VizDL) |
| :--- | :--- | :--- | :--- |
| **Inertia** | Mass $m$ | Inductance $L$ | Electron mass $m_e$ |
| **Loss** | Damper $c$ | Resistance $R$ | `damping` ($\hbar\gamma$) |
| **Restoring force** | Spring $k$ | Inverse cap $1/C$ | `natural_energy` ($\hbar\omega_0$) |
| **Gain / coupling** | Participation | Stage gain | `strength` ($S$) |

A material is simply a short list of these modes wired in parallel, evaluated along the Fourier axis ($s = -iE$, with photon energy $E = \hbar\omega$ in eV):

$$\tilde{\epsilon}(E) = 1 + \sum_k \frac{S_k}{E_{0,k}^2 - E^2 - i\,\Gamma_k E}$$

### 4.2 Why Three Numbers per Mode?
In the Laplace s-plane, each mode is a damped sine wave $h(t) \propto S\,e^{-(\gamma/2)t}\sin(\omega_d t)$:

1. **`natural_energy` ($E_0 = \hbar\omega_0$, eV)** — *where* it acts (the imaginary part of the pole for underdamped modes). Putting $E_0 = 0.0$ removes the spring and gives free conduction electrons (metals) without any separate Drude formula or `is_metal` flag. Using undamped $E_0$ also handles overdamped and free-electron modes cleanly where $\omega_d$ vanishes.
2. **`damping` ($\Gamma = \hbar\gamma$, eV)** — *how fast it decays and how wide it is* (the real part of the pole, $\sigma = -\gamma/2$). Small damping gives crisp, lossless bending or mirror reflection; larger damping gives broad color absorption and turns light into heat.
3. **`strength` ($S$, $\text{eV}^2$)** — *how strongly it couples to light* (the residue multiplying the impulse response). Proportional to electron density times transition probability, it separates air from glass and a drop of dye from pure pigment.

Because $E_0$, $\Gamma$, and $S$ come from different physical origins (bond stiffness, collisions, and electron density), they are independent — though the total strength across all modes is bounded by total electron density (the f-sum rule), and radiation sets a tiny theoretical floor on damping.

### 4.3 Causality and Energy Conservation Come for Free
As long as `natural_energy >= 0`, `damping >= 0`, and `strength >= 0`, every pole stays in the left half of the Laplace s-plane:
- The material is guaranteed **passive and stable**.
- Real and imaginary parts of $\tilde{\epsilon}(E)$ automatically obey the **Kramers–Kronig relation** (the optical equivalent of the Bode gain–phase relation).
- From $\tilde{n}(E) = \sqrt{\tilde{\epsilon}(E)} = n(E) + i\kappa(E)$, exact unpolarized complex Fresnel reflectance and Beer–Lambert extinction emerge directly, conserving energy everywhere:

$$\text{Reflected} + \text{Transmitted} + \text{Absorbed} = 1.0$$

*(In RF/electronics terms, normal Fresnel reflection $\Gamma = (1 - \tilde{n})/(1 + \tilde{n})$ is literally the impedance mismatch formula $(Z - Z_0)/(Z + Z_0)$ against free space.)*

### 4.4 What the Oscillator Bank Does *Not* Cover Alone
A linear bank of `[[modes]]` handles reflection, refraction, dispersion, metals, pigments, and thin-film interference. Three small additions sit beside it to cover the rest of everyday and celestial appearance:

1. **`temperature` ($T$, K)** — how strongly thermal collisions shake those oscillators. Drives emission via Planck's law (weighted by spectral emissivity), explaining why metal glows red around 1273 K (1000 °C) and the sun glows white at 5778 K.
2. **`[scattering]`** — wavelength-scale particles or density fluctuations (such as air molecules giving a blue sky via Rayleigh scattering, $p = 4$, or cloud droplets giving white light via Mie scattering, $p = 0$).
3. **`roughness` ($\alpha \in [0.0, 1.0]$)** — microfacet surface geometry (matte vs. polished), not chemistry.

To keep materials strictly intrinsic, **thickness** $d$ belongs to object geometry, **environment** belongs to the scene, and **exposure / tone mapping** belongs to the camera.

*(Non-linear or frequency-shifting effects such as fluorescence, non-thermal cold emission like LEDs/lasers, anisotropic crystals, and measured $(n, \kappa)$ tables are intentionally deferred beyond Version 1.2.)*

---

## 5. Light as Hot Matter

In nature, light is not an invisible mathematical point floating in empty space; it comes from physical matter whose charges are moving — such as a hot filament, glowing metal, or the sun.

In VizDL v1.2, **there are no standalone light entities**. Instead, light is produced by any object whose material has a high enough `temperature` ($T > 0$):

- At room temperature ($300\text{ K}$), thermal radiation sits deep in the infrared — effectively dark to the human eye.
- Around $1273\text{ K}$ ($1000\ ^\circ\text{C}$), the short-wavelength tail of Planck's curve enters red visible light.
- Around $5778\text{ K}$, thermal radiation spans the whole visible spectrum and appears bright white (the sun).

By Kirchhoff's law, a material emits best at the same frequencies where it absorbs best.

---

## 6. The Four Pillars of Animation

All movement and changes over time fit into four basic categories:

1. **Sweep**: Moving an object along a 3D curve path.
2. **Revolve**: Spinning or orbiting an object around a directional axis.
3. **Morph**: Smoothly blending the shape of one mesh into another.
4. **Temperature**: Changing how hot a material is over time (heating up, cooling down, or pulsing).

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
