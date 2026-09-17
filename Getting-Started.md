# Getting Started

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

> [!IMPORTANT]
> The documented development baseline is **Windows 11 x64**. Linux and macOS are future native targets, not supported end-to-end workflows today ([`docs/PLATFORM_PORTABILITY.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PLATFORM_PORTABILITY.md)).

Nakagawa Recomp is a developer-facing PSP static-recompilation project. Its deepest validation target is *Hot Shots Tennis: Get a Grip*, USA (`UCUS-98701`); the public repository is not an arbitrary-game launcher.

## Supported baseline

| Component | Current requirement |
| --- | --- |
| **Host OS** | Windows 11 x64 |
| **Shell** | PowerShell 7.6+ (`pwsh`); Windows PowerShell 5.1 is not supported |
| **Python** | CPython 3.14.x on `PATH` |
| **Compiler/build** | MSYS2 UCRT64 GCC/G++ and GNU Make |
| **Runtime libraries** | SDL3 (`mingw-w64-ucrt-x86_64-sdl3`) |
| **Graphics** | Current Vulkan SDK, loader, and Vulkan-capable GPU |

Install the MSYS2 UCRT64 packages:

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-make \
    mingw-w64-ucrt-x86_64-sdl3 mingw-w64-ucrt-x86_64-vulkan-headers mingw-w64-ucrt-x86_64-vulkan-loader
```

Run the repository doctor before building:

```powershell
.\nk.ps1 Doctor -Scope build
```

(`tools/nk_doctor.py` is canonical; `tools/hst_doctor.py` is a deprecated forwarding wrapper). The [setup guide](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md) is authoritative for detailed toolchain and runtime-DLL (`SDL3.dll`, `vulkan-1.dll`) setup.

## Quick path

```mermaid
flowchart LR
    A["1 · Clone public source"] --> B["2 · Install toolchain"]
    B --> C["3 · Run nk.ps1 Doctor"]
    C --> D["4 · Supply local inputs"]
    D --> E["5 · nk_manager BuildFull"]
    E --> F["6 · Run / Verify"]
```

| Step | Action | Notes |
| --- | --- | --- |
| **1–3 · Prepare** | Clone the repository, install toolchain, and run `.\nk.ps1 Doctor`. | Verifies compiler, Python, SDL3, and Vulkan discovery. |
| **4 · Supply inputs** | Populate `place_game_here/` with your own lawful local files. | Private inputs stay in Git-ignored storage. |
| **5 · Build** | Run `.\nk_manager.ps1 -Action BuildFull -TitleManifest assets/titles/hst-ucus98701.json -GameName hst`. | Refreshes analysis and generated C before native compilation. |
| **6 · Run** | Launch with `.\nk_manager.ps1 -Action Run -TitleManifest assets/titles/hst-ucus98701.json -GameName hst`. | Or compile the standalone player via `mingw32-make player`. |

## Required local game files

The repository intentionally excludes all game content. Private inputs reside in the Git-ignored `place_game_here/` directory:

```text
place_game_here/
├── EBOOT.elf                    # decrypted flat build input
├── ISO/<game>.iso
└── EXTRACTED/
    ├── decrypted/
    │   ├── libfont.prx
    │   ├── scePsmf_library.prx
    │   └── scePsmfP_library.prx
    └── PSP_GAME/
        ├── SYSDIR/EBOOT.BIN     # PSP header/BSS metadata
        └── USRDIR/xbdata_extracted/
```

- Extract the asset tree using the repository-owned extractor:
  ```powershell
  python tools/extract_xb.py place_game_here/EXTRACTED/PSP_GAME/USRDIR/xbdata --output place_game_here/EXTRACTED/PSP_GAME/USRDIR/xbdata_extracted -v
  ```
  `libxb` is no longer used; extraction is entirely handled by `tools/extract_xb.py`.
- Decrypted PRX modules (`libfont.prx`, `scePsmf_library.prx`, `scePsmfP_library.prx`) can be dumped from your own legally obtained copy via PPSSPP Developer Tools (**Settings > Tools > Developer Tools > Dump PRX**).

> [!CAUTION]
> Do not put ISOs, PBP files, firmware modules, keys, proprietary assets, generated retail C, saves, or private paths into issues, pull requests, or Wiki pages. If publication status is uncertain, keep the material private.

Continue with [Build and Run](Build-and-Run), [Native Player](Native-Player), and [Current Status](Current-Status).
