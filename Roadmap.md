# Roadmap

Where the project is heading, in plain words. No dates are promised. The live priorities are the
[open issues](https://github.com/Jstar269/nakagawa-recomp/issues) and the
[milestones](https://github.com/Jstar269/nakagawa-recomp/milestones); the twelve-month plan is in
[PROJECT_MODEL.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PROJECT_MODEL.md#roadmap-next-12-months).
Last refreshed 2026-10-26.

## Now: the first release, v0.0.1

v0.0.1 is the first public Windows build: the player, **BUILD PACKAGE**, the showcase demos, and honest messages
for everything that isn't supported yet. What still stands between today and the release:

- **Release qualification** ([#278](https://github.com/Jstar269/nakagawa-recomp/issues/278)): the checklist run
  against the exact release candidate. Tagging and publishing the release are done by the maintainer alone.
- **Build tools inside the zip** ([#1285](https://github.com/Jstar269/nakagawa-recomp/issues/1285)): the release zip
  carries the pinned build tools, so the first build needs no download and works fully offline.
- **Release metadata at the candidate**: the remaining items in the
  [v0.0.1 milestone](https://github.com/Jstar269/nakagawa-recomp/milestone/1).

The [draft release notes](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/RELEASE_NOTES_v0.0.1.md) say
what v0.0.1 is and isn't. v0.0.1 will not be code-signed; it ships with a checksum and build attestations instead,
and signing is tracked in [#1284](https://github.com/Jstar269/nakagawa-recomp/issues/1284).

## Next: make games genuinely playable

This work is already under way alongside the release. It turns "it runs" into "it plays well":

- **Speed and sound** ([#1296](https://github.com/Jstar269/nakagawa-recomp/issues/1296)): Hot Shots Tennis at its
  own 30 frames per second, with no sound effects dropping out, and loads about as fast as on a PSP.
- **Saves you can trust** ([#1387](https://github.com/Jstar269/nakagawa-recomp/issues/1387)): atomic writes, no
  silent truncation on load, and consistent free-space answers.
- **Movies and audio** ([#279](https://github.com/Jstar269/nakagawa-recomp/issues/279)): prove that cutscene video
  and sound stay in step, and fix audio streams that are refused today
  ([#1291](https://github.com/Jstar269/nakagawa-recomp/issues/1291),
  [#1096](https://github.com/Jstar269/nakagawa-recomp/issues/1096)).
- **A second game, end to end** ([#1126](https://github.com/Jstar269/nakagawa-recomp/issues/1126)): import,
  recompile, play a documented scenario, save, close and resume, with no game-specific code. PAC-MAN Championship
  Edition is the starting point.
- **An in-game pause menu** ([#1159](https://github.com/Jstar269/nakagawa-recomp/issues/1159)): the pause itself
  works; its screens are next.

## The long-term goal: faithful low-level emulation

Today the runtime reimplements many PSP system services directly in host code (high-level emulation, HLE). The
direction is the opposite: run as much of the original code as possible, the game's own modules and libraries
included, on top of hardware behaviour measured on a real PSP (low-level emulation, LLE). Correctness comes before
convenience, and game-specific workarounds go to zero. Concretely:

- retire the Hot Shots Tennis compatibility patches, each one root-caused and removed or replaced by a general
  mechanism backed by evidence
  ([#363](https://github.com/Jstar269/nakagawa-recomp/issues/363));
- run the games' own font and movie-player modules instead of host stand-ins
  ([#299](https://github.com/Jstar269/nakagawa-recomp/issues/299),
  [#286](https://github.com/Jstar269/nakagawa-recomp/issues/286));
- model interrupts the way the hardware delivers them
  ([#325](https://github.com/Jstar269/nakagawa-recomp/issues/325));
- check the recompiler instruction by instruction against a real PSP
  ([#312](https://github.com/Jstar269/nakagawa-recomp/issues/312),
  [#352](https://github.com/Jstar269/nakagawa-recomp/issues/352)).

The reasoning is in [LLE_FIDELITY_ARCHITECTURE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/LLE_FIDELITY_ARCHITECTURE.md),
the budget for what may stay high-level in
[HLE_AND_WORKAROUND_INVENTORY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HLE_AND_WORKAROUND_INVENTORY.md),
and what has been measured on hardware so far in
[HARDWARE_ORACLE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HARDWARE_ORACLE.md).

## Later

- **One-click play from your own ISO**, with no developer tools to install
  ([#308](https://github.com/Jstar269/nakagawa-recomp/issues/308)), and reproducible end-user packages
  ([#324](https://github.com/Jstar269/nakagawa-recomp/issues/324)).
- **More platforms**: Linux ([#306](https://github.com/Jstar269/nakagawa-recomp/issues/306)), macOS
  ([#329](https://github.com/Jstar269/nakagawa-recomp/issues/329)) and Android
  ([#360](https://github.com/Jstar269/nakagawa-recomp/issues/360)).
- **Optional extras, off by default**: an opt-in online mode for things like an update check (a design, nothing
  built: [ONLINE_FEATURES.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/ONLINE_FEATURES.md)),
  RetroAchievements ([#1316](https://github.com/Jstar269/nakagawa-recomp/issues/1316)) and path-traced RTX Remix
  presentation ([#1330](https://github.com/Jstar269/nakagawa-recomp/issues/1330)).

The project does not intend to bundle games, firmware, keys or fonts, to download game data, or to help anyone get
games they don't own.

## Recently landed (2026-10-27)

- **Encrypted discs**: the player decrypts your own UMD disc image on your PC with the public game key tables
  PPSSPP ships; firmware is never touched, and PlayStation Store downloads come later
  ([#1494](https://github.com/Jstar269/nakagawa-recomp/pull/1494)). This reverses the earlier removal noted below.

## Recently landed (2026-10-19 to 2026-10-26)

A selection of what reached `main` in that week, for players:

- **A new launcher is the default** ([#1245](https://github.com/Jstar269/nakagawa-recomp/pull/1245)): controller
  first, with the setup wizard, Settings, controller settings, About and a developer log
  ([#1230](https://github.com/Jstar269/nakagawa-recomp/pull/1230),
  [#1242](https://github.com/Jstar269/nakagawa-recomp/pull/1242),
  [#1314](https://github.com/Jstar269/nakagawa-recomp/pull/1314),
  [#1324](https://github.com/Jstar269/nakagawa-recomp/pull/1324)). Disc art comes from your own disc
  ([#1265](https://github.com/Jstar269/nakagawa-recomp/pull/1265)).
- **Sharper picture**: the launcher draws at the window's real size
  ([#1255](https://github.com/Jstar269/nakagawa-recomp/pull/1255)), game frames get sharp or integer scaling at any
  window size ([#1131](https://github.com/Jstar269/nakagawa-recomp/pull/1131)), and texture filtering follows what
  the game asks for ([#1401](https://github.com/Jstar269/nakagawa-recomp/pull/1401)).
- **Faster**: Hot Shots Tennis matches run about 2.7 times faster than before
  ([#1309](https://github.com/Jstar269/nakagawa-recomp/pull/1309)), and builds reuse compiled parts across games and
  size their work to your memory ([#1322](https://github.com/Jstar269/nakagawa-recomp/pull/1322),
  [#1307](https://github.com/Jstar269/nakagawa-recomp/pull/1307)).
- **In-game**: Esc, F1 or Guide pauses the game
  ([#1319](https://github.com/Jstar269/nakagawa-recomp/pull/1319)), and the window caption shows the game's title
  ([#1317](https://github.com/Jstar269/nakagawa-recomp/pull/1317)).
- **Clearer when things go wrong**: plain error and status cards
  ([#1293](https://github.com/Jstar269/nakagawa-recomp/pull/1293)), a report when a game stalls or never starts
  ([#1371](https://github.com/Jstar269/nakagawa-recomp/pull/1371),
  [#1398](https://github.com/Jstar269/nakagawa-recomp/pull/1398)), and each game session's log is kept
  ([#1308](https://github.com/Jstar269/nakagawa-recomp/pull/1308)).
- **Tidier on Windows**: no console windows beside the player or its helpers
  ([#1254](https://github.com/Jstar269/nakagawa-recomp/pull/1254),
  [#1294](https://github.com/Jstar269/nakagawa-recomp/pull/1294)); the title page follows the running game, and a game
  can be removed from the library ([#1311](https://github.com/Jstar269/nakagawa-recomp/pull/1311)).
- **Media**: a portable H.264 video decoder built from a pinned FFmpeg subset
  ([#1263](https://github.com/Jstar269/nakagawa-recomp/pull/1263)) and MP3 playback
  ([#1264](https://github.com/Jstar269/nakagawa-recomp/pull/1264)).
- **Your files stay yours**: offline by default is now a written, tested rule
  ([#1175](https://github.com/Jstar269/nakagawa-recomp/pull/1175)), and built-in decryption was removed: Nakagawa does
  not decrypt games ([#1187](https://github.com/Jstar269/nakagawa-recomp/pull/1187)).
- **Release groundwork**: build provenance for the v0.0.1 binaries
  ([#1094](https://github.com/Jstar269/nakagawa-recomp/pull/1094)), a checksum and SmartScreen guidance
  ([#1325](https://github.com/Jstar269/nakagawa-recomp/pull/1325)), and an accessibility statement with a
  getting-help page ([#1261](https://github.com/Jstar269/nakagawa-recomp/pull/1261)).

The full list is in the
[merged pull requests](https://github.com/Jstar269/nakagawa-recomp/pulls?q=is%3Apr+is%3Amerged).
