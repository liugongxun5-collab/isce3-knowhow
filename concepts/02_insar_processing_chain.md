# InSAR Processing Chain

The end-to-end pipeline from raw satellite data to a surface deformation map, with isce3 module callouts.

---

## Overview

```
Raw L0 data
    │
    ▼  [isce3.focus / isce3.stripmap]
Focused SLC image (complex-valued, slant-range coordinates)
    │
    ▼  [isce3.matchtemplate]
Coregistered SLC pair (both images on same pixel grid)
    │
    ▼  [multiply + conjugate]
Interferogram (complex, phase = range change)
    │
    ▼  [isce3.signal — filtering, multilooking]
Filtered interferogram + coherence map
    │
    ▼  [isce3.unwrap / snaphu-py]
Unwrapped phase (continuous, not wrapped 0–2π)
    │
    ▼  [subtract reference phase, apply corrections]
Displacement phase (remove topography, atmosphere)
    │
    ▼  [isce3.geocode]
Geocoded displacement map (GeoTIFF, lat/lon)
```

---

## Step 1 — Focusing (Raw → SLC)

**What:** Raw SAR data (Level 0) is a stream of pulse returns. Focusing applies matched filters in range and azimuth to compress these into a sharp SLC image.

**isce3 modules:** `isce3.focus`, `isce3.stripmap`

**Key concepts:**
- Range compression: matched filter with the transmitted pulse shape
- Azimuth compression: matched filter over the synthetic aperture
- Doppler centroid: the center frequency of the azimuth spectrum (depends on squint angle)

**Note:** For many workflows you start with an already-focused SLC (provided by the data agency) and skip this step.

---

## Step 2 — Coregistration

**What:** Two SLC images of the same area, acquired at different times, will be slightly misaligned due to orbit differences and Earth rotation. Coregistration aligns them to sub-pixel accuracy on a common grid.

**isce3 modules:** `isce3.matchtemplate`, `isce3.geometry`

**How:**
1. Compute the geometric offsets using `rdr2geo` / `geo2rdr` (orbit-based)
2. Refine using cross-correlation (matchtemplate) on small chips
3. Resample the secondary SLC onto the primary's grid

**Why it matters:** A 1-pixel misregistration introduces a phase error equivalent to the fringe spacing — completely corrupting the interferogram.

---

## Step 3 — Interferogram Formation

**What:** Multiply the primary SLC by the complex conjugate of the coregistered secondary.

```python
interferogram = slc_primary * np.conj(slc_secondary)
```

The result is complex. Its **phase** is the phase difference between acquisitions. Its **magnitude** is the coherence proxy (high = reliable phase, low = noisy).

**Phase components in the interferogram:**
```
φ_total = φ_deformation + φ_topography + φ_atmosphere + φ_noise
```

---

## Step 4 — Multilooking and Filtering

**What:** Average neighboring pixels to reduce noise at the cost of resolution. Spatial filtering suppresses random phase noise while preserving fringes.

**isce3 modules:** `isce3.signal`

**Multilook ratio:** Typically 5–20 looks in azimuth, 1–5 in range. NISAR products are pre-multilooked.

---

## Step 5 — Phase Unwrapping

**What:** The interferometric phase is wrapped modulo 2π. Unwrapping recovers the continuous phase by adding the correct integer multiple of 2π to each pixel.

**isce3 modules:** `isce3.unwrap`

**External tool:** [SNAPHU](https://web.stanford.edu/group/radar/softwareandlinks/sw/snaphu/) via [snaphu-py](https://github.com/isce-framework/snaphu-py)

**Challenge:** Unwrapping is ambiguous where coherence is low or the fringe rate is high (steep topography, fast deformation). Poor unwrapping produces "jumps" of 2π in the result.

---

## Step 6 — Reference Phase Removal

**What:** Subtract the expected phase contribution from:
- **Flat Earth phase**: phase due to the reference ellipsoid (not topography)
- **Topographic phase**: phase due to terrain height, using a DEM
- **Atmospheric phase**: tropospheric and ionospheric delay differences

**isce3 modules:** `isce3.atmosphere`, `isce3.solid_earth_tides`

After this step, the remaining phase is primarily surface deformation.

**Convert phase to displacement:**
```
displacement (m) = -φ_unwrapped * λ / (4π)
```

The negative sign: positive displacement (toward satellite) gives negative phase change.

---

## Step 7 — Geocoding

**What:** The interferogram is in slant-range/azimuth (radar) coordinates. Geocoding projects it onto a geographic grid (lat/lon or UTM).

**isce3 modules:** `isce3.geocode`

**How:** For each output map pixel, compute the corresponding radar pixel using `geo2rdr`, then interpolate the radar-coordinate product.

**Output formats:** GeoTIFF (via GDAL), NISAR HDF5 products

---

## Corrections and refinements

| Correction | When needed | isce3 module |
|-----------|-------------|-------------|
| Solid Earth tides | Always (mm-level) | `isce3.solid_earth_tides` |
| Ionospheric delay | L-band, long baselines | `isce3.atmosphere` |
| Tropospheric delay | All bands | `isce3.atmosphere` |
| DEM error | When DEM is inaccurate | Iterative correction |
| Orbital ramps | Long-wavelength phase trends | `isce3.geometry` |

---

## isce2 vs. isce3 workflow comparison

| Aspect | isce2 | isce3 |
|--------|-------|-------|
| Entry point | `insarApp.py` (CLI) | Python API / Jupyter |
| Configuration | XML files | Python function arguments |
| Processing unit | Whole scene at once | Block-based (memory efficient) |
| Output format | Binary + VRT | HDF5 (NISAR) + GeoTIFF |
| GPU support | Optional add-on | First-class (`isce3.cuda`) |
| Primary sensor | ALOS, ERS, Envisat, etc. | NISAR (+ Sentinel-1, ALOS-2) |
