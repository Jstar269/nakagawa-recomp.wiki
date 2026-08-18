# Getting Started

Nakagawa Recomp is a source project for developers who want to study or extend a PSP static-recompilation pipeline. The current focus is the PSP release of *Hot Shots Tennis: Get a Grip*; the public repository is not an arbitrary-game launcher.

## Supported development baseline

The documented and validated core build is Windows-first:

- Windows 11 x64.
- PowerShell 7.6 or newer (pwsh); Windows PowerShell 5.1 is not supported.
- CPython 3.14.x.
- MSYS2 UCRT64 GCC/G++, GNU Make, SDL3, and the Vulkan loader.
- A current Vulkan SDK and Vulkan-capable GPU for the default renderer.

Linux and macOS are long-term native-host goals. The repository's POSIX/host-neutral compile paths
are portability seams and test surfaces, not supported end-to-end Linux/macOS builds.

Run the repository doctor before debugging a build:

    python tools/hst_doctor.py --scope build

See the [setup guide](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md) for the discovery rules and package names. The optional dashboard is a separate web project; it is not required for the native runtime.

## Lawful local inputs

The project expects users to supply files from their own lawful copy. Those inputs stay in Git-ignored local storage and are never part of the public repository or this Wiki. The current workflow needs a decrypted flat PSP executable plus the decrypted modules and extracted data required by the route being run. The repository does not provide a game ISO, PBP, firmware modules, keys, proprietary assets, private captures, or generated retail-title C.

Do not paste local paths, hashes, traces, screenshots containing restricted material, or extracted game data into issues, pull requests, Wiki pages, or public research reports. If publication status is uncertain, leave the material private.

## First build

1. Clone the [public repository](https://github.com/Jstar269/nakagawa-recomp).
2. Install the supported toolchain and run the doctor.
3. Prepare only your own local inputs according to [SETUP.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md).
4. Use the HST manager's BuildFull action; it regenerates analysis/codegen output before compiling.
5. Continue with [Build and Run](Build-and-Run), then read [Architecture](Architecture).

Before treating a run as a result, read [Current Status](Current-Status). The public source does
not yet provide a fresh-machine, release-accepted path from a public checkout plus user-owned
inputs to complete title acceptance.

Generated translation units and executable output are local build products. Their count and names can change with the discovered function inventory; never edit generated C by hand.

## What success looks like

A successful build means the documented pipeline completed for the selected local inputs and host toolchain. It does not prove PSP hardware equivalence, complete API coverage, or support for another title. Missing inputs, an invalid Vulkan SDK, unsupported encrypted modules, or an HLE gap should remain visible as a failure to diagnose rather than being worked around with fabricated success.

Next: [Build and Run](Build-and-Run) → [Repository Tour](Repository-Tour).
