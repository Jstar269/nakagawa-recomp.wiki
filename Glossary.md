# Glossary

Plain-language meanings of the words you will meet in Nakagawa Recomp's player, issues and documentation. Where a
term has a document of its own, the entry links to it.

## Core ideas

- **Static recompilation (recomp)**: Translating a program's machine code into another form once, before it runs,
  instead of while it runs. Nakagawa translates a PSP game's code into C and compiles that into a native Windows
  program.

- **AOT (ahead-of-time)**: Done before the program runs. Nakagawa's code generator translates the game's code ahead of
  time; an emulator's interpreter or JIT translates it while the game runs.

- **Decompilation (decomp)**: Rebuilding a game's source code, function by function, until it compiles back to exactly
  the original bytes. That is what [hst-decomp](https://github.com/Jstar269/hst-decomp) does for Hot Shots Tennis.
  Nakagawa Recomp is a recompiler, not a decompilation, and the two projects share no source.

- **HLE (high-level emulation)**: Re-implementing a PSP system service, such as a kernel call, file access or audio
  output, directly in host code instead of running the original. Nakagawa uses HLE for the PSP's operating-system
  services and hardware boundaries, and keeps it as small as it can.

- **LLE (low-level emulation)**: Running the original code, the game's own modules and libraries included, on top of
  hardware behaviour measured on a real PSP, rather than replacing that code with host stand-ins. This is the
  project's long-term direction ([Roadmap](Roadmap#the-long-term-goal-faithful-low-level-emulation),
  [LLE_FIDELITY_ARCHITECTURE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/LLE_FIDELITY_ARCHITECTURE.md)).

- **Ace Mode**: The project's isolated, opt-in host enhancement mode
  ([ENHANCEMENT_CONTRACT.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/ENHANCEMENT_CONTRACT.md)).
  Layered strictly above the authentic baseline without mutating guest execution flow, for capabilities such as
  high-refresh display pacing ([#328](https://github.com/Jstar269/nakagawa-recomp/issues/328)) or asset replacement.
  Never called "Boost Mode".

- **Fail closed, named boundary**: When something is unsupported, missing or not implemented, the software stops at
  that point and names it, instead of pretending it worked. A message such as `ENCRYPTED_EXECUTABLE` is a named
  boundary.

- **Interpreter floor**: A safety net for game code that was not translated ahead of time: a fail-closed interpreter
  runs it, and stops with a named message on anything it can't handle.

- **Hardware oracle**: A real PSP used as the reference. Small test programs the project wrote run on the console, and
  the measured results decide how Nakagawa must behave
  ([HARDWARE_ORACLE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HARDWARE_ORACLE.md)).

## PSP terms

- **Allegrex**: The PSP's main processor, a MIPS-based CPU. Its machine code is what Nakagawa translates.

- **VFPU**: The vector floating-point unit beside the PSP's CPU, used for 3D maths. Nakagawa translates its
  instructions, with results checked against a real PSP.

- **GE (Graphics Engine)**: The PSP's graphics chip. Games send it lists of drawing commands; Nakagawa draws them with
  Vulkan, or with a software renderer.

- **PRX**: A PSP module, roughly the PSP's version of a Windows DLL. Games ship their own PRX modules beside the main
  executable, and the PSP's system libraries are PRX modules too. On retail discs they are often encrypted.

- **NID**: A 32-bit number that stands for a function a PSP module provides, used instead of the function's name (it
  is usually derived from a hash of the name). Games call system functions by NID. Nakagawa connects each NID it
  supports to an implementation and refuses any other one by name.

- **EBOOT.BIN, EBOOT.elf**: `EBOOT.BIN` is a game's main executable on the disc, usually encrypted on retail discs.
  `EBOOT.elf` is its decrypted copy, which the player makes from your own disc in the per-game folder (or which you
  place there when a file can't be decrypted).

- **PARAM.SFO**: A small file on every PSP disc with the game's title, disc ID and version. The player reads it to
  identify a disc.

- **Disc ID**: The nine-character product code of a PSP disc, such as `UCUS98701`. The player names a game's folders
  after it.

- **ISO**: A disc image: one file holding a copy of a whole disc. Nakagawa reads uncompressed standard `.iso` images
  of games you own, as well as compressed `.cso`, `.zso` or `.chd` images, and PSN UMD packages (`EBOOT.PBP`).

- **Memory Stick, `ms0:`**: The PSP's storage card, where games keep their saves. Nakagawa maps it to a folder on your
  PC ([where saves live](FAQ#where-are-my-saves)).

- **PGF**: The PSP's font file format. The PSP's system fonts are PGF files, and the project builds its own open fonts
  as PGF too.

- **ATRAC3, ATRAC3+**: Sony's compressed audio formats, used by many PSP games for music and sound effects.

- **SAS**: The PSP's sound-mixing library, which games use to play many voices at once.

- **PSMF**: The PSP's movie format for cutscenes, usually H.264 video with ATRAC3+ audio.

- **PSPDEV, PSPSDK**: The open-source PSP homebrew toolchain and SDK. The project uses them to build its own test
  programs and the showcase demos, never games.

## In the player

- **BUILD PACKAGE, package**: The player's button that recompiles a game on your PC. The result, the package, is the
  native program and what it needs, kept in your user data folder.

- **Showcase demos**: Two small PSP programs the project wrote itself, a 3D scene and a Breakout game, which run
  without any game files ([SHOWCASE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SHOWCASE.md)).

- **Check for updates**: An opt-in feature in Settings > Updates. Queries GitHub's public Releases API anonymously,
  verifies cryptographic signatures and SHA-256 digests, and never overwrites files without confirmation
  ([ONLINE_FEATURES.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/ONLINE_FEATURES.md)).

- **Tier, status word**: The player shows a tier on each game's page, from *Perfect* to *Won't boot*; the
  documentation uses status words such as *Partially works*. [Compatibility](Compatibility#how-to-read-a-status)
  explains both.

- **Experimental, Untested**: A retail game someone has seen boot, with no check by the maintainer, is *Experimental*;
  one with no record at all is *Untested*. The **EXPERIMENTAL** badge on an imported disc only says that its
  compatibility is unknown.

- **Title manifest**: A small file describing one game for the recompiler: its disc ID, executable, modules and data
  folders. The project's own test programs and Hot Shots Tennis have public manifests; user manifests stay on your PC.

- **SDL3, Vulkan**: SDL3 is the library the player and runtime use for the window, controllers and sound. Vulkan is
  the graphics interface they draw with.

## In the project

- **Provenance**: The record of where each file came from and under which licence. The project checks it before
  anything is published.

- **Assisted-by**: A line at the end of a commit message that names the AI tool that helped make it
  ([Contributing](Contributing#ai-assisted-development)).

- **Signed-off-by, DCO**: An optional line added by `git commit -s`, in which the human author certifies the
  Developer Certificate of Origin ([DCO_POLICY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/DCO_POLICY.md)).
  Contributors confirm their right to submit under GPL-3.0-or-later in the pull request template.
