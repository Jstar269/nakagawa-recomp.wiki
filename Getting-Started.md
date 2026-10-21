# Getting Started

> Pointers only. Each step links to the maintained document that holds the details, and the repository's docs are authoritative.

> [!IMPORTANT]
> Windows 11 x64 is the only supported player platform today. Linux, macOS and Android are roadmap items ([PROJECT_MODEL.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PROJECT_MODEL.md)).

## 1. Know what it is

Read the [Home](Home) page and the [README](https://github.com/Jstar269/nakagawa-recomp/blob/main/README.md). Nakagawa Recomp is not an emulator, and it includes no game: you need a game you own.

## 2. Check your machine

You need Windows 11 x64 and a Vulkan-capable graphics card with current drivers. See "What you need" in [Playing your own games](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/YOUR_OWN_GAMES.md).

## 3. Install the toolchain

[SETUP.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md) lists the supported baseline and the install steps: PowerShell 7.4 or later, CPython 3.14.x, the MSYS2 UCRT64 packages (GCC, GNU Make, SDL3 and the Vulkan loader), and the Vulkan SDK. Windows PowerShell 5.1 is not supported.

## 4. Build the player

From a clone of the repository, run `mingw32-make player`, the command the [README](https://github.com/Jstar269/nakagawa-recomp/blob/main/README.md) uses. It produces `build/nakagawa_player.exe`. [SETUP.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md) covers the runtime DLLs and how to run the player.

## 5. Try the showcase without a game

`mingw32-make player showcase` builds two project-written PSP demos, and the player finds them on its own (see the [README](https://github.com/Jstar269/nakagawa-recomp/blob/main/README.md)). The showcase build needs the PSPDEV toolchain installed in WSL. [SHOWCASE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SHOWCASE.md) explains that requirement and what the demos do.

## 6. Play a game you own

[Playing your own games](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/YOUR_OWN_GAMES.md) is the authority. In short:

- Add a disc image of a game you own, in uncompressed standard `.iso` format. The player identifies the disc and shows a compatibility checklist.
- **Build package** recompiles the title on your machine. It needs the developer toolchain from step 3.
- Most retail discs also need an unencrypted executable, or your own local key file for the built-in decryption step.
- Everything the build makes stays in your user data folder. No game data is downloaded. The player may fetch its pinned build tools, but only after you consent ([README](https://github.com/Jstar269/nakagawa-recomp/blob/main/README.md)).

## 7. Optional: fonts

Authentic in-game typography uses font files dumped from your own PSP. The project does not supply them. See [Playing your own games](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/YOUR_OWN_GAMES.md) and the "System fonts" section of [SETUP.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md).

## 8. Go further

- [Compatibility](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/COMPATIBILITY.md): what is tested, per title and per subsystem.
- [Debugging](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/DEBUGGING.md): diagnostics and safe local troubleshooting.
- [Contributing](https://github.com/Jstar269/nakagawa-recomp/blob/main/CONTRIBUTING.md): focused changes, verification gates and sign-off. Automated and AI-assisted contributors also follow [AGENTS.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/AGENTS.md).

> [!CAUTION]
> Never put game files, disc images, keys, decrypted modules, saves or local paths in an issue, pull request or wiki page. Report security vulnerabilities privately, as [SECURITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/SECURITY.md) describes.
