# Verification and Testing

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

Nakagawa Recomp uses layered evidence. A passing command proves only the path and contract it actually executes; synthetic test passes are not commercial-title playability or PSP hardware proof.

## Evidence categories

1. **Production dispatch:** A test reaches the real registered NID or entry point through the production dispatcher and checks PSP-visible returns, outputs, memory writes, or wake behavior.
2. **Production helper or white-box:** Real runtime implementation code runs, but fixture setup, memory configuration, or the entry point is test-specific.
3. **Model or reference:** A separate reference implementation (such as `src/ref/` reference interpreter) is exercised.
4. **Source-shape or static:** Code structure, headers, manifests, or text are checked without executing dynamic behavior.

Keep these labels explicit in reports and PRs. In-repository software-vs-Vulkan agreement is useful localization evidence, not an external hardware oracle.

## Public local gates

From the repository root:

```powershell
.\nk_manager.ps1 -Action Test
python -m unittest discover -s tools -p "test_*.py" -v
python tools/publish_audit.py --tracked-only --worktree --public-scope --provenance-self-consistency
python -m pre_commit run --all-files
mingw32-make --no-print-directory compiler-info
```

The publication audit has two intentional sources: tracked Git blobs for hook-style verification, and worktree bytes (`--worktree`) for working-directory changes. `--provenance-self-consistency` is a developer tripwire that checks coverage and hashes against the local ledger without attesting provenance.

## Source-owned synthetic Make targets

The Makefile provides dedicated synthetic verification targets requiring no proprietary game inputs:

| Target | Command | Evidence contract |
| --- | --- | --- |
| **Production Smoke** | `mingw32-make production-smoke` | Generates a synthetic PSP PRX, statically recompiles it, compiles native code, and verifies execution of the AOT output. |
| **AOT Gap Seam** | `mingw32-make production-smoke-gap` | Proves fail-closed dispatch when a synthetic function is intentionally omitted from AOT emission (`--omit-aot`). |
| **Cosimulation** | `mingw32-make cosim-selftest` | Compares AOT and interpreter execution traces, memory writes, and architectural state over synthetic cells. |
| **Cosim Mutants** | `mingw32-make cosim-mutants` | Mutates interpreter and codegen to prove the differential comparator detects semantic defects. |
| **Platform Ladder** | `mingw32-make platform-ladder` | Tests relocation, scheduler, FPU, VFS, and negative cases across synthetic workloads. |
| **Scheduler Test** | `mingw32-make sched-selftest` | Exercises cooperative scheduler invariants and thread lifecycles. |
| **HLE Thread Test** | `mingw32-make hle-thread-selftest` | Executes production HLE handlers against a synthetic scheduler world. |
| **Public Safe Verify** | `mingw32-make public-safe-verify` | Audits public-safe object boundaries. |
| **Native Player** | `mingw32-make player` | Compiles the standalone desktop player (`build/nakagawa_player.exe`). |

## External oracle and hardware evidence

The full `mingw32-make verify` gate requires external oracle traces and microtests not present in the repository. If `CODEGEN_ORACLE`, `MICROTEST_MODULE`, or `MICROTEST_ORACLE` is absent, the gate intentionally reports `BLOCKED`. Never convert a blocked external check into a pass.

Hardware routes qualify the probe, transport, model, firmware, and repeat counts on physical silicon. PPSSPP or software-vs-Vulkan agreement can corroborate a comparator, but physical hardware acceptance remains a distinct claim.

## Hosted CI

Hosted GitHub Actions enforces path-gated public checks. [`docs/CI.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/CI.md) documents the workflow jobs and the `CI required` aggregate status. Local passes do not substitute for hosted CI evidence.

**Maintained guides:** [`docs/CI.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/CI.md) · [`docs/STATIC_VERIFY.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/STATIC_VERIFY.md) · [`docs/HARDWARE_ORACLE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HARDWARE_ORACLE.md)