# Architecture

Nakagawa's implemented pipeline turns a user-supplied PSP executable/module into a native host program. The code, tests, Makefile, and current public source are authoritative when prose disagrees.

## Pipeline

    user-supplied decrypted ELF/PRX
                 |
                 v
      prxload.py -> rebased/relocated guest image
                 |
        imports.py + analyze.py
        NID mapping + function/CFG metadata
                 |
                 v
             codegen.py
             MIPS/VFPU -> generated C
                 |
                 v
             GNU Make
       generated C + native runtime
                 |
                 v
              host executable
                 |
                 v
        runtime/HLE + GE + audio + I/O
                 |
                 v
             SDL3/Vulkan host

The input is a local lawful prerequisite, not a repository artifact. The pipeline is intentionally split: offline analysis and translation produce generated source; the native runtime supplies guest state, memory, scheduling, HLE services, and host backends.

## Major boundaries

- tools/prxload.py rebases modules, applies supported relocations, and builds a flat guest image.
- tools/imports.py reconstructs PSP import/NID information used by codegen and HLE dispatch.
- tools/analyze.py discovers functions and control-flow metadata.
- tools/codegen.py translates guest MIPS/VFPU instructions into C operating on the shared CpuState ABI.
- GNU Make compiles generated translation units with the native runtime.
- src/rt/ executes the guest translation and implements compatibility services.
- src/ref/ is a separate reference interpreter used by verification; it is not linked into the normal game executable.

The generated-source boundary is deliberate. build/<game>/*_recomp*.c is reproducible output and must not be hand-edited. The number of chunks depends on the discovered function count and FUNCS_PER_CHUNK.

## Shared guest state

src/rt/recomp.h defines the load-bearing CpuState structure: general registers, HI/LO, PC and delay-slot state, FPU/VFPU registers and control state, modeled status, and runtime bookkeeping. Generated code and runtime consumers must agree on this ABI; a layout change requires coordinated updates and focused regression coverage.

## Runtime handoff

After compilation, the host executable enters the runtime driver. Guest calls cross into registered NID/HLE handlers, scheduler and memory helpers, and the graphics/audio/filesystem/input backends. A successful local route shows that this implementation path executed; it is not by itself proof of PSP hardware behavior.

For generalized platform theory, read [Static Recompilation Architecture](https://recomp.jaycast.net/static-recompilation-architecture/), [PSP Executable Model](https://recomp.jaycast.net/psp-executable-model/), and the [Build a PSP Static Recompiler course](https://recomp.jaycast.net/build-a-psp-static-recompiler/).

Next: [Static Recompiler](Static-Recompiler) → [Runtime and HLE](Runtime-and-HLE).