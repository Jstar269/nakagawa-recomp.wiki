# Architecture

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

Nakagawa Recomp translates user-supplied PSP executables and dynamic modules into C, links them with an authentic C runtime and platform services, and executes the result on modern host hardware.

## Pipeline

```mermaid
flowchart LR
    A["User-supplied<br/>PSP ELF / PRXs"] --> B["Program image<br/>relocations + imports"]
    B --> C["Analysis<br/>CFG + ownership + entries"]
    C --> D["Translation<br/>tools/codegen.py"]
    D --> E["Generated C<br/>chunked units"]
    E --> F["Native runtime<br/>CpuState + HLE + sched"]
    F --> G["Host backends<br/>SDL3 + Vulkan"]
    G --> H["Native executable<br/>build/<game>/<game>.exe"]
```

The offline analysis and translation pipeline runs on the development host; the native runtime executes generated functions and bridges OS/hardware boundaries. A standalone desktop player UI is provided in `src/player/` (`build/nakagawa_player.exe`).

## Responsibility map

| Layer | Path | Responsibility |
| --- | --- | --- |
| **Load and relocate** | [`tools/prxload.py`](https://github.com/Jstar269/nakagawa-recomp/blob/main/tools/prxload.py) | Rebase modules, apply supported relocations, and build a flat guest image. |
| **Imports and NIDs** | [`tools/imports.py`](https://github.com/Jstar269/nakagawa-recomp/blob/main/tools/imports.py) | Reconstruct PSP import NID metadata for code generation and runtime dispatch. |
| **Analysis** | [`tools/analyze.py`](https://github.com/Jstar269/nakagawa-recomp/blob/main/tools/analyze.py) | Discover function boundaries, ownership, interior entries, and control flow. |
| **Translation** | [`tools/codegen.py`](https://github.com/Jstar269/nakagawa-recomp/blob/main/tools/codegen.py) | Translate guest MIPS/Allegrex instructions into C chunks operating on `CpuState`. |
| **Core services** | [`src/core/`](https://github.com/Jstar269/nakagawa-recomp/tree/main/src/core) | Manifest-derived title catalog, ISO parsing, and launch session management. |
| **Native player** | [`src/player/`](https://github.com/Jstar269/nakagawa-recomp/tree/main/src/player) | Standalone SDL3 desktop launcher, ISO reader, setup wizard staging, and library state. |
| **Runtime & HLE** | [`src/rt/`](https://github.com/Jstar269/nakagawa-recomp/tree/main/src/rt) | `CpuState` ABI, scheduler, fibers, memory helpers, HLE services, and renderer backends. |
| **Reference path** | [`src/ref/`](https://github.com/Jstar269/nakagawa-recomp/tree/main/src/ref) | C++ reference interpreter used for differential verification; not part of normal builds. |
| **Build driver** | [`Makefile`](https://github.com/Jstar269/nakagawa-recomp/blob/main/Makefile) | Two-phase build orchestrator (`pipeline` then `compile`). |

## Authentic Guest Execution (LLE) doctrine

Nakagawa follows the doctrine in [`docs/LLE_FIDELITY_ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/LLE_FIDELITY_ARCHITECTURE.md):

$$\text{CORRECTNESS / FIDELITY} > \text{ARCHITECTURAL CLEANLINESS} > \text{GENERALITY} > \text{SHORT-TERM EASE}$$

1. **Primacy of Guest Execution:** All guest code—including dynamic vendor PRX middleware (`libfont.prx`, `scePsmf_library.prx`)—executes as recompiled MIPS instructions rather than being rewritten in host C.
2. **Role of HLE:** HLE is strictly restricted to platform OS/kernel boundaries that inherently require host implementation (fibers/threads, Vulkan GE command submission, SDL3 audio, raw I/O). HLE is never used as a bypass shortcut.
3. **Staged Roadmap:** HLE $\longrightarrow$ Co-simulation $\longrightarrow$ LLE. Phase 1 plan focuses on zero-initializing BSS and segment extents, auditing `tools/codegen.py` for `$s0` register preservation, eliminating `INIT_WALKER_GUARD`, and revalidating historical walker bypass rationale ([`docs/HLE_AND_WORKAROUND_INVENTORY.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HLE_AND_WORKAROUND_INVENTORY.md)).
4. **Five-Tier HLE Budget:**
   - Tier 1 (`ORIGINAL_GUEST_EXECUTION`): Target $\ge 90\%$ of all executed instructions.
   - Tier 2 (`LLE_RUNTIME`): Low-level virtualization services (register state, MIPS ABI compliance, dispatch latching).
   - Tier 3 (`GENERIC_HLE`): Platform OS/kernel abstractions.
   - Tier 4 (`TITLE_SPECIFIC_HLE`): Title-specific hooks/memory writes (driven to 0).
   - Tier 5 (`PATCH/WORKAROUND`): Fake-success stubs and bypasses (driven to 0).

## Load-bearing execution boundaries

- **`CpuState` ABI:** Defined in `src/rt/recomp.h`. General registers `r[32]`, HI/LO, PC, FPU `f[32]`, VFPU `v[128]`, and control states. MIPS `$ra` is `r[31]` (there is no separate `lr`).
- **Fail-closed interpreter floor (#118):** The production interpreter executes omitted or uncompiled AOT gaps. Only analyzer-owned executable spans carry executable authority; unsupported forms fail closed.
- **Latch semantics (#126):** Computed `jr`/`jalr` targets are latched at transfer before link writes and delay slot.
- **Continuation contract (#127):** Linked calls pass explicit `target` and `resume_pc` through `dispatch_call()`. CALL and TAIL crossings are distinct; live `$ra` is not used as a resume descriptor.
- **Cosimulation gate (#128):** `mingw32-make cosim-selftest` differential comparator verifies AOT and interpreter instruction traces, memory writes, and architectural state over synthetic cells.
- **Dynamic chunking:** Generated C is split into chunks based on discovered functions and `FUNCS_PER_CHUNK`; generated C files must never be hand-edited.
- **Two-phase Make build:** `all` invokes `pipeline` to emit chunks, then `compile` to parse the Makefile with discovered chunk files.

## Build and optimization profiles

For HST, the default profile uses runtime `-O2` and generated code `-O1`. Generic or unqualified titles default to `-O0/-O0`. Overrides (`RUNTIME_OPT`, `RECOMP_OPT`) remain supported on direct Make and `nk_manager.ps1`.

**Maintained guides:** [`docs/ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/ARCHITECTURE.md) · [`docs/LLE_FIDELITY_ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/LLE_FIDELITY_ARCHITECTURE.md) · [`docs/NATIVE_PLAYER_ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/NATIVE_PLAYER_ARCHITECTURE.md)
