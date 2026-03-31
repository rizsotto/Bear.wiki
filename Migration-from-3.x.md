# Migrating from 3.x to 4.x

Bear 4.x is a complete rewrite in Rust, replacing the C++/CMake-based 3.x line. The user-facing interface is similar, but internals and some behaviors have changed.

## What changed

### Language and build system

| | 3.x | 4.x |
|---|---|---|
| Language | C++17 | Rust |
| Build system | CMake | Cargo |
| Dependencies | gRPC, protobuf, spdlog, nlohmann-json, fmt | Rust crates only |

### Executables

| 3.x | 4.x | Role |
|---|---|---|
| `bear` | `bear` | Entry point (now a shell script calling `bear-driver`) |
| `intercept` | `bear-driver` | Orchestrates interception |
| `citnames` | `bear-driver` | Semantic analysis (now built into the same binary) |
| `wrapper` | `bear-wrapper` | Proxy executable during builds |
| `libexec.so` / `libear.so` | `libexec.so` | Preload library |

In 3.x, `intercept` and `citnames` were separate executables called by `bear` in sequence. In 4.x, `bear-driver` handles both steps.

### IPC

| | 3.x | 4.x |
|---|---|---|
| Protocol | gRPC over localhost | TCP with length-value JSON |
| Dependencies | gRPC, protobuf | None (plain TCP) |

The gRPC-related proxy issues from 3.x (where `http_proxy`, `https_proxy` environment variables interfered with internal communication) do not apply to 4.x.

### Debug logging

| | 3.x | 4.x |
|---|---|---|
| Verbose flag | `-vvvv` (multiple `-v` flags) | Not available |
| Environment variable | N/A | `RUST_LOG=debug` |

To get debug output in 4.x:

```
RUST_LOG=debug bear -- make
```

### Configuration

The YAML configuration file schema changed from `3.0` to `4.1`. The structure is similar but not identical. See [Configuration](Configuration) for the full reference.

Key differences:
- Schema version must be `"4.1"`
- Compiler hints use `as:` instead of type-specific fields
- `--force-wrapper` CLI flag was removed; use the config file instead:
  ```yaml
  schema: "4.1"
  intercept:
    mode: wrapper
  ```

### Installation layout

| | 3.x | 4.x |
|---|---|---|
| Library dir config | `CMAKE_INSTALL_LIBDIR` | `INTERCEPT_LIBDIR` env var |
| Build command | `cmake && make && make install` | `cargo build --release && ./scripts/install.sh` |

### Preload library

The preload library is called `libexec.so` in 4.x (same as in late 3.x). Earlier 3.x versions called it `libear.so`. The functionality is the same: intercept `exec*` calls and report them to the main process.

## Common migration issues

### Empty output after upgrading

If Bear produced output with 3.x but not with 4.x:

1. Check that your compiler is recognized. 4.x may have different default patterns. Add explicit [compiler hints](Configuration#compilers) if needed.
2. Check interception mode. If you relied on `--force-wrapper`, set it in the config file.
3. Run with `RUST_LOG=debug` to see what Bear is doing.

### Configuration file not accepted

Update the schema version to `"4.1"` and adjust field names per the [Configuration](Configuration) reference.

### Build from source fails

4.x requires Rust 1.85+ and a C compiler. See [INSTALL.md](https://github.com/rizsotto/Bear/blob/master/INSTALL.md).

### Compiler path not absolute in output

This was a regression in 4.0.x that has been fixed. Update to the latest release.
