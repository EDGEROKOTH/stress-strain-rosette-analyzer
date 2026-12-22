# 2D Stress & Strain Rosette Analyzer

An interactive browser-based engineering web application for 2D plane stress transformation, Mohr's circle visualization, rotated stress elements, and strain rosette analysis (rectangular 0°/45°/90° and delta 0°/60°/120°).

## Features
- **2D Stress Analysis**: Computes principal stresses (σ1, σ2), principal angles (θp1, θp2), maximum in-plane shear stress (τmax), average normal stress (σavg), and transformed stresses (σx', σy', τx'y') on any arbitrary plane θ.
- **Interactive Visuals**: Live Mohr's circle (drag directly on the circle to rotate plane angle θ) and synchronized rotated stress element with color-coded tension, compression, and shear arrows.
- **Strain Rosette Analysis**: Supports rectangular (0°, 45°, 90°) and delta (0°, 60°, 120°) rosettes, isotropic linear elastic Hooke's law under plane stress, out-of-plane strain εz, and one-click transfer into the 2D Stress Analyzer.
- **Built-in Validation**: 5 automated test scenarios comparing independent hand calculations with live application outputs.

## Sign Conventions
- **Normal stress (σ)**: positive (+) in tension, negative (−) in compression.
- **Shear stress (τxy)**: positive (+) pointing in +y direction on the +x face.
- **Angle (θ)**: positive (+) counter-clockwise (CCW) from the +x axis.
- **Mohr's circle**: +τ (and +γ/2) plotted downward so a CCW rotation of 2θ on the circle matches a CCW rotation of θ on the physical element.

## Core Equations
### Plane Stress Transformation
- σ_avg = (σx + σy) / 2
- R = τ_max = √[((σx − σy)/2)² + τxy²]
- σ1, σ2 = σ_avg ± R
- tan(2θp) = 2τxy / (σx − σy)
- σx' = σ_avg + [(σx − σy)/2]cos(2θ) + τxy·sin(2θ)
- τx'y' = −[(σx − σy)/2]sin(2θ) + τxy·cos(2θ)

### Strain Rosettes
- **Rectangular (0°, 45°, 90°)**: εx = εa, εy = εc, γxy = 2εb − (εa + εc)
- **Delta (0°, 60°, 120°)**: εx = εa, εy = [2(εb + εc) − εa]/3, γxy = (2/√3)(εb − εc)

### Isotropic Plane Stress (Hooke's Law)
- σ1 = [E / (1 − ν²)](ε1 + νε2)
- σ2 = [E / (1 − ν²)](ε2 + νε1)
- τxy = G·γxy, where G = E / [2(1 + ν)]
- εz = −[ν / (1 − ν)](εx + εy)

## Assumptions
1. Plane stress condition (σz = τxz = τyz = 0).
2. Homogeneous, isotropic, linearly elastic material.
3. Small-strain theory; Poisson's ratio −1 < ν < 0.5.

## Validation Summary
| Case | Inputs | Key Expected | Key Computed | Status |
| --- | --- | --- | --- | --- |
| 1. Pure Shear | σx=0, σy=0, τxy=50 MPa, θ=45° | σ1=50, σ2=-50, θp1=45° | Matches (±0.00) | PASS |
| 2. General Biaxial | σx=80, σy=-40, τxy=30 MPa, θ=30° | σ1=87.08, σ2=-47.08, σx'=75.98 | Matches (±0.01) | PASS |
| 3. Uniaxial Tension | σx=100, σy=0, τxy=0 MPa, θ=45° | σx'=50, σy'=50, τx'y'=-50 | Matches (±0.00) | PASS |
| 4. Rect. Rosette | εa=400, εb=200, εc=-100 με; Steel | γxy=100 με, σ1=82.08 MPa | Matches (±0.01) | PASS |
| 5. Delta Rosette | εa=300, εb=150, εc=-150 με; Al | γxy=346.41 με, σ1=24.37 MPa | Matches (±0.01) | PASS |

## Deployment (GitHub Pages)
1. Push `index.html` and `README.md` to a public GitHub repository.
2. Enable **Settings → Pages → Deploy from a branch (main / root)**.
3. Access the live app at `https://<username>.github.io/<repo-name>/`.
