project('tsase', 'c', 'fortran',
  version: '1.0',
  meson_version: '>=1.1.0',
  default_options: ['warning_level=2'],
)

py = import('python').find_installation(pure: false)
py_dep = py.dependency()
fs = import('fs')

incdir_numpy = run_command(py,
  ['-c', 'import numpy; print(numpy.get_include())'],
  check: true
).stdout().strip()

incdir_f2py = run_command(py,
  ['-c', 'import numpy.f2py; print(numpy.f2py.get_include())'],
  check: true
).stdout().strip()

inc_np = include_directories(incdir_numpy, incdir_f2py)

# Find fortranobject.c
fortranobject_c = incdir_f2py / 'fortranobject.c'

# Find f2py command
f2py = find_program('f2py')

# AL extension module
al_sources = files(
  'tsase/calculators/al/code/sumembforce.f',
  'tsase/calculators/al/code/potinit.f',
  'tsase/calculators/al/code/gagafeDblexp.f',
  'tsase/calculators/al/code/forces.f',
  'tsase/calculators/al/code/fofrhoDblexp.f',
  'tsase/calculators/al/code/embedenergy.f',
  'tsase/calculators/al/code/dfrhoDblexp.f',
)

al_gen = custom_target('al_module_c',
  input: 'tsase/calculators/al/code/al_.pyf',
  output: ['al_module.c', 'al_-f2pywrappers.f'],
  command: [f2py, '@INPUT@', '--build-dir', '@OUTDIR@', '--lower']
)

py.extension_module('al_',
  [al_sources, al_gen, fortranobject_c],
  c_args: ['-DNPY_NO_DEPRECATED_API=NPY_1_9_API_VERSION'],
  include_directories: [inc_np, include_directories('tsase/calculators/al/code/commonblks')],
  dependencies: py_dep,
  install: true,
  subdir: 'tsase/calculators/al',
)

# LEPSPHO extension module
lepspho_gen = custom_target('lepspho_module_c',
  input: 'tsase/calculators/lepspho/code/lepspho_.pyf',
  output: ['lepspho_module.c', 'lepspho_-f2pywrappers.f'],
  command: [f2py, '@INPUT@', '--build-dir', '@OUTDIR@', '--lower']
)

py.extension_module('lepspho_',
  [files('tsase/calculators/lepspho/code/lepspho.f'), lepspho_gen, fortranobject_c],
  c_args: ['-DNPY_NO_DEPRECATED_API=NPY_1_9_API_VERSION'],
  include_directories: inc_np,
  dependencies: py_dep,
  install: true,
  subdir: 'tsase/calculators/lepspho',
)

# LJ extension module
lj_gen = custom_target('lj_module_c',
  input: 'tsase/calculators/lj/code/lj_.pyf',
  output: ['lj_module.c', 'lj_-f2pywrappers.f'],
  command: [f2py, '@INPUT@', '--build-dir', '@OUTDIR@', '--lower']
)

py.extension_module('lj_',
  [files('tsase/calculators/lj/code/lj.f'), lj_gen, fortranobject_c],
  c_args: ['-DNPY_NO_DEPRECATED_API=NPY_1_9_API_VERSION'],
  include_directories: inc_np,
  dependencies: py_dep,
  install: true,
  subdir: 'tsase/calculators/lj',
)

# Morse extension module
morse_gen = custom_target('morse_module_c',
  input: 'tsase/calculators/morse/code/morse_.pyf',
  output: ['morse_module.c', 'morse_-f2pywrappers.f'],
  command: [f2py, '@INPUT@', '--build-dir', '@OUTDIR@', '--lower']
)

py.extension_module('morse_',
  [files('tsase/calculators/morse/code/morse.f'), morse_gen, fortranobject_c],
  c_args: ['-DNPY_NO_DEPRECATED_API=NPY_1_9_API_VERSION'],
  include_directories: inc_np,
  dependencies: py_dep,
  install: true,
  subdir: 'tsase/calculators/morse',
)

# Install Python source files - using subdir approach to maintain directory structure
install_subdir('tsase',
  install_dir: py.get_install_dir(),
  exclude_files: ['*.pyc'],
  exclude_directories: ['__pycache__', '.git'],
  strip_directory: false
)

# Install scripts
install_data(
  'bin/dump2xdat',
  'bin/kmc',
  'bin/lmp2con',
  'bin/lmp2pos',
  'bin/mobfil',
  'bin/neighbors',
  'bin/oldexpectra',
  'bin/pdf-make.py',
  'bin/soc2pos',
  'bin/splitxdat',
  'bin/temgui',
  'bin/tsase',
  'bin/water_solvate',
  'bin/water_solvate_z',
  'bin/xyz',
  install_dir: get_option('bindir'),
  install_mode: 'rwxr-xr-x'
)

# Note: All package data files (*.glade, *.help, *.png, *.meam, *.set, etc.)
# are already installed via install_subdir('tsase', ...) above
