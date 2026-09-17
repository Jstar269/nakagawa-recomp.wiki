# Current Status

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

> [!IMPORTANT]
> Nakagawa Recomp is an experimental compatibility/research project and not an end-user release. The public-source boundary deliberately makes no claim about title playability, private runtime routes, or hardware acceptance. See [`docs/PUBLICATION_READINESS.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PUBLICATION_READINESS.md) for the evidence boundary and public GitHub Issues for curated engineering work.

Reviewed against public head [`d924e73`](https://github.com/Jstar269/nakagawa-recomp/commit/d924e73b105dbb4c96089275fd11cab582e4e16f).

## Status dashboard

| Capability | State | Current truth |
| --- | :---: | --- |
| Recompiler pipeline | ✅ **Working** | Public loading, analysis, code generation, native compilation, fail-closed interpreter floor, and verification gates exist. |
| Native player UI | ✅ **Working** | Standalone SDL3 player (`build/nakagawa_player.exe`) connects bounded setup staging, asset census, library management, and gamepad navigation. |
| Public-safe verification | ✅ **Working** | Source-owned synthetic gates compile and pass without proprietary game inputs: `production-smoke`, `production-smoke-gap`, `platform-ladder`, `cosim-selftest`, `hle-thread-selftest`. |
| Graphics and presentation | 🟡 **Partial** | Software/Vulkan GE support exists. Transient menu model corruption remains open under [#69](https://github.com/Jstar269/nakagawa-recomp/issues/69); no public-scope reproduction exists. |
| Audio and media | 🟡 **Partial** | ATRAC3+ decoder/bridge and SAS/mixing are implemented; public-safe builds link `audio_unavailable.c` pending review. [Issue #67](https://github.com/Jstar269/nakagawa-recomp/issues/67) is closed; see the live issue. |
| Timing and scheduler | ✅ **Working** | Rational 60000/1001 VBLANK model and unified monotonic timeline in `sched.c`. [Issue #70](https://github.com/Jstar269/nakagawa-recomp/issues/70) is closed; see the live issue. |
| Save and storage | 🟡 **Partial** | Runtime filesystem and savedata support exist; direct XB archive access and VFS tooling are documented in [`docs/ISSUE196_DIRECT_XB.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/ISSUE196_DIRECT_XB.md). |
| Native 480x272 host mode | 🧭 **Planned** | Guest framebuffer is 480x272; current host window starts resizable at 960x544 (2x-style presentation). Selectable 1x presentation is planned. |
| Linux and macOS hosts | 🧭 **Planned** | Host-neutral portable core objects compile; complete platform support remains future work ([`docs/PLATFORM_PORTABILITY.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PLATFORM_PORTABILITY.md)). |
| Multi-title support | 🧭 **Planned** | Title manifest decoupling landed ([`docs/TITLE_MANAGER_DECOUPLING.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/TITLE_MANAGER_DECOUPLING.md)); multi-title generalization is governed by [`docs/PORTING.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PORTING.md). |
| Fresh-machine productization | 🧭 **Planned** | Full automated disc preparation without manual PRX dumping or developer tooling is an active target architecture ([`docs/NATIVE_PLAYER_ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/NATIVE_PLAYER_ARCHITECTURE.md)). |

## Live work areas and issues

Live GitHub Issues are the authority for active work. Only issues #166 and #69 are currently open:

