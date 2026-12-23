<img src="https://raw.githubusercontent.com/duoryn/.github/main/profile/duoryn.svg" alt="" width="64" height="64">

# Duoryn

[Website](https://www.duoryn.com/) · [Get started](https://www.duoryn.com/get-started) · [Docs](https://www.duoryn.com/docs) · [Playground](https://www.duoryn.com/playground) · [Benchmarks](https://www.duoryn.com/benchmarks)

Duoryn is a typed programming language for small services and command-line tools on Linux. It compiles in hundredths of a second to one small file without dependencies. There is no garbage collector, and there are no lifetimes in the source. A forgotten case, an ignored failure or a file access that a function does not declare is an error of the compiler.

[Duoryn, C, C++, Rust and Zig](https://www.duoryn.com/compare) shows what happens to fifteen typical mistakes in each language, how the five work inside, and when another language is the better choice.

## Try it

[Download Duoryn 0.4.1](https://github.com/duoryn/duoryn/releases/tag/v0.4.1) · [Choose a package and check it](https://www.duoryn.com/get-started#os-support)

The native compiler runs on Linux x86-64, also in WSL and in containers. The portable edition runs console programs on Windows, macOS and Linux ARM64 and brings its own runtime.

Extract the whole archive and open a terminal in its folder. On Linux and macOS run `./duoryn run examples/hello.duo`, and in PowerShell `.\duoryn.cmd run examples\hello.duo`.

0.4.1 is an experimental release for internal services, tools and experiments. It is not ready for payments or personal data. [Production readiness](https://github.com/duoryn/duoryn/blob/main/docs/production-readiness.md) says what has been tested. Run only programs that you trust.

## Explore

- [Duoryn](https://github.com/duoryn/duoryn) has the compiler, the runtime, the standard library and examples.
- [Duoryn on one page](https://github.com/duoryn/duoryn/blob/main/docs/ai-guide.md) shows the whole language by example, for people in a hurry and for AI assistants.
- [The language guide](https://github.com/duoryn/duoryn/blob/main/docs/language.md) explains every feature with its rules.
- [Benchmarks](https://github.com/duoryn/benchmarks) has the programs, the script and the results of the comparison with C, C++, Rust and Zig.
- [The website](https://github.com/duoryn/site) has the lessons and the playground, which runs Duoryn in the browser.
- [The brand page](https://www.duoryn.com/brand) has the logo for light and dark backgrounds.
