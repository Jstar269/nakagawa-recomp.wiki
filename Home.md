# Nakagawa Recomp

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jstar269/nakagawa-recomp/main/docs/images/brand/nakagawa-mark-dark.svg">
    <img src="https://raw.githubusercontent.com/Jstar269/nakagawa-recomp/main/docs/images/brand/nakagawa-mark-light.svg" width="96" height="96" alt="Nakagawa mark">
  </picture>
</p>

**Your PSP games, recompiled into native Windows programs.**

Welcome. This wiki is the front door to Nakagawa Recomp: what it is, where it stands, and where to go next. The
documents in the repository hold the details. If this wiki and a document disagree, the document wins. Last
refreshed 2026-10-31.

## What it is

Nakagawa Recomp turns a PSP game's program code into a real Windows program, much like a PC port. It is not an
emulator. An emulator pretends to be a PSP while the game runs; here the game's own code is translated once, ahead
of time, into C and compiled into a program your PC runs directly. A built-in runtime stands in for the PSP's system
software, sound and graphics (SDL3 and Vulkan).

The same approach is behind [Zelda 64: Recompiled](https://github.com/Zelda64Recomp/Zelda64Recomp) and
[Unleashed Recompiled](https://github.com/hedge-dev/UnleashedRecomp). Nakagawa brings it to the PlayStation Portable.

**You bring your own game.** Use a disc image of a game you own: an uncompressed `.iso`, a compressed `.cso`, `.zso`
or `.chd`, or a PSN release of a UMD game (`EBOOT.PBP`). Nakagawa reads it on your PC, decrypting its code there
with built-in game key tables the way PPSSPP does, and never downloads games. The project ships no games, firmware
or system fonts and never touches PSP firmware.

## Where it stands today

- **The first preview, v0.0.1, is out** for Windows 11: [download it from the release page](https://github.com/Jstar269/nakagawa-recomp/releases/tag/v0.0.1). It is early,
  so read its [release notes](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/RELEASE_NOTES_v0.0.1.md) first; [Getting Started](Getting-Started) walks you through it.
- **One game is far along.** *Hot Shots Tennis: Get a Grip* is the game the project is built around. On the
  maintainer's own copy it plays full matches and Story Mode, and the player rates it *Playable* at the game's
  native 30 frames per second on reference hardware. Sound effects can drop out while loading
  ([#1296](https://github.com/Jstar269/nakagawa-recomp/issues/1296)) and movies show black
  ([#1049](https://github.com/Jstar269/nakagawa-recomp/issues/1049)). It needs your own disc image; the title
  manifest ships with the project.
- **A second game plays a stage.** PAC-MAN Championship Edition reaches its menu, plays a stage, and saves, closes
  and resumes cleanly through general fixes with no game-specific code
  ([#1126](https://github.com/Jstar269/nakagawa-recomp/issues/1126)).
- **Every other game is unknown.** It imports as Experimental or Untested, and the player names what is missing.
- **Windows 11 x64 only**, for now. Linux, macOS and Android are in progress or planned.
- **It tells you what it can't do.** When something isn't supported, the player stops and names the missing piece
  in a plain message. It never pretends something worked.

The details are on the [Compatibility](Compatibility) and [Roadmap](Roadmap) pages.

## Quick links

| I want to | Go to |
| --- | --- |
| Get the short tour | [The project website](https://jstar269.github.io/nakagawa-recomp/) |
| Try it with a game I own | [Getting Started](Getting-Started) |
| Know whether a game works | [Compatibility](Compatibility) |
| Get a short answer | [FAQ](FAQ) |
| See what is next, and what just landed | [Roadmap](Roadmap) |
| Look up a word like AOT, HLE or NID | [Glossary](Glossary) |
| Help out, with or without AI tools | [Contributing](Contributing) |
| Read the full documentation | [Documentation index](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/README.md) |
| Ask a question, share a screenshot or say how a game runs | [Discussions](https://github.com/Jstar269/nakagawa-recomp/discussions) |
| Report a bug | [Getting help](https://github.com/Jstar269/nakagawa-recomp/blob/main/SUPPORT.md) |
| Report a security problem | [SECURITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/SECURITY.md), privately, never in a public issue |

## The Nakagawa family

Nakagawa Recomp is part of the Nakagawa family, with [hst-decomp](https://github.com/Jstar269/hst-decomp), the
matching decompilation of *Hot Shots Tennis: Get a Grip*. They are separate projects: hst-decomp rebuilds the game's
source code, while Nakagawa Recomp is a general recompiler and runtime. hst-decomp's sources are never copied into
Nakagawa Recomp.

## Legal

Nakagawa Recomp is an independent fan project. It is not affiliated with or endorsed by Sony Interactive
Entertainment, Clap Hanz, or any game publisher. PlayStation and PSP are trademarks of Sony Interactive Entertainment
Inc., and game titles are trademarks of their owners. The code is licensed GPL-3.0-or-later; the
[README](https://github.com/Jstar269/nakagawa-recomp/blob/main/README.md#license-and-lineage) has the licence and
lineage.
