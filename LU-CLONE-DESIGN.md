# LU Clone — research synthesis + design (2026-12-31 eve)

Goal: a clean from-scratch app ("LU Clone") that reaches 60fps on the HA9920 4KP by doing
the playfield scanout LU's way. Built on our AtGames SDK (AcceleratedDisplay) — the only
KMS/gbm code we have — because upstream VPX has NO KMS path (all SDL) and LU's engine is a
closed, DRM-locked binary not in any package we hold.

## Sources re-read this pass (so this is grounded, not remembered)
- Own records: BUILD-LOG.md (full r12–r56), VPX-FPS-CHECKLIST.md, TODAY-TIMELINE.md, memory /areas/vpx-standalone-engine.md.
- LU package (_vpx-alienstar): vpinball.log (runtime, init-only), VPinballX.ini (full config). NOTE: vpx-alienstar.elf is the **Go launcher/wrapper**, not the engine (Go-runtime strings) — LU's actual engine code is NOT recoverable.
- Upstream VPX source (vpinball/vpinball @ standalone, cloned): confirmed it has NONE of LU's KMS/owned-playfield code and no gbm/drm present path at all. The scanout layer is entirely our SDK.
- Web: rockchip async page-flip support (kernel.org / collabora patches).

## VERIFIED facts
- LU playfield (vpinball.log): owned EGL 1.4 on a **gbm_surface**; **swap_interval=0**; **async_pageflip=1**; **plane_driven=0**; **4 persistent LINEAR XR24 render slots** for "direct KMS scanout"; SyncMode=0; **display FPS=60** (ours reported 0). Slots have DRM fb_ids (teardown logs "restore CRTC framebuffer fb_id=201"). Config: BackBufferScale=0.5, KMSPlaneDriven=1, every aux surface *PlaneDriven/*PlaneFlip=1, B2SGBMProducer=1.
- LU aux (DMD/backglass): KmsGbmProducer (3 GBM producer slots each) + KmsPlanePresenter guarded ATOMIC page flips + "shared DRM event coordination on the one SDL KMSDRM fd"; VOP2 plane scaling.
- Our hand-rolled gbm_bo+EGLImage+FBO ring: **overlap WORKS** (~41fps, present ~22ms→~9-11ms, bopool 8) but **doubles under load** (GPU writes not drained to scan-out RAM; glFinish fixes it, a fence did not). Earlier (r42-47) it went blank until the content-into-slot rework; app #2 later showed these slots CAN scan out clean (no load).
- Our gbm_surface path (swapAcceleratedDisplay): **coherent, correct, single** (the ~28-30fps path) but **serializes** — eglSwapBuffers blocks on GPU completion (r40: gpu~17ms, drain/lock/commit~0).
- glFinish before flip = single (coherent) but serial (~22fps). Route B (VPX VSM_FRAME_PACING) = worse (~22) and not LU's method. Both dead.
- **rockchip DRM historically does NOT support async page-flip via the ATOMIC API** (Helen Koike/Collabora 2019: async hooks added for cursors only; "rockchip doesn't support async page flip"). Async flip is FB-only (no scaling change) and "only via the drmModePageFlip IOCTL, primary plane only" (kernel docs). Our SDK uses atomic commits.

## The reframe (what the research changes)
1. **Overlap is already solved** — our ring hit ~41fps. The unsolved problem is **coherency** (the double), not overlap.
2. **The coherent buffer type is the gbm_surface** (proven: the ~28fps path never doubled). The hand-rolled gbm_bo slots are what double.
3. So the target is: **gbm_surface (coherent) buffers used with overlap** — not hand-rolled slots.
4. Why the gbm_surface path serializes: eglSwapBuffers blocks until a buffer is free; non-async flips free buffers only at vblank. **Async flip frees buffers immediately → eglSwapBuffers stops blocking → overlap.** That is LU's `async_pageflip=1`. BUT rockchip atomic async is unsupported → async likely needs the **legacy drmModePageFlip** path, which doesn't do plane scaling the atomic way.

## LU Clone design (v1)
A new present path in the SDK ("lu" mode), deployed as a separate `lu-clone` app (Game Show table, for real GPU load). Legacy paths untouched; the working ~28fps baseline (vpx-table-test) stays as fallback.

Core: **gbm_surface buffers + 1-frame-latency overlap + swap_interval=0**, LINEAR XR24, matching LU's owned-EGL direct-scanout shape.
- Render frame N into the gbm_surface; eglSwapBuffers (coherent flush); gbm_surface_lock_front_buffer → buffer N.
- Flip the PREVIOUS frame's locked buffer (GPU already done) non-blocking; hold N for next frame; release N-2 on flip-complete. = present with 1-frame latency → CPU/GPU overlap, on coherent buffers.

Levers (toggles, for one decisive cabinet session):
- `lu.async` — async page-flip. Try atomic-async first (retry-without-async fallback already exists); if rejected, a **legacy drmModePageFlip ASYNC** path (the likely rockchip route). This is the buffer-free-rate lever that determines whether eglSwapBuffers stops blocking.
- `lu.latency` — 0 (present current, serial) vs 1 (present previous, overlap).
- coherency guard toggle (glFinish) as the known-good correctness reference to A/B against.

Instrumentation (decisive single run): per-sec fps; frametime split (render / swap / flip-wait → is overlap happening); async accepted vs rejected-fell-back; buffer-free latency; single-vs-double is visual.

## UNKNOWN — to settle on the cabinet (explicitly NOT assumed)
- Whether async page-flip works on this cabinet's BSP via atomic, via legacy, or not at all. LU uses it at 60fps, so SOMETHING works here — mechanism unconfirmed.
- Whether async + 1080→4K plane scaling coexist (async is FB-only; scaling needs props). LU does both, mechanism unconfirmed.
- Whether gbm_surface 1-frame-latency alone (no async) already overlaps, or needs async to stop eglSwapBuffers blocking.
- LU's exact per-slot coherency detail (not in the init-only log; engine binary not available).

## Build/test plan
- Build engine via build-vpx-fork; new `lu-clone` app folder; Game Show table for load. Heavily instrumented; levers default to the safest (lu.latency=1, lu.async=0) first.
- First cabinet run answers: does gbm_surface 1-frame-latency overlap (fps up, single)? Then toggle lu.async to test the buffer-free-rate lever. One session, decisive.

## REFINED after re-reading the SDK present code (the decisive constraint)
- swapAcceleratedDisplay (gbm_surface path) blocks in eglSwapBuffers on the CURRENT frame's GPU -> it structurally CANNOT overlap (you render into the window surface, so present is tied to this frame). Confirms: the coherent gbm_surface path is inherently serial.
- Therefore OVERLAP requires the FBO ring (render into slot FBOs, flip a previous slot). That path overlaps (~41fps proven) but doubles: on tile-based Mali the GPU's writeback to the slot's dma_buf is not guaranteed complete at EGL-fence signal (the existing clientWaitSync on the pending slot does NOT fix it); a global glFinish DOES, but it drains the whole GPU incl. the current frame -> serial (~22fps).
- So the ONE problem to solve = a PER-SLOT writeback flush for the pending slot (rendered last frame, already done) that forces its dma_buf to be materialized WITHOUT draining the current frame's GPU.

### Coherency-fix levers to A/B in one cabinet session (ring.cohere)
- 0 none    : baseline (doubles) — control.
- 1 finish  : global glFinish on pending FBO (single, but serial ~22) — correctness reference.
- 2 readpx  : glReadPixels(1px) on the pending FBO before its flip. glReadPixels forces that FBO to be materialized in memory (per-slot writeback), and since the pending slot finished last frame it should be cheap and NOT drain the current frame. (Build log notes the READ VALUE is unreliable on these FBOs — irrelevant; we use it only to force writeback.) -> candidate for single + overlap.
- 3 glflush : glBindFramebuffer(pending)+glFlush only (lighter than finish; may be insufficient) — datapoint.
- plus present.asyncflip lever (frees buffers immediately; LU uses async_pageflip=1; rockchip atomic-async is historically unsupported so this may fall back — the retry-without-async path logs which).
Decisive run: cohere=readpx first (hoped single+~40). If it doubles -> cohere=finish proves correctness; if readpx is single AND fast -> that's the unlock.
