# How it works

Bear builds the compilation database in two major steps:

1. **Intercept**: Execute the build and capture all executed commands.
2. **Semantic analysis**: Filter the captured commands to identify compiler calls and extract compilation flags.

In the default combined mode, both steps run in a single invocation. They can also run separately using `bear intercept` and `bear semantic`.

## Architecture

Bear consists of three executables and one shared library:

| Component | Description |
|---|---|
| `bear` | Shell script entry point in `$PREFIX/bin/`. Calls `bear-driver`. |
| `bear-driver` | Main executable. Orchestrates interception and semantic analysis. |
| `bear-wrapper` | Proxy executable invoked during builds. Reports executions back to `bear-driver`. |
| `libexec.so` | Shared library for preload mode. Intercepts `exec*` system calls. |

The `bear` shell script exists so that `bear-driver` and its siblings can live outside `$PREFIX/bin/` (under `$PREFIX/share/bear/bin/`), keeping the user's `PATH` clean.

## Interception

Bear supports two interception methods.

### Preload mode

The operating system's dynamic linker supports preloading shared libraries before the program's own libraries. Bear uses this to inject `libexec.so` into every process spawned during the build.

`libexec.so` intercepts the POSIX `exec*` family of functions (`execve`, `execvp`, `posix_spawn`, `system`, `popen`, etc.). When the build tool calls one of these functions, `libexec.so`:

1. Reports the execution (program path, arguments, working directory) to `bear-driver` via TCP.
2. Calls the real system function so the build proceeds normally.

The library also ensures that `LD_PRELOAD` (or `DYLD_INSERT_LIBRARIES` on macOS) is preserved in child processes, even if the build system clears the environment.

**Advantages**: Transparent to the build system. Works regardless of how the build finds compilers.

**Limitations**: Does not work with statically linked build tools (the dynamic linker is not involved). Blocked by macOS SIP for system binaries.

### Wrapper mode

Bear creates a `.bear/` directory in the current working directory containing hard links (or copies) of `bear-wrapper`, each named after a known compiler (e.g., `gcc`, `g++`, `clang`, `cc`). This directory is prepended to `PATH`, and compiler environment variables (`CC`, `CXX`, etc.) are pointed at the wrappers.

When the build system invokes a compiler, it finds the wrapper instead. The wrapper:

1. Reads `.bear/wrappers.cfg` to find the real compiler path and the TCP address of `bear-driver`.
2. Reports the execution to `bear-driver` via TCP.
3. Executes the real compiler with the original arguments.
4. Exits with the same exit code as the real compiler.

**Advantages**: Works with statically linked build tools. Works on macOS (no SIP issues). Works on Windows.

**Limitations**: Requires the build system to find compilers via `PATH` or `CC`/`CXX`. Only compilers that have a corresponding wrapper link are intercepted.

## Communication

`bear-driver` opens a TCP listener on a random port on localhost (`127.0.0.1:0`). Both the preload library and the wrapper executable connect to this port to report executions.

Messages use a simple length-value format: 4-byte big-endian length followed by a JSON-encoded event. This is lightweight and avoids any external dependencies (no gRPC, no HTTP).

## Semantic analysis

After the build completes (or in `bear semantic` mode), the captured events are processed:

1. **Compiler recognition**: Each executed command is checked against known compiler filename patterns (and any user-configured hints). Non-compiler commands are discarded.
2. **Compile pass detection**: Only commands that compile source files are kept. Link-only invocations are filtered out.
3. **Flag extraction**: Compiler flags are classified. Only compilation-relevant flags are retained.
4. **Source filtering**: If configured, entries are filtered by source file directory.
5. **Duplicate removal**: If configured, duplicate entries are removed based on specified fields.
6. **Output formatting**: Paths are resolved and entries are formatted according to configuration.

The result is written as a JSON array conforming to the [Clang JSON Compilation Database](https://clang.llvm.org/docs/JSONCompilationDatabase.html) specification.

## Environment variables

Bear tracks a set of environment variables that are relevant to compilation. Only these are included in captured events:

- Compiler selection: `CC`, `CXX`, `CPP`, `FC`, `AR`, `AS`, `CARGO`, `RUSTC`
- Compiler flags: `CFLAGS`, `CXXFLAGS`, `CPPFLAGS`, `FFLAGS`, `LDFLAGS`, `RUSTFLAGS`
- Include paths: `CPATH`, `C_INCLUDE_PATH`, `CPLUS_INCLUDE_PATH`

Internal variables used by Bear:
- `BEAR_INTERCEPT`: State variable for preload mode, carrying the TCP address
- `LD_PRELOAD` / `DYLD_INSERT_LIBRARIES`: Set by Bear in preload mode
- `PATH`: Modified by Bear in wrapper mode
