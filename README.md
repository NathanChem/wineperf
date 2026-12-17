# wineperf

Where a Windows program running under Wine or Proton spends its processor time, by module and by
function.

`perf` alone cannot say. Wine maps a PE module's sections as anonymous memory, so `perf report`
shows most samples as `[unknown]` (or under a `perf-<pid>.map` entry), and it does not read `.pdb`
symbols. `wineperf`:

1. samples the process with `perf record` (user-space samples, 997 Hz),
2. reads the process's memory map and each mapped PE file's header, and puts every sample back
   into the module whose image range contains it,
3. names the functions of every module that has a `.pdb`, with `llvm-symbolizer`.

It works at `kernel.perf_event_paranoid=2`, the default on most distributions: no root needed for
your own processes.

## Requirements

- Linux `perf`
- `llvm-symbolizer` (package `llvm`)
- Python 3

## Use

```sh
wineperf game.exe                 # 15 s of the process whose command line contains "game.exe"
wineperf 12345 -s 30              # by process id, 30 s
wineperf game.exe --pdb game.exe=build/release/game.pdb
wineperf game.exe --lines         # by function and source line
wineperf game.exe --tid 12399     # one thread only
wineperf --again wineperf-out/14-05-12 --inlines --top 60   # report a recording again
```

A `.pdb` that sits beside its module with the same name is found without `--pdb`.

Each run keeps `<time>.data` (perf's recording), `<time>.maps`, `<time>.threads` and the report
`<time>.txt` in `wineperf-out/` (or `-o DIR`), so a recording can be reported again with other
options, or with a `.pdb` you only found later.

## What the report looks like

```
17795 samples, about 17.8 s of one core's time

by module:
   77.3%  game-image.dll
   12.8%  engine.exe
    2.6%  vcruntime140.dll
    2.1%  libvulkan_radeon.so
    1.3%  libc.so.6

by thread:
    8.2%  main [110350]
    7.7%  worker [110337]

inside engine.exe (12.8% of all), named from build/release/engine.pdb:
   4.25%  copy_guarded
   1.35%  engine::draw::State::bind
   0.85%  engine::audio::submit
```

Modules without a `.pdb` are listed with their busiest addresses (`module.dll+0x1202b`), which is
enough to look them up in a disassembler.

## Limits

- Samples only: no call graphs. `perf`'s stack unwinding does not understand PE unwind data.
- Code that belongs to no file (a JIT, or a module loaded by hand into allocated memory) is
  reported as "anonymous memory" with its address range.
- A module's `.pdb` must be the one from the same build as the module.
