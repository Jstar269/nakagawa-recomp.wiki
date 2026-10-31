# FAQ

Short answers. The linked documents in the repository are the authority.

## The basics

### Is it an emulator?

No. It is a static recompiler. The game's program code is translated once, ahead of time, into C and compiled into a
native Windows program. A built-in runtime then stands in for the PSP's system software, sound and graphics. See the
[Glossary](Glossary) for the terms.

### How is it different from PPSSPP?

[PPSSPP](https://www.ppsspp.org/) is a mature emulator that runs a large part of the PSP library. Nakagawa takes a
different route: it recompiles each game into a native program, much like a PC port. That route is newer, and today
far fewer games work in Nakagawa. Some of Nakagawa's code is adapted from PPSSPP, with credit in
[NOTICE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/NOTICE.md).

### Can I download it?

Yes. The first preview, v0.0.1, is on the [release page](https://github.com/Jstar269/nakagawa-recomp/releases/tag/v0.0.1): a zip for Windows 11 (64-bit) with its SHA-256
checksum. It is early, so read the [release notes](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/RELEASE_NOTES_v0.0.1.md) for what works and what doesn't yet.
[Getting Started](Getting-Started) walks you through the first run.

### Which games work?

One game is far along, one plays a stage with full save/load, and the rest are untested. The [Compatibility](Compatibility) page has
the summary and [docs/COMPATIBILITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/COMPATIBILITY.md) the detail.

### Can I just add my ISO and play?

Not end to end yet. Adding an image (`.iso`, `.cso`, `.zso`, `.chd`, or PSN UMD `EBOOT.PBP`) identifies the game, decrypts
its code on your PC if it is encrypted, and shows what is ready and what is missing. You then press **BUILD PACKAGE** to
recompile it on your PC, and press **Play**. The v0.0.1 release zip bundles the build tools, so a first build needs no
download. Even then, an untested game may stop at a named point. One-click play from an ISO with no developer tools is
in the works ([#308](https://github.com/Jstar269/nakagawa-recomp/issues/308)).

## Your games and files

### Does it include games, firmware or fonts?

No. The repository and the player ship no games, firmware or Sony fonts, and nothing downloads game data. You supply
your own copy of a game, and optionally fonts from your own PSP. To read encrypted discs, the player carries the
public game key tables that PPSSPP also ships.

### Does Nakagawa decrypt games?

Your own disc images, yes, on your PC. Most retail PSP discs carry an encrypted executable. When the player checks a
disc you added, it decrypts those files locally the way PPSSPP does, with the same public game key tables. PSN releases
of UMD games (`EBOOT.PBP` containing an NPUMDIMG disc image) are converted and decrypted locally the same way. Nothing
is downloaded or uploaded, and PSP firmware is never decrypted. Other PSN (NPDRM) packages and PGD-protected data aren't
decrypted yet. A file it can't decrypt stops with a message that names it, and you can put a decrypted copy from your
own game in the per-game folder the player shows ([how](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/YOUR_OWN_GAMES.md#supplying-unencrypted-files)).
This is not legal advice: laws on decrypting and copying games differ by country, so check the rules where you live.

### Why does it need a compiler?

Because the game's code is recompiled on your own PC. Nothing built from a game is ever distributed by the project,
so the translation has to happen where the game is. The first build of a game takes several minutes. The
v0.0.1 zip bundles the build tools, so a first build needs no download
([#1285](https://github.com/Jstar269/nakagawa-recomp/issues/1285)).

### Where are my saves?

On your PC, one folder per game. On Windows that is normally `%LOCALAPPDATA%\Nakagawa\saves\<DISC_ID>`. The game's
page in the player has an **Open save folder** button, and Settings shows the saves folder. A save is written to
temporary files first and then put in place, which protects the existing save if writing fails. Saves are ordinary files: back them up like any others.

**Remove from library** keeps a game's saves unless you tick the box to delete them too. Removing the downloaded
build tools never touches your games, saves or built packages.

### Where does everything else go?

In your user data folder, on Windows normally `%LOCALAPPDATA%\Nakagawa\data`: the library, the disc files the
player copies, built packages, the folder for your decrypted files, imported fonts, and any build tools you let it
download. Logs are in `%LOCALAPPDATA%\Nakagawa\logs`. For Hot Shots Tennis, the copied disc, the built game and its
build cache take about 2.3 GB together
([system requirements](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md#system-requirements)).
Don't share these files: everything built from your game stays yours.

## Privacy and the network

### Does it go online?

Not unless you agree. Nakagawa works offline by default, and a game never reaches the network.

You can check for player updates anytime in **Settings > Updates**: selecting **CHECK FOR UPDATES** asks GitHub's
public Releases API anonymously for newer releases, and an optional **Check at start** switch checks once on start
(off by default). Downloaded release archives verify a cryptographic signature and SHA-256 before unpacking.

The setup wizard also asks about an optional **Online mode** (off by default) that connects only to
`nakagawa.jaycast.net` for news and user-initiated problem reports.

When a build needs tools you don't have, a consent card lists each one, and nothing is downloaded until you choose
**DOWNLOAD** (connecting only to `www.python.org` and `repo.msys2.org`).

Games themselves never reach the network. See
[Network use](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md#network-use).

### Does it collect data?

No. There is no telemetry, no analytics and no crash upload. Nothing built from your game, and none of your files or
saves, is uploaded or shared. If you report a bug, you choose what to attach.

### Do games' online features work?

No. Online and ad hoc (local wireless) play are not implemented; every network function refuses by name, with no
fake connections ([#1139](https://github.com/Jstar269/nakagawa-recomp/issues/1139)).

## Running it

### Which platforms are supported?

Windows 11 x64, with a Vulkan graphics card. Linux works as a development platform and player support is in progress
([#306](https://github.com/Jstar269/nakagawa-recomp/issues/306)); macOS
([#329](https://github.com/Jstar269/nakagawa-recomp/issues/329)) and Android
([#360](https://github.com/Jstar269/nakagawa-recomp/issues/360)) are planned.

### What PC do I need?

8 GB of RAM (16 GB recommended), 5 GB of free disk space (10 GB on an SSD recommended) and a GPU with a current
Vulkan driver. Building a game is the heavy part; playing needs far less.
[System requirements](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md#system-requirements) has
the measured numbers.

### Windows warns that it protected my PC. Is that expected?

For v0.0.1, yes: the first release is not code-signed, so SmartScreen may warn on first run. Check the download's
checksum and build attestation first, as
[Checking your download](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/RELEASE_NOTES_v0.0.1.md#checking-your-download)
explains. Signing is tracked in [#1284](https://github.com/Jstar269/nakagawa-recomp/issues/1284).

### What does "stops at a named boundary" or "fails closed" mean?

When something is unsupported, missing or not implemented yet, the software stops at that point and says what it
is, instead of pretending it worked. A build or a run can therefore stop early on purpose, with a message that names
the missing piece.

### Is the player accessible?

The launcher works with a controller, a keyboard or a mouse alone. It never uses colour alone to carry meaning, and
nothing needs motion to be understood. [ACCESSIBILITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/ACCESSIBILITY.md) says what works,
what doesn't, and how to report a barrier.

## The project

### Is it affiliated with Sony?

No. It is an independent fan project, not affiliated with or endorsed by Sony Interactive Entertainment, Clap Hanz,
any game publisher, or the upstream projects it builds on.

### What licence is it under?

GPL-3.0-or-later ([LICENSE](https://github.com/Jstar269/nakagawa-recomp/blob/main/LICENSE)). Some files keep
GPL-2.0-or-later or their upstream terms; [NOTICE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/NOTICE.md)
and [CREDITS.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/CREDITS.md) record the lineage.

### Is it made with AI?

Yes. The maintainer directs AI coding agents, mainly Claude Code and Codex. Their output is treated as untrusted
until a person understands and verifies it, it passes the same automatic checks as every other change, and every
commit made with AI help says so. [Contributing](Contributing#ai-assisted-development) has the rules.

### How do I report a bug?

Search the [open issues](https://github.com/Jstar269/nakagawa-recomp/issues) first, then use the
[bug report form](https://github.com/Jstar269/nakagawa-recomp/issues/new?template=bug_report.yml). Include the exact
message and, after checking it holds nothing private, the log: build logs are in `%LOCALAPPDATA%\Nakagawa\data\logs`
and the last game session's output is `%LOCALAPPDATA%\Nakagawa\logs\game-<DISC_ID>-last.txt`.

Never attach game files, disc images, keys, decrypted modules or saves. Report security vulnerabilities privately with
the **Report a vulnerability** button on the [Security tab](https://github.com/Jstar269/nakagawa-recomp/security), as
[SECURITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/SECURITY.md) describes.

### Where can I ask a question?

[Getting help](https://github.com/Jstar269/nakagawa-recomp/blob/main/SUPPORT.md) lists where each kind of question
goes. Ask in the
[Help category of Discussions](https://github.com/Jstar269/nakagawa-recomp/discussions/categories/help); there is no chat
server or support email.
