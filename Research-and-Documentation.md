# Research and Documentation

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

Nakagawa Recomp's documentation is intentionally split across repository documentation, project tracking, and generalized external research.

| Purpose | Location | Notes |
| --- | --- | --- |
| **Maintained engineering guides** | [`docs/`](https://github.com/Jstar269/nakagawa-recomp/tree/main/docs) | [`docs/README.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/README.md) indexes all maintained guides and status classifications. |
| **Active work & acceptance criteria** | [GitHub Issues](https://github.com/Jstar269/nakagawa-recomp/issues) | Canonical for live work items and defect tracking. Link live issues rather than restating state. |
| **Current status dashboard** | [`ISSUES.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/ISSUES.md) | Concise status map across live work areas and past milestone closures. |
| **Agent operating contract** | [`AGENTS.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/AGENTS.md) | Canonical contract for automated agents touching source, tests, or documentation. |
| **Project manual & summary** | This GitHub Wiki | High-level overview and onboarding manual. Repository docs remain authoritative. |
| **PSP threading research** | [PSP Threading Semantics](PSP-Threading-Semantics) | Summary of CreateThread and StartThread research; campaign remains `HARDWARE_NOT_RUN`. |
| **General PSP architecture** | [Research Knowledge Base](https://recomp.jaycast.net/research/) | External research companion covering binary translation, Allegrex, VFPU, and ThreadMan. |
| **Evidence vocabulary** | [Evidence Standard](https://recomp.jaycast.net/evidence-standard/) | Tiered evidence definitions (hardware-measured vs model vs inference). |
| **Hardware experiments** | [Hardware Replication](https://recomp.jaycast.net/hardware-replication/) | Runbooks and registries for physical PSP measurements. |

## Document status taxonomy

As defined in [`docs/README.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/README.md), substantial repository documents carry explicit status labels:

- **`CURRENT`:** Maintained contract — updated when implementation changes occur.
- **`REFERENCE`:** Dated evidence or external cross-project snapshots — read for context, do not cite as current implementation.
- **`HISTORICAL`:** Pre-republication evidence — preserved for provenance, do not cite as current project status.
- **`SUPERSEDED`:** Identifies superseded sections or hypotheses within a file, accompanied by a pointer to newer contracts.
- **`DRAFT`:** Explicitly unfinished design — conveys architectural intent; never cite as built capability.

## Mutable facts policy

To avoid stale documentation drift, mutable facts must be generated, linked, or cited from tools rather than hand-maintained in prose:

- **Issue state:** Always link the live GitHub issue; do not freeze counts or open/closed labels in documentation prose.
- **Compatibility and HLE counts:** Cite `tools/test_compat_manifest.py` over static prose.
- **Toolchain versions:** Read from `python tools/nk_doctor.py` and live manifests rather than copying historical snapshots.
- **Provenance path totals:** Regenerate via `python tools/policy_sync.py --regen-export`.