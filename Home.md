# Nakagawa Recomp

<p align="center">
  <img src="https://raw.githubusercontent.com/Jstar269/nakagawa-recomp/main/docs/images/brand/nakagawa-mark-light.svg" width="96" height="96" alt="Nakagawa mark">
</p>

> This wiki is a set of pointers. The maintained documents in the repository are authoritative; if this page and a maintained document disagree, the document wins. Refreshed 2026-10-21.

**Your PSP games, recompiled into native Windows programs.**

Nakagawa Recomp is a static recompiler and native runtime for PSP games. The game's MIPS code is translated ahead of time into C and compiled into a real Windows program, and a native runtime supplies the PSP's system services, audio and an SDL3 + Vulkan renderer. When something is not supported yet, it stops at a named boundary with a plain message and never fakes success. The project ships no games, firmware, keys or Sony fonts, and nothing downloads game data: you bring your own.

Part of the Nakagawa family, with [hst-decomp](https://github.com/Jstar269/hst-decomp), the matching decompilation of *Hot Shots Tennis: Get a Grip*.

## Start here

- [Getting Started](Getting-Started): the newcomer path, step by step, with links to the maintained setup and game guides.
- [FAQ](FAQ): short answers on emulation, bundled content, supported games and platforms, and bug reports.
- [Graphics and Display](Graphics-and-Display) and [Audio and Media](Audio-and-Media): pointers into the maintained docs for those subsystems.

## Maintained docs

- [README](https://github.com/Jstar269/nakagawa-recomp/blob/main/README.md): what the project is, and the quick start.
- [Documentation index](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/README.md): every maintained guide, organized by task.
- [Setup](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md) and [Playing your own games](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/YOUR_OWN_GAMES.md).
- [Showcase demos](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SHOWCASE.md): two project-written demos that run without any game.
- [Compatibility](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/COMPATIBILITY.md) and [Project model and roadmap](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PROJECT_MODEL.md).
- [Architecture](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/ARCHITECTURE.md): how the pipeline and runtime fit together.
- [Status summary](https://github.com/Jstar269/nakagawa-recomp/blob/main/ISSUES.md) and [open issues](https://github.com/Jstar269/nakagawa-recomp/issues): the live work.
- [Draft v0.0.1 release notes](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/RELEASE_NOTES_v0.0.1.md) (status: draft).
- [Contributing](https://github.com/Jstar269/nakagawa-recomp/blob/main/CONTRIBUTING.md) and [Security](https://github.com/Jstar269/nakagawa-recomp/blob/main/SECURITY.md).
