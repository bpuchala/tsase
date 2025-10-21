# Migration to NumPy 2.0+ and Modern Build System

## Summary

Successfully migrated the tsase project from `numpy.distutils` (removed in NumPy 2.0) to `meson-python`, the modern recommended build system for Python packages with compiled extensions.

## Changes Made

### 1. Created `pyproject.toml`
Modern Python packaging configuration file that replaces the old setup.py-only approach.
- Uses `meson-python` as the build backend
- Requires NumPy >= 2.0
- Defines project metadata (name, version, description, authors, dependencies)
- Homepage: http://www.henkelmanlab.org

### 2. Created `meson.build`
Meson build configuration that handles compilation of Fortran extensions.
- Generates `.pyf` signature files from Fortran code using f2py
- Builds 4 Fortran extension modules:
  - `al_` - Aluminum calculator
  - `lepspho_` - LEPSPHO calculator
  - `lj_` - Lennard-Jones calculator
  - `morse_` - Morse potential calculator
- Installs all Python source files and package data
- Installs executable scripts from `bin/` directory

### 3. Generated F2PY Signature Files
Created `.pyf` files for proper Python-Fortran interface:
- `tsase/calculators/al/code/al_.pyf`
- `tsase/calculators/lepspho/code/lepspho_.pyf`
- `tsase/calculators/lj/code/lj_.pyf`
- `tsase/calculators/morse/code/morse_.pyf`

These files define the interface between Python and the Fortran subroutines.

## Installation

The package now uses modern Python packaging standards:

```bash
# Install the package (works with NumPy 2.0+)
pip install .

# Or in editable mode for development
pip install -e .
```

## Requirements

- Python >= 3.9
- NumPy >= 2.0
- meson-python (build dependency)
- meson (build dependency)
- A Fortran compiler (e.g., gfortran)

## Verification

The migration has been tested and verified:
- ✅ Package builds successfully with NumPy 2.2.6
- ✅ All 4 Fortran extensions import correctly
- ✅ Compatible with modern Python packaging standards (PEP 517/518)

## Legacy Files

The original `setup.py` is still present in the repository but is no longer used by the build process. It can be kept for reference or removed in a future cleanup.

## Technical Details

The migration addresses the `ModuleNotFoundError: No module named 'numpy.distutils'` error that occurs when trying to install packages that used the old NumPy build system with NumPy 2.0+. The `numpy.distutils` module was officially removed in NumPy 2.0.0 (released June 2024) as it had been deprecated since NumPy 1.23.0.

The new `meson-python` build system is the officially recommended replacement for scientific Python packages with compiled extensions, as endorsed by the NumPy and SciPy communities.
