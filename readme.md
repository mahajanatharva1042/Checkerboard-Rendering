# Checkerboard Rendering (CBR)

**Modular C++20 temporal checkerboard reconstruction core with an RDR2 (RAGE 8) reference adapter**
**Backends:** Vulkan *(live-validated in RDR2)* & DirectX 12 *(experimental, CI WARP-validated)*

<p align="center">
  <a href="https://github.com/mahajanatharva1042/Checkerboard-Rendering/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/mahajanatharva1042/Checkerboard-Rendering/build.yml?branch=main&style=flat-square&label=ci" alt="CI status"></a>
  <a href="https://github.com/mahajanatharva1042/Checkerboard-Rendering/releases"><img src="https://img.shields.io/github/v/release/mahajanatharva1042/Checkerboard-Rendering?style=flat-square&color=blue&label=release" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20x64-blue?style=flat-square" alt="Platform: Windows x64">
  <img src="https://img.shields.io/badge/API-Vulkan%20%7C%20DX12-green?style=flat-square" alt="API: Vulkan | DX12">
  <img src="https://img.shields.io/badge/validation-Khronos%200%20errors-brightgreen?style=flat-square" alt="Khronos Validation: 0 errors">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square" alt="License: MIT"></a>
  <a href="https://github.com/mahajanatharva1042/Checkerboard-Rendering"><img src="https://komarev.com/ghpvc/?username=mahajanatharva1042&repo=Checkerboard-Rendering&label=Repo%20Views&color=blue&style=flat-square" alt="Repo Views"></a>
</p>

