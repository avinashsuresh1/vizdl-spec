# Materials in VizDL

Materials define passive matter and self-radiant active matter from a minimal 7-parameter condensed-matter analytic model.

---

## 1. The 7-Parameter Material Model

In VizDL, materials are defined directly in canonical physical units rather than arbitrary RGB colors or `is_metal` flags. Using physical units avoids any ambiguity around values near or below `1.0` (such as `eps_inf >= 1.0` or `damping` in `0.02–0.5 eV`).

```toml
name = "<string>"                 # Required. Unique material identifier.
description = "<string>"          # Optional.
plasma_energy = <f64>             # Required. Free-electron plasma energy (hbar * omega_p) in eV (>= 0.0).
damping = <f64>                   # Required. Electronic collision rate (hbar * gamma) in eV (>= 0.0).
eps_inf = <f64>                   # Required. High-frequency bound-electron permittivity (>= 1.0).
energy_gap = <f64>                # Required. Interband / absorption onset energy (E_g) in eV (>= 0.0).
roughness = <f64>                 # Required. Microfacet RMS slope alpha in [0.0, 1.0].
scattering = <f64>                # Required. Bulk volumetric scattering coefficient (sigma_s) in m^-1 (>= 0.0).
excitation = <f64>                # Optional. Default: 0.0. Fractional electronic pumping in [0.0, 1.0].
```

### Separation of Concerns
Material files encode **intrinsic matter properties only**:
- Physical **thickness** $d$ ($\text{m}$) belongs on geometry.
- **Lighting and environment radiance** belong on the scene.
- **Exposure and display tone mapping** belong on the camera.

*(Tabulated $(n(\lambda), \kappa(\lambda))$ spectral curves may be supported as a future extension when measured laboratory fidelity is required beyond this 7-parameter analytic model.)*

---

## 2. Physical Scale Boundaries (`visual.toml`)

Workspace domain boundaries are declared in `visual.toml` at the workspace root for validation and optional internal normalization:

$$u = \frac{x - \min}{\max - \min} \iff x = \min + u \cdot (\max - \min)$$

Implementations provide clearly labelled code-level defaults. When `visual.toml` is present, its values strictly override these defaults:

| Property | Default Min | Default Max | Physical Unit | Physical Scale Meaning |
| :--- | :--- | :--- | :--- | :--- |
| `plasma_energy` | `0.0` | `20.0` | $\text{eV}$ | Free-electron plasma energy $\hbar\omega_p$: insulators ($0.0$), Ag/Au ($\approx 9.0$), Al ($\approx 15.8$) |
| `damping` | `0.0` | `5.0` | $\text{eV}$ | Electronic collision rate $\hbar\gamma$: lossless ($0.0$), Ag/Au ($0.02\text{–}0.07$), lossy metals higher |
| `eps_inf` | `1.0` | `20.0` | dimensionless | High-frequency permittivity $\epsilon_\infty$: vacuum ($1.0$), glass ($\approx 2.28$), diamond ($\approx 5.84$), noble metals ($\approx 3.7\text{–}10$) |
| `energy_gap` | `0.0` | `10.0` | $\text{eV}$ | Interband / absorption onset $E_g$: gapless ($0.0$), Au ($\approx 2.4$), diamond ($5.5$), quartz ($\approx 9.0$) |
| `roughness` | `0.0` | `1.0` | dimensionless | Microfacet RMS slope $\alpha$: mirror ($0.0$) to rough diffuse-like surface ($1.0$) |
| `scattering` | `0.0` | `1000.0` | $\text{m}^{-1}$ | Bulk volumetric scattering $\sigma_s$: optically clear ($0.0$) to opaque ceramics and plastics |
| `excitation` | `0.0` | `1.0` | dimensionless | Fractional population inversion: ground state ($0.0$) to inversion ($1.0$) |

### Example `visual.toml`
```toml
name = "VisualWorld"
description = "Global physical domain boundaries for the 7-parameter condensed-matter material model"

[properties.plasma_energy]
min = 0.0
max = 20.0

[properties.damping]
min = 0.0
max = 5.0

[properties.eps_inf]
min = 1.0
max = 20.0

[properties.energy_gap]
min = 0.0
max = 10.0

[properties.roughness]
min = 0.0
max = 1.0

[properties.scattering]
min = 0.0
max = 1000.0

[properties.excitation]
min = 0.0
max = 1.0
```

---

## 3. Unified Physical Equations and Parameter Roles

### 3.1 Complex Dielectric Function ($\tilde{\epsilon}$)
A single Drude–interband dielectric function unifies conductors, semiconductors, and insulators:

$$\tilde{\epsilon}(\omega) = \epsilon_\infty - \frac{\omega_p^2}{\omega^2 + i\gamma\omega} + \tilde{\epsilon}_{\text{interband}}(\omega; E_g)$$

Taking the principal complex square root yields the complex refractive index ($\kappa \ge 0$):

$$\tilde{n}(\omega) = n(\omega) + i\kappa(\omega) = \sqrt{\tilde{\epsilon}(\omega)}$$

