# Graphics and Display

Graphics debugging is easier when display state, guest memory, GE semantics, and host presentation are kept separate.

## Code map

- [src/rt/ge.c](https://github.com/Jstar269/nakagawa-recomp/blob/main/src/rt/ge.c) is the software GE comparison rasterizer.
- [src/rt/gpu_sdl3vk/](https://github.com/Jstar269/nakagawa-recomp/tree/main/src/rt/gpu_sdl3vk) contains SDL3/Vulkan initialization, presentation, and GPU GE command processing.
- [src/rt/recomp.h](https://github.com/Jstar269/nakagawa-recomp/blob/main/src/rt/recomp.h) exposes the shared guest state and memory interfaces used by both paths.
- Display/VBLANK and framebuffer state are coordinated by runtime code rather than assumed from host presentation timing.

SR_GPU_GE=1 selects the Vulkan GE path; SR_GPU_GE=0 selects the software comparison path. In-repository agreement between these paths can localize a bug, but neither path is an external PSP oracle.

## Coherency questions

When a frame is wrong, ask in this order:

1. Did the guest write the intended memory span?
2. Did the display latch select the intended framebuffer?
3. Did GE consume the correct command/state sequence?
4. Did guest VRAM and host-visible data synchronize at the expected boundary?
5. Did the renderer/backend present the result without an additional conversion error?

A screenshot is a symptom, not a diagnosis. Use source-owned GPU capture/selftests and bounded visual-oracle routes when they are available; do not publish commercial screenshots or framebuffer dumps.

## Research links

- [PSP display, VBLANK, and framebuffer latching](https://recomp.jaycast.net/research/psp-display-vblank-and-framebuffer-latching/)
- [GE and graphics pipeline](https://recomp.jaycast.net/research/psp-ge-and-graphics-pipeline-for-recompiler-authors/)
- [VRAM and framebuffer coherency](https://recomp.jaycast.net/research/vram-and-framebuffer-coherency-explicit-ownership-across-cpu-and-gpu-paths/)
- [GE list synchronization](https://recomp.jaycast.net/research/psp-ge-list-synchronization-stall-signal-finish-and-ordering/)

See [Debugging](Debugging) for a bounded investigation loop and [Verification and Testing](Verification-and-Testing) for renderer evidence limits.