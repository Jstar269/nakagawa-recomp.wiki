# Hardware Research

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

This page summarizes the project's hardware-oracle method and evidence boundary. The research site remains the canonical findings and experiments registry.

## Status of hardware tooling

The hardware integration status is maintained across two documents in the repository:

- **Hardware Oracle ([`docs/HARDWARE_ORACLE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HARDWARE_ORACLE.md)):**
  > *"Status: proposal. The trace-oracle design below has not been built or tested."*
  A narrower subset is implemented: the source-owned scalar-probe runbook (`fixtures/psp_oracle/README.md`), strict result protocol (`tools/psp_oracle/protocol.py`), and precondition checker (`tools/psp_readiness.py`). What remains genuinely unbuilt is the *instruction-trace* oracle (`CODEGEN_ORACLE`/`MICROTEST_ORACLE` capture on real silicon).
- **Hardware Runner Autonomy ([`docs/HARDWARE_RUNNER_AUTONOMY.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HARDWARE_RUNNER_AUTONOMY.md)):**
  > *"Status: design + source-owned conformance suite."*
  The state machine, framed protocol (v2), recovery ladder, and evidence envelope are verified end-to-end against a deterministic simulated transport by `tools/test_hardware_runner_protocol.py`. The PSP-side resident runner PRX and real-transport host adapter are not built yet.

## Measured to date (exact cells only, do not generalize)

Claims apply only to the exact measured fixtures and qualified routes:

- **DMA concurrency ([issue #23](https://github.com/Jstar269/nakagawa-recomp/issues/23) closed):** On the qualified PSP-3000-series / 6.61 / ARK-5.1.0 route, a second-context `sceDmacTryMemcpy` returned BUSY (`0x80000021`) in 64/64 trials while a first transfer was pending, and concurrent blocking `sceDmacMemcpy` waited and returned 0 in 64/64 trials. Invalid-tail precedence remains `NOT_MEASURED`.
- **VFPU NaN/Inf and overlap fixtures ([issue #40](https://github.com/Jstar269/nakagawa-recomp/issues/40) closed):** Group A `vhdp`/`vdot` NaN/Inf matrix passed 13 records across 4 launches; Group B 91-cell overlap matrix passed across 3 bitwise-identical launches. Bulk random differential fuzz remains unbuilt.
- **Display and VBLANK masking:** Masked-window behavior is `HARDWARE_MEASURED` via the `display-mask-vcount` probe (`PSP-DISPLAY-001`): +0 credits when no period crossed, +1 when one or more periods crossed. Enabled-service-starved behavior stays `CORROBORATIVE_ONLY`.

> [!NOTE]
> Bare `#N` references in historical hardware proposals are **pre-republication tracker numbers**, not current GitHub issue numbers.

## Transport vs semantics

| Observation | What it establishes |
| --- | --- |
| **Transport succeeds** | Connection and data capture functioned for that specific attempt. |
| **Transport fails** | No semantic measurement can be accepted from that run. |
| **Probe returns a value** | Candidate data exists; requires repeat count and environment review. |
| **Qualified repeated result** | Bounded evidence for the exact measured cell—never an automatic general rule. |

PPSSPP or software-vs-Vulkan agreement can validate test harnesses, but physical PSP silicon measurements remain distinct ground truth.

## Public replication path

Start with a narrow research question or [replication request](https://recomp.jaycast.net/replication-wanted/). Use source-owned synthetic probes, verify preconditions with `tools/psp_readiness.py`, and submit only redacted scalar output.

**Research portal:** [Hardware Oracle Methodology](https://recomp.jaycast.net/hardware-oracle-methodology/) · [Hardware Replication](https://recomp.jaycast.net/hardware-replication/) · [Findings Registry](https://recomp.jaycast.net/research/hardware-findings-registry/) · [Experiments Registry](https://recomp.jaycast.net/research/experiments-registry/)

**Operational contracts:** [`docs/HARDWARE_ORACLE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HARDWARE_ORACLE.md) · [`docs/HARDWARE_RUNNER_AUTONOMY.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HARDWARE_RUNNER_AUTONOMY.md)