- **Dielectric / Insulator (`plasma_energy = 0.0`)**: The Drude term vanishes identically. Below `energy_gap`, the material is transparent with refractive index $n = \sqrt{\epsilon_\infty}$.
- **Conductor / Metal (`plasma_energy > 0.0`)**: Free electrons produce strong broadband reflection without requiring any `is_metal` cutoff. `damping` controls reflectivity loss and `eps_inf` + `energy_gap` shape interband color (e.g., gold, copper vs. silver, aluminum).

### 3.2 Parameter Roles
- **`plasma_energy` ($\hbar\omega_p$, eV)**: Free-electron density expressed directly as plasma energy. Eliminates hardcoded metal classification thresholds.
- **`damping` ($\hbar\gamma$, eV)**: Bulk electronic collision rate. Distinguishes shiny low-loss metals (Ag, Au) from duller high-loss metals (Ti, Fe).
- **`eps_inf` ($\epsilon_\infty \ge 1.0$)**: Bound-electron background permittivity. Directly sets $n = \sqrt{\epsilon_\infty}$ in transparent dielectrics and captures $d$-band screening in noble/transition metals.
- **`energy_gap` ($E_g$, eV)**: Interband / optical absorption threshold. Photons above $E_g$ are attenuated, producing hue in both tinted dielectrics and interband-colored metals.
- **`roughness` ($\alpha \in [0.0, 1.0]$)**: Microfacet RMS slope driving the GGX / Trowbridge-Reitz normal distribution $D(\mathbf{h}, \alpha)$ and Smith-GGX masking-shadowing $G_1(\theta, \alpha)$.
- **`scattering` ($\sigma_s \ge 0.0$, $\text{m}^{-1}$)**: Bulk volumetric scattering coefficient. Clear glass and resin use `scattering = 0.0`; opaque plastics, paints, and ceramics use high $\sigma_s$. Combined with Beer–Lambert extinction:
  $$T(\lambda) = \exp\!\left(-\frac{4\pi\kappa(\lambda)\, d}{\lambda}\right)$$
  over the geometry's optical path length $d$.
- **`excitation` ($\epsilon \in [0.0, 1.0]$)**: Optional non-thermal electronic pumping. When $\epsilon > 0.0$, the material radiates emission at its characteristic spectral distribution:
  $$\Phi_{\text{emit}} = \epsilon \cdot L_{\max}$$

### 3.3 Interface Reflectance and Energy Conservation
Surface reflection follows exact unpolarized complex Fresnel reflectance $R(\theta_i, n, \kappa)$ (Born & Wolf). Every interaction conserves energy:

$$R + T + A = 1.0$$

---

## 4. Physical Material Reference Examples

### Mirror Metal (Silver-like Conductor)
```toml
name = "polished_metal"
plasma_energy = 9.0       # Free-electron plasma energy (eV)
damping = 0.02            # Low collision rate for high specular reflectance (eV)
eps_inf = 3.7             # Background bound-electron permittivity
energy_gap = 3.9          # UV interband onset -> neutral silver reflection (eV)
roughness = 0.04          # Mirror polish
scattering = 0.0          # Metallic surface (zero volumetric transmission)
```

### Gold (Interband-Colored Conductor)
```toml
name = "gold"
plasma_energy = 9.0       # Free-electron plasma energy (eV)
damping = 0.07            # Low Drude damping (eV)
eps_inf = 9.8             # Real d-band background permittivity
energy_gap = 2.4          # 5d -> 6s interband onset absorbs blue/green (eV)
roughness = 0.08          # Polished gold surface
scattering = 0.0
```

### Clear Optical Glass (Transparent Dielectric)
```toml
name = "clear_glass"
plasma_energy = 0.0       # Insulator (no free electrons)
damping = 0.0
eps_inf = 2.28            # n = sqrt(2.28) ~ 1.51
energy_gap = 9.0          # Wide UV gap (transparent across visible spectrum, eV)
roughness = 0.02          # Optical polish
scattering = 0.0          # Clear bulk medium
```

### Amber Resin (Tinted Transmissive Polymer)
```toml
name = "amber_resin"
plasma_energy = 0.0
damping = 0.0
eps_inf = 2.37            # n ~ 1.54
energy_gap = 2.35         # Selective blue/violet absorption (eV)
roughness = 0.12          # Glossy cast polymer
scattering = 0.0          # Translucent bulk medium
```

### Glossy Crimson (Opaque Pigmented Dielectric)
```toml
name = "glossy_crimson"
plasma_energy = 0.0
damping = 0.0
eps_inf = 2.25            # n = 1.50 clearcoat interface
energy_gap = 2.15         # Absorbs green/blue; scatters red (eV)
roughness = 0.15          # Glossy finish
scattering = 800.0        # Strong bulk scattering -> opaque body (m^-1)
```

### Radiant Beacon (Self-Illuminating Active Matter)
```toml
name = "radiant_beacon"
plasma_energy = 0.0
damping = 0.0
eps_inf = 2.25
energy_gap = 2.8          # Visible emission spectrum (eV)
roughness = 0.10
scattering = 100.0        # Soft internal diffusion (m^-1)
excitation = 0.90         # High electronic pump driving emission
```
