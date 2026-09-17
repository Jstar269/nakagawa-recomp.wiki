# Static Recompiler

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

This page maps the offline pipeline and analysis concepts that translate PSP Allegrex/MIPS machine code into native C.

## Input and executable inventory

The loader and build orchestration identify the user-supplied ELF/PRX modules, their base addresses, sections, BSS metadata, and supported relocation records:
- `tools/prxload.py` parses the ELF envelope and produces a flat guest image.
- Title manifests (`assets/titles/`) keep module identity and runtime bindings decoupled from private input bytes.

## Imports and NIDs

PSP imports are represented by library metadata, NID tables, and positional stub slots:
- `tools/imports.py` reconstructs import tables for code generation and runtime registration.
- A numeric NID is an identity clue, not proof that the operation is implemented. Missing or unverified operations fail closed.

## Analysis and ownership

`tools/analyze.py` reconstructs function boundaries, control flow, and entry metadata:
- **Callable entries:** Begin a function under the normal MIPS calling convention.
- **Resume / interior entries:** Re-enter an existing function with live state from a delay slot or continuation.
- **Indirect targets:** Discovered from jump tables or computed transfers.
- **Unresolved targets:** Kept conservative and routed to runtime dispatch.

Function ownership is distinct from "what address was reached." This prevents interior entries from being miscompiled with invalid prologue or epilogue assumptions.

## Code generation and chunking

`tools/codegen.py` translates guest MIPS/VFPU instructions into C functions operating on `CpuState`:
- **Dynamic chunking:** Generated functions are partitioned across multiple translation units (`<game>_recomp_0.c` through `<game>_recomp_N.c`). Chunk count is dynamic and determined by discovered functions and `FUNCS_PER_CHUNK`.
- **Generated files are never hand-edited:** Changes must be made in the generator, analysis, or runtime source, followed by regeneration.

## Execution contract state

The AOT/interpreter execution boundary is strictly bounded:

- **Fail-closed interpreter floor (#118):** The production interpreter executes omitted or uncompiled AOT gaps. Only analyzer-owned executable spans have executable authority; mapped RAM outside those ranges is never implicit code.
- **Latch semantics (#126):** Computed `jr`/`jalr` targets are latched at transfer before link writes and delay slot, preventing subsequent register mutations from altering the destination.
- **Continuation contract (#127):** Linked calls pass explicit `target` and `resume_pc` descriptors through `dispatch_call()`. CALL and TAIL crossings are distinct; live `$ra` is not used as a resume descriptor.
- **Cosimulation gate (#128):** `mingw32-make cosim-selftest` differential testing compares AOT and interpreter instruction traces, memory writes, memory windows, and architectural state over both CALL and TAIL cells.
- **Fail-closed decoding:** Unsupported forms fail closed rather than decoding into incorrect arithmetic. The interpreter is not an all-Allegrex interpreter.

## Pipeline verification targets

- `mingw32-make production-smoke`: Proves the full two-phase pipeline using a source-owned synthetic PSP PRX without proprietary game inputs.
- `mingw32-make production-smoke-gap`: Proves the fail-closed dispatch seam by intentionally omitting a helper function from AOT compilation (`--omit-aot`).

**Deeper references:**
- [`docs/ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/ARCHITECTURE.md)
- [PSP Executable Model](https://recomp.jaycast.net/psp-executable-model/)
- [Imports and NIDs](https://recomp.jaycast.net/research/psp-imports-nids-and-stub-tables-positional-reconstruction-for-static-recompilation/)
- [Callable Functions vs Resume Entries](https://recomp.jaycast.net/research/callable-functions-vs-resume-entries-function-ownership-and-stack-contracts/)
- [Static Recompilation Architecture](https://recomp.jaycast.net/static-recompilation-architecture/)