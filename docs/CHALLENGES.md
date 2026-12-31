# Problems faced and how they were solved

### 1. Compiled cleanly, wrong at boot
Six faults appeared only when the operating system ran (2026-11-19), each now with a regression test:
- firmware calls use the Microsoft x64 convention while `extern "efiapi"` used System V: a UEFI module is now compiled in
  Microsoft x64 throughout;
- a `repr(transparent)` wrapper of one scalar was passed as an aggregate;
- a function pointer carried no convention, so the kernel received a null handoff;
- the constant evaluator wrapped `1 << 36` to 32 bits, which broke disk encryption;
- an `Arc<T>` to `Arc<dyn Trait>` cast lowered as an enum cast and lost the vtable, crashing the TLS setup;
- one network failure was a product bug, not a compiler bug.

### 2. Dependency trees that exercise every corner
Compiling a TLS stack and its crypto crates demanded associated-type bounds on projections, deep supertrait elaboration, a
type-level constant hook, `&dyn` values in statics, `NonZero<T>`, `Box<Self>` receivers on trait objects and exported
macro re-exports. Probe passes rose from 20 to 34, 58, 78 and then 82 of 84 between 2026-11-11 and 2026-11-19.

### 3. Integration of four parallel feature branches
Register allocation, debug info, dynamic linking and new targets landed on separate branches and then merged on
2026-11-25. The merges crossed in several places (debug-info fields missing from a new back end, variables pinned to float
registers losing their debug locations); each was fixed and the workspace tests passed in full afterwards.

### 4. Panics that did not unwind
`catch_unwind` caught nothing (exit status 101) when found on 2026-11-25; panic configuration now follows the target and the
`-C panic` option so the standard library unwinds by default (2026-11-26, 2026-11-27). WebAssembly panics exit 101.

### 5. A conformance suite that says little
The upstream suite passes 50 of 50 but covers five chapters. The project wrote 339 more tests and 84 probes, each verified
against rustc, and reports all three rather than the flattering one.

### 6. Slow tests over a flaky link
Running the whole suite in one remote session lost the run whenever the connection dropped. Tests now loop by directory with
retries, and a cost table shows the cheapest check for each kind of change.

### 7. Not yet solved: self-hosting
Stage 0 (built by rustc) builds stage 1 in dependency order, but 28 attempts stopped at closures in constant and static
initialisers. A dedicated branch exists for it.
