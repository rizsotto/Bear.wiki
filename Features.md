# Features

Summary of existing and planned features.

## Output format

### `arguments` vs `command` field

The JSON compilation database spec offers two ways to represent the compilation command: an array of strings (`arguments`) or a single shell-escaped string (`command`).

* Both formats can be read (since 2.3.0)
* Both formats can be written (since 3.0.0)
* Configurable via `format.entries.use_array_format` in the config file (since 4.0.0)

### `output` field

The optional `output` field names the compiler output file.

* Present in output (since 2.4.2)
* Configurable via `format.entries.include_output_field` (since 4.0.0)

### Path formatting

Control how paths are represented in the output.

* `as-is`, `canonical`, `relative`, `absolute` options (since 4.0.0)
* Configurable via `format.paths.directory` and `format.paths.file`

## Append mode

Append results to an existing compilation database instead of overwriting.

* Append to existing output (since 2.0.0)
* Stale entries (source file deleted) are removed during append
* Configurable via `--append` flag

## Compiler recognition

### Built-in recognition

Bear recognizes compilers by filename pattern matching:

* GCC family: `gcc`, `g++`, `cc`, `c++`, including versioned and cross-prefixed variants (since 0.3)
* Clang family: `clang`, `clang++` (since 0.3)
* Fortran: `gfortran`, `flang`, `flang-new`, `ifort`, `ifx`, `crayftn`, `ftn` (since 2.4.2)
* CUDA: `nvcc` (since 2.4.3)
* MSVC: `cl` (since 4.2)
* clang-cl: `clang-cl` (since 4.2)
* Intel C/C++: `icx`, `icpx`, `icc`, `icpc` (since 4.2)
* NVIDIA HPC SDK: `nvc`, `nvc++`, `nvfortran`, `pgcc`, `pgc++`, `pgfortran` (since 4.2)
* ARM Compiler 6: `armclang`, `armclang++` (since 4.2)
* IBM Open XL: `ibm-clang`, `ibm-clang++`, `xlclang`, `xlclang++` (since 4.2)

### Compiler wrappers

* `ccache` (since 2.3.7)
* `distcc` (since 2.3.7)
* `sccache` (since 4.0.0)
* OpenMPI wrappers (since 2.3.7)
* MPICH wrappers (since 2.3.7)

### Custom compilers

* User-configurable compiler hints via YAML config (since 4.0.0)
* `as:` field to specify compiler type
* `ignore:` field to exclude specific compilers

## Source filtering

Filter entries based on source file location.

* Include/exclude by directory (since 2.4.2)
* Configurable via `sources.directories` in config file (since 4.0.0)

## Duplicate filtering

Remove duplicate entries from the output.

* Configurable fields for duplicate detection: `file`, `directory`, `arguments`, `command`, `output` (since 4.0.0)

## Interception modes

### Preload mode

Uses dynamic linker library preloading (`LD_PRELOAD` / `DYLD_INSERT_LIBRARIES`) to intercept `exec*` calls.

* Linux support (since 1.0)
* macOS support (limited by SIP, since 1.0)
* FreeBSD, OpenBSD, NetBSD support (since 4.0.0)

### Wrapper mode

Creates wrapper executables that proxy compiler calls.

* Available since 3.0.0
* Default on macOS and Windows (since 4.0.0)
* Deterministic `.bear/` directory (since 4.0.0)

## Platform support

* Linux (since 1.0)
* macOS (since 1.0, wrapper mode since 3.0.0)
* FreeBSD (since 2.x)
* OpenBSD, NetBSD, DragonFly BSD (since 4.0.0)
* Windows / MSYS2 (experimental, since 4.0.0)

## Planned

* Build log parsing: generate compilation database from build log output without running the build
* C++20 modules support
* Dry run mode: build plan without actual compilation
