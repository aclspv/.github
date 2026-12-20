```
             _                
   __ _  ___| |___ _ ____   __
  / _` |/ __| / __| '_ \ \ / /
 | (_| | (__| \__ \ |_) \ V / 
  \__,_|\___|_|___/ .__/ \_/  
                  |_|
```

**an experimental compiler project: annotated C-family source in, SPIR-V out.**

`aclspv` compiles annotated C-family source into SPIR-V. The core is written
in strict ISO C90 to stay portable and stable, uses `clang-c` as its frontend,
and follows one rule for entry points: **the memory model picks the lane** —
the OpenCL memory model selects the OpenCL Kernel lane, and every other memory
model selects the Vulkan/shader lane.

The project is actively developed, and everything here exists to build, test,
or learn it.

## playground

Try `aclspv` in your browser, no install needed:

**[aclspv.talkischeap.work.gd](https://aclspv.talkischeap.work.gd)** — a static WebAssembly build of
`essential` (with libclang, SPIRV-Tools and SPIRV-Cross), running entirely on your machine.

- [compile](https://aclspv.talkischeap.work.gd/compile.html) — write annotated C, compile to
  SPIR-V, and inspect the module (disassembly, words, validation)
- [vfx](https://aclspv.talkischeap.work.gd/vfx.html) — write a fragment shader, compile it, and
  run it live on a WebGL2 canvas

## where the code lives

The home is a self-hosted **Forgejo** at
[talkischeap.work.gd/aclspv](https://talkischeap.work.gd/aclspv);
[GitHub](https://github.com/aclspv) and
[Codeberg](https://codeberg.org/aclspv) carry exact mirrors. File issues and
pull requests wherever you are — they all reach the same place.

## repositories

| repo | what it is | license |
| --- | --- | --- |
| [**essential**](https://github.com/aclspv/essential) | the compiler core: C-family + annotations → SPIR-V, strict C90, clang-c frontend, OpenCL Kernel / Vulkan shader lanes | Apache-2.0 WITH LLVM-exception |
| [**playground**](https://talkischeap.work.gd/aclspv/playground) | the browser playground: `essential` compiled to WebAssembly, with compile/inspect and live WebGL2 pages | GPL-3.0-or-later |
| [**aclspv**](https://github.com/aclspv/aclspv) | the main project repo | GPL-3.0-or-later |
| [**acli**](https://github.com/aclspv/acli) | global features for the CLI tools that are to come | GPL-3.0-or-later |
| [**LearnVulkan**](https://github.com/aclspv/LearnVulkan) | a study project walking through the Vulkan API from the ground up, in the spirit of LearnOpenGL — with `essential` as its shader language | GPL-3.0-or-later |
| [**SPIRV-Headers**](https://github.com/aclspv/SPIRV-Headers) | fork of KhronosGroup/SPIRV-Headers | Apache-2.0 |

## reading order

1. `essential` — what the compiler is, and the [`aclang`](https://github.com/aclspv/essential/blob/master/docs/aclang.adoc)
   annotation language it accepts.
2. [playground](https://aclspv.talkischeap.work.gd) — see it work in the browser.
3. `LearnVulkan` — the compiler exercised on real Vulkan code.
4. `acli` — where the command-line tools will live.

## support

`aclspv` is made in spare time and stays free. If it helps you — or you just
want to keep the lights on for the compiler — a coffee is always welcome:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/dalmurii)

https://ko-fi.com/dalmurii
