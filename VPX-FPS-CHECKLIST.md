# Cross-platform VPX frame-rate checklist vs our build

Method: pulled the performance guidance that appears on **PC/desktop, Linux, Batocera, Recalbox, and Android standalone** (vpforums, pinballpov, emulationrealm 10.8 release notes, batocera/recalbox wikis, the VPX 4K-cabinet manual). The levers below are the ones that show up **consistently on every platform** — i.e. the fundamental ones.

## The universal VPX FPS checklist (same everywhere) — and where we stand
| Lever | Standard recommendation | Our build | Status |
|---|---|---|---|
| Ambient Occlusion | OFF (`DisableAO=1`, `DynamicAO=0`) — "brings the GPU to its knees" | DisableAO=1 | ✅ (adding DynamicAO=0 explicitly) |
| Screen-space reflections | OFF (`SSRefl=0`) | SSRefl=0 | ✅ |
| Playfield reflections | OFF (`PFReflection=0`) | PFReflection=0 | ✅ |
| Bloom | OFF (`ForceBloomOff=1`) | ForceBloomOff=1 | ✅ |
| Refraction | OFF (`Refraction=0`) | Refraction=0 | ✅ |
| Supersampling / render scale | 1.0 (no supersample) | AAFactor=1.0 | ✅ |
| MSAA | 0 / off | not set (defaulting) | ⚠ add `MSAASamples=0` |
| Post-AA (FXAA) + Sharpen | off for max perf (cheap; optional) | FXAA=1, Sharpen=0 | ✅ (FXAA kept — nearly free, improves looks) |
| Ball trail | OFF (`BallTrail=0`) | not set | ⚠ add `BallTrail=0` |
| Ball shadows (raytraced) | OFF (`RaytracedBallShadows=0`) | not set | ⚠ add `RaytracedBallShadows=0` |
| Max prerendered frames | 0–1 | not set | ⚠ add `MaxPrerenderedFrames=0` |
| Texture dimension cap | 3072 | not set | ⚠ add `MaxTexDimension=3072` |
| Render resolution | lower = faster (1080p) | 1080p via plane-scale | ✅ |
| Sync / frame cap | Frame-pacing + MaxFramerate=refresh | SyncMode=0 | see note |

## The big conclusion
**We are not missing any major standard lever.** The heavy hitters (AO, reflections, bloom, supersampling) are all already off. The ⚠ items are **minor** — they were in our later ini and got dropped when I restored the r33-era matched ini tonight. Re-adding them is image-safe and costs nothing.

## Why the standard checklist can't get us to 60 (platform-specific, proven on-cabinet r38–r40)
The standard checklist assumes the bottleneck is **scene cost**. Ours isn't:
- The playfield is **GPU-bound at ~17 ms** and **lowering render resolution did NOT reduce it** → it's geometry/draw-call bound for this table, not fill-bound. So the resolution/quality levers (the whole checklist) barely move our number.
- The real cost is **CPU/GPU serialization**: present blocks on the GPU, so CPU prep (~12 ms) and GPU (~17 ms) run back-to-back → ~30 fps. 60 needs CPU/GPU **overlap**, which the reference engine does with an owned-EGL path we can't replicate (our ring version renders blank on this Mali).

## The one image-safe lever that actually moves our number
- **Harder secondary (DMD/backglass) capture throttle.** The ~12 ms CPU prep includes capturing the software-rendered backglass/DMD. Lowering `bg.maxfps` (20→10) and `dmd.maxfps` (30→20) cuts that CPU cost → shrinks the serial frame budget → FPS up. It touches **only capture rate**, never the render or display path, so it cannot cause a double/mirror/failure. Realistic target: ~30 → mid‑30s fps.
- `SyncMode`/`MaxFramerate` frame-pacing is **not** applied, because our bottleneck is the GPU-blocking present, not sync — frame pacing would add waiting, not remove it.
