# Compatibility

> A summary for players. [docs/COMPATIBILITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/COMPATIBILITY.md)
> is the authority: it holds the evidence for each row, every named boundary, and its tracking issue. If the two
> disagree, the document wins.

## How to read a status

The player shows each game's **tier** on its page, with a sentence on what to expect. The documentation uses a
**status word**, which describes the project's own test route. They line up like this:

| Status word (docs) | Tier (player) | Meaning |
| --- | --- | --- |
| Works | Perfect | Verified by the maintainer on a documented route. |
| Partially works | In-game | Some named parts are verified; the rest is named as missing or refused. |
| Boots to a named boundary | Title screen | Starts, then stops at a named point that isn't supported yet. |
| Not started | Won't boot | Not implemented yet. |
| Experimental | no tier | A retail game someone has seen boot or run, not checked by the maintainer. |
| Untested | no tier | No record at all. |

A game whose own run was recorded in the player carries that run's tier instead, which is why the player can show a
higher tier than the status word. Hot Shots Tennis is one: its row below shows its tier. The **EXPERIMENTAL** badge
on an imported disc only says that compatibility is unknown. The [status words](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/COMPATIBILITY.md#status-words)
section has the exact rules.

## Games

| Game | Status | In plain words |
| --- | --- | --- |
| *Hot Shots Tennis: Get a Grip* | Playable | The game the project is built around. On the maintainer's own copy it plays full matches and Story Mode, though not yet at full speed: sound drops out ([#1296](https://github.com/Jstar269/nakagawa-recomp/issues/1296)) and movies show black ([#1049](https://github.com/Jstar269/nakagawa-recomp/issues/1049)). It needs your own disc image and a title manifest that the project does not publish, so most people can't run it yet. |
| PAC-MAN Championship Edition | Partially works | Reaches its menu and plays a stage on the maintainer's copy, through general fixes with no game-specific code. Not the whole game; the next goal is a full save, close and resume ([#1126](https://github.com/Jstar269/nakagawa-recomp/issues/1126)). |
| The two showcase demos | Partially works | Small PSP programs the project wrote (a 3D scene and Breakout). They build and run without any game files. |
| Any other PSP game | Experimental or Untested | Imports with the **EXPERIMENTAL** badge. **BUILD PACKAGE** can build it, and the build report names what is still missing. Play stays off until a valid package exists. |

The documentation also lists a few source-owned test fixtures that the automated checks run; they are not games.
No retail game is claimed to play from an ISO alone, start to finish.

## Features

What the runtime can do today, in short. Each area links to where its work is tracked.

| Area | Status | In short | Tracking |
| --- | --- | --- | --- |
| Graphics | Partially works | SDL3 and Vulkan draw menus and in-game 3D, with a software renderer as a fallback. Moving vertex transform and lighting onto the GPU waits for measurements, and some CPU reads of GPU-drawn memory are still wrong. | [#318](https://github.com/Jstar269/nakagawa-recomp/issues/318), [#343](https://github.com/Jstar269/nakagawa-recomp/issues/343), [#1049](https://github.com/Jstar269/nakagawa-recomp/issues/1049) |
| Sound | Works | Plays through your default audio device; with no device the game runs silently. Unsupported ATRAC3 and ATRAC3+ streams are refused by name, and some sound effects still fail to decode. | [#322](https://github.com/Jstar269/nakagawa-recomp/issues/322), [#1096](https://github.com/Jstar269/nakagawa-recomp/issues/1096), [#1291](https://github.com/Jstar269/nakagawa-recomp/issues/1291) |
| Video cutscenes | Partially works | PSMF movies (H.264) play in tested games. Audio and video timing is still being proven, and running the game's own movie-player module is planned. | [#279](https://github.com/Jstar269/nakagawa-recomp/issues/279), [#283](https://github.com/Jstar269/nakagawa-recomp/issues/283), [#286](https://github.com/Jstar269/nakagawa-recomp/issues/286) |
| Controllers | Partially works | Gamepads work in the launcher and in games. Remap buttons and the stick, calibrate, and keep a custom mapping per game. Esc, F1 or Guide pauses a game; the pause menu's screens are in the works. | [#1159](https://github.com/Jstar269/nakagawa-recomp/issues/1159) |
| Saves | Partially works | Games save and load through the PSP's save utility, into a folder on your PC. Making saves robust (atomic writes, no silent truncation) is in the works. | [#1387](https://github.com/Jstar269/nakagawa-recomp/issues/1387) |
| Text and fonts | Partially works | The project's own open fonts, or the fonts from your own PSP if you import them. A game's own font library starting up is still being validated. | [#299](https://github.com/Jstar269/nakagawa-recomp/issues/299) |
| Networking | Not started | Online and ad hoc play are not implemented. Every network function refuses by name; there are no fake connections. | [#1139](https://github.com/Jstar269/nakagawa-recomp/issues/1139) |
| CPU | Works | The game's MIPS code is translated ahead of time; code that wasn't translated runs in a fail-closed interpreter. Interrupt delivery is in the works. | [#325](https://github.com/Jstar269/nakagawa-recomp/issues/325) |
| Vector unit (VFPU) | Partially works | Arithmetic, transforms and trigonometry, with results measured on a real PSP. Coverage for more games is in the works. | [#326](https://github.com/Jstar269/nakagawa-recomp/issues/326) |
| Threads | Works | Threads, semaphores, mutexes, event flags, message boxes and vblank wake-ups. | |
| Discs and files | Partially works | Reads the ISO itself and serves game data straight from archives on the disc. | |
| Encrypted games | Partially works | Disc images: the player decrypts the game's encrypted program files from your own disc on your PC, with the public game key tables PPSSPP ships ([#295](https://github.com/Jstar269/nakagawa-recomp/issues/295)). A file it can't decrypt stops with a named reason, and a plain copy you supply is used instead. PlayStation Store downloads (`EBOOT.PBP`) and PGD-protected data are not decrypted yet. Firmware is never decrypted. | [#308](https://github.com/Jstar269/nakagawa-recomp/issues/308) |
| Building and launching | Partially works | **BUILD PACKAGE**, then **Play**, all inside the player. One-click play from an ISO with no developer tools is in the works. | [#308](https://github.com/Jstar269/nakagawa-recomp/issues/308) |
| Platforms | Partially works | Windows 11 x64. Linux is in progress; macOS and Android are planned. | [#306](https://github.com/Jstar269/nakagawa-recomp/issues/306), [#329](https://github.com/Jstar269/nakagawa-recomp/issues/329), [#360](https://github.com/Jstar269/nakagawa-recomp/issues/360) |

For known problems in the first release, see the **Known issues** in the
[draft v0.0.1 release notes](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/RELEASE_NOTES_v0.0.1.md#known-issues).
