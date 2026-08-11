# Publication and Provenance

The public repository and this Wiki are deliberately smaller than the full development environment.

## Public boundary

The public source contains generic recompiler tooling, native runtime code, source-owned synthetic fixtures, and documentation that can be reviewed without proprietary game data. Users supply their own lawful inputs locally.

Never publish:

- ISO/CSO/PBP or retail executables;
- decrypted retail PRXs or generated retail-title C;
- proprietary assets, saves, routes, captures, framebuffer/memory dumps, or derived bytes;
- keys, secrets, unique device identifiers, private paths, or private Git history.

Unknown publication status means do not publish. A technical result is not automatically a licence or legal-clearance conclusion.

## Source lineage

Nakagawa began from sal063's PSP Recompilation Project and has substantially extended the codebase. Current source and [NOTICE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/NOTICE.md) preserve the project-level and inherited component notices. The repository-level declaration is GPL-3.0-or-later, while many files retain GPL-2.0-or-later or upstream-specific terms. Component-level provenance and licensing questions remain separate review items.

The public-safe profile intentionally excludes disputed or restricted components and uses fail-closed backends where required. Do not infer that a clean source audit or green test run is legal clearance for every combined configuration.

## Two-repository boundary

The public repository is canonical for publishable generic source, public documentation, public CI, and public contributions. The historical development archive remains private and is canonical for title-derived evidence, private oracle material, routes, captures, and historical private records. Never move a private ref, input, or derived artifact into the public Wiki.

For the operational contract, read [PUBLICATION_READINESS.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PUBLICATION_READINESS.md), [PUBLIC_SOURCE_PROFILE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PUBLIC_SOURCE_PROFILE.md), [DUAL_REPO_SYNC.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/DUAL_REPO_SYNC.md), and [NOTICE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/NOTICE.md).

## Audit before sharing

Run the publication audit over tracked and worktree content, review third-party notices, and scan the intended history when a visibility change is contemplated. These are engineering gates for qualified review, not a substitute for legal advice.