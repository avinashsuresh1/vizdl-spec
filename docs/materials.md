# Materials in VizDL (Version 1.2)

Materials define both passive matter and glowing hot matter using a parallel bank of damped harmonic oscillator modes (`[[modes]]`), plus surface `roughness`, optional `temperature`, and optional `[scattering]`.

---

## 1. The Oscillator-Mode Material Schema

Instead of RGB colors, `is_metal` flags, or separate Drude/interband formulas, a material lists one or more second-order oscillator modes in photon energy units (eV and $\text{eV}^2$):

```toml
name = "<string>"                 # Required. Unique material identifier.
description = "<string>"          # Optional.
roughness = <f64>                 # Required. Microfacet RMS slope alpha in [0.0, 1.0].
temperature = <f64>               # Optional. Default: 300.0. Absolute temperature T in Kelvin (>= 0.0).

# One or more passive second-order Laplace modes:
# eps(s) = 1 + sum_k S_k / (s^2 + Gamma_k * s + E_0k^2), evaluated at s = -i*E.
[[modes]]
natural_energy = <f64>                 # Required. Undamped natural energy hbar*omega_0 in eV (>= 0.0; 0.0 for free electrons).
damping = <f64>                   # Required. Decay / collision energy hbar*gamma in eV (>= 0.0).
strength = <f64>                  # Required. Coupling strength S_k in eV^2 (>= 0.0).

# Optional bulk volumetric scattering (omitted = clear, non-scattering medium).
[scattering]
coefficient = <f64>               # Required (if block present). Reference scattering sigma_s0 at 550 nm in m^-1 (>= 0.0).
exponent = <f64>                  # Optional. Default: 0.0. Wavelength exponent p (0.0 = Mie/white, 4.0 = Rayleigh/blue sky).
anisotropy = <f64>                # Optional. Default: 0.0. Henyey-Greenstein asymmetry g in [-1.0, 1.0].
```

### Separation of Concerns
Material files encode **intrinsic matter properties only**:
- Physical **thickness** $d$ ($\text{m}$) belongs on geometry.
- **Environment / sky** belongs on the scene.
- **Exposure and display tone mapping** belong on the camera.

*(Fluorescence, non-thermal cold emission such as LEDs/lasers via chemical potential $\mu$, anisotropic crystals, and tabulated $(n(\lambda), \kappa(\lambda))$ measurements are deferred beyond Version 1.2.)*

---

## 2. Physical Scale Boundaries (`visual.toml`)

Workspace domain boundaries are declared in `visual.toml` at the workspace root for validation and optional internal normalization:

$$u = \frac{x - \min}{\max - \min} \iff x = \min + u \cdot (\max - \min)$$

| Property | Default Min | Default Max | Physical Unit | Physical Scale Meaning |
| :--- | :--- | :--- | :--- | :--- |
| `mode_natural_energy` | `0.0` | `30.0` | $\text{eV}$ | `0.0` (free electrons in metals), `1.5–3.5` (visible bands), `4–15` (UV bound modes) |
| `mode_damping` | `0.0` | `10.0` | $\text{eV}$ | `0.0` (lossless), `0.02–0.07` (noble metals), `0.3–2.0` (broad visible bands) |
| `mode_strength` | `0.0` | `500.0` | $\text{eV}^2$ | Proportional to electron density times oscillator probability |
| `roughness` | `0.0` | `1.0` | dimensionless | Microfacet RMS slope $\alpha$: mirror (`0.0`) to rough matte (`1.0`) |
| `temperature` | `0.0` | `50000.0` | $\text{K}$ | Absolute temperature: room temp (`300`), red-hot metal (`1273`), sun (`5778`) |
| `scattering_coefficient` | `0.0` | `1000.0` | $\text{m}^{-1}$ | Bulk scattering $\sigma_{s0}$ at $\lambda_0 = 550\text{ nm}$ |
| `scattering_exponent` | `0.0` | `4.0` | dimensionless | `0.0` (Mie / clouds / opaque paint) to `4.0` (Rayleigh / air) |
| `scattering_anisotropy` | `-1.0` | `1.0` | dimensionless | Back-scattering (`-1`), isotropic (`0`), forward-scattering (`+1`) |

