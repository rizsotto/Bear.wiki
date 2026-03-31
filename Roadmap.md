# Roadmap

Read from bottom to top for the full history.

## 4.x Bear in Rust (current)

* Written in: Rust (2024 edition)
* Build system: Cargo

Complete rewrite from C++ to Rust. The major goals were:

* Eliminate heavy C++ dependencies (gRPC, protobuf, spdlog, nlohmann-json, fmt).
* Simplify IPC: replaced gRPC with plain TCP sockets using length-value JSON serialization.
* Unify `intercept` and `citnames` into a single `bear-driver` binary.
* Processing, filtering events during interception. Eliminate the long pause at the end of build.
* Improve portability: wrapper mode works on macOS (SIP-safe) and Windows (MSYS2).
* Deterministic wrapper directory (`.bear/` in CWD instead of random temp directory).
* YAML configuration file (schema `4.1`) replaces the old format.

Released features:

* Preload and wrapper interception modes.
* YAML configuration for compiler hints, source filtering, duplicate removal, output formatting.
* Shell completions (bash, zsh, fish, elvish).
* Cross-compiler and Fortran compiler recognition.
* Path formatting options (canonical, relative, absolute, as-is).

## 3.x Bear in C++ (legacy)

* Written in: C++17
* Build system: CMake
* Dependencies: gRPC, protobuf, spdlog, nlohmann-json, fmt

The major change here was that `libexec` (the preload library) no longer sent reports itself. Instead, it executed a `wrapper` process which did the IPC. This reduced the complexity of the preload library (no memory allocation during `exec` calls, no encoding, no threading issues).

The `wrapper` process supervised the child process, enabling:

* Process exit status reporting.
* Statically linked compiler recording (via wrapper mode).
* Encoding problem resolution.
* Multi-threading safety.
* Tools using `LD_PRELOAD` could also work.
* Compiler wrappers on macOS and Windows.

## 2.x Polyglot Bear

* Written in: C89 and Python 2.7 / 3.x
* Build system: CMake

Rewrote the `bear` process in Python. The built-in JSON module and file system handling made the code smaller and more portable. Dropped socket-based IPC in favor of temporary files, which improved reliability for long-running builds.

## 1.x Bear in C

* Written in: C98
* Build system: CMake
* Dependency: `libconfig`

Original implementation. Used `LD_PRELOAD` to inject `libear`, which intercepted `exec` calls and reported them over a Unix domain socket to the `bear` process.
