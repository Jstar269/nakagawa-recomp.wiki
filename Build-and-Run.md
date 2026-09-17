# Build and Run

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

Use the canonical PowerShell manager `nk_manager.ps1` from the repository root. It supplies the title profile, discovers the Vulkan SDK, and resolves documented local inputs.

## Manager entry points

- **`nk_manager.ps1`:** The canonical orchestration layer for build, test, runtime profiles, visual oracle, and verification ([`docs/TITLE_MANAGER_DECOUPLING.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/TITLE_MANAGER_DECOUPLING.md)). When `-TitleManifest` is omitted, it selects the public synthetic manifest (`assets/titles/synthetic.json`).
- **`nk.ps1`:** Simple developer front end CLI for preflight diagnostics, builds, and launches (`.\nk.ps1 Doctor`, `.\nk.ps1 Build`, `.\nk.ps1 Play`).
- **`hst_manager.ps1` and `hst.ps1`:** Deprecated forwarding wrappers preserved for backward compatibility; both issue a deprecation warning and delegate to `nk_manager.ps1` / `nk.ps1` with the HST manifest.

## Manager actions

| Intent | Command | Notes |
| --- | --- | --- |
| Complete build | `.\nk_manager.ps1 -Action BuildFull -TitleManifest assets/titles/hst-ucus98701.json -GameName hst` | Regenerates analysis/codegen output, then compiles. |
| Fast rebuild | `.\nk_manager.ps1 -Action BuildFast -TitleManifest assets/titles/hst-ucus98701.json -GameName hst` | For runtime-only incremental changes. |
| Focused tests | `.\nk_manager.ps1 -Action Test` | Runs the manager's configured selftest route. |
| GUI run | `.\nk_manager.ps1 -Action Run -TitleManifest assets/titles/hst-ucus98701.json -GameName hst` | Launches the runtime GUI route. |
| Software renderer | `.\nk_manager.ps1 -Action Run -TitleManifest assets/titles/hst-ucus98701.json -GameName hst -SoftwareRender` | Uses the software GE comparison path. |
| Bounded run | `.\nk_manager.ps1 -Action Run -TitleManifest assets/titles/hst-ucus98701.json -GameName hst -NoGui -Duration 30` | Time-bounded headless run for telemetry. |
| Preflight doctor | `.\nk.ps1 Doctor -TitleManifest assets/titles/hst-ucus98701.json -GameName hst` | Validates host environment, toolchain, and inputs. |

Runtime profiles: `-Profile Performance` redirects stdout/stderr to null; `-Profile Benchmark` enables 1 Hz telemetry and `logs/perf.csv`; `-GuestProfile` enables the call/block profiler.

## Direct Make build

Direct Make invocations require `VULKAN_SDK` exported in the environment or passed as a variable:

```powershell
mingw32-make --no-print-directory compiler-info
mingw32-make GAME_NAME=hst GAME_ELF=place_game_here/EBOOT.elf GAME_BASE=0 GAME_ENTRY=0 \
    TITLE_MANIFEST=assets/titles/hst-ucus98701.json all
```

The `all` target invokes Make in two phases:
1. `pipeline`: generates image, imports, and C chunks.
2. `compile`: reparses the Makefile after generated chunk files exist.

Do not combine these into a single dependency line (`all: pipeline compile`), as chunk discovery occurs during the second parse.

## Important Make targets

The repository provides targeted Make rules for standalone components and verification:

| Target | Command | Purpose |
| --- | --- | --- |
| **Native Player** | `mingw32-make player` | Compiles the standalone SDL3 desktop player (`build/nakagawa_player.exe`). |
| **Synthetic Smoke** | `mingw32-make production-smoke` | Builds and runs the game-input-free synthetic PSP PRX pipeline. |
| **AOT Gap Seam** | `mingw32-make production-smoke-gap` | Proves fail-closed dispatch when a synthetic function is omitted from AOT. |
| **Cosimulation** | `mingw32-make cosim-selftest` | Compares AOT and interpreter traces, writes, and state. |
| **Platform Ladder** | `mingw32-make platform-ladder` | Exercises synthetic workload ladder (reloc, scheduler, FPU, VFS). |
| **HLE / Thread** | `mingw32-make hle-thread-selftest` | Verifies production HLE handlers against synthetic scheduler. |
| **Public Safe Verify**| `mingw32-make public-safe-verify` | Audits public-safe object boundaries. |

### Build cleanup targets

- `mingw32-make clean`: removes build outputs for the current target (`build/$(GAME_NAME)`).
- `mingw32-make clean-fixtures`: removes temporary smoke, cosimulation, and oracle artifacts (`build/production-smoke`, `build/cosim`).
- `mingw32-make tidy` (or `distclean`): removes intermediate object files (`.o`, `.d`) while preserving linked binaries.
- `mingw32-make clean-all`: comprehensively cleans all subdirectories under `build/` and ephemeral logs under `logs/`.

Protected input paths (`place_game_here/`, `memstick/`, `keys/`, `assets/`, `docs/`, `src/`, `tools/`) are never touched by cleanup targets.

## Troubleshooting map

| Symptom | First stop |
| --- | --- |
| Toolchain or SDK issue | Run `.\nk.ps1 Doctor -Scope build` and check [`docs/SETUP.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md). |
| Missing `SDL3.dll` or `vulkan-1.dll` | Follow runtime DLL instructions in [`docs/SETUP.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md). |
| `PUBLIC_SAFE=1` active | Capability-excluded backends are stubbed; UMD/ISO lookups return -1 and retail routes fail closed. |
| Watchdog exits (`SR_WATCHDOG_EXIT`) | The watchdog detects NO-NEW-FLIP, not a hang. Inspect `WATCHDOG_DISPLAY` counters and thread wait states. |
| Missing chunks on clean build | Ensure you use the unmodified two-phase `all` target. |
