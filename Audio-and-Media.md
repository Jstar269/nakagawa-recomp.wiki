# Audio and Media

> Pointer page. The maintained docs are authoritative; this page does not restate them.

- **How audio output fits the runtime:** the runtime diagram and HLE section of [ARCHITECTURE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/ARCHITECTURE.md).
- **Per-subsystem state:** the "Audio output" and "Video / FMV / PSMF" rows of [COMPATIBILITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/COMPATIBILITY.md).
- **Decoder provenance:** the ATRAC3+ decoder is built from an FFmpeg subset. Its notices are in [NOTICE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/NOTICE.md) and [src/rt/atrac3p/PROVENANCE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/src/rt/atrac3p/PROVENANCE.md).
- **Work in the works (all open):** [#322](https://github.com/Jstar269/nakagawa-recomp/issues/322) (ATRAC3 voice lifecycle), [#302](https://github.com/Jstar269/nakagawa-recomp/issues/302) (MPEG YCbCr, color conversion and PCM semantics), [#279](https://github.com/Jstar269/nakagawa-recomp/issues/279) (PSMF decoded versus delivered frames and A/V timing) and [#286](https://github.com/Jstar269/nakagawa-recomp/issues/286) (running the guest PSMF player module).
