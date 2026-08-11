# Static Recompiler

This page maps the implementation concepts that turn PSP code into generated C. It does not replace the deeper PSP format and binary-translation research on the [research site](https://recomp.jaycast.net/).

## Input and executable inventory

The loader and build orchestration identify the user-supplied ELF/PRX modules, their bases, sections, BSS metadata, and supported relocation records. tools/prxload.py produces a flat guest image; the build manifest keeps module identity and generated artifacts separate from private input bytes.

## Imports and NIDs

PSP imports are represented by library metadata, NID tables, and positional stub slots. tools/imports.py reconstructs that information for codegen and runtime registration. A name or numeric NID is an identity clue, not proof that the operation is implemented. Missing or uncertain operations stay visible.

## Analysis and ownership

tools/analyze.py reconstructs function boundaries and control-flow metadata. Nakagawa distinguishes:

- callable entries that begin a function under the normal call contract;
- resume/interior entries that re-enter an existing function with live state;
- indirect targets discovered from tables or computed control flow;
- unresolved or ambiguous targets that must remain conservative.

Function ownership is separate from “what address was reached.” This prevents an interior entry or adjacent function from being incorrectly emitted with the wrong prologue/epilogue assumptions.

## Code generation

tools/codegen.py consumes the loader, import, and analysis products and emits C that operates on the shared CpuState. Generated functions are split into dynamic chunks. Translation-specific compatibility overrides are narrow semantic debt: they require evidence, a regression or bounded route, and a retirement criterion.

## Source ownership

Work on the generator, analyzer, loader, runtime, or tests—not on generated C. When a generated function looks wrong, inspect the earliest divergence, verify the source inputs and manifest, then regenerate and compare the resulting output.

Deeper references:

- [PSP Executable Model](https://recomp.jaycast.net/psp-executable-model/)
- [Imports and NIDs](https://recomp.jaycast.net/research/psp-imports-nids-and-stub-tables-positional-reconstruction-for-static-recompilation/)
- [Callable Functions vs Resume Entries](https://recomp.jaycast.net/research/callable-functions-vs-resume-entries-function-ownership-and-stack-contracts/)
- [PRX relocation and GP identity](https://recomp.jaycast.net/research/psp-prx-relocation-and-gp-import-export-identity/)
- [Allegrex execution model](https://recomp.jaycast.net/research/allegrex-execution-model-for-recompiler-authors/)
- [VFPU architecture](https://recomp.jaycast.net/research/vfpu-architecture-for-binary-translation/)
- [Static Recompilation Architecture](https://recomp.jaycast.net/static-recompilation-architecture/)

Next: [Architecture](Architecture) → [Verification and Testing](Verification-and-Testing).