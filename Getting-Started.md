# Getting Started

A player's path from nothing to a game running in Nakagawa. Each step links to the document that holds the details;
[Playing your own games](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/YOUR_OWN_GAMES.md) is the
authority.

> [!IMPORTANT]
> Nakagawa Recomp is early, experimental software, and most games are untested. The first preview, v0.0.1, is out:
> [download it](https://github.com/Jstar269/nakagawa-recomp/releases/tag/v0.0.1), or build the player yourself as below. Read [What to expect](#what-to-expect) before you
> start.

## What you need

- **A Windows 11 PC (64-bit)** with a graphics card that supports Vulkan, and its current driver. Windows is the
  only supported player platform today.
- **8 GB of RAM** (16 GB recommended) and **5 GB of free disk space** (10 GB on an SSD recommended). Building a game
  is the heavy part; [System requirements](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md#system-requirements)
  has the measured numbers.
- **Your own copy of the game**, as an uncompressed standard `.iso` disc image. Nakagawa never downloads games, and
  whether you may make an image depends on where you live and the terms you accepted.
- **Nothing else, for most retail games.** Most retail PSP discs carry an encrypted executable; the player decrypts
  it from your own disc on your PC. Only a file it can't decrypt needs a copy from you
  ([step 4](#4-supply-decrypted-files-if-the-game-needs-them)).
- **Optional: your PSP's system fonts.** In-game text uses the project's own open fonts. For the PSP's original
  typography, copy the font files from your own PSP and import them ([step 6](#6-optional-import-your-psps-fonts)).

## 1. Get the player

**Today: build it yourself.** This is the developer route.

1. Install the [prerequisites](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md#prerequisites):
   PowerShell 7.4 or later, MSYS2 UCRT64 with its compiler packages, Python, the Vulkan SDK and Git.
2. From a clone of the repository, run `mingw32-make player`. It builds `build\nakagawa_player.exe`.

If the build fails, [Windows host pitfalls](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md#windows-host-pitfalls)
covers the common causes.

**From the v0.0.1 release:** download the zip from the [release page](https://github.com/Jstar269/nakagawa-recomp/releases/tag/v0.0.1), check it, unzip it and run
`nakagawa_player.exe`. The first release is not code-signed, so Windows SmartScreen may warn; the
[release notes](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/RELEASE_NOTES_v0.0.1.md#checking-your-download)
explain how to check the download first.

## 2. First run: the setup wizard

Start the player. On first run a setup wizard walks you through six short steps: Welcome, Options, Game, Verify,
Fonts and Ready. It works with a keyboard, a mouse or a controller.

The Options step asks about online mode and developer mode. This version has no online features: Nakagawa works
offline, and the only connection it can make is the build-tool download in [step 5](#5-build-the-package), after
you agree to it.

## 3. Add your game

Drag your `.iso` onto the player window, or choose **START SETUP WIZARD**. Later games go in through the
**Add a disc image you own** tile in the library.

The player reads the disc's own `PARAM.SFO` to find the title and disc ID, then shows the game's page: a checklist of
what is ready and what is missing, and a short **What to expect** note with a tier such as *Playable* or
*Title screen* ([what the tiers mean](Compatibility#how-to-read-a-status)). A game nobody has tested yet carries an
**EXPERIMENTAL** badge, which only says that its compatibility is unknown.

## 4. Supply decrypted files, if the game needs them

When the player checks your disc, it decrypts the game's encrypted executable and modules on your PC, the way PPSSPP
does, and puts them in the game's folder. You only need this step when a file can't be decrypted: the game page then
names the file, the reason, and the folder where the player looks for your copy. On Windows it is normally:

```text
%LOCALAPPDATA%\Nakagawa\data\titles\<DISC_ID>\decrypted\
├── EBOOT.elf        (the game's main executable, decrypted from your own copy)
└── <module>.prx     (only modules the player or the build says are needed)
```

Nakagawa never reads a key file and never decrypts PSP firmware. The player picks the folder up the next time it checks
the game. [Supplying unencrypted files](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/YOUR_OWN_GAMES.md#supplying-unencrypted-files)
has the details and the messages you may see. Laws on decrypting and copying games differ by country; check yours.

## 5. Build the package

Press **BUILD PACKAGE**. The player recompiles the game's code into a native program on your PC and shows each
stage as it goes. A first build takes several minutes.

If the build tools are missing, a consent card lists each one with its version, source, size and licence. Nothing is
downloaded until you choose **DOWNLOAD**, and it comes only from `www.python.org` and `repo.msys2.org`
([network use](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md#network-use)). You can also
install the tools yourself. Everything the build makes stays in your user data folder.

## 6. Optional: import your PSP's fonts

Copy the `.pgf` font files from your own PSP into a folder, then run:

```text
python tools/nk_cli.py fonts import <folder>
```

`python tools/nk_cli.py fonts status` shows what each font slot uses. The project never includes or downloads these
files.

## 7. Play

Press **Play**. A few things work inside a running game:

- **Esc**, **F1** or the controller's **Guide** button pauses the game.
- **F3** shows or hides a small performance overlay.
- **Settings > Controller settings** remaps buttons and the analog stick, with an optional mapping for one game.
- The game page's **Open save folder** button opens where that game's saves are kept.

## What to expect

- **Hot Shots Tennis** is the most complete game, and even it is not finished: it is not yet at full speed and sound
  effects can drop out ([#1296](https://github.com/Jstar269/nakagawa-recomp/issues/1296)).
- **Other games are untested.** Expect a build or a run to stop at a named point. That is the project working as
  designed: it tells you what is missing instead of pretending, and the message names the missing piece, often with
  its tracking issue.
- See [Compatibility](Compatibility) for the per-game picture.

## No game at hand? Try the showcase

`mingw32-make player showcase` builds two small PSP programs the project wrote itself (a 3D scene and a Breakout
game), and the player lists them on its own. On Windows this needs WSL 2 and PSPDEV;
[the steps](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md#showcase-demos-on-windows-wsl-2-and-pspdev)
and [SHOWCASE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SHOWCASE.md) explain them.

## When something goes wrong

- Read the message: it names what is missing or unsupported.
- Logs live on your PC: build logs in `%LOCALAPPDATA%\Nakagawa\data\logs`, and the last game session's output in
  `%LOCALAPPDATA%\Nakagawa\logs\game-<DISC_ID>-last.txt`. **Copy details** on an error card names the file.
- Search the [open issues](https://github.com/Jstar269/nakagawa-recomp/issues), then use the
  [bug report form](https://github.com/Jstar269/nakagawa-recomp/issues/new?template=bug_report.yml).
  [Getting help](https://github.com/Jstar269/nakagawa-recomp/blob/main/SUPPORT.md) lists every route.

> [!CAUTION]
> Never put game files, disc images, keys, decrypted modules, saves or personal paths in an issue, pull request or
> wiki page. Check logs before you attach them. Report security problems privately, as
> [SECURITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/SECURITY.md) describes.
