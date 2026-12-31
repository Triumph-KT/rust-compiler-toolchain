# Architecture

```mermaid
flowchart LR
  SRC[Rust source] --> LEX[Lexer and syntax]
  LEX --> EXP[Macro and proc-macro expansion]
  EXP --> HIR[HIR: name resolution, items]
  HIR --> TY[Type checker: traits, GATs, async, consts]
  TY --> BCK[Borrow checker]
  BCK --> MIR[MIR]
  MIR --> MONO[Monomorphisation]
  MONO --> IR[Compiler IR]
  IR --> OPT[Optimiser: folding, inlining, dead code, ranges]
  OPT --> RA[Register allocator]
  RA --> CG[Code generators: x86-64, AArch64, RISC-V, i686]
  OPT --> WASM[WebAssembly writer]
  CG --> OBJ[Object writers]
  OBJ --> LNK[Linkers: ELF, Mach-O, PE, UEFI]
  LNK --> OUT[Executables and images]
  DB[Incremental query database] --- TY
  LIB[Own core, alloc and std library] --- TY
```

| Part | Design |
|---|---|
| Size | 29 crates, about 161,000 lines of Rust, plus about 46,000 lines of its own `core`, `alloc` and `std` embedded in the binary |
| Front end | Lexer, parser, hygienic `macro_rules!`, procedural macros, name resolution; rustc-style diagnostics with codes |
| Type system | Trait solver with associated types and supertrait elaboration, generic associated types, `async` and `-> impl Trait` in traits, closures, 128-bit integers, niche layout, unsized tails |
| Borrow checker | Own implementation checked against rustc's accept and reject results on each test program |
| Evaluation | A compile-time interpreter for constants and statics |
| Back end | A block-local linear-scan allocator (written from the design of regalloc2, not using it) shared by x86-64, AArch64 and RISC-V; a pass that keeps the busiest 8-byte frame slots in registers across a function (loop-depth weighting); interval analysis that removes proven-safe overflow and index panics; i686 keeps every value in a frame slot |
| Targets | Linux (ELF, static or dynamic), macOS (signed Mach-O), Windows (PE32+ with PDB), UEFI, bare metal, the operating system's own target, WebAssembly (WASI 1, threads, component) |
| Debug info | DWARF 5 with line tables, frames, variables and types on four Linux targets; unwinding tables for panics |
| Reproducibility | A pinned build environment and path remapping; a test builds twice and compares |
| Library | Own `core`, `alloc` and `std`: strings with Unicode-aware case mapping from tables generated against rustc, patterns, formatting, atomics, threads |
| Driver | `silikc` as a rustc-compatible command line, used with cargo through the `RUSTC` variable |

## How it is tested
A conformance runner compiles each program with the compiler under test, runs it on an x86-64 Linux host, and compares
output with rustc's. Programs run through the upstream suite, 339 own tests, and 84 feature probes (all of which also pass
under rustc, to prove the probes themselves are valid). Cross-target code runs under QEMU user-mode or a small RISC-V
emulator in the tests; Windows binaries under Wine.
