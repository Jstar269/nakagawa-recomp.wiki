# Build and Run

Use the HST-specific PowerShell manager from the repository root. It supplies the title's current base and entry settings and resolves the documented local-input layout.

## Manager actions

Run these from PowerShell 7.6+:

    .\hst_manager.ps1 -Action BuildFull
    .\hst_manager.ps1 -Action BuildFast
    .\hst_manager.ps1 -Action Test
    .\hst_manager.ps1 -Action Run
    .\hst_manager.ps1 -Action Run -SoftwareRender
    .\hst_manager.ps1 -Action Run -NoGui -Duration 30
    .\hst_manager.ps1 -Action Verify

BuildFull is the complete pipeline plus compile. BuildFast is for valid runtime-focused incremental changes. Test runs the manager's narrower configured selftest route. Run launches the GUI/runtime route. Verify is the non-interactive aggregate and may report external-oracle portions as blocked when their private inputs are absent.

The HST profile defaults to runtime `-O2` and generated translation `-O1`; generic or unqualified
titles remain at conservative `-O0/-O0`. Explicit `RUNTIME_OPT` and `RECOMP_OPT` overrides remain
supported. These title-profile defaults do not make another title a supported one.

For performance work, the manager provides profiles such as -Profile Performance and -Profile Benchmark; add -GuestProfile when guest-PC hotspot summaries are needed. The diagnostic profiles clear stale presence-based switches before launching.

## Direct Make

The direct Make path is useful for toolchain inspection or a controlled build:

    mingw32-make --no-print-directory compiler-info
    mingw32-make GAME_NAME=hst GAME_ELF=<your-decrypted-ELF> GAME_BASE=0 GAME_ENTRY=0 all

Direct Make callers must provide VULKAN_SDK (export it or pass it as a Make variable). The manager discovers and validates the SDK automatically. The all target intentionally runs in two Make phases: generated chunks are discovered when the second process reparses the Makefile. Do not collapse that into a single pipeline compile dependency.

## Generated output and freshness

The pipeline writes generated C and local executable/build artifacts under the ignored build output. Chunk count is dynamic and controlled by FUNCS_PER_CHUNK; there is no fixed HST chunk count. Change tools/codegen.py, analysis/import tooling, or runtime source, then regenerate. Never hand-edit a generated translation unit.

Content-addressed manifests, shader freshness checks, and dependency metadata protect common stale-build cases. After broad build-system changes, use a known-complete rebuild.

The guest framebuffer is 480x272. The current SDL path starts a resizable 960x544 host window;
that is 2x-style presentation, not native PSP window sizing. Internal render scale, host window
size, and final filtering are separate. A selectable native 480x272/1x host mode is not implemented
yet; see [Current Status](Current-Status).

## Troubleshooting

- SDK or header errors: run the doctor and check VULKAN_SDK; see [Getting Started](Getting-Started).
- A runtime DLL is missing: follow the runtime-DLL section of [SETUP.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md).
- A route stops at an unknown NID: treat it as an HLE gap; read [Runtime and HLE](Runtime-and-HLE) and [Debugging](Debugging).
- A visual or audio symptom is ambiguous: compare the software and Vulkan paths, then use the bounded diagnostic workflow rather than a symptom-specific hack.

The [verification guide](Verification-and-Testing) explains what each command can and cannot establish.
