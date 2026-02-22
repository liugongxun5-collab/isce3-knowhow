# isce3 Architecture

## How isce3 is structured

isce3 is a **C++ library with Python bindings**. The C++ core (in `cxx/isce3/`) provides the compute-intensive algorithms; the Python layer (in `python/packages/isce3/`) exposes them and adds higher-level utilities.

```
isce3/
├── cxx/isce3/          # C++ implementations (compiled to shared library)
├── python/packages/isce3/
│   ├── ext/isce3/      # pybind11 bindings — direct wrappers of C++ classes
│   └── <module>/       # Python additions on top of C++ bindings
├── share/nisar/        # NISAR mission configs, schemas, default values
├── tests/              # Unit and integration tests
└── share/isce3/        # Example scripts (tsx_doppler.py, etc.)
```

### The import chain

```python
from isce3.core import orbit          # Python module
# → isce3/python/packages/isce3/core/__init__.py
#   → from isce3.ext.isce3.core import *   # C++ binding
#   + additional Python utilities
```

---

## Module Map

| Module | Purpose | Key classes/functions |
|--------|---------|----------------------|
| `isce3.core` | Base types: time, orbit, coordinates | `dateTime`, `timeDelta`, `orbit`, `statevector`, `ellipsoid`, `lut2d`, `LLH` |
| `isce3.geometry` | Radar ↔ geographic coordinate transforms | `rdr2geo_point`, `rdr2geo_cone`, `geo2rdr`, `compute_incidence_angle` |
| `isce3.focus` | SAR image focusing algorithms | Range/azimuth compression |
| `isce3.stripmap` | Stripmap-mode processing pipeline | Full stripmap workflow |
| `isce3.geocode` | Range-Doppler → map projection | `geocode_slc`, `geocode` |
| `isce3.geogrid` | Geographic grid generation and handling | `GeoGridParameters` |
| `isce3.matchtemplate` | Template matching / cross-correlation | Offset estimation for coregistration |
| `isce3.signal` | Signal processing | Filtering, FFT, multilooking, spectral utilities |
| `isce3.math` | Math utilities | Interpolation, polynomial fitting, `LUT2D` |
| `isce3.unwrap` | Phase unwrapping | SNAPHU wrapper, ICU |
| `isce3.io` | Raster I/O | `Raster` class (wraps GDAL), HDF5 helpers |
| `isce3.image` | Image operations | Resample, crop, statistics |
| `isce3.product` | NISAR product I/O | `RadarGridParameters`, `GeoGridParameters`, `SLC` |
| `isce3.parsers` | Metadata parsers | Sensor XML parsing |
| `isce3.antenna` | Antenna pattern modeling | Elevation/azimuth beam patterns |
| `isce3.cal` | Radiometric calibration | Absolute calibration, noise equivalent sigma |
| `isce3.polsar` | Polarimetric SAR | Decomposition, scattering matrices |
| `isce3.noise` | Noise estimation | NESZ, thermal noise correction |
| `isce3.atmosphere` | Atmospheric corrections | Ionosphere, troposphere |
| `isce3.solid_earth_tides` | Solid Earth tide corrections | IERS-based corrections |
| `isce3.splitspectrum` | Spectral splitting | Sub-band processing for ionosphere |
| `isce3.container` | Data container types | Typed data structures |
| `isce3.cuda` | GPU-accelerated versions | Mirror of CPU modules |
| `isce3.ext` | Raw C++ bindings | `isce3.ext.isce3.*` — use parent modules instead |

---

## Key design patterns

### Lowercase class names (unlike most Python libs)

isce3 uses lowercase names for core C++ wrapper classes — a consequence of C++ conventions:

```python
from isce3.core import orbit, statevector, dateTime, timeDelta, lut2d
# NOT: Orbit, StateVector, DateTime, TimeDelta
```

Higher-level Python-only classes use normal PascalCase: `LLH`, `RadarGridParameters`, `GeoGridParameters`.

### `isceextension` for low-level C++ objects

Some objects (quaternion attitudes, DEM interpolator) live in:

```python
from isce3 import isceextension as ie
attitude = ie.pyQuaternion(dt_array, quaternion_array)
dem = ie.pyDEMInterpolator(height=0.0)     # flat Earth at given height
```

### Raster I/O via GDAL

isce3 wraps GDAL for all raster I/O:

```python
from isce3.io import Raster
raster = Raster("output.tif")   # or .vrt, .h5, etc.
```

Supports GeoTIFF, HDF5 datasets, VRT virtual rasters.

### Block-based processing

Large arrays are processed in blocks for memory efficiency:

```python
from isce3.core import BlockParam, block_param_generator
```

---

## The isce-framework ecosystem

isce3 is the core library. These companion packages from [github.com/isce-framework](https://github.com/isce-framework) extend it:

| Package | Purpose | Install |
|---------|---------|---------|
| [isce3](https://github.com/isce-framework/isce3) | Core library | `conda install -c conda-forge isce3` |
| [dolphin](https://github.com/isce-framework/dolphin) | Phase linking for displacement time-series | `pip install dolphin` |
| [snaphu-py](https://github.com/isce-framework/snaphu-py) | Python bindings for SNAPHU phase unwrapper | `pip install snaphu` |
| [tophu](https://github.com/isce-framework/tophu) | Multi-scale 2D phase unwrapping | `pip install tophu` |
| [s1-reader](https://github.com/isce-framework/s1-reader) | Sentinel-1 burst SLC reader | `pip install s1-reader` |
| [fringe](https://github.com/isce-framework/fringe) | Fine resolution InSAR with eigenvectors | Source build |
| [sweets](https://github.com/isce-framework/sweets) | End-to-end time-series workflow | `pip install sweets` |

---

## isce2 vs. isce3 architecture comparison

| Aspect | isce2 | isce3 |
|--------|-------|-------|
| Language | Python + C/Fortran | C++17 + Python (pybind11) |
| Build | SCons / CMake | CMake + scikit-build-core |
| API style | Application scripts (`insarApp.py`) | Library modules |
| GPU | Optional (limited) | First-class CUDA support |
| Sensors | ~10 platforms built-in | Modular parsers, NISAR primary |
| Product format | Binary + XML/VRT | HDF5 (NISAR standard) |
| Time system | Custom | ISO 8601 throughout |
| Status | Stable, production | Active development |

The mental model shift from isce2 to isce3: instead of calling `insarApp.py` with an XML config file, you write Python code that assembles the processing pipeline from isce3 modules.
