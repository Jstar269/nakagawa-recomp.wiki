# Graphics and Display

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

Graphics work is easiest to reason about when guest memory, display state, GE command processing, and host presentation remain separate concepts.

## Frame path

```mermaid
flowchart LR
    A["Guest writes<br/>VRAM / framebuffer"] --> B["Display state<br/>selects and latches"]
    B --> C["GE consumes<br/>commands + state"]
    C --> D["Render target<br/>software or Vulkan"]
    D --> E["Host viewport<br/>resizable window"]
    E --> F["Presentation filter<br/>NEAREST or LINEAR"]
```

| Dimension | Current contract |
| --- | --- |
| **Guest framebuffer** | Native PSP-visible 480x272 memory surface. |
| **Internal render target** | Backend-dependent scale used during rendering. |
| **Host window** | Current SDL path starts resizable at 960x544 (2x-style presentation). Selectable 1x presentation is planned. |
| **Presentation filter** | NEAREST only for exact positive integer, uniform scaling in both axes; LINEAR otherwise ([PR #71](https://github.com/Jstar269/nakagawa-recomp/pull/71)). |

## Code map

| Path | Role | Notes |
| --- | --- | --- |
| [`src/rt/ge.c`](https://github.com/Jstar269/nakagawa-recomp/blob/main/src/rt/ge.c) | Software GE comparison rasterizer. | Compiled with dedicated `-O2 -fno-math-errno` rule for speed. |
| [`src/rt/gpu_sdl3vk/`](https://github.com/Jstar269/nakagawa-recomp/tree/main/src/rt/gpu_sdl3vk) | SDL3/Vulkan presentation and GPU GE. | Default renderer path. |
| [`src/rt/recomp.h`](https://github.com/Jstar269/nakagawa-recomp/blob/main/src/rt/recomp.h) | Shared guest state ABI and memory helpers. | Used by both software and Vulkan backends. |

`SR_GPU_GE=1` selects the Vulkan GE path; `SR_GPU_GE=0` selects the software comparison path. Agreement between these paths helps localize bugs, but neither path is an external PSP oracle.

## Display clock and hardware boundaries

- **Display domain:** Derived from the monotonic microsecond timeline (`s_vtime_us`) through the rational 60000/1001 Hz model (286 scanlines per frame). Display reads never deliver vblanks or advance counters.
- **Interrupt-gated VCOUNT:** VCOUNT advances only when the scheduler latches elapsed display periods. Under CPU interrupt mask (`sceKernelCpuSuspendIntr`), VCOUNT and VBLANK delivery freeze. Resume delivers exactly one coalesced episode and credits VCOUNT exactly one (`HARDWARE_MEASURED` on PSP-3001 ARK-5 silicon via `display-mask-vcount` probe).
- **GE is a separate hardware domain:** Hardware measurements (`display-ge-mask`) established that GE transfers continue executing while CPU interrupts are masked; the CPU interrupt mask blocks finish interrupt delivery, not GE execution.

## Active issues and verification

- **Main-menu model corruption:** [Issue #69](https://github.com/Jstar269/nakagawa-recomp/issues/69) remains open for transient model corruption entering the main menu; no public-scope reproduction exists.
- **Visual diagnostics:** `ppmdiff.py` compares framebuffer snapshots between software and Vulkan paths. Rotating PPM snapshots can be captured with `SR_FBSNAP=N`.

> [!WARNING]
> A screenshot is a symptom, not a diagnosis. Use source-owned captures and synthetic fixtures where available; never publish commercial screenshots or framebuffer dumps.

**Research:** [Display and VBLANK](https://recomp.jaycast.net/research/psp-display-vblank-and-framebuffer-latching/) · [GE pipeline](https://recomp.jaycast.net/research/psp-ge-and-graphics-pipeline-for-recompiler-authors/) · [VRAM coherency](https://recomp.jaycast.net/research/vram-and-framebuffer-coherency-explicit-ownership-across-cpu-and-gpu-paths/) · [GE list synchronization](https://recomp.jaycast.net/research/psp-ge-list-synchronization-stall-signal-finish-and-ordering/)
