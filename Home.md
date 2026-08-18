# Nakagawa Recomp Wiki

Nakagawa Recomp is an experimental static recompiler and native compatibility runtime for PSP software. It is currently validated most deeply against the USA PSP release of *Hot Shots Tennis: Get a Grip* (`UCUS-98701`). It translates a user-supplied decrypted PSP ELF/PRX into C, links the generated translation with a native runtime, and develops/validates the host path on Windows today. The architecture is intended to grow toward broader PSP titles and portable Linux/macOS host backends; it is not general PSP compatibility software yet.

This Wiki is the project manual: practical guidance for using and extending the public repository. The repository is not a game download, a firmware bundle, or a general-purpose PSP emulator. It does not distribute the retail game, decrypted game modules, private keys, proprietary assets, generated retail-title C, or private oracle captures.

## Start here

- [Getting Started](Getting-Started) — prerequisites, lawful local inputs, and the first build.
- [Current Status](Current-Status) — working, partial, open, and planned capabilities.
- [Build and Run](Build-and-Run) — supported manager and Make workflows.
- [Repository Tour](Repository-Tour) — where tools, runtime, tests, and documentation live.
- [Architecture](Architecture) — the implemented translation and runtime pipeline.
- [Verification and Testing](Verification-and-Testing) — evidence tiers and public checks.
- [Debugging](Debugging) — bounded diagnosis for guest, runtime, renderer, and media problems.
- [Contributing](Contributing) — focused changes, provenance, testing, and review.

## What this project is

Nakagawa is a title-focused compatibility and research project. The public source contains the recompiler tooling, native runtime, synthetic fixtures, reference-interpreter support, and audit/verification infrastructure. It is actively developed and should not be read as an end-user release or as proof that arbitrary PSP games are supported.

## Research

General PSP architecture, static-recompilation theory, hardware findings, experiment records, and evidence methodology belong on the [PSP Recompilation & Binary Translation Research site](https://recomp.jaycast.net/).

Useful starting points:

- [Start Here](https://recomp.jaycast.net/start-here/)
- [Static Recompilation Architecture](https://recomp.jaycast.net/static-recompilation-architecture/)
- [Evidence Standard](https://recomp.jaycast.net/evidence-standard/)
- [Knowledge Base](https://recomp.jaycast.net/research/)
- [Hardware Replication](https://recomp.jaycast.net/hardware-replication/)
- [Nakagawa Recomp Case Study](https://recomp.jaycast.net/nakagawa-recomp-case-study/)

Use GitHub Issues and pull requests for concrete engineering work, and GitHub Discussions for questions, replication reports, and experiment proposals.

## Project status

Status is intentionally bounded. Start with [Current Status](Current-Status), then read the current [README](https://github.com/Jstar269/nakagawa-recomp/blob/main/README.md), [Issues](https://github.com/Jstar269/nakagawa-recomp/issues), and [pull requests](https://github.com/Jstar269/nakagawa-recomp/pulls) for implementation and work-tracking state. The state-qualified private HST route has reached gameplay, but rough/stuttering audio (#67), transient menu corruption (#69), timing/pacing (#70), absent portraits, native 480x272/1x host presentation, and public fresh-machine acceptance remain open or planned. Historical measurements and screenshots are not guarantees for later revisions.

Next: [Getting Started](Getting-Started) → [Build and Run](Build-and-Run) → [Architecture](Architecture).
