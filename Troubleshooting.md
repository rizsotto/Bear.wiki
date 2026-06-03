# Troubleshooting

## Enable debug logging

Before investigating any issue, run Bear with debug logging:

```
RUST_LOG=debug bear -- <your-build-command>
```

This shows detailed information about interception, compiler recognition, and output generation. **Include this output in any bug report.**

## The output is empty

The most common problem. Possible causes:

**1. Incremental build skipped compilation**

Bear intercepts executed commands. If nothing was compiled (because everything is up-to-date), the output is empty.

Fix: Clean your build first.
```
make clean
bear -- make -j4
```

**2. Compiler not recognized**

Bear recognizes common compiler names (`gcc`, `g++`, `clang`, `clang++`, etc.) by filename pattern. If your compiler has a non-standard name, Bear will not include it.

Fix: Add the compiler to a [configuration file](Configuration):
```yaml
schema: "4.1"
compilers:
  - path: /usr/local/bin/my-custom-cc
    as: gcc
```

**3. Static build tool (preload mode)**

If the build tool itself is statically linked, `LD_PRELOAD` cannot intercept its child process executions.

Fix: Switch to wrapper mode:
```yaml
schema: "4.1"
intercept:
  mode: wrapper
```

**4. Build has a configure step**

Some build systems capture the compiler path during configuration. If Bear only wraps the build step (not configure), the build may call the real compiler directly, bypassing Bear's wrappers.

Fix: Run the configure step with Bear too (discard that output), then run the build with Bear.

**5. Running Bear outside a Docker container**

`bear -- docker exec ...` does not work. The Docker daemon executes the command in a separate process tree. See [Platform notes](Platform-Notes#docker).

## The output is missing entries

Same causes as empty output, but partial. Additionally:

- **`--append` not used**: Each Bear run overwrites the output by default. If you build incrementally, use `--append` to accumulate results:
  ```
  bear --append -- make module_a
  bear --append -- make module_b
  ```

## The output has duplicate entries

Duplicates occur when the build compiles the same source file multiple times (e.g., debug and release builds, or dependency tracking with `-M` flags).

Fix: Use the [configuration file](Configuration) to filter:
```yaml
schema: "4.1"
duplicates:
  match_on:
    - file
    - arguments
sources:
  directories:
    - path: /project/tests
      action: exclude
```

## The output has extra entries

Causes:
- Using `--append` carries over entries from previous runs, including deleted files.
- Including a configure step in the build.

Fix: Run a clean build without `--append`:
```
make clean
bear -- make -j4
```

## The build behaves differently with Bear

### Harmless differences

Extra messages in the build output are usually harmless. Examples:
- `LD_PRELOAD` warnings about `libexec.so`
- Additional environment variables set by Bear

### Harmful differences

If the build result changes, Bear's interception is interfering. Check:
- Whether the `.bear/` wrapper directory is conflicting with the build system's expectations
- Whether environment variables set by Bear (`LD_PRELOAD`, modified `PATH`) affect the build

Report these as bugs with `RUST_LOG=debug` output.

## LD_PRELOAD errors

```
ERROR: ld.so: object '...libexec.so' from LD_PRELOAD cannot be preloaded: ignored.
```

The preload library (`libexec.so`) is not at the expected path. Bear locates it relative to the `bear-driver` executable. See [Platform notes](Platform-Notes#linux) for how to fix this.

### GLIBC version errors in cross-compilation

```
.../libexec.so: version `GLIBC_2.33' not found (required by .../libexec.so)
```

When the build runs compilers from a cross-compilation SDK, this means Bear's preload library was built against a newer glibc than the SDK toolchain provides. The dynamic linker still loads `libexec.so` into the compiler process (the architecture matches, so this is not the "wrong ELF class" case), but the SDK sysroot's libc does not provide the symbol version the library needs, so the intercepted compiler invocation fails and that command is not recorded.

The library must be ABI-compatible not only with the host system but also with the libc the intercepted compiler process loads from the SDK sysroot.

Compare the highest glibc version Bear's library requires against the highest the SDK's libc provides:

```sh
# Highest glibc version Bear's preload library requires
strings <prefix>/libexec/bear/lib/libexec.so | grep -oE 'GLIBC_[0-9.]+' | sort -V | tail -1

# Highest glibc version the SDK toolchain libc provides
strings /path/to/sdk/sysroot/lib/libc.so.6 | grep -oE 'GLIBC_[0-9.]+' | sort -V | tail -1
```

If `objdump` is available, it reports the requirements more precisely:

```sh
objdump -T <prefix>/libexec/bear/lib/libexec.so | grep -oE 'GLIBC_[0-9.]+' | sort -uV | tail
```

If the version the library requires is newer than the SDK's libc provides, build (or obtain) a Bear linked against a glibc no newer than the SDK's, and use that build for the cross-compilation. Building on a host whose glibc matches or is older than the SDK's libc avoids the mismatch.

## Getting help

1. Run with `RUST_LOG=debug` and read the output
2. Search [existing issues](https://github.com/rizsotto/Bear/issues?q=is%3Aissue)
3. Check the [FAQ](FAQ)
4. Open a new issue with debug logs and system information
