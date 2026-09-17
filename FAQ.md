# FAQ

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

## Is Nakagawa Recomp an emulator?

No. It is an experimental static recompiler and native compatibility runtime: offline tools translate a user-supplied PSP ELF/PRX into C, and a native host executable runs the generated code alongside an authentic C runtime and HLE services. It is title-focused and does not claim general-purpose PSP emulation.

## Does the repository contain Hot Shots Tennis: Get a Grip?

No. The public repository and Wiki exclude the game, firmware modules, decrypted retail inputs, proprietary assets, keys, generated retail-title output, and private traces. Users must supply required files from their own lawfully obtained copy locally.

## Does it support arbitrary PSP games?

Not as a current promise. The recompiler toolkit has been decoupled from legacy title-specific names and entry points ([`docs/TITLE_MANAGER_DECOUPLING.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/TITLE_MANAGER_DECOUPLING.md)), but multi-title generalization remains governed by the engineering boundaries in [`docs/PORTING.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PORTING.md).

## What is the Native Player?

The native player is a standalone, cross-platform SDL3 desktop application (`build/nakagawa_player.exe`, `src/player/`) designed to provide a zero-terminal desktop launcher with native ISO selection, setup wizard staging, and library management, replacing the prototype web dashboard ([`docs/NATIVE_PLAYER_ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/NATIVE_PLAYER_ARCHITECTURE.md)).

## What is the Authentic Guest Execution (LLE) doctrine?

Nakagawa follows the engineering priority: $\text{Fidelity} > \text{Cleanliness} > \text{Generality} > \text{Ease}$. Rather than rewriting game subsystems or vendor middleware in host C/C++, all original MIPS machine code and dynamic PRX modules execute directly. High-Level Emulation (HLE) is strictly restricted to platform OS/kernel host boundaries (fibers, Vulkan GE rasterization, SDL3 audio, raw I/O), not used as a bypass shortcut ([`docs/LLE_FIDELITY_ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/LLE_FIDELITY_ARCHITECTURE.md)).

## Is 480x272 the current host window?

480x272 is the PSP guest framebuffer size. The current SDL path starts a resizable 960x544 host window, which is 2x-style presentation rather than native PSP window sizing. A user-selectable 480x272/1x host mode is planned; internal render scale, host-window size, and final filtering are separate concepts.

## Which host platforms are supported?

Windows 11 x64 is the primary development and validation host. Portable core objects compile host-neutrally, but full Linux and macOS support remains future work ([`docs/PLATFORM_PORTABILITY.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PLATFORM_PORTABILITY.md)).

## Why generate C?

Generated C is a reviewable, portable boundary between PSP instruction translation and the native compiler/runtime. It makes generated-source freshness, dependency tracking, and ABI agreement explicit. It is not a claim that C is the PSP's native execution model.

## Why is real PSP hardware used?

A recompiler and an emulator can agree with each other while both being wrong. Physical PSP hardware running custom firmware executes on genuine Allegrex silicon and provides external ground truth for under-documented edge cases (DMA concurrency, VFPU NaN/Inf quieting, display interrupt masking).

## Can I contribute results from my PSP?

Yes, through the public replication and experiment workflow. Use source-owned synthetic probes, record console model and firmware metadata, separate observation from inference, and submit only redacted/public-safe artifacts. Start with [Hardware Research](Hardware-Research) and the external [research runbook](https://recomp.jaycast.net/how-to-run-a-psp-research-experiment/).

## Why are some APIs incomplete?

HLE coverage is an evidence-driven compatibility surface. An unknown or unregistered operation fails closed so the gap remains visible, rather than faking success to advance execution.

## What is a resume entry?

It is an interior or alternate entry that re-enters an existing function with live state, rather than a normal callable function start. Treating every reached address as a fresh function can corrupt ownership and stack assumptions; see [Static Recompiler](Static-Recompiler).

## What does public-safe mean?

It means a source tree, fixture, report, or Wiki page can be shared without private inputs, restricted game material, keys, local identifiers, or unsupported legal/provenance claims. When uncertain, keep it private.