- **Purge force-pushed commits:** [issue #166](https://github.com/Jstar269/nakagawa-recomp/issues/166) is open. Unreachable commits after a history rewrite require GitHub-side garbage collection.
- **Transient model corruption entering the main menu:** [issue #69](https://github.com/Jstar269/nakagawa-recomp/issues/69) is open. No public-scope reproduction exists; the public repository holds no private-title route evidence.
- **Public-source safeguards:** Exact-tree, provenance, history, security, and export gates remain required for proposed changes and release candidates.
- **Unified PSP clocks, waits, and interrupt delivery:** Active runtime development in `src/rt/sched.c`.
- **Direct XB archive/VFS tooling:** Documented in [`docs/ISSUE196_DIRECT_XB.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/ISSUE196_DIRECT_XB.md); title inputs remain local-only.
- **Title manifest / toolkit boundary:** Versioned manifest architecture in [`assets/titles/README.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/assets/titles/README.md) and [`docs/TITLE_CODEGEN_PLAN.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/TITLE_CODEGEN_PLAN.md).
- **PGF/font and PGD/amctrl surfaces:** Excluded pending qualified provenance and distribution review.

## Records of past closures

Past closures record what was established. Verify current state on the linked live issues:

- PSP DMA copy semantics: [issue #23](https://github.com/Jstar269/nakagawa-recomp/issues/23) is closed; see the live issue.
- Post-save prize-ceremony progression: [issue #63](https://github.com/Jstar269/nakagawa-recomp/issues/63) is closed; see the live issue.
- Audio stuttering during qualified gameplay: [issue #67](https://github.com/Jstar269/nakagawa-recomp/issues/67) is closed; see the live issue.
- Guest virtual/vblank rate drift: [issue #70](https://github.com/Jstar269/nakagawa-recomp/issues/70) is closed; see the live issue.
- Title-#2 readiness debt: [issue #98](https://github.com/Jstar269/nakagawa-recomp/issues/98) is closed; see the live issue.
- Build orchestrator decoupling: [issue #196](https://github.com/Jstar269/nakagawa-recomp/issues/196) is closed; see the live issue.
- Trusted refresh path for public provenance ledger: [issue #132](https://github.com/Jstar269/nakagawa-recomp/issues/132) is closed; see the live issue.
- Exotic VFPU NaN/Inf matrix and multiply bit patterns: [issue #40](https://github.com/Jstar269/nakagawa-recomp/issues/40) is closed; measured and settled on PSP-3000 (ARK-5) hardware for exact measured cells.
- Acceptance-route determinism: [issue #64](https://github.com/Jstar269/nakagawa-recomp/issues/64) is closed; routes assert expected screens via `SR_PADSCRIPT`.
- Executing valid executable AOT misses: [issue #116](https://github.com/Jstar269/nakagawa-recomp/issues/116) is closed; production fail-closed interpreter floor landed.
- Proving full production pipeline with source-owned PSP guest: [issue #110](https://github.com/Jstar269/nakagawa-recomp/issues/110) is closed; deterministic synthetic fixtures verify the pipeline without proprietary inputs.

## Execution-contract state

The AOT/interpreter boundary contract is maintained exactly as:

- The production interpreter is a **fail-closed AOT-gap correctness floor**. Only analyzer-owned executable spans carry executable authority.
- Linked calls carry explicit `target` and `resume_pc` through `dispatch_call()`. CALL and TAIL crossings are distinct, and live `$ra` is not used as a resume descriptor.
- Computed jump targets (`jr`/`jalr`) are latched at transfer before link writes and delay slot (#126).
- Current evidence covers both CALL and TAIL crossings for the implemented interpreter instruction subset only (`src/rt/guest_interp.h`).
- Unsupported forms fail closed. The interpreter is not an all-Allegrex interpreter.
- Source-owned cosimulation compares AOT and interpreter traces, writes, memory, and architectural state over both tiers (`mingw32-make cosim-selftest`, `fixtures/cosim/README.md`).

## LLE staged roadmap

Nakagawa Recomp follows the **Authentic Guest Execution Doctrine** ([`docs/LLE_FIDELITY_ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/LLE_FIDELITY_ARCHITECTURE.md)):

$$\text{CORRECTNESS / FIDELITY} > \text{ARCHITECTURAL CLEANLINESS} > \text{GENERALITY} > \text{SHORT-TERM EASE}$$

Recompilation prioritizes genuine guest machine-code execution over host reimplementation:

1. **Primacy of Guest Execution:** All game code, dynamic PRX middleware (`libfont.prx`, `scePsmf_library.prx`), and math routines execute as compiled MIPS/Allegrex instructions.
2. **Role of HLE:** Strictly restricted to platform OS/kernel abstractions and physical host boundaries (fibers, Vulkan command submission, SDL3 audio streaming, raw I/O). HLE is never an architectural goal or shortcut to bypass difficult guest modules.
3. **Five-Tier HLE Budget:**
   - **Tier 1 (`ORIGINAL_GUEST_EXECUTION`):** Target $\ge 90\%$ of all executed instructions.
   - **Tier 2 (`LLE_RUNTIME`):** Low-level hardware virtualization services (register state, MIPS ABI compliance, dispatch latching).
   - **Tier 3 (`GENERIC_HLE`):** Strictly generic OS/kernel host bridges.
   - **Tier 4 (`TITLE_SPECIFIC_HLE`):** Special-cased hooks or memory writes; actively driven toward zero.
   - **Tier 5 (`PATCH/WORKAROUND`):** Fake success stubs and bypasses; actively driven toward zero.
4. **Staged Roadmap:** HLE $\longrightarrow$ Co-simulation $\longrightarrow$ LLE. The Phase 1 plan focuses on core execution invariants ([`docs/HLE_AND_WORKAROUND_INVENTORY.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HLE_AND_WORKAROUND_INVENTORY.md)): zero-initializing BSS and segment extents, auditing `tools/codegen.py` for `$s0` register preservation, eliminating `INIT_WALKER_GUARD`, and revalidating historical walker bypass rationale before advancing to Phase 2 (clean-room ATRAC3+ decoder and system registry).
