# Nakagawa Recomp Wiki

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.
>
> Nakagawa Recomp is an experimental PSP static recompiler and native compatibility runtime—not a game download, firmware bundle, or general-purpose PSP emulator.

| [🚀 **Getting Started**](Getting-Started) | [📊 **Current Status**](Current-Status) | [🏗️ **Architecture**](Architecture) |
| --- | --- | --- |
| Prepare the supported Windows toolchain and lawful local inputs. | See what is working, open, and planned across the project. | Follow the executable-to-native-runtime pipeline. |
| [🎮 **Native Player**](Native-Player) | [🧪 **Verification**](Verification-and-Testing) | [🛠️ **Contributing**](Contributing) |
| Standalone SDL3 desktop player and setup staging. | Understand what each evidence tier can—and cannot—prove. | Make a focused, reviewable, public-safe change. |

## At a glance

| Project dimension | Current public truth |
| --- | --- |
| **Deepest title validation** | *Hot Shots Tennis: Get a Grip*, USA (`UCUS-98701`) |
| **Current first-class host** | Windows 11 x64 |
| **Future native targets** | Linux and macOS; not supported end-to-end today |
| **Compatibility scope** | Title-focused research; general PSP compatibility is not claimed |
| **Guest framebuffer** | 480x272 |
| **Current host presentation** | Resizable 960x544 start; a selectable native 480x272/1x mode is not implemented |
| **Public release state** | Fresh-machine, public-source, user-supplied-input acceptance is not yet complete |

The public source contains the recompiler tooling, native runtime, synthetic fixtures, reference-interpreter support, and audit/verification infrastructure. Users provide their own lawful title inputs locally. Retail game binaries, decrypted modules, keys, proprietary assets, generated retail-title C, saves, and private oracle material are not distributed.

## Current signal

| State | Area | Summary |
| --- | --- | --- |
| ✅ **Working** | Translation pipeline | ELF/PRX representation, analysis, code generation, native compilation, fail-closed interpreter floor, and substantial runtime/HLE infrastructure are public. |
| ✅ **Working** | Native player | Clean-room SDL3 player UI (`build/nakagawa_player.exe`) connects bounded setup staging, asset census, library management, and gamepad navigation. |
| 🛡️ **Boundary** | Evidence scope | The public-source boundary makes no claim about commercial title playability, private runtime routes, or hardware acceptance. Public-scope builds prove that fail-closed boundaries compile and pass synthetic regressions. |
| 🔴 **Open** | Repository history | Unreachable commits after history rewrite require GitHub-side garbage collection ([#166](https://github.com/Jstar269/nakagawa-recomp/issues/166)). |
| 🔴 **Open** | Graphics | Transient menu corruption remains under investigation in [#69](https://github.com/Jstar269/nakagawa-recomp/issues/69); no public-scope reproduction exists. |
| 🟢 **Closed** | Past defect records | Audio stuttering ([#67](https://github.com/Jstar269/nakagawa-recomp/issues/67)) and rate drift ([#70](https://github.com/Jstar269/nakagawa-recomp/issues/70)) are closed; see the live issues. |
| 🧭 **Planned** | Productization target | KIRK module decryption, full automated retail preparation, native 480x272 presentation, and in-game pause overlay remain unbuilt targets. |

Read the complete [Current Status](Current-Status) page before interpreting a build or run result.

## Explore the manual

| Recompiler | Runtime | Host presentation |
| --- | --- | --- |
| [Static Recompiler](Static-Recompiler)<br>Loading, analysis, control flow, generated C, and fail-closed dispatch. | [Runtime and HLE](Runtime-and-HLE)<br>Guest state, memory, imports, scheduling, filesystem, and input. | [Graphics and Display](Graphics-and-Display)<br>Framebuffer, GE, Vulkan, scaling, and visual evidence. |
| **Player and staging** | **Media and timing** | **Project governance** |
| [Native Player](Native-Player)<br>SDL3 desktop UI, ISO inspection, setup staging, and library management. | [Audio and Media](Audio-and-Media)<br>SAS, ATRAC3+, output, buffering, and decoder bridges. | [Publication and Provenance](Publication-and-Provenance)<br>Public/private boundaries, licensing, and audit posture. |

## Research companion

The [PSP Recompilation & Binary Translation Research site](https://recomp.jaycast.net/) is the visual research companion to this project manual.

| Learn | Measure | Verify |
| --- | --- | --- |
| [Start Here](https://recomp.jaycast.net/start-here/)<br>[Static Recompilation Architecture](https://recomp.jaycast.net/static-recompilation-architecture/) | [Hardware Replication](https://recomp.jaycast.net/hardware-replication/)<br>[Hardware Findings Registry](https://recomp.jaycast.net/research/hardware-findings-registry/) | [Evidence Standard](https://recomp.jaycast.net/evidence-standard/)<br>[Nakagawa Case Study](https://recomp.jaycast.net/nakagawa-recomp-case-study/) |

> [!NOTE]
> The current implementation reference for this review is [`d924e73`](https://github.com/Jstar269/nakagawa-recomp/commit/d924e73b105dbb4c96089275fd11cab582e4e16f). Source, tests, the Makefile, current issues, and merged pull requests override older prose.

**Suggested route:** [Getting Started](Getting-Started) → [Build and Run](Build-and-Run) → [Native Player](Native-Player) → [Architecture](Architecture)
