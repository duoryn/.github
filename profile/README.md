<img src="https://raw.githubusercontent.com/duoryn/.github/main/profile/duoryn.svg" alt="" width="64" height="64">

# Duoryn

[Website](https://www.duoryn.com/) · [Docs](https://www.duoryn.com/docs) · [Playground](https://www.duoryn.com/playground) · [Benchmarks](https://www.duoryn.com/benchmarks)

Duoryn is a general-purpose programming language with a self-hosted compiler and native runtime. Its compiler uses the reads that remain in a program to decide which parts of a value must stay in memory.

In the [packet example](https://github.com/duoryn/duoryn/blob/main/examples/future.duo), a function scans 64 MiB and later reads just the first and last bytes. Duoryn preserves the original length and indexes while releasing all but two bytes of payload. A `retains` statement lets you ask the compiler to check that limit after an edit.

## Try it locally

**[OS support](https://github.com/duoryn/duoryn#os-support)** · The current experimental build supports Linux x86-64 with 4 KiB pages.

```sh
git clone https://github.com/duoryn/duoryn.git
cd duoryn
./duoryn run examples/hello.duo
./duoryn explain examples/future.duo --memory
```

The repository includes the native compiler, standard library and tests. Run only trusted programs.

## Explore

- [Duoryn](https://github.com/duoryn/duoryn) contains the compiler, runtime, standard library and examples.
- [Language guide](https://github.com/duoryn/duoryn/blob/main/docs/language.md) covers syntax, error handling, permissions and tools for editors and AI assistants.
- [Memory guide](https://github.com/duoryn/duoryn/blob/main/docs/memory.md) explains snapshots, future reads and retention limits.
- [Website and playground](https://github.com/duoryn/site) lets you edit and run Duoryn in a browser with a local execution service.
- [Benchmark sources and results](https://github.com/duoryn/benchmarks) compare Duoryn with C, C++20, Rust and Zig and track changes across Duoryn releases.
- [Brand assets](https://www.duoryn.com/brand) include the Duoryn icon and logo for light and dark backgrounds.
