# What is SAR?

## Synthetic Aperture Radar — the short version

A conventional camera needs sunlight and a clear sky. SAR is a **microwave imaging system** that carries its own illumination and penetrates clouds and darkness. The satellite transmits radar pulses, records the echoes, and produces images of the Earth's surface regardless of weather or time of day.

The word "synthetic aperture" refers to how high resolution is achieved: as the satellite moves along its track, it repeatedly illuminates the same ground patch from slightly different angles. Processing these echoes together synthesizes a very large virtual antenna — much larger than any physical antenna you could put on a satellite — which is what enables fine resolution.

**NISAR** (launched 2024) achieves ~5–10 m resolution with a 240 km swath using this principle.

---

## Key vocabulary

### Range and azimuth

SAR images have two dimensions with different physical meanings:

| Dimension | Direction | Physical meaning |
|-----------|-----------|-----------------|
| **Range** | Perpendicular to flight path | Distance from satellite to target (measured via pulse travel time) |
| **Azimuth** | Along flight path | Position along the satellite's track |

Range is sometimes called the **cross-track** direction; azimuth is the **along-track** direction.

### Slant range vs. ground range

The radar measures the **slant range** — the direct line-of-sight distance to the target. This is not the same as horizontal ground distance because the radar looks sideways at an angle (the **incidence angle**, typically 30–45°).

Raw SAR data lives in **slant-range coordinates**. Most isce3 processing works in slant range until a final geocoding step converts to map coordinates.

### SLC — Single Look Complex

The most basic SAR image product is an SLC:
- Each pixel contains a **complex number**: `amplitude * exp(i * phase)`
- **Amplitude** ≈ radar reflectivity of the surface
- **Phase** encodes the two-way travel distance: `φ = -4π R / λ` (where R = slant range, λ = wavelength)
- Phase wraps modulo 2π, so the raw phase looks like noise unless you compare two images

SLCs are the input to interferometric processing.

### Coherence

When two SAR images observe the same area from nearly the same position, their phases are correlated — they are said to be **coherent**. Coherence (γ, 0–1) measures how well-correlated two images are:

- γ ≈ 1: surface hasn't changed, phase difference is meaningful
- γ ≈ 0: surface has changed (vegetation growth, flooding, etc.), phase is noise

Coherence is lost by:
- **Temporal decorrelation**: surface changes between acquisitions
- **Baseline decorrelation**: large geometry differences between passes
- **Doppler decorrelation**: different look directions in azimuth

### InSAR — Interferometric SAR

By multiplying one SLC by the complex conjugate of another, we form an **interferogram**:

```
interferogram[i,j] = SLC_1[i,j] * conj(SLC_2[i,j])
```

The phase of this product is the **phase difference** between the two acquisitions, which contains information about:
- Topographic height (if images are from slightly different positions)
- Surface deformation (if images are from different times)
- Atmospheric delay changes
- Noise

### The fringe equation

One complete 2π phase cycle is called a **fringe**. Because radar is round-trip, one fringe corresponds to half a wavelength of range change:

```
Δrange = λ/2  per fringe
```

| Band | Wavelength (λ) | Displacement per fringe |
|------|---------------|------------------------|
| L-band (NISAR L) | ~24 cm | ~12 cm |
| S-band (NISAR S) | ~12 cm | ~6 cm |
| C-band (Sentinel-1) | ~5.6 cm | ~2.8 cm |
| X-band (TerraSAR-X) | ~3.1 cm | ~1.5 cm |

L-band is more sensitive to large deformations (earthquakes, ice flow) and penetrates vegetation better. C-band is more sensitive to small deformations (subsidence).

---

## What isce3 does with all this

isce3 takes SLC images and turns them into **geocoded surface deformation maps**. The core challenge is geometry: converting between the satellite's slant-range/azimuth coordinate system and geographic coordinates (lat/lon/height) while accounting for the orbit, the Earth's ellipsoidal shape, and topography.

See [02_insar_processing_chain.md](02_insar_processing_chain.md) for the step-by-step pipeline.
