# Audio and Media

> Maintained docs in the repository are authoritative; this page is a summary. Last reviewed 2026-09-16.

Audio and video subsystems in PSP recompilation are layered compatibility surfaces. A decoder producing raw PCM or RGB samples does not by itself establish that PSP API, scheduling, buffering, and host-device contracts are accurate.

## Audio path

```mermaid
flowchart LR
    A["Guest API<br/>returns + ownership"] --> B["Stream state<br/>logical + ring offsets"]
    B --> C["Decode / SAS<br/>frames + mixing"]
    C --> D["Scheduler<br/>timing + wakeups"]
    D --> E["Host queue<br/>SDL3 device output"]
```

| Layer | Invariants to preserve |
| --- | --- |
| **Guest API** | Return values, error paths, buffer ownership, and observable state. |
| **Stream state** | Logical stream position versus physical ring-buffer location. |
| **Codec / mixer** | Priming, frame boundaries, SAS voice mixing, and sample formats. |
| **Timing** | Delay, release, preemption, callback dispatch, and audio queue deadlines. |
| **Host device** | Output routing, queued audio latency, and device lifecycle via SDL3. |

## Code map

| Path | Role | Public status |
| --- | --- | --- |
| `src/rt/audio_unavailable.c` | Public-safe audio stub. | Linked under `PUBLIC_SAFE=1`; private `audio.c` backend excluded pending review. |
| `src/rt/atrac3p/` and `src/rt/atrac3p_bridge.c` | ATRAC3+ decoder and HLE bridge. | Imported FFmpeg n4.4 LGPL-2.1 subset; active development in `src/rt/atrac3p/PROVENANCE.md`. |
| `src/rt/mpeg.c` | MPEG, SAS, and ATRAC stream orchestration. | PPSSPP-derived stream handling; manages PTS and Demux state. |
| `src/rt/h264_mf.c` and `src/rt/h264_null.c` | H.264 video decode backends. | Windows Media Foundation implementation with host-neutral null fallback. |

## Subsystem milestones and boundaries

- **Audio playback defect status:** [Issue #67](https://github.com/Jstar269/nakagawa-recomp/issues/67) (audio stuttering during qualified gameplay) is closed; see the live issue. Source-owned ATRAC3+ bridge work continues under its dedicated provenance ledger.
- **Natural LLE boundary for PSMF video:** Under the authentic guest execution doctrine ([`docs/LLE_FIDELITY_ARCHITECTURE.md`](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/LLE_FIDELITY_ARCHITECTURE.md)), PSMF middleware (`scePsmf_library.prx`, `scePsmfP_library.prx`) executes as genuine guest code managing ring buffers and demuxing. The host HLE boundary is placed at `sceMpeg`/`sceVideocodec`, intercepting raw NAL packets for host hardware decoding.
- **Evidence boundary:** A standalone codec fixture can validate a decoder in isolation; production dispatch or qualified title routes are required to establish PSP-visible API behavior. Proprietary streams and media assets remain local.

**Research:** [PSP audio and media architecture](https://recomp.jaycast.net/research/psp-audio-and-media-architecture/) · [ATRAC streaming and ring buffers](https://recomp.jaycast.net/research/atrac-streaming-state-logical-stream-position-ring-buffers-and-decode-contracts/) · [Nakagawa case study](https://recomp.jaycast.net/nakagawa-recomp-case-study/)
