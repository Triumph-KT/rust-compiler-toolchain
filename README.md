# SilikC

A Rust compiler written in Rust, with its own front end, MIR, type checker, back ends and linkers. It uses no LLVM and no
Cranelift. It builds on rowan (syntax trees), salsa (incremental queries), ena (unification), polonius-engine (borrow
solving), egg (rewrites), iced-x86 (x86 encoding) and wasm-encoder. Parts are rewritten from the design of
rust-analyzer, rustc's lexer and float library, and regalloc2. It builds an entire operating system
([SilikOS](https://github.com/Triumph-KT/rust-microkernel-operating-system)) and is the back end of
[SilikLang](https://github.com/Triumph-KT/compiled-programming-language).

**Demo video:** coming soon

The source code is private. This repository documents the design, decisions, problems and measurements.

## Maturity, stated honestly
A working compiler for a large subset of stable Rust, developed between 2026-11-11 and 2026-12-04 (390 commits touch the
compiler). It is not a drop-in `rustc`.
- Proven: it compiled the whole x86-64 server image of an operating system, including a TLS stack with its large
  dependency tree, and that image booted and served HTTPS (2026-11-19).
- Conformance (2026-11-19): lccc-project/rust-spec-conformance 50 of 50 (it covers five chapters only), own suite 337 of 339, 84 feature
  probes 82 passing, component-model tests 15 of 15. No compiler crash or hang in any of the 473 tests.
- Known failures: an `async fn` borrow case, a subslice error-count case, and thread synchronisation in the probes at that
  date.
- Not self-hosting: staged builds reached stage 1 and stopped at closures in constant initialisers.
- Several back ends were checked structurally only (see Metrics).

## Stack
Rust 1.99.1 · x86-64, AArch64, RISC-V, 32-bit x86, WebAssembly (including component model) · ELF, Mach-O, PE,
UEFI · DWARF 5 and PDB debug info

## Documents
[Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Challenges](docs/CHALLENGES.md) ·
[Metrics](docs/METRICS.md)
