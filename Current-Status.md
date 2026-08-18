# Current Status

**Reviewed:** 2026-08-17
**Public repository head reviewed:** [`4eda0c4`](https://github.com/Jstar269/nakagawa-recomp/commit/4eda0c4f97ba0f74b7d0668411185624076d17be)
**Scope:** merged public source plus explicitly labelled private-title evidence.

Nakagawa is currently validated most deeply against the USA PSP release of *Hot Shots Tennis: Get a Grip* (`UCUS-98701`). It is not general PSP compatibility software today. The long-term project direction is a broader PSP recompiler/runtime and later decompilation tooling.

The public repository contains source, tests, synthetic fixtures, and audit/provenance tooling. A user must provide their own lawful title inputs locally. The project does not distribute an ISO, decrypted retail modules, generated retail-title C, keys, saves, proprietary assets, private captures, or private traces.

## Working

- The ELF/PRX → image → analysis/CFG/ownership → generated C → native-runtime pipeline is in the public source.
- HLE, guest memory, scheduler/wait, graphics, audio/media, filesystem, and input layers have substantial implementation and source-owned tests. Unknown/unimplemented NIDs remain visible; a generic success return is not treated as implementation.
- The state-qualified private route from [PR #66](https://github.com/Jstar269/nakagawa-recomp/pull/66) reached qualified HST gameplay and completed matches. This is private route evidence, not public release acceptance or PSP hardware proof.
- [PR #71](https://github.com/Jstar269/nakagawa-recomp/pull/71) uses NEAREST only for exact positive integer, uniform source-to-viewport scaling; other extents use LINEAR.
- The HST build profile from [PR #74](https://github.com/Jstar269/nakagawa-recomp/pull/74) defaults to runtime `-O2` and generated code `-O1`. Generic/unqualified titles remain `-O0/-O0`, and explicit overrides are supported.

## Partial or open

| Area | Current truth |
| --- | --- |
| Audio | SAS/mixing, ATRAC3+, and audio-output paths exist in the fuller runtime profile. Public-safe builds may select explicit unavailable backends for excluded components. Sustained smooth HST audio is not accepted; rough/stuttering audio remains [open in #67](https://github.com/Jstar269/nakagawa-recomp/issues/67). |
| Timing | The default paced profile has a rational scheduler-owned 60000/1001 VBLANK source and improved deadline/wait handling from [PR #72](https://github.com/Jstar269/nakagawa-recomp/pull/72). Delivery/coalescing under host load remains open in [#70](https://github.com/Jstar269/nakagawa-recomp/issues/70); do not call timing perfect or fully PSP-correct. |
| Graphics | Software GE and SDL3/Vulkan paths are available, but visual acceptance is incomplete. A transient main-menu model/render corruption remains reproducible and under investigation in [#69](https://github.com/Jstar269/nakagawa-recomp/issues/69); its cause is not established. Mid-game portrait/profile images remain absent. |
| VFPU/hardware | The merged [PR #58](https://github.com/Jstar269/nakagawa-recomp/pull/58) covers a host accumulation-shape/repaired-probe subset. [Issue #40](https://github.com/Jstar269/nakagawa-recomp/issues/40) remains open for the broader hardware/topology and overlap questions. PPSSPP agreement is corroboration, not PSP silicon truth. |
| Public workflow | A fresh-machine, public-source, user-supplied-input build/play workflow is not yet release-accepted. Public CI and local checks do not prove private gameplay or hardware acceptance. |

## Presentation and portability limits

- The PSP guest framebuffer is **480x272**.
- The current SDL path starts a resizable host window at **960x544**. That is 2x-style host presentation, not native PSP window sizing. Internal render scale, host window size, and final presentation filtering are separate concepts.
- A true user-selectable native 480x272/1x host mode is not implemented yet.
- Windows 11 x64 is the first-class development and validation host. Linux and macOS native hosts are long-term goals; the POSIX/host-neutral paths do not mean those platforms are supported today. See [Platform portability](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PLATFORM_PORTABILITY.md).

## Roadmap

The broad roadmap is staged:

1. HST research recompiler.
2. Public HST recompilation toolchain using user-owned lawful inputs.
3. General Nakagawa recompiler with reusable manifests, analysis, translation, and runtime contracts.
4. Reusable PSP runtime/core/toolkit with portable host boundaries.
5. Decompiler and reverse-engineering tooling with its own provenance boundary.

The acceptance target is a documented fresh-machine flow that builds from public source and user-owned input, launches a supported title, reaches menus and gameplay, presents correct UI, models, and portraits, produces stable audio, supports native and scaled presentation choices, saves/loads, and exits cleanly. That is planned work, not a claim about the current release state.

See the [research site's Nakagawa case study](https://recomp.jaycast.net/nakagawa-recomp-case-study/) for a concise public overview and [Build and Run](Build-and-Run) for the current Windows workflow.
