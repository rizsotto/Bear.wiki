# Release process

## Versioning

Version numbers follow [semantic versioning](https://semver.org/). Each release is associated with a Git tag.

Release announcements are on the GitHub [releases page](https://github.com/rizsotto/Bear/releases).

## Branching model

Similar to [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/):

* `master` is the main development branch.
* Release candidates are prepared on `X.Y.Z-rc` branches.
* Tags mark released versions.

## Build and release

Bear is built with Cargo:

```bash
cargo build --release
cargo test --release
```

The version number is maintained in `Cargo.toml` workspace members.

## Packaging

The project does not contain distribution-specific packaging material. Packaging issues are discussed in GitHub issues. The preference is to solve problems upstream rather than maintaining different patched versions.

See the [Packaging](Packaging) page for guidance aimed at distribution maintainers.
