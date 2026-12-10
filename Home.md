# Hydrogen Wiki

Hydrogen is a high performance, hardware-aware mod for Minecraft supporting **Fabric, Quilt, Forge, and NeoForge**. Hydrogen probes host CPU topology, GPU VRAM, display refresh rate, and settled frame times at runtime to derive machine-specific budgets.

---

## Contents

- [Supported Versions & Requirements](#supported-versions--requirements)
- [How Auto-Calibration Works](#how-auto-calibration-works)
- [Subsystems](#subsystems)
- [Commands & In-Game UI](#commands--in-game-ui)
- [Configuration Reference](#configuration-reference)
- [Mod Compatibility](#mod-compatibility)
- [Recommended JVM Flags](#recommended-jvm-flags)
- [Troubleshooting & Bug Reports](#troubleshooting--bug-reports)

---

## Supported Versions & Requirements

Drop the single jar matching your loader and Minecraft version into `mods/`. No external library mod (Fabric API, QSL, Cloth Config, or YACL) is required.

| Minecraft | Fabric | Quilt | Forge | NeoForge | Java |
|---|---|---|---|---|---|
| **26.3** | `0.19.3+` | `0.30.1+` | `66.1+` | `26.3+` | 25 |
| **26.2** | `0.19.3+` | `0.30.1+` | `65.1+` | `26.2+` | 25 |
| **26.1 – 26.1.2** | `0.19.3+` | `0.30.1+` | `64.1+` (26.1.2) | `26.1.2+` | 25 |
| **1.21.11** | `0.16.0+` | `0.26.0+` | `61.2+` | `21.11+` | 21 |
| **1.21 – 1.21.1** | `0.16.0+` | `0.26.0+` | `52.1+` (1.21.1) | `21.1+` | 21 |
| **1.20 – 1.20.4** | `0.16.0+` | `0.26.0+` | `47.4+` (1.20.1) | Use Forge 1.20.1 jar | 17 |

### Client vs. Dedicated Server

- **Client:** All rendering, culling, DRS + CAS, VRAM management, CPU affinity/governor, idle power saving, audio pool protection, HUD, and diagnostics.
- **Dedicated Server:** Dynamic simulation distance, bit-exact Voronoi biome lookup, quadrant-folded trig LUT, bounded NBT string deduplication, thread affinity/governor, GC telemetry/coordination, and opt-in passive mob AI / idle hopper throttling.

---

## How Auto-Calibration Works

When joining a world, Hydrogen runs a four-stage calibration sequence rather than sampling cold JIT/chunk-loading frames:

1. **Warmup (`calibration.warmupSeconds=3.0`):** Discards initial chunk-load and JIT compilation spikes.
2. **Settling (`calibration.maxSettleSeconds=15.0`, `calibration.settleCv=0.22`):** Waits until frame-time variance settles below a coefficient of variation of `0.22` (or until the max settle window expires).
3. **Sampling (`calibration.seconds=5.0`):** Computes target frame time and tolerance budgets from the settled baseline, display refresh rate, and detected hardware tier.
4. **Post-Warmup Recalibration (`calibration.recalibrateAfterSeconds=45.0`):** Runs one silent verification pass after 45 seconds of play once JIT Tier-4 compilation and chunk caches have stabilized.

The resulting baseline is fingerprinted against the current hardware and saved to `config/hydrogen-baseline.properties` (`calibration.persistBaseline=true`) so future launches start calibrated immediately. Run `/hydrogen benchmark reset` to clear the saved baseline and recalibrate.

---

## Subsystems

### Dynamic Resolution Scaling (DRS) & FidelityFX CAS

Under sustained GPU or VRAM pressure, Hydrogen renders the 3D world at a reduced internal scale (default floor `drs.minScale=0.70`) and upscales with single-pass **AMD FidelityFX CAS** before drawing the HUD, text, and menus at native resolution.

- **Backends:** OpenGL 3.2 (`1.20.x`–`1.21.1`), Blaze3D (`1.21.11`–`26.2`), and Vulkan RenderPearl (`26.3`).
- **Automatic Fallbacks:** Falls back to a filtered blit if shader compilation fails; pauses automatically when **Fabulous** graphics, post-processing effects, or **Iris/Oculus** shader packs are active.
- **Bottleneck Guard:** When frames are CPU-bound rather than GPU-bound, Hydrogen leaves resolution at `100%` and throttles CPU-side budgets instead.

### Bottleneck Split & Activity Profiles

- **CPU/GPU Split (`governor.bottleneck.enabled=true`):** Separates CPU work time from GPU/present wait (using non-blocking `GL_TIME_ELAPSED` queries where supported) so GPU scaling is never triggered by a CPU bottleneck.
- **Activity Profiles (`profile.activity.enabled=true`):** Classifies gameplay into `Still`, `Explore`, `Combat`, `Flight`, and `Chunks`. Stationary building locks native resolution; combat locks out proactive GC triggers (`gc.combatLockoutMs=6000`).

### Culling, Particles & Ambient Ticks

- **Voxel Occlusion Culling (`cull.occlusion.enabled=true`):** Zero-allocation 3D Amanatides-Woo DDA raymarcher testing the bounding-box center plus 4 padded corners against full opaque blocks before culling entities, block entities, or particles beyond `cull.occlusion.minDistance=6.0`.
- **Depth-2 Leaf Culling (`cull.leaves.enabled=true`):** Culls interior leaf faces only when surrounded at depth 2, preserving two intact canopy layers so trees never look hollow.
- **Sub-Pixel & Shadow Culling (`cull.subpixel.enabled=true`, `cull.shadows.enabled=true`):** DPI-aware screen-space culling for tiny distant entities/block entities and distant entity ground shadows.
- **Adaptive Particle Budget & Physics Culling (`particle.budget.enabled=true`, `particle.cullPhysics=true`):** Scales particle budgets under load and skips off-screen particle physics behind the camera.
- **Ambient `animateTick` Thinning (`world.animateTick.enabled=true`):** Thins distant decorative block ticks in the outer radius without affecting gameplay ticks.

### CPU Affinity, Frequency Governor & Idle Control

- **Topology Detection:** Reads physical cores, SMT siblings, and cache domains via `GetLogicalProcessorInformationEx` (Windows), sysfs (Linux), or sysctl (macOS).
- **Thread Pinning (`cpu.affinity.enabled=true`):** Pins the render/server thread to a single cache domain and sweeps background worker threads off those physical cores and SMT siblings.
- **Frequency Boost (`cpu.governor.enabled=true`):** Requests elevated performance states under load on AC power only. Persists the original power state to `config/hydrogen-restore.state` so crashes or forced kills restore the OS plan cleanly on next launch.
- **Idle & Battery Saver (`idle.enabled=true`, `idle.batterySaver=true`):** Caps FPS when minimized (`5`), unfocused (`15`), or paused (`30`), pauses background chunk meshing while idle (`idle.pauseMeshing=true`), and enforces stricter limits on battery power.

### GC Safety & Memory Management

- **Collector-Aware Policy (`gc.enabled=auto`):** Inspects the active GC and HotSpot VM flags at startup. Hydrogen **never** calls `System.gc()` on stop-the-world collectors unless `-XX:+ExplicitGCInvokesConcurrent` is enabled (stays in reporting-only mode otherwise).
- **Post-GC Old Gen Monitoring:** Evaluates true post-GC Old Gen occupancy rather than Young Gen allocation churn.
- **STW Circuit Breaker:** Automatically disables active GC coordination for the rest of the session if a triggered sweep ever stalls longer than `50 ms`.
- **VRAM Eviction (`vram.enabled=true`):** Releases idle GPU textures under VRAM pressure and can temporarily trim render distance (`vram.trimRenderDistance=true`) without overwriting `options.txt`.
- **NBT String Deduplication (`mem.dedupStrings=true`):** Lock-free, bounded 4096-slot interning pool for repeated NBT tag keys/strings.

### Math, Audio & Server Optimizations

- **Bit-Exact Fast Paths (`math.fastBiome=true`, `math.fastTrig=true`):** Early-pruned Voronoi biome lookup and a 64 KB quadrant-folded sine/cosine lookup table.
- **OpenAL Sound Pool Protection (`audio.enabled=true`):** Protects the 247-voice OpenAL pool from saturation by culling distant low-priority sounds above `75%` occupancy.
- **Dynamic Simulation Distance (`sim.dynamic.enabled=true`):** Scales server simulation distance down toward `sim.dynamic.minDistance=5` when MSPT exceeds `sim.dynamic.targetMspt=42.0`, restoring it once load drops (never mutates `options.txt`).
- **Opt-In Throttling (Off by Default):** `ai.throttle.enabled=false` (distant passive mob AI) and `hopper.throttle.enabled=false` (idle hopper scans). Both are disabled by default to preserve vanilla redstone and farm parity.

---

## Commands & In-Game UI

Open the native 5-tab configuration screen via **Mod Menu** (Fabric/Quilt) or `/hydrogen config` (all loaders). All commands accept `/hydrogen` or `/hy`.

| Command | Description |
|---|---|
| `/hydrogen config` | Open the native in-game configuration screen |
| `/hydrogen status` | Show live FPS, 1% low, frame pacing score, DRS/CAS scale, VRAM, CPU, GC, culling, and MSPT |
| `/hydrogen hud [on\|off\|pos]` | Toggle or move the corner Mini-HUD (`top_left`, `top_right`, `bottom_left`, `bottom_right`) |
| `/hydrogen memory` | Show GC collector mode, post-GC Old Gen %, allocation rate (MB/s), and pause stats |
| `/hydrogen stutters [clear]` | List recent frame hitches with root-cause attribution (GC, VRAM, server tick, DRS, chunk burst) |
| `/hydrogen doctor` | Inspect live JVM/GC/VRAM configuration and output tailored, Java-version-accurate JVM flags |
| `/hydrogen report` | Generate an anonymized Markdown bug report to clipboard and `config/hydrogen-report.md` |
| `/hydrogen compat` | Display detected mods, compatibility status, and stepped-aside hooks |
| `/hydrogen benchmark [reset]` | Re-run settled calibration (`reset` deletes `config/hydrogen-baseline.properties` first) |
| `/hydrogen toggle <feature>` | Toggle a subsystem for the current session without editing `config/hydrogen.properties` |
| `/hydrogen reload` | Hot-reload `config/hydrogen.properties` from disk |

Hydrogen also appends a compact telemetry line to the right side of the F3 overlay (`hud.f3.enabled=true`), with an optional second detail line (`hud.f3.detailed=true`).

---

## Configuration Reference

All settings are stored in `config/hydrogen.properties`. Keys set to `auto` resolve dynamically from measured hardware and calibration data; replacing `auto` with a concrete value pins that setting manually.

### Master & Calibration

| Key | Default | Description |
|---|---|---|
| `enabled` | `true` | Master switch for Hydrogen |
| `log.verbose` | `false` | Verbose diagnostic logging |
| `calibration.enabled` | `true` | Run automatic frame-time calibration on world join |
| `calibration.warmupSeconds` | `3.0` | Initial warmup window discarded before settling |
| `calibration.maxSettleSeconds` | `15.0` | Max wait for frame-time variance to settle |
| `calibration.settleCv` | `0.22` | Target coefficient of variation for settled frames |
| `calibration.seconds` | `5.0` | Sampling duration after settling |
| `calibration.recalibrateAfterSeconds` | `45.0` | Silent post-warmup verification pass delay |
| `calibration.persistBaseline` | `true` | Persist hardware-fingerprinted baseline across launches |
| `calibration.recalibrateOnResize` | `true` | Recalibrate after window/display resolution changes |
| `target.frameTimeMs` | `auto` | Target frame time budget in milliseconds |
| `target.toleranceFactor` | `auto` | Headroom multiplier before throttling/scaling engages |

### Rendering, DRS & VRAM

| Key | Default | Description |
|---|---|---|
| `drs.enabled` | `true` | Enable Dynamic Resolution Scaling |
| `drs.minScale` | `0.70` | Minimum 3D internal resolution scale (`0.50`–`1.0`) |
| `drs.maxScale` | `1.0` | Maximum 3D internal resolution scale |
| `drs.step` | `auto` | Scale adjustment step size |
| `drs.vramHighPercent` | `auto` | VRAM occupancy threshold that triggers DRS pressure |
| `drs.recoverySeconds` | `3.0` | Sustained headroom required before scaling back up |
| `drs.linearUpscale` | `true` | Use linear filtering when blitting scaled targets |
| `drs.cas.enabled` | `true` | Enable AMD FidelityFX CAS sharpening pass |
| `drs.cas.sharpness` | `auto` | CAS sharpening intensity (`0.0`–`1.0` or `auto`) |
| `drs.allowNewBlaze3d` | `true` | Allow DRS on Blaze3D (`1.21.11`–`26.2`) |
| `drs.allowWithSodium` | `auto` | Allow DRS alongside Sodium (`auto`, `true`, `false`) |
| `drs.spikeGuard` | `true` | Ignore single-frame spikes when computing DRS scale |
| `vram.enabled` | `true` | Monitor VRAM pressure and evict idle textures |
| `vram.evictAtPercent` | `auto` | VRAM % threshold to start evicting idle textures |
| `vram.releaseTargetPercent` | `auto` | VRAM % target to stop eviction |
| `vram.textureIdleSeconds` | `auto` | Seconds before an unused texture is eligible for eviction |
| `vram.trimRenderDistance` | `true` | Temporarily cap render distance under severe VRAM pressure |

### CPU, Governor, Profiles & Idle

| Key | Default | Description |
|---|---|---|
| `cpu.affinity.enabled` | `true` | Pin render/server threads and sweep background workers |
| `cpu.affinity.renderCores` | `auto` | Explicit core count/mask for render domain |
| `cpu.affinity.pinBackground` | `true` | Restrict worker pools off render cores and SMT siblings |
| `cpu.priority.native` | `true` | Elevate render/server thread priority via OS APIs |
| `cpu.priority.fallbackToJvm` | `true` | Fall back to `Thread.setPriority` if native call fails |
| `cpu.governor.enabled` | `true` | Boost CPU performance state under load (AC power only) |
| `cpu.governor.allowPowerPlanSwitch` | `auto` | Allow temporary OS power-plan switching on AC |
| `cpu.governor.spinHintFallback` | `true` | Use spin-wait hints where OS governor control is unavailable |
| `cpu.governor.minDwellMs` | `auto` | Minimum dwell time between governor state transitions |
| `governor.bottleneck.enabled` | `true` | Enable CPU vs. GPU bottleneck separation |
| `governor.cpuThrottle.enabled` | `true` | Throttle CPU-side budgets on CPU-bound frames |
| `profile.activity.enabled` | `true` | Adapt behavior to gameplay activity (`Still`/`Combat`/`Flight`/etc.) |
| `idle.enabled` | `true` | Enable FPS caps and power saving when idle |
| `idle.minimizedFps` | `5` | FPS cap while window is minimized |
| `idle.unfocusedFps` | `15` | FPS cap while window is unfocused |
| `idle.pausedFps` | `30` | FPS cap while pause screen is open |
| `idle.throttleOnPause` | `true` | Apply `idle.pausedFps` on the pause screen |
| `idle.pauseMeshing` | `true` | Pause background chunk meshing while unfocused/minimized |
| `idle.batterySaver` | `true` | Enforce stricter caps while running on battery |
| `idle.batteryUnfocusedFps` | `10` | Unfocused FPS cap on battery power |
| `idle.batteryActiveFps` | `0` | Optional active FPS cap on battery (`0` = uncapped) |

### Culling, Chunks, Particles & Audio

| Key | Default | Description |
|---|---|---|
| `cull.occlusion.enabled` | `true` | Enable 3D DDA opaque-block occlusion culling |
| `cull.occlusion.minDistance` | `6.0` | Minimum distance in blocks before occlusion tests run |
| `cull.subpixel.enabled` | `true` | Enable DPI-aware sub-pixel entity/block-entity culling |
| `cull.subpixel.minPixels` | `auto` | Minimum projected pixel size before culling |
| `cull.subpixel.minDistance` | `auto` | Minimum distance before sub-pixel culling applies |
| `cull.blockEntities.enabled` | `true` | Apply culling to block entities |
| `cull.leaves.enabled` | `true` | Enable depth-2 interior leaf face culling |
| `cull.leaves.sameTypeOnly` | `true` | Only cull interior faces between identical leaf block types |
| `cull.shadows.enabled` | `true` | Cull distant entity ground shadows |
| `cull.shadows.maxDistance` | `auto` | Maximum distance to render entity ground shadows |
| `chunk.cone.enabled` | `true` | Prioritize chunk builds inside the forward view cone |
| `chunk.cone.degrees` | `60` | Forward view cone half-angle in degrees |
| `chunk.cone.behindPenalty` | `auto` | Priority penalty for chunks behind the camera |
| `chunk.cone.deferBehind` | `true` | Defer behind-camera chunk rebuilds under frame pressure |
| `particle.cullPhysics` | `true` | Skip off-screen particle physics ticks |
| `particle.cullBehindOnly` | `true` | Restrict physics culling to particles behind the camera |
| `particle.minCullDistance` | `auto` | Minimum distance before particle culling engages |
| `particle.budget.enabled` | `true` | Enable adaptive particle spawn budgeting |
| `particle.budget.max` | `auto` | Maximum active particle budget |
| `particle.cullRender` | `true` | Cull occluded/off-screen particle rendering |
| `world.animateTick.enabled` | `true` | Thin outer-radius ambient block `animateTick` calls |
| `audio.enabled` | `true` | Protect OpenAL sound pool from saturation |
| `audio.poolSize` | `247` | Expected OpenAL source pool size |
| `audio.pressureAt` | `0.75` | Pool occupancy ratio where distant culling begins |
| `audio.cullDistance` | `auto` | Distance threshold for low-priority sound culling |

### GC, Memory, Math, Server, Compatibility & Diagnostics

| Key | Default | Description |
|---|---|---|
| `gc.enabled` | `auto` | Collector-aware GC coordination (`auto`, `true`, `false`) |
| `gc.heapTriggerPercent` | `auto` | Post-GC Old Gen % trigger threshold |
| `gc.minIntervalSeconds` | `auto` | Minimum cooldown between concurrent GC hints |
| `gc.combatLockoutMs` | `6000` | Suppress GC hints for this duration after combat activity |
| `gc.allowOnScreenOpen` | `true` | Allow opportunistic concurrent GC when opening pause/menus |
| `gc.allowWhileIdle` | `auto` | Allow opportunistic concurrent GC while idle |
| `mem.dedupStrings` | `true` | Bounded 4096-slot NBT string deduplication pool |
| `math.fastBiome` | `true` | Bit-exact early-pruned Voronoi biome lookup |
| `math.fastTrig` | `true` | Quadrant-folded 64 KB sine/cosine lookup table |
| `sim.dynamic.enabled` | `true` | Dynamically scale simulation distance under sustained MSPT load |
| `sim.dynamic.minDistance` | `5` | Minimum simulation distance floor |
| `sim.dynamic.targetMspt` | `42.0` | Target server MSPT threshold before scaling down |
| `ai.throttle.enabled` | `false` | Opt-in: throttle distant passive mob AI ticks |
| `ai.throttle.distance` | `48` | Distance in blocks for passive mob AI throttling |
| `ai.throttle.interval` | `4` | Tick interval for throttled passive mobs |
| `hopper.throttle.enabled` | `false` | Opt-in: throttle empty/idle hopper transfer scans |
| `hopper.throttle.interval` | `4` | Tick interval for throttled idle hoppers |
| `compat.autoResolve` | `true` | Automatically step aside on overlapping hooks from other mods |
| `compat.ignoreConflictGuard` | `false` | Force-enable stepped-aside hooks (not recommended) |
| `compat.disableDrsOnVulkan` | `true` | Disable OpenGL DRS hooks when VulkanMod is present |
| `hud.overlay.enabled` | `false` | Show corner Mini-HUD with frametime sparkline |
| `hud.overlay.position` | `top_left` | Mini-HUD corner (`top_left`, `top_right`, `bottom_left`, `bottom_right`) |
| `hud.overlay.keybind` | `none` | Optional keybind to toggle Mini-HUD |
| `hud.f3.enabled` | `true` | Show compact Hydrogen status line on the F3 screen |
| `hud.f3.detailed` | `false` | Show extended second Hydrogen telemetry line on F3 |
| `diagnostics.stutterLog.enabled` | `false` | Log frame hitches to disk/buffer for `/hydrogen stutters` |
| `diagnostics.stutterLog.thresholdMs` | `auto` | Frame-time threshold in ms to classify a stutter |

---

## Mod Compatibility

At pre-launch, `CompatRegistry` and `HydrogenMixinPlugin` inspect loaded mods and step aside **only** on overlapping hooks while keeping all non-overlapping subsystems active. Run `/hydrogen compat` in-game to verify active resolutions.

| Mod(s) | Status | Behavior |
|---|---|---|
| **Sodium / Embeddium / Rubidium / Xenon / Magnesium** | Adapted | Defers chunk ordering, chunk deferral, idle mesh pause, and leaf culling to Sodium; keeps CPU pinning, GC, DRS+CAS, VRAM, and entity/particle culling active |
| **Iris / Oculus** | Compatible | DRS and CAS pause automatically while a shader pack is active and resume when shaders are turned off |
| **VulkanMod** | Conflict Resolved | Disables OpenGL framebuffer, DRS/CAS, VRAM, chunk, and leaf hooks; keeps CPU, GC, culling, and simulation active |
| **Gap (RenderPearl Shaders)** | Conflict Resolved | Disables Hydrogen DRS and CAS so Gap owns RenderPearl render target sizing |
| **Distant Horizons** | Conflict Resolved | Disables viewport DRS so LOD depth buffers remain aligned with terrain |
| **OptiFine / OptiFabric** | Conflict Resolved | Disables conflicting rendering/chunk/leaf/shadow/particle-render mixins; keeps CPU, GC, audio, and simulation active |
| **Resolution Control / DynRes / Polypheides** | Conflict Resolved | Disables Hydrogen DRS and CAS to avoid competing framebuffer scalers |
| **Nvidium** | Adapted | Defers terrain chunk meshing to Nvidium |
| **EntityCulling** | Adapted | Defers wall-occlusion raytracing to EntityCulling; keeps sub-pixel culling active |
| **MoreCulling / CullLeaves / FastLeaves** | Adapted | Defers leaf face culling |
| **Polytone** | Adapted | Defers `QuadParticleGroup` frustum hook; keeps particle budget and physics culling active |
| **Dynamic FPS / FPS Reducer / IdleFPS** | Adapted | Defers idle FPS caps and idle mesh pause; CPU boost still releases when unfocused |
| **FerriteCore / ModernFix** | Adapted | Defers NBT string deduplication |
| **Lithium / Radium / Canary / RoadRunner** | Adapted | Defers biome/trig math and hopper hooks; keeps CPU, GC, and client features active |
| **ServerCore / DynamicView / VMP** | Adapted | Defers dynamic simulation distance |
| **ImmediatelyFast, Sodium Extra, Fabrishot, C2ME, Ixeris, Spark, BetterF3** | Compatible | Runs cleanly alongside with zero overlapping hooks (Spark samplers are exempt from worker affinity sweeping; C2ME workers are kept off render cores) |

Missing bytecode targets or unexpected runtime hook exceptions are isolated by per-feature circuit breakers so a single hook failure cannot crash the game.

---

## Recommended JVM Flags

Run `/hydrogen doctor` in-game to generate exact flags tailored to your Java version, CPU thread count, and RAM. As a general baseline:

### Java 25+ (Minecraft 26.x) — Tuned G1GC

```text
-Xms4G -Xmx4G -XX:+UseG1GC -XX:+ExplicitGCInvokesConcurrent -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=35 -XX:+UseCompactObjectHeaders -XX:+AlwaysPreTouch
```

> **Note:** On Java 25+, `-XX:+UseCompactObjectHeaders` (JEP 519) is a standard product flag and does **not** require `-XX:+UnlockExperimentalVMOptions`.

### Java 21 (Minecraft 1.21.x) / Java 17 (Minecraft 1.20.x) — Tuned G1GC

```text
-Xms4G -Xmx4G -XX:+UseG1GC -XX:+ExplicitGCInvokesConcurrent -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=35 -XX:+AlwaysPreTouch
```

### Large Modpacks (>10 GB Heap) — Generational ZGC

- **Java 24+:** `-Xms12G -Xmx12G -XX:+UseZGC -XX:+AlwaysPreTouch` (add `-XX:+UseCompactObjectHeaders` on Java 25+; do **not** pass `-XX:+ZGenerational`, which was removed in Java 24).
- **Java 21–23:** `-Xms12G -Xmx12G -XX:+UseZGC -XX:+ZGenerational -XX:+AlwaysPreTouch`.

Always set `-Xms` equal to `-Xmx` to prevent mid-game heap-resize hitches.

---

## Troubleshooting & Bug Reports

### Common Checks

- **GC status says "reporting-only":** Your JVM is using G1GC without `-XX:+ExplicitGCInvokesConcurrent` (or has `-XX:+DisableExplicitGC` set). Hydrogen intentionally refuses to trigger stop-the-world `System.gc()` pauses. Add `-XX:+ExplicitGCInvokesConcurrent` or run `/hydrogen doctor`.
- **DRS is not engaging:** Check `/hydrogen status`. DRS stays at `100%` when frames are CPU-bound, when you are standing still (`Still` activity profile), or when Fabulous graphics, post-effects, Iris shaders, Distant Horizons, or VulkanMod are active.
- **Visual artifacts or driver issues with DRS/CAS:** Disable CAS first (`/hydrogen toggle cas` or `drs.cas.enabled=false`) to fall back to linear blitting, or disable DRS (`drs.enabled=false`).
- **Unexpected frame hitches:** Enable `diagnostics.stutterLog.enabled=true` and inspect `/hydrogen stutters` to see whether spikes come from GC, VRAM, server MSPT, chunk bursts, or DRS transitions.

### Submitting a Bug Report

1. Run `/hydrogen report` in-game. This copies a sanitized Markdown summary (all IPv4/IPv6 addresses, usernames, and home paths are automatically stripped) to your clipboard and writes it to `config/hydrogen-report.md`.
2. Open an issue at [github.com/revxiz/Hydrogen/issues](https://github.com/revxiz/Hydrogen/issues) and paste the generated report along with steps to reproduce and `logs/latest.log` if a crash occurred.