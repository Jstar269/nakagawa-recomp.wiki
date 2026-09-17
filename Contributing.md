# Contributing

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

Contributions should improve the public source without importing private title material, overstating evidence, or breaking provenance invariants.

## Before changing code

1. Read [`AGENTS.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/AGENTS.md) (mandatory contract for automated contributors, especially Section 3 human-only hard stops and Section 5 public/private boundaries).
2. Search **GitHub Issues**, which are canonical for actionable work. Link live issues rather than restating state.
3. Consult [`ISSUES.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/ISSUES.md) as the concise status dashboard; currently only issues #166 and #69 are open.
4. Read the maintained documentation in [`docs/`](https://github.com/Jstar269/nakagawa-recomp/tree/main/docs) relevant to your subsystem.
5. Follow [`docs/AI_USAGE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/AI_USAGE.md) when using AI-assisted tools.

## Public-safe inputs and boundary rules

Do not commit game ISOs, executables, decrypted retail PRXs, generated retail-title C, proprietary assets, private saves/routes, private traces/captures, cryptographic keys, local filesystem paths, or derived bytes. Source-owned synthetic fixtures (`fixtures/`) are preferred. When private inputs are required for local acceptance, state the boundary explicitly without uploading the private material.

Never edit generated `build/<game>/<game>_recomp_*.c` by hand. Modify the generator (`tools/codegen.py`), analysis (`tools/analyze.py`), or runtime source (`src/rt/`) and regenerate.

## Contributor Rights Attestation (DCO 1.1)

Outside contributions require a **Developer Certificate of Origin (DCO 1.1)** sign-off line in every commit message:

```text
Signed-off-by: Real Name <email@example.com>
```

- Use `git commit -s` to automatically append this line.
- DCO sign-off certifies that you authored the contribution or have the right to submit it under the project's applicable terms.
- The maintainer's standing waiver applies personally to the maintainer and does not change obligations for outside contributors ([`docs/DCO_POLICY.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/DCO_POLICY.md)).
- Automated agents must never invent a human contributor identity or add a `Signed-off-by:` trailer on anyone's behalf.

## Local verification gates

Before opening a pull request, run the checks proportional to your change:

```powershell
python -m unittest discover -s tools -p "test_*.py" -v
python tools/publish_audit.py --tracked-only --worktree --public-scope --provenance-self-consistency
python -m pre_commit run --all-files
```

For native runtime changes:

```powershell
.\nk_manager.ps1 -Action Test
mingw32-make production-smoke
```

Keep pull requests focused, link canonical live issues, and disclose third-party origins or AI assistance. For security vulnerabilities, use the private reporting route in [`SECURITY.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/SECURITY.md).