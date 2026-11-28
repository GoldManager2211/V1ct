# VIctory — RX 7900 XTX

An experimental fork of [VIctory](https://github.com/Marvisak/VIctory), a compatibility layer that runs the Xbox Series X|S version of GTA VI natively on Windows using game files provided by the user.

**This repository contains no game files, code or assets.** You need your own copy of the game. It is not affiliated with or endorsed by the game's developer or publisher.

## Goal

The main goal of this fork is to achieve a stable 30 FPS or higher on the AMD Radeon RX 7900 XTX with ray tracing disabled. Once that target is reached, the focus will shift toward improving frame rates, reducing frame times, and lowering overall memory usage.

The project focuses on porting rather than emulation: the title’s renderer is patched so it behaves more like a native PC renderer, instead of having the compatibility layer watch and copy the console’s shared memory every frame. Shaders are translated ahead of time into a versioned cache that is kept between builds.

Ray tracing remains optional and is disabled by default. Visual quality comes after performance: texture pop-in and indoor lighting issues are the next areas being worked on.

## Current Status

The project is still experimental and under active development.

The measurements below come from one Windows 11 PC with an Intel i9-12900K, 64 GB of system RAM, and a Radeon RX 7900 XTX with 24 GB of dedicated video memory. Ray tracing was disabled for these runs.

| Configuration | Result |
|---|---|
| City street, Series S profile, renderer patches 1, 2, 5, 6, and 7 enabled | About 45 ms per frame, roughly 22 FPS |
| Same configuration, patches 1, 2, 5, and 6 | 45.6 ms per frame, p95 47 ms |
| Same configuration, patches 1, 2, and 5 | 47.3 ms per frame, roughly 21 FPS, p95 49 ms |
| Series X profile, patches 1 and 2 | About 53 ms per frame, roughly 19 FPS |
| Same scene before the patches | 57–75 ms per frame, roughly 13–17 FPS |

The project previously measured around 280 ms per frame in the same scenes. The current bottleneck is the single thread that submits the title’s work to the GPU, which takes about 40 ms per frame. The GPU itself needs about 36 ms and currently waits about 7 ms per frame with nothing queued.

## Memory Requirements

The current runs use about 30 GB of private system memory and 10.5 GB of VRAM. For now, 64 GB of system RAM is recommended. Memory usage and frame times depend heavily on the scene and settings.

## Renderer Patches

The renderer patches are disabled by default while they are being tested.

| Switch | What it does |
|---|---|
| VICTORY_PORT_CONSTANTS=1 | Lets the GPU read the title’s 174 MB constants heap directly where the title writes it, removing uploads and fills |
| VICTORY_PORT_DESCRIPTORS=1 | Patches the title’s descriptor-table stores to report the slots they write, instead of scanning around 600,000 slots every frame |
| VICTORY_PORT_CBV=1 | Lets translated shaders read constant buffers in place as raw bytes, reducing around 22,000 fills per frame to none |
| VICTORY_PORT_GUARD=1 | Shares the write guards’ lock between faults and refreshes, with one claim per 64 KiB block; reduces title thread waits from about 29 ms to about 2 ms per frame |
| VICTORY_PORT_JOURNAL=1 | Requests heap records at the title’s submit and splits journal notes into 64 parts with separate locks; reduces submit-thread waits |

## Other Options

| Switch | What it does |
|---|---|
| `--console series-s` | The Series S profile: 1080p output, about 5 ms faster, a softer picture |
| `VICTORY_OUTPUT=1920x1080` | The title renders to that output size itself (Series X profile; about 16 ms less card time) |
| `VICTORY_FRAME_INTERVAL_MS=16.667` | Lets the title go above 30 fps (menus and videos reach 60; the game's clock stays right) |
| `VICTORY_AMBIENT_SETTLE` | How fast light settles after walking indoors (on by default, `250,3`; `0` turns it off) |
| `VICTORY_TEXTURE_STORE=1` | Converted textures kept between runs (about 8 ms a frame for now: off) |
| `VICTORY_KBM_GTA=1` | Optional GTA V PC-style keyboard and mouse mapping on the stand-in pad: `F2` or `` ` `` (`~`) toggles mouse-look and auto-hides the cursor while locked (`Esc`/`P`/focus loss unlocks and restores it), LMB/RMB = RT/LT, MMB/`C` = R3, `Shift` = A, `Space` = X, `R` = B, `F` = Y, `Tab` = LB, `Q` = RB, `Ctrl` = L3, `E` = D-pad Right, `V` = View. Tune with `VICTORY_MOUSE_SENS` (default `1.0`) and `VICTORY_MOUSE_INVERT_Y=1` |

What is known to be wrong:

- Trees, signs and far objects flicker in the distance in some places.
- Lighting is too bright or too dark after walking indoors, until the title has run for a while; rooms with little direct light are too dark without `-RayTracing`.
- Textures of what just came into view appear late while the title streams.
- The first run of a new build stutters while the driver makes pipelines (`victory warm` makes them ahead).
- Recording a frame in the world makes the title's own watchdog end it.

## How to run it

You need Windows 10/11 x64, a CPU with AVX2, a Direct3D 12 GPU with shader model 6.6 and mesh shaders, Rust (the toolchain is pinned), the MSVC build tools, and your own dump of the title.

```powershell
copy victory.example.toml victory.toml      # then set your paths, outside this folder
cargo build --locked --profile diag -p victory --features diagnostics
scripts\play.ps1 -Exe <path of your copy's executable>
```

The launcher requests light device removal diagnostics (DRED) by default with `-Build diag`. DRED requires `--features diagnostics`. For a release binary built with that feature, request DRED with `-Build release -More @{VICTORY_D3D12_DRED='light'}`.

`scripts\play.ps1 -Safe` leaves out the newest, faster ways; try it first when something is wrong. `-RayTracing` turns the title's ray-traced indirect light on.

For PC FSR 4.1.2, set `[paths].fidelityfx_dir` in `victory.toml` or `VICTORY_FIDELITYFX_DIR` to the folder containing AMD's signed `amd_fidelityfx_upscaler_dx12.dll`.

On a hybrid-graphics PC, the runtime and offline pipeline checks prefer a high-performance adapter with Shader Model 6.6. The runtime logs its adapter name, PCI vendor and device IDs, and dedicated VRAM. Set `VICTORY_D3D12_ADAPTER` to a zero-based DXGI index or part of the adapter's name to select it explicitly.

Before the first run, ahead of time (both can be stopped and go on later):

```powershell
target\diag\victory.exe shaders <the shader archives>   # every shader translated, minutes
target\diag\victory.exe warm --used                     # pipelines earlier runs drew with, for a new driver or build
```

Commands, debugging switches and upstream's own description: [docs/README-fxceless.md](docs/README-fxceless.md). Every `VICTORY_...` switch is described in a comment where it is read.

## Credits

This is a tree of other people's work with more on top. The history is kept, and commits taken from elsewhere name the commit and its author.

- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and its contributors: the loader, the runtime services, the Direct3D 12 back end and the shader recompiler.
- **[fxceless/victory-fork](https://github.com/fxceless/victory-fork)**: the fork this one started from, and the people whose pull requests it carries.
- **[DexNom/VIctory](https://github.com/DexNom/VIctory)**: ray tracing fixes, cube gradients, sparse textures.
- **[Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD)**: the ambient light idea, pipeline workers, and work by romainhedouin.
- **[FQY55kai/ZJOU-VICTORY](https://github.com/FQY55kai/ZJOU-VICTORY)**.
- **[myokex/victory-amd](https://github.com/myokex/victory-amd)**: the guard over every view of a page (with Spexivus, joroyt and tightfall), and Joshua Odom's reads into title memory.
- **Geckomacabre** and **cxy0072019-sketch**: the texture read-back.
- **[XCL](https://github.com/ivall/xcl)** (GPL-2.0-only) was read for how the same title behaves under another layer; no code of it is here.

## License

GPL-3.0-or-later, as VIctory. See [LICENSE](LICENSE); the one file that is not covered is named in [docs/asset-policy.md](docs/asset-policy.md).
