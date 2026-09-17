# Publication and Provenance

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

> [!IMPORTANT]
> The public source repository and this Wiki are deliberately smaller than the full development environment. Publication gates are engineering containment controls, not legal clearance, a release announcement, or permission to redistribute proprietary assets.

## Public and private boundary

| ✅ Public project | 🔒 Kept local / private |
| --- | --- |
| Generic recompiler and runtime source | Retail ISO/CSO/PBP and game executables |
| Clean-room SDL3 player UI and core services | Decrypted retail PRXs and generated retail C |
| Source-owned synthetic fixtures and tests | Proprietary game assets, saves, captures, and dumps |
| Maintained public documentation and schemas | Cryptographic keys, secrets, device identifiers, and local paths |
| Pinned VFPU lookup tables with upstream provenance | Private oracle traces, private routes, and historical Git history |
| Machine-readable provenance ledger and SBOM | Excluded PGF/PGD/ISO/audio implementation files |

Users supply their own lawful inputs locally. Unknown publication status means **do not publish**.

## Source lineage and licensing

Nakagawa began as a fork of sal063's PSP Recompilation Project (GPL-2.0-or-later) and has substantially extended and modified that codebase. Upstream provenance notices are preserved in [`NOTICE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/NOTICE.md):

| Scope | Declaration |
| --- | --- |
| **Repository-level project declaration** | GPL-3.0-or-later |
| **Inherited components and files** | Retain GPL-2.0-or-later, LGPL-2.1-or-later (FFmpeg ATRAC3+ subset), zlib (SDL3), or upstream terms |
| **Combined configurations** | Require separate review; the root declaration does not grant clearance for every combined distribution |

## Excluded surfaces and font status

The machine-readable policy in [`assets/public_source_profile.json`](https://github.com/Jstar269/nakagawa-recomp/blob/main/assets/public_source_profile.json) enforces explicit exclusions:

- **PGF font payloads and parser:** Four replacement PGF payloads evaluated during local development were copied from PPSSPP (`jpn0.pgf`, `kr0.pgf`, `ltn0.pgf`, `ltn8.pgf`). While their headers descend from open typefaces (Source Han Sans, Ume Hy Gothic), their exact release sources and manual modification history remain unresolved. **Font payloads remain excluded from the public source profile pending qualified review; they are NOT cleared or redistributable.** Public-safe builds link `src/rt/pgf_unavailable.c`. Authentic LLE rendering requires genuine user-supplied firmware fonts from `flash0:/font/`.
- **PGD and amctrl:** Installed-data and cryptographic backends are excluded; public-safe builds link `src/rt/pgd_unavailable.c`.
- **Sal063-derived ISO/VFS and SDL audio backends:** Excluded pending public review; public-safe builds link `src/rt/iso_unavailable.c` and `src/rt/audio_unavailable.c`.
- **Title manifests:** Title-specific manifests (`assets/titles/hst-ucus98701.json`) are Git-ignored and excluded from publication; only generic and synthetic manifests are public.

## Publication gates and audit controls

Public-source integrity is maintained through strict engineering gates ([`docs/PUBLICATION_READINESS.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PUBLICATION_READINESS.md)):

```mermaid
flowchart LR
    A["Exact Tree Binding<br/>git write-tree"] --> B["Policy & Provenance<br/>profile + ledger"]
    B --> C["Candidate Export<br/>single fresh commit"]
    C --> D["History & Object Audit<br/>reachable commit scan"]
    D --> E["Supply Chain<br/>SBOM + notices"]
    E --> F["Source-Owned Builds<br/>synthetic gates pass"]
```

1. **Exact-tree binding:** Audits bind to the `git write-tree` result for the staged index or an immutable commit. Unstaged edits do not count as evidence.
2. **Path authority:** Every included path must have an explicit record in the externally trusted provenance ledger (`assets/public_provenance_ledger.json`).
3. **Tripwire vs Attestation:** `--provenance-self-consistency` is a developer tripwire only (used in pre-commit and local verification); it verifies internal consistency but cannot authorize new paths. Path attestation requires the maintainer's trusted external ledger.
4. **Candidate export:** `python tools/build_public_export.py --public-safe-profile --export-dir <staging>` builds a deterministic export.
5. **Ledger refresh helper:** `python tools/provenance_refresh.py` stages the worktree, regenerates the ledger from the index, and verifies both audit legs in the required order.
6. **Out-of-band private root detection:** Sensitive host paths are passed via `--private-root` or `PUBLISH_AUDIT_PRIVATE_ROOTS` so developer paths are not checked into Git.

## Two-repository model

The active public repository (`Jstar269/nakagawa-recomp`) deliberately begins with the sanitized restoration lineage; former development history must not be reconnected. Private title routes, keys, saves, and captures remain in local or private archival storage.

**Operational contracts:** [`docs/PUBLICATION_READINESS.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PUBLICATION_READINESS.md) · [`docs/PUBLIC_SOURCE_PROFILE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PUBLIC_SOURCE_PROFILE.md) · [`NOTICE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/NOTICE.md) · [`font/README.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/font/README.md)
