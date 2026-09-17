# Development Workflow

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

Use a small, reviewable loop that keeps implementation facts, evidence, and publication boundaries aligned.

```text
    issue or narrow question
             │
             ▼
    inspect current source/tests
             │
             ▼
    focused change + synthetic regression
             │
             ▼
    focused verification
             │
             ▼
    broader local gates + publication audit
             │
             ▼
    pull request -> review -> maintainer merge
```

## Before editing

- Search GitHub Issues; they are canonical for active work and acceptance criteria.
- Consult [`ISSUES.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/ISSUES.md) for the concise status map. Only issues #166 and #69 are currently open; others are closed (link live issues).
- Read the maintained subsystem guide in [`docs/`](https://github.com/Jstar269/nakagawa-recomp/tree/main/docs) and current tests.
- Automated contributors must follow [`AGENTS.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/AGENTS.md) operating contracts (sections 3 and 5).
- Never commit with a repository-local Git identity (`.git/config` `[user]` block).

## During the change

- Prefer root-cause fixes over compatibility overrides.
- Preserve the `CpuState` ABI (`src/rt/recomp.h`), whole-span guest-memory validation, fail-closed handling of unknown NIDs, and the two-phase Make build.
- Add a synthetic regression in `tools/test_*.py` or `fixtures/` before relying on a title route.
- Generated C translation units (`build/<game>/<game>_recomp_*.c`) must never be hand-edited; change the generator or runtime source and regenerate.

## Verification before review

Run checks proportional to the change:

```powershell
python -m unittest discover -s tools -p "test_*.py" -v
python tools/publish_audit.py --tracked-only --worktree --public-scope --provenance-self-consistency
python -m pre_commit run --all-files
```

For native runtime changes:
```powershell
.\nk_manager.ps1 -Action Test
mingw32-make production-smoke
mingw32-make cosim-selftest
```

## Pull requests

Keep pull requests narrow:
- Link canonical live issues rather than restating issue state.
- Provide failing-before evidence and exact test commands/results.
- Outside contributors must include standard DCO 1.1 sign-off (`git commit -s`).
- Report hosted CI, hardware, visual, DCO, and maintainer-dependent conditions separately; local success does not imply hosted green status.

The repository's [`CONTRIBUTING.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/CONTRIBUTING.md), [`AGENTS.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/AGENTS.md), and [`docs/AI_USAGE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/AI_USAGE.md) remain authoritative.