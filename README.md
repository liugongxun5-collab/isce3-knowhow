# isce3 Knowhow

Personal knowledge base for learning and using [isce3](https://github.com/isce-framework/isce3) — the InSAR Scientific Computing Environment, developed at JPL for NASA's NISAR mission.

Structured after the [isce2 tutorial](https://github.com/isce-framework/isce2-docs/blob/master/tutorial/isce_tutorial.pdf) but adapted for isce3's modern Python/Jupyter API.

---

## What is isce3?

isce3 is an open-source Python/C++ library for processing Interferometric Synthetic Aperture Radar (InSAR) data. It is a ground-up redesign of isce2 with:

- A modular Python API (no monolithic CLI apps)
- C++ core with pybind11 Python bindings
- GPU acceleration via CUDA
- Primary focus on the NISAR satellite mission (L-band + S-band, launched 2024)

---

## Prerequisites

```bash
# Install via conda-forge (CPU only)
conda install -c conda-forge isce3

# Or with GPU support
conda install -c conda-forge isce3-cuda
```

Requires: Python 3.8+, Jupyter

---

## How to Use This Repo

Read in order:

### 1. Concepts (Markdown — read first)

| File | What it covers |
|------|---------------|
| [concepts/01_what_is_sar.md](concepts/01_what_is_sar.md) | SAR basics: range/azimuth, SLC, coherence, InSAR fringes |
| [concepts/02_insar_processing_chain.md](concepts/02_insar_processing_chain.md) | End-to-end pipeline: focus → coregister → interferogram → unwrap → geocode |
| [concepts/03_isce3_architecture.md](concepts/03_isce3_architecture.md) | isce3 module map, C++/Python structure, ecosystem |

### 2. Notebooks (Jupyter — run these)

| Notebook | Topic | Mirrors isce2 tutorial |
|----------|-------|----------------------|
| [01_getting_started.ipynb](notebooks/01_getting_started.ipynb) | Import, version check, module inventory | Ch. 2 |
| [02_core_objects.ipynb](notebooks/02_core_objects.ipynb) | `dateTime`, `orbit`, `statevector`, `LLH` | Building blocks |
| [03_geometry_basics.ipynb](notebooks/03_geometry_basics.ipynb) | `rdr2geo_point`: radar pixel → lat/lon | Ch. 4 (geometry half) |
| [04_alos_palsar_workflow.ipynb](notebooks/04_alos_palsar_workflow.ipynb) | TSX metadata → orbit → Doppler LUT → HDF5 | Ch. 4 (ALOS walkthrough) |
| [05_sentinel1_workflow.ipynb](notebooks/05_sentinel1_workflow.ipynb) | Sentinel-1 via `s1-reader` | Ch. 5–6 |
| [06_nisar_product_intro.ipynb](notebooks/06_nisar_product_intro.ipynb) | NISAR HDF5 product structure | Ch. 8 |
| [07_geocoding_and_unwrap.ipynb](notebooks/07_geocoding_and_unwrap.ipynb) | Geocoding + phase unwrapping with snaphu-py | Ch. 9–10 |

---

## Key Links

- [isce3 GitHub](https://github.com/isce-framework/isce3)
- [isce3 Documentation](https://isce-framework.github.io/isce3/)
- [isce2 Tutorial PDF](https://github.com/isce-framework/isce2-docs/blob/master/tutorial/isce_tutorial.pdf) (reference model for this repo)
- [isce-framework org](https://github.com/isce-framework) (dolphin, snaphu-py, s1-reader, tophu)
- [NISAR Mission](https://nisar.jpl.nasa.gov/)