---

## 3. Unified Physical Equations

### 3.1 Complex Permittivity from Second-Order Modes
Every mode is a passive second-order Laplace transfer function:

$$H_k(s) = \frac{S_k}{s^2 + \Gamma_k s + E_{0,k}^2}$$

Summing all modes in parallel and evaluating along the Fourier axis ($s = -iE$, where $E = \hbar\omega$ is photon energy in eV) gives the complex relative permittivity:

$$\tilde{\epsilon}(E) = 1 + \sum_k \frac{S_k}{E_{0,k}^2 - E^2 - i\,\Gamma_k E}$$

Taking the principal complex square root yields the complex refractive index ($\kappa \ge 0$):

$$\tilde{n}(E) = n(E) + i\kappa(E) = \sqrt{\tilde{\epsilon}(E)}$$

- **Why `natural_energy`, `damping`, and `strength`?** In the time domain each mode's impulse response is a damped sine wave:
  $$h_k(t) \propto S_k\,e^{-(\Gamma_k/2)t}\sin(\omega_{d,k} t)$$
  `damping` is the decay rate (real part of the pole), `natural_energy` sets the resonance position (imaginary part for underdamped modes, or `0.0` for free electrons), and `strength` scales how strongly light couples to it.
- **Passivity & causality**: With $E_{0,k} \ge 0$, $\Gamma_k \ge 0$, and $S_k \ge 0$, every pole lies in the left half of the s-plane. Real and imaginary parts automatically obey the Kramers–Kronig (gain–phase) relation.
- **Metals vs. dielectrics without flags**: Setting `natural_energy = 0.0` turns a mode into a free-electron (Drude) response automatically; setting `natural_energy` in the UV gives a clear dielectric with natural chromatic dispersion.

### 3.2 Reflection, Extinction, and Energy Conservation
- Surface reflection uses exact unpolarized complex Fresnel reflectance $R(\theta_i, n, \kappa)$ (at normal incidence, $R = |(1 - \tilde{n})/(1 + \tilde{n})|^2$).
- Roughness $\alpha$ drives the GGX / Trowbridge-Reitz microfacet distribution $D(\mathbf{h}, \alpha)$ and Smith masking-shadowing $G_1(\theta, \alpha)$.
- Bulk transmission follows Beer–Lambert extinction over the geometry's optical path length $d$:
  $$T(\lambda) = \exp\!\left(-\frac{4\pi\kappa(\lambda)\, d}{\lambda}\right)$$
- Energy is conserved at every wavelength: $R + T + A = 1.0$.

### 3.3 Volumetric Scattering
When `[scattering]` is present, the scattering coefficient varies with wavelength as:

$$\sigma_s(\lambda) = \sigma_{s0} \left(\frac{\lambda_0}{\lambda}\right)^p, \qquad \lambda_0 = 550\text{ nm}$$

- **`exponent = 4.0`** reproduces Rayleigh scattering (short blue wavelengths scatter much more strongly than red — clear air, blue sky, orange sunset).
- **`exponent = 0.0`** reproduces wavelength-independent Mie/geometric scattering (white clouds, opaque paints, ceramics).
- **`anisotropy` ($g$)** sets the Henyey-Greenstein phase function directionality.

### 3.4 Thermal Emission (Planck + Kirchhoff)
Thermal radiance at photon energy $E$ and temperature $T$ (thermal energy $E_T = k_B T$) follows Planck's law, weighted by spectral emissivity $\varepsilon(E)$:

$$L(E, T) = \varepsilon(E) \cdot \frac{2 E^3}{h^3 c^2} \cdot \frac{1}{\exp\!\left(E / k_B T\right) - 1}$$

For opaque bodies in thermal equilibrium, Kirchhoff's law links emission directly to the oscillator model: $\varepsilon(E) = 1 - R(E)$.

