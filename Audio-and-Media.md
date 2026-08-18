# Audio and Media

Audio and video are layered compatibility problems. A decoder producing samples is not the same thing as a PSP API, timing, buffering, or device contract being correct.

## Code map

- src/rt/audio.c maps PSP audio services to SDL3 host audio.
- src/rt/atrac3p/ and src/rt/atrac3p_bridge.c contain the ATRAC3+ decoder and the HLE bridge used by the decode path.
- src/rt/mpeg.c covers MPEG/SAS/ATRAC-adjacent behavior maintained by the runtime.
- src/rt/h264_mf.c and src/rt/h264_null.c separate the Windows Media Foundation path from the host-neutral/test path.
- src/rt/savedata.c and filesystem code remain separate from media decoding even when a title loads media through guest I/O.

The source-owned selftests and the current [project status](https://github.com/Jstar269/nakagawa-recomp/blob/main/README.md#project-status) are more precise than a generic “audio works” claim. The fuller runtime has SAS/mixing, ATRAC3+, and audio-output paths, but sustained smooth HST audio is not accepted; rough/stuttering audio remains open in [issue #67](https://github.com/Jstar269/nakagawa-recomp/issues/67).

## Correctness layers

When a stream fails, separate:

1. guest API return values, buffer ownership, and error paths;
2. logical stream position versus physical ring-buffer location;
3. decoder priming, frame boundaries, and sample format;
4. scheduler/timing and callback behavior;
5. host output routing and device state.

A codec fixture may validate the decoder, while a production dispatch or title route is needed to establish PSP-visible API behavior. Keep proprietary streams and derived bytes local.

## Research links

- [PSP audio and media architecture](https://recomp.jaycast.net/research/psp-audio-and-media-architecture/)
- [ATRAC streaming state and ring buffers](https://recomp.jaycast.net/research/atrac-streaming-state-logical-stream-position-ring-buffers-and-decode-contracts/)
- [Nakagawa case study](https://recomp.jaycast.net/nakagawa-recomp-case-study/)

Next: [Verification and Testing](Verification-and-Testing) → [Debugging](Debugging).
