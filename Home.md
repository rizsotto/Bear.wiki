Bear is a tool that generates a [JSON compilation database](https://clang.llvm.org/docs/JSONCompilationDatabase.html) for Clang tooling.

It captures compiler invocations during the build process and writes `compile_commands.json`, which describes how each translation unit is compiled. Tools like `clangd`, `clang-tidy`, and other Clang-based analysis tools use this file to understand your project's build configuration.

## Quick start

```
bear -- <your-build-command>
```

## User guide

* [Installation](Installation) - packages and building from source
* [Usage](Usage) - basic usage, examples, limitations
* [Configuration](Configuration) - YAML config file reference
* [Platform notes](Platform-Notes) - macOS, Windows, WSL2, Docker, BSD
* [How it works](How-It-Works) - architecture and internals
* [Troubleshooting](Troubleshooting) - common problems and solutions
* [FAQ](FAQ) - frequently asked questions
* [Migrating from 3.x](Migration-from-3.x) - what changed in 4.x

## Project

* [Roadmap](Roadmap)
* [Features](Features)
* [Packaging](Packaging) - guide for distribution maintainers
* [Release process](Release-process)
* [Contributing](https://github.com/rizsotto/Bear/blob/master/CONTRIBUTING.md)
