# Publication and Provenance

> [!IMPORTANT]
> The public source repository and this Wiki are deliberately smaller than the full development environment. A technical result, clean scan, or successful run is not automatically legal clearance.

## Public/private boundary

| ✅ Public project | 🔒 Kept local/private |
| --- | --- |
| Generic recompiler and runtime source | ISO/CSO/PBP and retail executables |
| Source-owned synthetic fixtures | Decrypted retail PRXs and generated retail-title C |
| Public tests and verification tooling | Proprietary assets, saves, routes, captures, dumps, and derived bytes |
| Maintained public documentation | Keys, secrets, device identifiers, private paths, and private Git history |
| Published specifications and properly attributed upstream material | Private provenance/legal-review work products |

Users supply their own lawful inputs locally. Unknown publication status means **do not publish**.

## Source lineage and licence

Nakagawa began from sal063's PSP Recompilation Project and has substantially extended the codebase. Current source and [`NOTICE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/NOTICE.md) preserve project-level and inherited component notices.

| Scope | Current statement |
| --- | --- |
| **Repository-level declaration** | GPL-3.0-or-later |
| **Inherited files/components** | May retain GPL-2.0-or-later or other upstream-specific notices |
| **Combined configurations** | Require separate review; the root licence does not clear every component combination |

The public-safe profile intentionally excludes disputed or restricted components and uses fail-closed backends where required.

## Publication audit

```mermaid
flowchart LR
    A["Tracked Git blobs"] --> C["Content + path inspection"]
    B["Working-tree bytes"] --> C
    C --> D["Prohibited classes<br/>magic + file checks"]
    D --> E["Secret scanning<br/>filename safety"]
    E --> F["LFS / gitlink integrity"]
    F --> G["Deterministic manifest<br/>reviewable report"]
```

The audit helps inspect tracked/working-tree content, prohibited classes, file magic, secrets, path safety, and repository-object integrity. It is an engineering gate for qualified review—not self-attestation or a substitute for legal advice.

## Two-repository model

| Public repository | Private historical archive |
| --- | --- |
| Canonical for publishable generic source, public docs, CI, and contributions. | Canonical for title-derived evidence, private oracle material, routes, captures, and historical private records. |

Never move a private ref, input, or derived artifact into the public Wiki.

**Operational contracts:** [`PUBLICATION_READINESS.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PUBLICATION_READINESS.md) · [`PUBLIC_SOURCE_PROFILE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/PUBLIC_SOURCE_PROFILE.md) · [`NOTICE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/NOTICE.md)
