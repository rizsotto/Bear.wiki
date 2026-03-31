# Packaging

Guide for distribution package maintainers.

## Build and install

See [INSTALL.md](https://github.com/rizsotto/Bear/blob/master/INSTALL.md) for the full reference. The key commands for packaging:

```bash
# Build
INTERCEPT_LIBDIR=lib64 cargo build --release

# Generate shell completions (optional)
target/release/generate-completions target/release/completions

# Install to staging directory
INTERCEPT_LIBDIR=lib64 DESTDIR="$pkgdir" PREFIX=/usr ./scripts/install.sh
```

## Important variables

| Variable | Purpose | Default |
|---|---|---|
| `PREFIX` | Final install prefix baked into the `bear` script | `/usr/local` (root) or `$HOME/.local` (user) |
| `DESTDIR` | Staging directory prepended to all paths during install | (none) |
| `INTERCEPT_LIBDIR` | Directory name for `libexec.so`, relative to `$PREFIX/share/bear/` | `lib` |

`INTERCEPT_LIBDIR` must be set at **both** build and install time. It is compiled into `bear-driver` so it can locate `libexec.so` at runtime.

## Installation layout

```
$PREFIX/
├── bin/
│   └── bear                              (shell script)
└── share/
    ├── bash-completion/completions/bear   (optional)
    ├── zsh/site-functions/_bear           (optional)
    ├── fish/vendor_completions.d/bear.fish (optional)
    ├── elvish/lib/bear.elv               (optional)
    ├── doc/bear/
    │   ├── README.md
    │   └── COPYING
    ├── man/man1/bear.1
    └── bear/
        ├── bin/
        │   ├── bear-driver
        │   └── bear-wrapper
        └── $INTERCEPT_LIBDIR/
            └── libexec.so
```

## Path resolution

`bear-driver` locates its siblings using **relative paths** from its own executable location:

- `bear-wrapper`: same directory as `bear-driver` (`./bear-wrapper`)
- `libexec.so`: one level up, then into `$INTERCEPT_LIBDIR` (`../$INTERCEPT_LIBDIR/libexec.so`)

The `bear` shell script in `$PREFIX/bin/` is the only artifact that uses an absolute path (to call `bear-driver`).

## Common pitfalls

- **Build-time paths baked in**: If `INTERCEPT_LIBDIR` is not set consistently between build and install, `bear-driver` will look for `libexec.so` in the wrong place. This caused issues in Arch Linux packages for v4.0.0.
- **`libexec.so` only on Unix**: The preload library is not built on Windows. Windows packages only contain `bear-driver` and `bear-wrapper`.
- **Test in sandbox environments**: Bear's preload mode sets `LD_PRELOAD`, which can conflict with sandbox environments (e.g., Gentoo's sandbox). Consider testing wrapper mode separately.
- **Verify with smoke test**: After packaging, run `bear -- true` to confirm the installation layout is correct. It should produce an empty `compile_commands.json` without errors.

## Platform-specific notes

- On **glibc Linux**, `INTERCEPT_LIBDIR` can use the `$LIB` token (expanded by the dynamic linker at runtime, e.g., `lib/x86_64-linux-gnu`). On musl, macOS, and FreeBSD, use a concrete directory name.
- On **macOS**, `libexec.so` becomes `libexec.dylib`.
- On **Windows/MSYS2**, only `bear-driver` and `bear-wrapper` are installed. Use the `DESTDIR` and `PREFIX` variables as shown above.
