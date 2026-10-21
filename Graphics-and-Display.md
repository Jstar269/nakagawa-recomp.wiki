# Graphics and Display

> Pointer page. The maintained docs are authoritative; this page does not restate them.

- **How the renderer fits together** (the guest framebuffer, the GE command path, the software comparison path and the Vulkan presenter): the GE / graphics section of [ARCHITECTURE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/ARCHITECTURE.md).
- **Per-subsystem state:** the Graphics / GE row of [COMPATIBILITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/COMPATIBILITY.md).
- **Sharp UI and game output at any window size, including fullscreen:** in the works, tracked in [#1129](https://github.com/Jstar269/nakagawa-recomp/issues/1129).
- **Renderer work in the works:** [#1049](https://github.com/Jstar269/nakagawa-recomp/issues/1049) (CPU reads of VRAM miss GPU-rendered color and depth) and [#318](https://github.com/Jstar269/nakagawa-recomp/issues/318) (moving GE transform and lighting to Vulkan, behind a software-reference proof). Both are open.
