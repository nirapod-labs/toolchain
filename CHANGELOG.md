# Changelog

## 2026.12.0

- Jasmin: upstream `main` of 2026-12-16 (`f7560ed`) with 21 topics merged.
  - Added: register clearing at the end of export functions (`-clear-regs`),
    with a speculation barrier (`-clear-regs-fence`), on x86-64 and ARMv8-A,
    vector and MMX registers included, and `-check-boundary <depth>`, which
    checks that every export ends with a barrier and how deep its calls go.
    That the cleared registers are zero at the return is proved in Rocq. With
    `PSTATE.DIT` set as well, the scratch register of the restore is cleared
    again.
  - Dropped: the safety pass (#1572), since upstream now has its own with a
    soundness proof.
  - Now upstream, so no longer carried: #1670 and #1693, from the safety
    checker topics.
  - Adapted to upstream: the ARMv8-A SIMD topic to narrow stores, the new
    instruction descriptors and the renamed EasyCrypt model
    (`JModel_arm_a.ec`; `JModel_armv8a.ec` re-exports it), `jasmin2ec -m
    safety` to upstream's safety pass, and `PSTATE.DIT` to upstream's function
    information.
  - The assembly now reports a declassified value in a `/* ... */` comment
    instead of a `//` one.
- The compiler theorem no longer rests on axioms about code labels, nor the
  x86-64 model on axioms about the AES MixColumns steps: upstream made the
  first a parameter and implemented the second.
- `build.sh` also prints and checks what the three theorems about export
  functions rest on.
- The environment is that of the new upstream base: rocq-elpi 3.3.0, elpi
  3.6.1, hierarchy-builder 1.10.3, yojson 3.0.0 and atdgen 4.2.0. OCaml, Rocq,
  mathcomp, EasyCrypt and the provers are those of 2026.11.0.
- `toolchain.sh install <release> compiler` ends cleanly. It used to stop at
  `jasmin-checksafety`, which needs the switch to run.

## 2026.11.1

- Jasmin: upstream `main` of 2026-11-07 (`af6e17f`) with 18 topics merged.
  - Dropped, now upstream: the Mach-O relocations (#1594) and the report of
    unbounded memory ranges (#1672); the first three commits of the safety
    pass (#1572), the total mode of the operators, the variable map and the
    expressions.
  - Added: `PSTATE.DIT` in ARMv8-A export functions (#1678).
  - Adapted to upstream: the safety pass and its EasyCrypt translation to
    the for-to-while pass of `jasmin2ec` (#1666), the ARMv8-A SIMD lowering
    proof to the min and max operators, the SIMD printer to the removal of
    UXTW, and the tests to the cortex-m3 target (#1611).
- The environment, EasyCrypt and the provers are those of 2026.11.0.

## 2026.11.0

The first release. The toolchain that nirapod-sha2 and nirapod-slhdsa built
in their own `toolchain/` directories, moved here. Their patch series is now
the fork nirapod-labs/jasmin: one topic branch per change and an
`integration` branch that merges them.

- Jasmin: upstream `main` of 2026-10-29 (`6c4994d`) with 18 topics merged:
  the ARMv8-A Advanced SIMD and SHA-2/SHA-3 instructions, the Mach-O
  relocations, armv8a code generation fixes, the safety pass with its
  EasyCrypt translation, and the safety checker changes.
- EasyCrypt `e7eff05d`, OCaml 4.14.4, Rocq 9.0, as in both components.
