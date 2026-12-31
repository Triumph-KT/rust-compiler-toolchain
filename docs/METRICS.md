# Metrics

Counts of 2026-12-31; test results are from 2026-11-19 unless dated. Results were measured by compiling on a laptop and
running programs on a lab desktop. The compiler has been extended since (register allocator, debug info, dynamic linking,
new targets); on 2026-11-25 the workspace tests all passed, but the conformance runs were not repeated.

## Size
| Measure | Value |
|---|---|
| Commits touching the compiler | 390 (2026-11-11 onward) |
| Crates / Rust lines | 29 / about 161,100 |
| Own `core`, `alloc`, `std` | about 45,800 lines |
| Crates in the compiler's dependency graph | 144 |
| Compiler build, clean, release | about 1.5 min on a Mac; about 3.7 min on a 4-vCPU Linux VM |
| Reproducibility test | passes; 46 s |

## Conformance (2026-11-19, against rustc 1.99.1 as reference)
| Set | Result |
|---|---|
| Upstream spec suite (5 chapters only) | 50 of 50 (5 more skipped upstream) |
| Own suite-format tests | 337 of 339 (failures: `async` borrow in a trait method; subslice error count) |
| Feature probes | 82 of 84 (98%); 78 of 83 on 2026-11-17, 58 on 2026-11-15, 34 and 20 earlier |
| Component-model tests | 15 of 15 |
| Support libraries of the OS compiled by it | 90 of 90 unit tests |
| Compiler crashes or hangs in the 473 tests | 0 |
| Two probe failures | `catch_unwind` (fixed 2026-11-27, not re-run) and thread synchronisation |

## Real programs compiled
The loader, kernel, two drivers, the supervisor and the three heaviest services of an operating system (TLS 1.3 with
P-256, P-384, RSA and Ed25519, TCP/IP, AES-GCM, FAT) build with `RUSTC=silikc`; the image booted and a 20-minute soak
passed 1,020 of 1,020 rounds. The language SilikLang uses the same back end; its benchmark numbers (12x to 55x faster
than CPython and 1.8x to 10x slower than `gcc -O2` on numeric loops, 2026-11-21) are in that project's metrics.

## Targets (what the tests do)
| Target | Evidence |
|---|---|
| x86-64 Linux (glibc, musl) | tests run executables directly |
| AArch64 and RISC-V Linux | qemu user-mode where installed; a test RISC-V emulator |
| Bare-metal and UEFI | boot tests under QEMU with firmware |
| macOS (x86-64, arm64) | tests run only on a Mac; not rerun after the Mac was retired |
| Windows x86-64 | under Wine |
| Windows ARM64, 32-bit x86 Linux and Windows | structure checks and unit tests only; no program run |
| WebAssembly (WASI 1) | run under an embedded interpreter; component targets validated, never run under a host |

## Cost of a check (2026-11-19)
Upstream suite about 1 min; own 339 tests about 10 min (a 5 to 60 s range per directory); probes about 4 min; workspace
tests an estimated 4 to 6 min; a clean image build 50 to 95 min.