- At **300 K** ($k_B T \approx 0.026\text{ eV}$), visible emission is essentially zero.
- At **1273 K** ($1000\ ^\circ\text{C}$, $k_B T \approx 0.11\text{ eV}$), red photons are orders of magnitude brighter than green or blue — producing a dull red glow.
- At **5778 K** ($k_B T \approx 0.50\text{ eV}$), emission fills the visible band as bright white sunlight.

---

## 4. Reference Examples

All values below have been numerically checked at red (650 nm / 1.91 eV), green (550 nm / 2.25 eV), and blue (460 nm / 2.70 eV).

### Mirror Metal (Silver-like Conductor)
Gives $R \approx 0.992$ (R), $0.987$ (G), $0.968$ (B) with 2 modes:
```toml
name = "mirror_metal"
roughness = 0.04

[[modes]]
natural_energy = 0.0           # Free electrons (omega_p = 9.0 eV -> S = 81 eV^2)
damping = 0.02
strength = 81.0

[[modes]]
natural_energy = 5.0           # UV bound-electron screening
damping = 0.4
strength = 65.0
```

### Gold
Gives $R \approx 0.927$ (R), $0.766$ (G), $0.468$ (B) with 3 modes:
```toml
name = "gold"
roughness = 0.08

[[modes]]
natural_energy = 0.0           # Free conduction electrons
damping = 0.07
strength = 81.0

[[modes]]
natural_energy = 2.8           # 5d -> 6s interband absorption in blue/green
damping = 0.55
strength = 11.0

[[modes]]
natural_energy = 4.2           # Deeper UV bound transitions
damping = 1.4
strength = 62.0
```

### Clear Optical Glass
Gives $n \approx 1.520$ (R), $1.525$ (G), $1.532$ (B) with natural dispersion from 1 mode:
```toml
name = "dielectric_glass"
roughness = 0.02

[[modes]]
natural_energy = 12.0
damping = 0.0
strength = 184.0
```

### Liquid Water
Gives $n \approx 1.339$ (R), $1.342$ (G), $1.346$ (B) from 1 mode:
```toml
name = "water"
roughness = 0.02

[[modes]]
natural_energy = 12.5
damping = 0.0
strength = 121.0
```

### Amber Resin (Tinted Transmissive Polymer)
Transmits red/green and strongly absorbs blue ($T_{1\,\mu\text{m}} \approx 0.68$ R, $0.40$ G, $0.01$ B):
```toml
name = "amber_resin"
roughness = 0.12

[[modes]]
natural_energy = 3.0
damping = 0.5
strength = 2.0

[[modes]]
natural_energy = 10.0
damping = 0.0
strength = 125.0
```

### Glossy Crimson (Opaque Pigmented Dielectric)
Strongly absorbs green/blue ($T_{1\,\mu\text{m}} \approx 0.50$ R, $0.07$ G, $0.001$ B) with opaque bulk scattering:
```toml
name = "glossy_crimson"
roughness = 0.15

[[modes]]
natural_energy = 2.55
damping = 0.45
strength = 1.2

[[modes]]
natural_energy = 10.0
damping = 0.0
strength = 118.0

[scattering]
coefficient = 800.0
exponent = 0.0
anisotropy = 0.0
```

### Radiant Sun (5778 K Thermal Emitter)
Broadband damped plasma ($R \approx 0.02\text{–}0.05$, emissivity $\varepsilon \approx 0.95\text{–}0.98$ across visible):
```toml
name = "radiant_sun"
roughness = 0.55
temperature = 5778.0

[[modes]]
natural_energy = 0.0
damping = 2.0
strength = 4.0

[scattering]
coefficient = 1000.0
exponent = 0.0
anisotropy = 0.0
```

### Rayleigh Air Layer (Conceptual Scattering Example)
```toml
name = "air"
roughness = 0.0

[[modes]]
natural_energy = 12.0
damping = 0.0
strength = 0.086          # n ~ 1.0003 near sea level

[scattering]
coefficient = 0.000012    # ~1.2e-5 m^-1 at 550 nm (blue sky over km paths)
exponent = 4.0            # Rayleigh 1/lambda^4 scattering
anisotropy = 0.0
```
