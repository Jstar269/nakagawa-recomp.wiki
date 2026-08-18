# Hardware Research

This page is a project gateway to the public hardware-oracle method. It is not a duplicate findings registry.

## Why hardware is used

A static recompiler can agree with its own reference implementation while sharing an incorrect assumption. Real PSP hardware is therefore a behavioral authority for selected questions: return values, timing, wake behavior, register/state transitions, transport effects, or bounded media/display contracts.

The hardware oracle is not “the game ran.” A useful record qualifies the source-owned probe, exact source revision, toolchain, binary identity, PSP model/firmware, transport, raw result, repeatability, interpretation, and remaining unknowns.

## Public-safe contribution path

- Start with a narrow question or an existing replication request.
- Prefer source-owned synthetic probes that do not embed commercial data.
- Qualify PSPLink/HostFS transport before interpreting a semantic result.
- Record what was observed separately from what is inferred.
- Publish only redacted, reproducible, public-safe artifacts; keep private title inputs and derived captures local.
- Put implementation changes and concrete acceptance criteria in GitHub Issues/PRs.

A PPSSPP run or software-vs-Vulkan comparison can validate a probe and comparator chain, but it is not a PSP hardware acceptance result.

The current planned physical test device is a Japanese-region PSP-3000 configured and presenting as
U.S., with firmware 6.61-ARK. Historical records may retain their recorded PSP-3001 identity; do
not rewrite those records. A transport-qualified connection is still distinct from a semantic
measurement result.

## Canonical research links

- [Hardware Replication](https://recomp.jaycast.net/hardware-replication/)
- [Replication Wanted](https://recomp.jaycast.net/replication-wanted/)
- [How to Run a PSP Research Experiment](https://recomp.jaycast.net/how-to-run-a-psp-research-experiment/)
- [Submitting Results Safely](https://recomp.jaycast.net/submitting-results-safely/)
- [Hardware Findings Registry](https://recomp.jaycast.net/research/hardware-findings-registry/)
- [Experiments Registry](https://recomp.jaycast.net/research/experiments-registry/)
- [Contradictions Registry](https://recomp.jaycast.net/research/contradictions-registry/)
- [Evidence Standard](https://recomp.jaycast.net/evidence-standard/)

The repository-side protocol is maintained in [docs/HARDWARE_ORACLE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/HARDWARE_ORACLE.md).
