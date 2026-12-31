# Key decisions

| Decision | Why | Trade-off accepted |
|---|---|---|
| Write a compiler rather than use `rustc` or LLVM | A pure-Rust toolchain for an OS with no LLVM, C or nightly feature in the image, and full control over targets and debug info | Years of upstream work to match; 144 crates in its own dependency graph to keep compiling |
| Skip LLVM and Cranelift | The OS rule is Rust only, with no LLVM, Cranelift or C in the toolchain | Generated code trails an optimising compiler (SilikLang measured 1.8x to 10x slower than `gcc -O2` on numeric loops) |
| Linear-scan allocator per block plus whole-function promotion | Fast to compile and simple to check; promotion gives most of the benefit on loops | No global allocator, no vectorisation or unrolling; RISC-V and i686 get less |
| Write the allocator from regalloc2's design, not link it | Cranelift's code is excluded by policy | Re-derived algorithms to verify |
| Validate every probe under rustc first | A wrong test would blame the compiler for a test bug | Needs a reference compiler on the build machines |
| Treat a booted image as the test | Compiling cleanly proved nothing; six bugs appeared only on boot | Slow: a clean image takes 50 to 95 minutes |
| Targets listed with what is tested and what is not | A claim of "supports Windows ARM64" without a run is false | The table has many cells reading "untested" |
| Overflow checks on, ranges analysis removes the provable ones | Debug-build behaviour matches rustc | Analysis work in the optimiser |
| A rustc-compatible command line | cargo and build scripts work unchanged through `RUSTC` | Matching flag semantics |
| Reproducible builds as a test | Two machines must produce the same bytes | Path remapping and pinned container digests |
