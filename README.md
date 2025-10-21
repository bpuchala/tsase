*This repository contains a version of `tsase` modified by Brian Puchala using `Claude Code` to migrate `tsase` from `numpy.distutils` to `meson-python` for compatibility with NumPy >= 2.0. All modifications are tracked in git and the modified project is licensed under the GNU General Public License v3.0, or (at your option) any later version. `Claude Code` summarized the changes made in [CHANGES.md](CHANGES.md)*


# (modified) TSASE: Transition State Library for ASE 

TSASE is a Python library built upon the [Atomic Simulation Environment (ASE)](https://wiki.fysik.dtu.dk/ase/index.html) for performing transition state theory calculations and saddle point searches.

## Overview

TSASE provides tools and methods for:

- **Saddle Point Searches**: Finding transition states using methods like dimer and nudged elastic band (NEB)
- **Transition State Calculations**: Computing reaction pathways and energy barriers
- **Optimization**: Various optimization algorithms including basin hopping and minima hopping
- **Molecular Dynamics**: MD simulation capabilities
- **Structure Analysis**: Tools for analyzing atomic structures
- **Calculators**: Built-in potential calculators (Lennard-Jones, Morse, EAM, etc.)

## Installation

### Requirements

- Python (2.7 or 3.x)
- NumPy
- ASE (Atomic Simulation Environment)
- Fortran compiler (for building extensions)

### Install from source

```bash
python setup.py install
```

## Features

### Saddle Point Search Methods

- **Dimer Method**: Efficient saddle point search without Hessian calculation
- **Nudged Elastic Band (NEB)**: Finding minimum energy paths between states
- **Super-String (SS) Methods**: Advanced NEB variants

### Optimization Algorithms

- BFGS and L-BFGS optimizers
- Minima hopping for global optimization
- Basin hopping methods
- Molecular dynamics minimization

### Calculators

Built-in potential calculators for various systems:
- Aluminum (EAM)
- Lennard-Jones
- Morse potential
- Transition metals (Mo, W)
- Semiconductors (Si)
- Alloys (LiSi)
- Metal oxides (CuO)

### Utilities

- File format conversion tools (LAMMPS, XYZ, etc.)
- Structure visualization
- Kinetic Monte Carlo (KMC)
- TEM simulation tools

## Documentation

For detailed documentation, see the `docs/` directory or visit [http://theory.cm.utexas.edu/henkelman/code/tsase/](http://theory.cm.utexas.edu/henkelman/code/tsase/).

## Contributors

- Rye Terrell (UT)
- Sam Chill (UT)
- Penghao Xiao (UT)
- Juliana Duncan (UT)
- Shannon Stauffer (UT)
- Rileigh Bandy (UT)
- Jan Janssen (LANL)

## License

This project is licensed under the GNU General Public License v3.0, or (at your option) any later version. A copy of the GNU General Public License is available at http://www.gnu.org/licenses/. A copy of v3.0 has been included in this repository as [LICENSE.txt](LICENSE.txt).

## Citation

If you use TSASE in your research, please cite the Henkelman Research Group and the original ASE library.

## Contact

Henkelman Research Group
Email: henkelman@utexas.edu
Web: [http://www.henkelmanlab.org](http://www.henkelmanlab.org)

## Links

- Original distribution: [http://theory.cm.utexas.edu/code/tsase.tgz](http://theory.cm.utexas.edu/code/tsase.tgz)
- ASE Documentation: [https://wiki.fysik.dtu.dk/ase/index.html](https://wiki.fysik.dtu.dk/ase/index.html)