CBR is a title-independent reconstruction core (`cbr.asi`, MinHook-based, zero external runtime dependencies — static CRT, no VC++ Redistributable, no network calls) with per-game adapters plugged underneath. The shipped reference adapter targets **Red Dead Redemption 2 / RAGE 8**: pre-tonemap HDR, depth, and motion-vector inputs captured from the stock FSR 2 path. **Offline single-player only** — see the [anti-cheat notice](#anti-cheat-notice) before installing.

<p align="center">
  <a href="docs/assets/CBR.gif">
    <img src="docs/assets/CBR.gif" alt="CBR Pipeline Architecture Showcase Video" width="100%">
  </a>
</p>
<p align="center"><em>1: ground truth (100% shaded) · 2: active checkerboard samples (50%) · 3: temporal history (previous 50%) · 4: reconstructed output (100%)</em></p>

---

## The Problem & Our Solution

Deferred open-world engines shade 100% of pixels every frame — a pixel-shader bottleneck at 1080p+. Checkerboard Rendering cuts active shading by ~50% via temporal reconstruction: each frame shades only pixels matching the active parity, `((x ^ y) & 1) == parity`, and motion-vector reprojection fills the rest from history. Parity flips every frame, disocclusions fall back to fresh spatial neighbours, and the result is full-resolution continuity for roughly half the pixel-shading cost — on standard GPU hardware, no proprietary AI lock-in.

## Backend Status

| Backend / Mode | Target Hardware | Status | Validation |
| :--- | :--- | :--- | :--- |
| **Vulkan — Tier 1 (2× MSAA CBR)** | Discrete GPUs (1440p / 4K) | **Stable** | Live RDR2 + Lavapipe CI (0 VUID errors) |
| **Vulkan — Tier 2 (Pre-Tonemap 1× Temporal)** | iGPUs / 1080p (e.g., Vega 7) | **Stable** | Live RDR2 + Lavapipe CI (0 VUID errors) |
| **DirectX 12 — Tier 2 (Pre-Tonemap 1× Temporal)** | Vega 7 (SM 6.2 FP16) / Pascal+ (SM 6.0 FP32) | **Experimental** | CI WARP + `ID3D12InfoQueue` (0 errors); live RDR2 pass pending |
| **DirectX 12 — Tier 1 (2× MSAA CBR)** | Discrete GPUs | **Fail-Open** | Guarded pending 1× → MSAA resolve PSO |

## Features

CBR exposes two tiers of the same pre-tonemap temporal reconstruction engine:

- **Tier 1 — 2× MSAA Checkerboard (Discrete GPUs, 1440p/4K):** True 50% checkerboard fragment shading via half-width 2× MSAA targets and subpixel reconstruction — maximizing pixel-shader savings where memory bandwidth is abundant.
  - Zero-copy cached views of the game's HDR color, depth, and velocity attachments where eligible (copy fallback otherwise).
  - Two mutually exclusive sampling strategies: viewport-shift jitter (Strategy A) or programmable sample locations (Strategy B, auto-fallback to A).
  - Stage 1 temporal resolve (variance-clipped history, spatial fallback on disocclusion) + Stage 2 guided present with bounded sharpening.
- **Tier 2 — Pre-Tonemap 1× Temporal (iGPUs / 1080p):** Built for bandwidth-limited iGPUs (like Radeon Vega 7) where stock FSR 2's multi-pass overhead costs more than a single-pass LDS temporal resolve, while keeping RAGE's pre-tonemap HDR, depth, and motion-vector inputs.
  - Intercepts the game's FSR 2 dispatch at variable ratios with a single 1× pass — no MSAA targets, no Stage 2 (`S2 = 0.00 ms`).
  - Catmull-Rom history filtering (bilinear auto-selected on UMA/APU in the DX12 path).
- **Both tiers:** FP16/FP32 shader variants selected by device capability (Vulkan float16 / DX12 SM 6.0 vs SM 6.2), right-side hotkey HUD (`F11`/`Insert` telemetry, `F9` DebugView 0–7), dual-stage GPU timing, fail-open design — any missing resource or format falls back to native rendering, never a crash.

Implementation details (hook lists, barrier aspects, tile sizes, UBO layouts, DX12 placed-heap/RootSig internals) live in [`docs/SHADER_PIPELINE_AND_MATH.md`](docs/SHADER_PIPELINE_AND_MATH.md), [`docs/VULKAN_HOOKING_GUIDE.md`](docs/VULKAN_HOOKING_GUIDE.md), and [`docs/DX12_IMPLEMENTATION.md`](docs/DX12_IMPLEMENTATION.md).

---

## Benchmarks

> Numbers below are filled from real `cbr.log` captures (60-second steady camera & pan, averaged). Replace every `TBD` cell before tagging a release — placeholders never ship in a tagged build.

- **Hardware:** AMD Ryzen 5 5600H / Radeon Vega 7 (16 GB DDR4) — Adrenalin `TBD`
- **Test Scene:** Valentine Main Street, 1080p, V-Sync Off, TAA Off (for CBR), Async Compute Off
- **Methodology:** 60-second steady camera & pan capture logged via `cbr.log`

| Mode | Avg FPS | 1% Low | Avg Frametime (ms) | Stage 1 GPU (ms) | Stage 2 GPU (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Native 1080p (Vulkan) | TBD (pending live capture) | TBD | TBD | — | — |
| Stock FSR 2 Balanced (Vulkan) | TBD (pending live capture) | TBD | TBD | — | — |
| CBR Tier 1 — 2× MSAA (Vulkan) | TBD (pending live capture) | TBD | TBD | TBD | TBD |
| CBR Tier 2 — Pre-Tonemap 1× (Vulkan) | TBD (pending live capture) | TBD | TBD | TBD | 0.00 (no Stage 2) |

Comparing Vulkan and DX12 side-by-side matters in RDR2 because average FPS and 1% low frame-time consistency often diverge significantly between the two APIs depending on GPU architecture — capture each backend separately.

## VRAM Footprint Breakdown

Computed from the actual formats/counts allocated in `src/render_target_manager.cpp` (quarter-res = ½×½ full-res; excludes descriptor heaps/driver padding). Vulkan totals follow the accounting in `RenderTargetManager::Initialize()` (asserted at 4K by `scripts/audit_verify.py`); DX12 totals are the placed-pool plan in `BuildDx12PoolPlan()`.

| Target | Vulkan Tier 1 (2× MSAA) | Vulkan Tier 2 (1×) | DX12 Pool Tier 1 | DX12 Pool Tier 2 |
| :--- | :---: | :---: | :---: | :---: |
| **1080p** (1920×1080) | 59.33 MiB | 51.42 MiB | 45.48 MiB | 39.55 MiB |
| **1440p** (2560×1440) | 105.47 MiB | 91.41 MiB | 80.86 MiB | 70.31 MiB |
| **4K** (3840×2160) | 237.30 MiB | 205.66 MiB | 181.93 MiB | 158.20 MiB |

What consumes it: full-res history ping-pong (`R11G11B10_FLOAT` color ×2 + `R32_FLOAT` depth ×2 — the dominant cost), quarter-res color/depth/velocity targets (×2 samples in Tier 1), and on Vulkan additionally the quarter-res `RGBA16F` swapchain guide and full-res `RGBA8` present output. The DX12 pool writes directly to history/game attachments, so it carries no guide/present copies — hence the smaller totals. All figures are MiB (`bytes / 1024²`); the 4K Vulkan Tier 1 total is 248,832,000 B exactly.

---

## Quick Start (Reference Adapter: RDR2)

1. Download **`cbr-release.zip`** from [Releases](https://github.com/mahajanatharva1042/Checkerboard-Rendering/releases) (verify with `SHA256SUMS.txt`).
2. Install `dinput8.dll` from the official [Script Hook RDR2](https://www.dev-c.com/rdr2/scripthookrdr2/) release next to `RDR2.exe` (RDR2 adapter only; future titles use their own loader).
3. Extract `cbr.asi`, `cbr.ini`, the full `shaders/` folder, and `presets/` next to `RDR2.exe`.
4. Pick a preset — copy-rename it over `cbr.ini`:
   - Discrete 1440p/4K: [`presets/cbr_2x_msaa.ini`](presets/cbr_2x_msaa.ini) — in-game `Resolution Scale = 1/2`, `MSAA = 2×`, `FSR 2 = Off`.
   - Vega 7 / 1080p iGPU: [`presets/fsr2_1x_igpu.ini`](presets/fsr2_1x_igpu.ini) — in-game `FSR 2 = Balanced/Performance`, `MSAA = Off`.
   - DirectX 12: set in-game Graphics API = DirectX 12 and `PreferredApi = D3D12` (or `Auto`) in `cbr.ini`, then use either profile; the DX12 backend arms fail-open and activates once attachments are captured (see [`docs/DX12_IMPLEMENTATION.md`](docs/DX12_IMPLEMENTATION.md)).
5. In-game settings: confirm Vulkan API (or DX12 per above), **`Async Compute = Off`** (ensures deterministic command-buffer barrier ordering) and **`TAA = Off`** (prevents double temporal jitter — CBR already owns temporal accumulation).
6. Launch **offline single-player** only. Press `F11` / `Insert` for HUD, `F9` to cycle `DebugView`:
   `0=Normal` · `1=Mask` · `2=Disocclusion` · `3=Motion` · `4=QuarterRaw` · `5=SpatialBaseline` · `6=RawStage1Hdr` · `7=SampleDiff`

---

## Known Limitations & Artifacts

- **Fine geometry & foliage shimmer:** Disabling TAA (required to avoid double temporal jitter) can leave thin geometry, wires, and dithered hair/foliage visibly shimmering during motion — a common failure mode in non-AI temporal upscalers.
- **Disocclusion halos on fast pans:** Rapid camera swings or moving foreground silhouettes temporarily uncover unshaded background pixels, causing 1–2 frames of spatial-fallback softening along trailing edges.
- **2× MSAA G-buffer overhead on iGPUs:** Pure Tier 1 checkerboard rendering relies on 2× MSAA render targets, whose extra G-buffer bandwidth can outweigh pixel-shading savings at 1080p on DDR4-bound iGPUs — which is why discrete 1440p/4K cards benefit most from Tier 1 while iGPUs should use Tier 2.
- **Transparent particles & alpha-tested effects:** Smoke, fire, and alpha-blended particles often lack per-pixel motion vectors, which can introduce brief trailing or pixelation in temporal history.
- **Anti-cheat notice:** see below — always remove `cbr.asi` and `dinput8.dll` before launching **Red Dead Online**.

## Anti-Cheat Notice

CBR's `CheckAntiCheatModules()` is a **best-effort, one-way safety latch**: if known anti-cheat or online-multiplayer modules/flags are detected, it latches `m_antiCheatBlocked`, disables CBR, and refuses hook installation for the rest of the process. It is a guardrail, **not a guarantee** — module detection can miss renamed or late-loading components, and no in-process check can make modding safe online. **Always physically delete `cbr.asi` and `dinput8.dll` from your game folder before launching Red Dead Online.**

---

## Build from Source

**Requirements:** Visual Studio 2022 (C++20), CMake ≥ 3.20, optional Vulkan SDK (`glslangValidator` + `dxc` for shader compilation).

```powershell
git clone https://github.com/mahajanatharva1042/Checkerboard-Rendering.git
cd Checkerboard-Rendering
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

Outputs: `build/bin/Release/cbr.asi`, `cbr.ini`, and `shaders/*.spv` (plus `.dxil` when `dxc` is available).

---

## Verification & CI

Every push/PR runs `.github/workflows/build.yml`:
- **`tests-and-shaders` (Ubuntu):** compiles all GLSL/HLSL SPIR-V variants (`glslangValidator`), runs the full CTest suite (core, engine ×3 modes, Vulkan headless on Mesa Lavapipe with **`VK_LAYER_KHRONOS_validation` = 0 errors**, shader-mapping) and `scripts/audit_verify.py` (incl. the 237.30 MiB 4K VRAM accounting).
- **`windows-syntax-check`:** MinGW-w64 C++20 `-Wall -Wextra -Wpedantic -Wshadow -Werror` over sources and tests.
- **`windows-release`:** Windows SDK `dxc.exe` DXIL matrix (SM 6.0 / SM 6.2 FP16 / temporal variants), headless **DX12 WARP pipeline test** (`cbr_dx12_warp`, D3D12 debug layer = **0 errors** required), MSVC Release static-CRT build, ZIP packaging (incl. `presets/`) + SHA-256 checksums, and auto-release on `v*` tags.

---

## Repository Layout

```text
Checkerboard-Rendering/
├── CMakeLists.txt             # Build & CTest configuration
├── cbr.ini                    # Default runtime configuration
├── presets/                   # cbr_2x_msaa.ini (discrete) · fsr2_1x_igpu.ini (iGPU)
├── include/cbr/               # Engine, config, hooks, jitter, RTM, pass, HUD, scanner
├── src/                       # Vulkan/FSR2/DX12 hooks, compute dispatch, logger, crash handler
├── shaders/                   # cbr_reconstruct, cbr_guided_present, cbr_temporal_1x,
│                              # cbr_hud_overlay, cbr_resolve_simple (GLSL + HLSL)
├── tests/                     # test_core, test_engine, test_vulkan_headless, test_dx12_pipeline (WARP), check_shader_mapping.py
├── scripts/audit_verify.py    # Coverage, format legality & VRAM arithmetic verification
├── vendor/minhook/            # Vendored MinHook x64 library
├── docs/                      # Specs, architecture, hardware guides, audit logs & showcase image
└── .github/workflows/build.yml
```

## Documentation

| Topic | File |
|---|---|
| Docs Hub | [`docs/README.md`](docs/README.md) |
| Shader Math & Strategy A Proof | [`docs/SHADER_PIPELINE_AND_MATH.md`](docs/SHADER_PIPELINE_AND_MATH.md) |
| Vulkan Hooking Guide | [`docs/VULKAN_HOOKING_GUIDE.md`](docs/VULKAN_HOOKING_GUIDE.md) |
| Configuration & Troubleshooting | [`docs/CONFIGURATION_AND_TROUBLESHOOTING.md`](docs/CONFIGURATION_AND_TROUBLESHOOTING.md) |
| Testing & CI Guide | [`docs/TESTING_AND_CI_GUIDE.md`](docs/TESTING_AND_CI_GUIDE.md) |
| Audit Resolution Log | [`docs/AUDIT_RESOLUTION_LOG.md`](docs/AUDIT_RESOLUTION_LOG.md) |
| DirectX 12 Backend Report | [`docs/DX12_IMPLEMENTATION.md`](docs/DX12_IMPLEMENTATION.md) |
| AMD Vega 7 Tuning | [`docs/AMD_VEGA_OPTIMIZATION.md`](docs/AMD_VEGA_OPTIMIZATION.md) |
| Hardware & Report | [`HARDWARE.md`](HARDWARE.md) · [`REPORT.md`](REPORT.md) · [`CHECKERBOARD.md`](CHECKERBOARD.md) |

## Contributing & License

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Released under the [MIT License](LICENSE).

*Disclaimer: Fan-made, offline-only research project. Not affiliated with Rockstar Games, Take-Two Interactive, AMD, or NVIDIA.*
