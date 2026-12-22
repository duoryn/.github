<img src="https://raw.githubusercontent.com/duoryn/.github/main/profile/duoryn.svg" alt="" width="64" height="64">

# Duoryn

[Website](https://www.duoryn.com/) · [Docs](https://www.duoryn.com/docs) · [Playground](https://www.duoryn.com/playground) · [Benchmarks](https://www.duoryn.com/benchmarks)

Duoryn is a general-purpose programming language with a self-hosted compiler and native runtime. Its compiler uses the reads that remain in a program to decide which parts of a value must stay in memory.

In the [packet example](https://github.com/duoryn/duoryn/blob/main/examples/future.duo), a function scans 64 MiB and later reads just the first and last bytes. Duoryn preserves the original length and indexes while releasing all but two bytes of payload. A `retains` statement lets you ask the compiler to check that limit after an edit.

## Try it locally

[Download Duoryn from GitHub Releases](https://github.com/duoryn/duoryn/releases/tag/v0.4.0) · [Choose a package and verify the checksum](https://www.duoryn.com/get-started#os-support)

The native compiler runs on Linux x86-64 with 4 KiB pages. The portable edition runs console programs through WebAssembly on Windows x64 and ARM64, macOS Intel and Apple silicon, and Linux ARM64. Portable archives include their own runtime.

Extract the entire archive and open a terminal in the extracted folder. On Linux and macOS run `./duoryn run examples/hello.duo`. In Windows PowerShell run `.\duoryn.cmd run examples\hello.duo`. These packages are experimental and unsigned. Run only trusted programs.

## Explore

- [Duoryn](https://github.com/duoryn/duoryn) contains the compiler, runtime, standard library and examples.
- [Language guide](https://github.com/duoryn/duoryn/blob/main/docs/language.md) covers syntax, error handling, permissions and tools for editors and AI assistants.
- [Memory guide](https://github.com/duoryn/duoryn/blob/main/docs/memory.md) explains snapshots, future reads and retention limits.
- [Website and playground](https://github.com/duoryn/site) lets you edit and run Duoryn in a browser using WebAssembly.
- [Benchmark sources and results](https://github.com/duoryn/benchmarks) compare Duoryn with C, C++20, Rust and Zig and track changes across Duoryn releases.
- [Brand assets](https://www.duoryn.com/brand) include the Duoryn icon and logo for light and dark backgrounds.
