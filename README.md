# VIctory — RX 7900 XTX

An experimental fork of [VIctory](https://github.com/Marvisak/VIctory), a compatibility layer that runs the Xbox Series X|S version of GTA VI natively on Windows using game files provided by the user.

**This repository contains no game files, code or assets.** You need your own copy of the game.

## Goal

The main goal of this fork is to achieve a stable 30 FPS or higher on the AMD Radeon RX 7900 XTX with ray tracing disabled. Once that target is reached, the focus will shift toward improving frame rates, reducing frame times, and lowering overall memory usage.

The project focuses on porting rather than emulation: the title's renderer is patched so it behaves more like a native PC renderer, instead of having the compatibility layer watch and copy the console's shared memory every frame. Shaders are translated ahead of time into a versioned cache that is kept between builds.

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

The project previously measured around 280 ms per frame in the same scenes. The current bottleneck is the single thread that submits the title's work to the GPU, which takes about 40 ms per frame. The GPU itself needs about 36 ms and currently waits about 7 ms per frame with nothing queued.

## Memory Requirements

The current runs use about 30 GB of private system memory and 10.5 GB of VRAM. For now, 64 GB of system RAM is recommended. Memory usage and frame times depend heavily on the scene and settings.

## Renderer Patches

The renderer patches are disabled by default while they are being tested.

| Switch | What it does |
|---|---|
| VICTORY_PORT_CONSTANTS=1 | Lets the GPU read the title's 174 MB constants heap directly where the title writes it, removing uploads and fills |
| VICTORY_PORT_DESCRIPTORS=1 | Patches the title's descriptor-table stores to report the slots they write, instead of scanning around 600,000 slots every frame |
| VICTORY_PORT_CBV=1 | Lets translated shaders read constant buffers in place as raw bytes, reducing around 22,000 fills per frame to none |
| VICTORY_PORT_GUARD=1 | Shares the write guards' lock between faults and refreshes, with one claim per 64 KiB block; reduces title thread waits from about 29 ms to about 2 ms per frame |
| VICTORY_PORT_JOURNAL=1 | Requests heap records at the title's submit and splits journal notes into 64 parts with separate locks; reduces submit-thread waits |

## Other Options

| Switch | What it does |
|---|---|
| `--console series-s` | Uses the Series S profile: 1080p output, about 5 ms faster, and a softer image |
| `VICTORY_OUTPUT=1920x1080` | Makes the title render directly at that output size; on the Series X profile, it saves about 16 ms of GPU time |
| `VICTORY_FRAME_INTERVAL_MS=16.667` | Allows the title to go above 30 FPS; menus and videos can reach 60 FPS while the game clock remains correct |
| `VICTORY_AMBIENT_SETTLE` | Controls how quickly lighting settles after walking indoors; enabled by default with `250,3`, and `0` disables it |
| `VICTORY_TEXTURE_STORE=1` | Keeps converted textures between runs; currently costs about 8 ms per frame, so it is disabled by default |
| `VICTORY_KBM_GTA=1` | Enables optional GTA V PC-style keyboard and mouse controls through the stand-in controller |

## Keyboard and Mouse Controls

With `VICTORY_KBM_GTA=1`, the following mapping is available:

- `F2` or `` ` ``: toggles mouse look and automatically hides the cursor while locked
- `Esc`, `P`, or focus loss: unlocks the mouse and restores the cursor
- Left mouse button: RT
- Right mouse button: LT
- Middle mouse button or `C`: R3
- `Shift`: A
- `Space`: X
- `R`: B
- `F`: Y
- `Tab`: LB
- `Q`: RB
- `Ctrl`: L3
- `E`: D-pad Right
- `V`: View

Mouse sensitivity can be adjusted with `VICTORY_MOUSE_SENS`, which defaults to `1.0`. Vertical inversion can be enabled with `VICTORY_MOUSE_INVERT_Y=1`.

## Known Issues

- Trees, signs, and distant objects may flicker in some areas.
- Lighting can appear too bright or too dark after walking indoors.
- Rooms with little direct light may look too dark without ray tracing enabled.
- Textures can appear late while the game streams new areas.
- The first run after a new build may stutter while the driver creates pipelines.
- Recording a frame in-game can cause the game's watchdog to terminate the process.

## How to Run

You need Windows 10 or Windows 11 x64, a CPU with AVX2 support, a Direct3D 12 GPU with Shader Model 6.6 and mesh shaders, Rust, MSVC build tools, and your own copy of the game.

```powershell
git clone https://github.com/GoldManager2211/V1ct
cd V1ct
copy victory.example.toml victory.toml
cargo build --locked --profile diag -p victory --features diagnostics
scripts\play.ps1 -Exe <path to your game executable>
```

Before the first run, you can translate every shader and prepare pipelines ahead of time:

```powershell
target\diag\victory.exe shaders <path to shader archives>
target\diag\victory.exe warm --used
```

The launcher enables light device-removal diagnostics (DRED) by default with `-Build diag`. DRED requires `--features diagnostics`.

For a release build with DRED enabled:

```
-Build release -More @{VICTORY_D3D12_DRED='light'}
```

If something does not work, try the safe mode first:

```powershell
scripts\play.ps1 -Safe
```

To enable ray tracing:

```powershell
scripts\play.ps1 -RayTracing
```

## FSR 4 Support

For PC FSR 4.1.2, set `[paths].fidelityfx_dir` in `victory.toml` or `VICTORY_FIDELITYFX_DIR` to the folder containing AMD's signed `amd_fidelityfx_upscaler_dx12.dll`.

Use the DirectX 12 upscaler from AMD's FidelityFX SDK:

```
Kits/FidelityFX/signedbin
```

Example:

```powershell
scripts\play.ps1 -Exe <path> -Fsr4K quality
```

- `quality`: 2560 × 1440 input
- `balanced`: 2258 × 1270 input
- `performance`: 1920 × 1080 input

All three presets output 3840 × 2160.

AMD's SDK only offers FSR 4.1.2 for some GPUs. Where it is unavailable, the newest available FSR 3.1 version is used instead, and the log reports the provider. If neither version is available, the run stops before the game starts and reports the available versions.

## Hardware Selection

On hybrid-graphics systems, the runtime and offline pipeline checks prefer a high-performance adapter with Shader Model 6.6. The runtime logs the adapter name, PCI vendor and device IDs, and dedicated VRAM.

To select an adapter manually, set `VICTORY_D3D12_ADAPTER` to a zero-based DXGI index or part of the adapter's name.

Example:

```
-More @{VICTORY_D3D12_ADAPTER='NVIDIA'}
```

## Credits and License

This project is built on the work of many contributors.

- [Marvisak/VIctory](https://github.com/Marvisak/VIctory): the loader, runtime services, Direct3D 12 backend, and shader recompiler
- [fxceless/victory-fork](https://github.com/fxceless/victory-fork): the fork this project started from
- [DexNom/VIctory](https://github.com/DexNom/VIctory): ray tracing fixes, cube gradients, and sparse textures
- [Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD): ambient lighting ideas, pipeline workers, and related work
- [FQY55kai/ZJOU-VICTORY](https://github.com/FQY55kai/ZJOU-VICTORY)
- [myokex/victory-amd](https://github.com/myokex/victory-amd): page-view guard work and reads into title memory
- Geckomacabre and cxy0072019-sketch: texture read-back work
- [XCL](https://github.com/ivall/xcl): used as reference for understanding how the same title behaves under another compatibility layer

GitHub profile: [GoldManager2211](https://github.com/GoldManager2211)

License: [GPL-3.0-or-later](LICENSE)

This is an unofficial project and is not affiliated with, endorsed by, or supported by the game's developer or publisher. The repository does not include any game files, code, or assets. You'll need to provide your own copy of the game.
