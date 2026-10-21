# FAQ

> Short answers. The linked maintained documents are authoritative.

## Is it an emulator?

No. It is a static recompiler: the game's program code is translated ahead of time into C and compiled into a native Windows program, which runs on a native runtime that supplies the PSP's system services, audio and renderer.

## Does it include games, keys, firmware or fonts?

No. The repository and the player ship no games, firmware, keys or Sony fonts, and nothing downloads game data. You supply your own files; [Playing your own games](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/YOUR_OWN_GAMES.md) says what the player needs.

## Which games work?

Compatibility is tracked per title in [COMPATIBILITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/COMPATIBILITY.md). The project makes no claim that a retail title plays out of the box from an ISO alone. *Hot Shots Tennis: Get a Grip* is the flagship target, and the [README](https://github.com/Jstar269/nakagawa-recomp/blob/main/README.md) also names a second title, PAC-MAN Championship Edition, which reaches its menu and plays a stage. Use the table in COMPATIBILITY.md for the current state of each title.

## Can I add my ISO and just play it?

Not yet, end to end. Adding an ISO identifies the disc and shows what will and will not work. Building the package needs the developer toolchain, and most retail discs also need an unencrypted executable or your own local key file. One-click play from an ISO is in the works ([#308](https://github.com/Jstar269/nakagawa-recomp/issues/308)).

## What platforms are supported?

Windows 11 x64 is the only supported player platform today ([Playing your own games](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/YOUR_OWN_GAMES.md)). Linux, macOS and Android are roadmap items, tracked in open issues [#306](https://github.com/Jstar269/nakagawa-recomp/issues/306), [#329](https://github.com/Jstar269/nakagawa-recomp/issues/329) and [#360](https://github.com/Jstar269/nakagawa-recomp/issues/360), and described in [PROJECT_MODEL.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PROJECT_MODEL.md). [SETUP.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md) also documents a bounded headless Linux showcase route for the runtime. That route is not the player.

## What does "fails closed" mean?

When something is unsupported, missing or not yet implemented, the software stops at a named boundary and says so, instead of pretending it worked. A build or run can therefore stop early on purpose.

## Is it affiliated with Sony?

No. It is not affiliated with or endorsed by Sony Interactive Entertainment, Clap Hanz, or the upstream authors ([README](https://github.com/Jstar269/nakagawa-recomp/blob/main/README.md)).

## What license is it under?

GPL-3.0-or-later ([LICENSE](https://github.com/Jstar269/nakagawa-recomp/blob/main/LICENSE)). Some files keep GPL-2.0-or-later or their upstream terms, and [NOTICE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/NOTICE.md) records the lineage.

## Where is the live work?

In the [open issues](https://github.com/Jstar269/nakagawa-recomp/issues). Closed issues record what was established, with its limits. [ISSUES.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/ISSUES.md) is the status summary, and it deliberately carries no counts.

## How do I report a bug?

Open an issue on the [issue tracker](https://github.com/Jstar269/nakagawa-recomp/issues). Do not attach game files, disc images, keys, decrypted modules, saves or local paths. Report security vulnerabilities privately, using the **Report a vulnerability** button on the [Security tab](https://github.com/Jstar269/nakagawa-recomp/security), and do not open a public issue for them ([SECURITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/SECURITY.md)).
