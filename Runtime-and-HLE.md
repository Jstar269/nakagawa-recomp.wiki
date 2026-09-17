# Runtime and HLE

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

The native runtime is the host-side compatibility layer executing generated guest code and implementing the host side of PSP services. Key implementation files reside under [`src/rt/`](https://github.com/Jstar269/nakagawa-recomp/tree/main/src/rt).

## Responsibilities

| Area | Implementation | Public boundary notes |
| --- | --- | --- |
| **Guest state & dispatch** | `src/rt/recomp.h`, `recomp.c` | Defines `CpuState` ABI, guest memory access helpers, dispatch tables, and execution instrumentation. |
| **Scheduling & lifecycle** | `src/rt/sched.c`, `sr_coro.c` | Cooperative PSP threads, waits, callbacks, and fiber context switches (Windows fibers / POSIX ucontext). |
| **Clocks & vblank** | `src/rt/sched.c` | Monotonic microsecond clock (`s_vtime_us`) and rational 60000/1001 Hz display domain. |
| **HLE / NID dispatch** | `src/rt/hle.c` | Syscall/NID registration and handler dispatch for kernel and user PSP services. |
| **Filesystem & storage** | `src/rt/iso_unavailable.c`, `savedata.c` | Public-safe builds link `iso_unavailable.c` stub under `PUBLIC_SAFE=1`; private `iso.c` backend is excluded pending review. |
| **PGF font system** | `src/rt/pgf_unavailable.c` | Public-safe stub; font payloads and parser remain excluded pending qualified review. |
| **PGD & amctrl** | `src/rt/pgd_unavailable.c` | Public-safe stub; installed-data cryptographic backend excluded pending review. |
| **Audio & ATRAC3+** | `src/rt/audio_unavailable.c`, `src/rt/atrac3p/` | Public-safe builds link `audio_unavailable.c`; ATRAC3+ decoder is in `atrac3p/` and `atrac3p_bridge.c`. |
| **Video & PSMF** | `src/rt/mpeg.c`, `h264_mf.c`, `h264_null.c` | Media Foundation video decode with host-neutral null fallback. |
| **Display & GE** | `src/rt/gpu_sdl3vk/`, `src/rt/ge.c` | Vulkan hardware GE processor (`SR_GPU_GE=1`) and software comparison rasterizer (`SR_GPU_GE=0`). |

The separate [reference interpreter](https://github.com/Jstar269/nakagawa-recomp/tree/main/src/ref) (`src/ref/`) provides differential execution verification; it is not linked into normal executables.

## Issue and milestone status

Work-item status is governed by live GitHub Issues:
- [Issue #70](https://github.com/Jstar269/nakagawa-recomp/issues/70) (guest virtual/vblank rate drift) is closed; see the live issue. Unified microsecond scheduling and rational VBLANK pacing are implemented.
- [Issue #67](https://github.com/Jstar269/nakagawa-recomp/issues/67) (audio stuttering during qualified gameplay) is closed; see the live issue. Source-owned ATRAC3+ bridge behavior remains an active work area (`src/rt/atrac3p/PROVENANCE.md`).
- Only [issue #166](https://github.com/Jstar269/nakagawa-recomp/issues/166) and [issue #69](https://github.com/Jstar269/nakagawa-recomp/issues/69) remain open across the project.

## Authentic Guest Execution (LLE) doctrine

Runtime design adheres to [`docs/LLE_FIDELITY_ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/LLE_FIDELITY_ARCHITECTURE.md):

- **Guest Execution over HLE Reimplementation:** Dynamic PRX middleware (`libfont.prx`, `scePsmf_library.prx`) executes as genuine recompiled machine code.
- **Natural HLE Boundaries:**
  - *PSMF Video:* Guest PSMF middleware manages demuxing, PTS timing, and ring buffers; the host HLE boundary is at `sceMpeg`/`sceVideocodec`, intercepting raw NAL packets for hardware host decoding.
  - *Font System:* Authentic PGF typography requires genuine user-supplied firmware fonts from `flash0:/font/`. Host TTF replacement is rejected as a baseline because metric differences cause text clipping in fixed HUD boxes.
- **Five-Tier HLE Budget:** Tier 1 (Guest Execution, $\ge 90\%$), Tier 2 (LLE Runtime), Tier 3 (Generic HLE), Tier 4 (Title-Specific HLE $\to 0$), Tier 5 (Workarounds/Stubs $\to 0$).
- **Staged Roadmap:** HLE $\longrightarrow$ Co-simulation $\longrightarrow$ LLE. The Phase 1 plan focuses on zero-initializing BSS and segment extents, auditing `tools/codegen.py` for `$s0` preservation, eliminating `INIT_WALKER_GUARD`, and revalidating historical walker bypasses before moving to subsequent phases ([`docs/HLE_AND_WORKAROUND_INVENTORY.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HLE_AND_WORKAROUND_INVENTORY.md)).

## Correctness rules

- Treat `CpuState` as a shared ABI. MIPS `$ra` is `r[31]`; there is no separate `lr`.
- Preflight complete readable/writable guest spans before bulk host pointer access when the PSP contract requires failure atomicity.
- Keep logical stream position separate from physical ring-buffer offsets in media streaming.
- Unknown or unregistered NIDs must not be converted into fake success; fail closed with `SR_DISPATCH_FATAL=1`.
- A passing title route proves only the specific path executed. Scheduler, wait, callback, lifecycle, and renderer agreement each have their own evidence boundaries.

**Maintained guides:** [`docs/ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/ARCHITECTURE.md) · [`docs/LLE_FIDELITY_ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/LLE_FIDELITY_ARCHITECTURE.md) · [`docs/DEBUGGING.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/DEBUGGING.md)
