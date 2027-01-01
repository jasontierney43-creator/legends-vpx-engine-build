# LU01 — match LU byte-for-byte, bridge the gaps with docs

Rule (Jason, 2026-12-31): match LU's settings/configs exactly where we know their
value; bridge only the genuine gaps using the most logical solution grounded in
published RK3588 / Mali / VPX / SDK docs. No invention.

## 1. MATCHED byte-for-byte (LU's VPinballX.ini value, read by stock vpinball@standalone)
Already identical in our ini BEFORE LU01 (prior copy of LU's effects profile):
  DisableAO=1  DynamicAO=0  PFReflection=0  SSRefl=0  Refraction=0
  ForceBloomOff=1  BallTrail=0  RaytracedBallShadows=0  AAFactor=1  FXAA=1
  Sharpen=0  MaxPrerenderedFrames=0  MaxTexDimension=3072  CacheMode=1  SyncMode=0
Changed in LU01 to match LU (were divergent/absent):
  BackBufferScale   1.0 -> 0.5   <-- THE big one. 4x less GPU fill per frame.
  AlphaRampAccuracy (absent) -> 10
  DisableLightingForBalls (absent) -> 0
Table [Standalone]/[TableOverride] block (vpx-alienstar.ini): BackBufferScale=0.5,
  MaxTexDimension=3072, Refraction=0, ForceBloomOff=1, RaytracedBallShadows=0,
  AAFactor=1, ViewCabMode=2, ViewCabRotation=180 — all matched.

## 2. KEPT OURS (display-ownership / table-specific; documented deviation)
  - ViewCab camera (ViewCabScale*, ViewCabWindowTop/Bot): tuned to OUR panel +
    Game Show; LU's are Alien-Star-specific. Camera, not load.
  - Window geometry (PinMAMEWindow*, B2SBackglass*): our SDK's AcceleratedDisplay
    OWNS display setup via screens.cfg, bypassing VPX windowing. LU's single-big-
    framebuffer coords (X=3840/5040) don't apply to our per-connector DRM model.
  - Paths/table: our stick + Bally Game Show (we do NOT have LU's Alien Star .vpx;
    their package ships only the Go launcher + logs, not the table).

## 3. BRIDGED — LU-custom engine features NOT in stock VPX (the real "no access")
These keys are in LU's ini but their custom engine implements them; stock vpinball
does not read them. We reconstruct the EFFECT in the SDK, grounded in docs:
  - KMSPlaneDriven=1  -> our AcceleratedDisplay direct-scanout ring (screens.cfg
      present.pipeline=1). RK3588 VOP2 scans a DMA-BUF plane directly; our ring
      allocates LINEAR XR24 GBM BOs (matches LU log "LINEAR XR24") + atomic plane
      commit. THIS is our KMSPlaneDriven.
  - async_pageflip=1  -> present.asyncflip=1 (DRM_MODE_PAGE_FLIP_ASYNC). NOTE:
      rockchip DRM historically supports async flip only via legacy drmModePageFlip,
      not the atomic API (published). Our atomic path adds the async bit and retries
      WITHOUT it if the BSP rejects — the log says which landed.
  - *GBMProducer / PUPGBMProducerSlots=3 / *PlaneDriven / *PlaneFlip -> our SDK's
      aux-screen (DMD/backglass) capture+plane path. Secondary to the playfield fps.
  - ScalerMode / VniScalerMode / RaytracedBallShadows(key) -> their scaler/shadow
      internals; not load-critical, left to engine defaults.

## 4. The coherency race (the one thing LU's materials DON'T reveal)
Double = KMS flip before Mali finishes the tile-buffer writeback to the memory the
VOP2 scans (GPU-LOAD dependent). 
  - Textbook fix = DRM plane IN_FENCE (KMS waits on GPU fence before scanout).
    CONFIRMED DEAD on this BSP: present.infence=1 hard-crashes/reboots (LOCKED).
  - LU's actual answer is in their config, not a fence: BackBufferScale=0.5 + every
    expensive effect off makes the GPU ~4x faster, so it WINS the writeback race.
    LU01 tests exactly this: pipeline=1 ring at 0.5 scale, ring.cohere=none.
  - Doc-grounded BACKUP if load alone doesn't fully win it (no rebuild, stick toggle):
    ring.cohere=readpx (force just the pending slot's writeback, Mali tile flush via
    a 1px read) then ring.cohere=finish (full GPU drain — correct but serial; proves
    "single" is reachable). These bridge the crash-locked in-fence.

## LU01 on-cabinet sequence (one session, cfg edits only — no rebuild, no 2nd trip)
 1. As shipped: pipeline=1, BackBufferScale=0.5, ring.cohere=none, asyncflip=1.
    -> single + fast? (LU's pure method.) Read COHERENCY verdict lines in vpinball.log.
 2. If it doubles: screens.cfg ring.cohere=readpx, relaunch. -> single + fast?
 3. If still doubles: ring.cohere=finish. -> single (proves the fence) but slower.
Logs carry: per-second present-split (ms/frame), periodic COHERENCY verdict
(COHERENT / INCOHERENT + cohere mode + cohms), async accept/fallback, build banner.
