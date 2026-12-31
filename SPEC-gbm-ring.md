# SPEC — gbm_surface-backed non-blocking ring (replace the glFinish crutch)
Date: 2026-12-31  |  Target: fold into app #1 engine (r54 -> r55)  |  Status: AWAITING JASON'S GO

## Goal
Keep the now-proven result — SINGLE playfield, correct orientation (ring.rot=0), stable under load —
but WITHOUT `present.ringflush=1` (glFinish), so we get the ~41fps overlap back instead of the glFinish stall.

## Root cause (confirmed on cabinet 2026-12-31)
- Ring path (`main.fbo=1`, `present.pipeline=1`) hand-rolls scanout buffers: `gbm_bo_create` + EGLImage + FBO
  (initPrimaryRing, AcceleratedDisplay.cpp ~737-860), then flips each slot's own DRM fb (`p.drmFb`) after an
  EGL **fence** (submitPipelineFrame ~1137-1242). A fence signals GPU *completion*, not that the writes are
  flushed to the RAM the VOP2 scans. On this Mali (not cache-coherent with the display) the slot is scanned
  before the writes drain under load -> VOP2 reads new-over-stale -> TWO playfields.
- `glFinish` (present.ringflush=1, ~1224) forces the drain -> single. Proven. But it serializes -> fps tanks.

## The fix (reuse what already works)
Our SDK ALREADY has the driver-managed, non-blocking, correct path — it's just not what the ring uses:
- `swapAcceleratedDisplay` (AcceleratedDisplay.cpp:1445): eglSwapBuffers -> gbm_surface_lock_front_buffer ->
  framebufferForBo (fb cache, :627) -> presentAtomic (non-blocking primaryNonBlock path, :919) ->
  boToRelease handling in the page-flip handler (:877-878, :907-908). This is LU's mechanism
  (gbm_surface + lock_front_buffer + async flip) and it's the SAME one our stable direct path (main.fbo=0) uses.
  `eglSwapBuffers` does the GPU->scanout handoff the driver's way (the cache/flush dance libmali needs),
  which is exactly what our manual fence skips.

Keep the decoupling that gives us overlap: VPX still renders into g_mainFbo; we still blit g_mainFbo into the
scanout buffer with the ring.rot=0 transform. Only the *scanout buffer* changes from a hand-rolled slot to the
gbm_surface's own back buffer (FBO 0), and the *submit* changes from the manual slot-flip to swapAcceleratedDisplay.

### Exact changes (surgical, gated)
1. New cfg flag `present.gbmring` (default 0). 1 = gbm_surface-backed pipeline; 0 = old hand-rolled ring (A/B, instant backout).
2. `acquirePipelineFbo` (:1123): when gbmring -> return 0 (FBO 0 = the gbm_surface back buffer) instead of a hand-rolled slot FBO.
   (The glue's existing blit — g_mainFbo -> pipeFbo via drawTexturedQuad Placement{rot=g_ringRot=0} — then lands in the back buffer unchanged.)
3. `submitPipelineFrame` (:1137): when gbmring -> delegate to `swapAcceleratedDisplay` (eglSwapBuffers + lock_front + non-blocking flip + release) instead of the fence+manual-flip slot path.
4. `initPrimaryRing` / hand-rolled slots: not used when gbmring=1 (left intact for A/B).
5. Glue (AtGamesGlue.cpp): no transform change. ring.rot stays 0. The blit target is FBO 0 instead of a slot FBO — handled by (2).

### What is NOT touched (scope lock)
- ring.rot=0, ring.flipx/flipy, main.fbo, main.res — unchanged.
- LOCKED: fps.osd=0, present.infence=0, present.directscanout=0 — unchanged.
- DMD/backglass path, direct path (main.fbo=0), controls, plunger, god mode, HOME x3 exit — byte-identical.
- The old hand-rolled ring stays in the binary behind present.gbmring=0.

## Instrumentation (one cabinet test proves it, per standing rule)
- present-split fps log (exists) -> shows we recovered ~41fps with glFinish OFF.
- one-time log: active present path (gbmring vs hand-rolled) + gbm_surface back-buffer count (overlap depth).
- diag.bomap stays available.
- Decisive test: present.gbmring=1, present.ringflush=0, present.pipeline=1, ring.rot=0.
  Expect: SINGLE + correct + ~41fps, no glFinish. If it still doubled (it should not), present.ringflush=1 is the known fallback.

## Confidence / risk
- HIGH: reuses swapAcceleratedDisplay verbatim (already works in the direct path, already non-blocking). New code is
  just "return FBO 0" + "delegate submit to swap" behind a flag.
- Risk: gbm_surface back-buffer count must be >=2-3 for overlap depth (driver usually gives 3-4; LU uses 3-4, our old ring used 4).
  If depth is thin, correctness still holds; only overlap/fps is affected (measurable from the log).
- Backout: present.gbmring=0 (old ring) or present.ringflush=1 (glFinish) — both one cfg line.

## Build/test plan
- Build engine r55 via GitHub Actions (fork build). New name (never reuse r54). Release number only in the outer zip name.
- Verify md5 + banner ON THE STICK before the run.
- Keep ring.rot=0. Test with present.gbmring=1, present.ringflush=0.
