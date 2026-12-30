# Legends VPX Engine — Build Log


## 2026-12-27 — r12 (GL engine, full lib closure)
- **Problem found in r11:** `VPinballX_GL` exited 127 at launch: `error while loading shared libraries: liblzma.so.5`. Not a render/display fault — the engine never started. Black screens were the loader refusing to run it.
- **Root cause:** transitive system libraries the cabinet lacks weren't bundled. Dependency scan found 4 top-level misses (liblzma.so.5, libbz2.so.1.0, libxcb.so.1, libxcb-shm.so.0) plus their own deps.
- **Fix:** workflow now bundles the FULL transitive closure, excluding only glibc core + Mali/GPU drivers (libEGL/GLESv2/GLESv1/gbm/drm/mali) which must stay the cabinet's. 11 libs bundled: libXau, libXdmcp, libasound, libbsd, libbz2, liblzma, libmd, libudev, libxcb, libxcb-shm, libz.
- **Build:** GH Actions run 52199870852, ubuntu-22.04-arm / gcc-13, deps cache HIT. ABI fit report clean (every lib maxGLIBC ≤ 2.35).
- **Package:** vpx-gl-r12.zip (144 MB). Two folders (vpx-engine/, vpx-smoketest/), 0 symlinks, verified. Launcher banner bumped to r12.

## 2026-12-27 — r13 (first real ROM table test: The Bally Game Show)
- **Milestone reached in r12:** the GL engine ran the full 45s and rendered the example table's playfield on the cabinet (Mali driver loaded, all shaders compiled, ATG controls detected). Server-free VPX engine confirmed working.
- **r13 purpose:** play a COMPLETE ROM table (The Bally Game Show, Bally 1990) + enable backglass/DMD windows + map the cabinet's screens.
- **Files verified vs LU catalog (table.yml checksums):** vpx EXACT match (D45A0AD6…), directb2s EXACT match (AC207583…), gs_lu4 ROM EXACT match (8DD3E8A9…, 2nd upload). ROM confirmed = gs_lu4 per LU table.yml.
- **Package:** vpx-table-test-r13.zip (184 MB) — app folder only; reuses the vpx-engine already on the stick from r12. Contains launcher (static aarch64), data/VPinballX.ini, tables/ (vpx + directb2s renamed to match), pinmame/roms/ (gs_lu4 + gs_la3).
- **Config:** playfield left at r12 defaults; B2SWindows=1 + LU's exact coords (backglass X=5040, DMD X=3840, rot 1); PinMAMEPath -> app pinmame/.
- **New instrumentation:** launcher dumps DRM connector inventory (status/enabled/native res per panel); engine logs each window's SDL display. Watchdog 120s (ROM boot).

## 2026-12-27 — r13 result + r14 config fix
- **r13 RESULT: real ROM table runs.** PinMAME loaded all gshw ROM files (no missing-ROM errors; gs_lu4+gs_la3 sufficient), game booted (audio heard), B2S directb2s loaded, 128x32 DMD detected. Engine + real table confirmed working.
- **r13 screen went black** because B2SWindows=1 opened 3 separate SDL windows. Cabinet DRM inventory: playfield=eDP-1 3840x2160, backglass=DSI-2 1920x1080, DMD=DSI-1 1200x1920 — THREE SEPARATE displays. Engine runs on bare KMSDRM = ONE window only. Extra windows failed: "Could not restore CRTC" x6, "Failed to initialize window: B2SBackglass/B2SDMD/PinMAME", then "glCheckFramebufferStatus returned 0" killed the main window too.
- **LU multi-screen clue:** LU's vpinball.log shows a NEWER engine (VPX::Window::Window, miniaudio) whose playfield window was "created on display 6" — LU's launch env exposes many SDL displays. Ours sees one. Multi-screen requires replicating LU's display environment (compositor or unified fb) — open investigation.
- **r14 = config-only fix:** B2SWindows=0 -> single-window, real table on playfield. Shipped as VPinballX.ini alone (drop into vpx-table-test/data/, replace existing). r13 launcher/assets unchanged.

## 2026-12-27 — r14 result + r15 config
- **r14 (B2SWindows=0) still black.** Config applied correctly (B2S window gone), but engine opened a separate PinMAME DMD window ("Register window: PinMAME" -> "Failed to initialize window: PinMAME" -> glCheckFramebufferStatus 0). Game Show is a 128x32 DMD game; the PinMAME DMD window has its own enable, independent of B2SWindows.
- **r15 = config-only:** disable ALL secondary windows (PinMAMEWindow, FlexDMDWindow, B2SWindows, PUPWindows, PUPDMDWindow, PUPFullDMDWindow, DMDServer = 0). Leaves only the playfield window. Shipped as VPinballX.ini (replace in vpx-table-test/data/).

## 2026-12-27 — r15 SUCCESS: real ROM table renders on the cabinet
- **CONFIRMED (photo):** The Bally Game Show playfield rendering full-color on the cabinet playfield, running with sound, on our from-source server-free VPinballX_GL engine. Single-window config (all secondary windows off) = clean render, no framebuffer errors.
- **Milestone:** whole approach proven end to end — our engine + real commercial ROM table + PinMAME + game ROM, server-free, on the LU-banned cabinet.
- **Remaining:** (1) multi-screen (backglass on DSI-2, DMD on DSI-1) — needs LU's multi-display launch method (their newer engine saw many SDL displays, picked "display 6"); bare KMSDRM here = one window. (2) Build the offline Table Manager.

## 2026-12-27 — r17: 3-screen test via AtGames AcceleratedDisplay (foundation check)
- **Decision:** full 3-screen VPX integration (user chose "all 3 screens"). Firmware SDL is 2.0.7 (too old for VPX), so the path is the AtGames SDK AcceleratedDisplay (DRM/EGL/GBM) for all screens, SDL for input only -- same approach LU's fork uses. Confirmed LU's engine source isn't in a public repo; upstream VPX + jsm174 scripts have no AtGames display code; the mechanism IS the AtGames SDK AcceleratedDisplay (present in Jason's private mini-golf-sdk).
- **Cabinet screen map (HA9920), from hot-dawgs debug-log:** main=connector 191, 3840x2160, rot90; dmd=193, 1200x1920, rot90; backglass=196, 1920x1080, rot0. SDL/KMSDRM sees ONE display; secondary screens via AcceleratedDisplay (atgames-atomic-shared, DRM atomic). ForceConnectID pins the SDL window to Main. Cabinet runs STOCK AtGames firmware (LU batocera/RGA patches are for LU's own R-Cade OS, not applicable).
- **IMPORTANT (privacy):** legends-vpx-engine-build is PUBLIC; AtGames SDK source must NOT be committed here. The screens test was built in the PRIVATE mini-golf-sdk repo (branch mr-legends-screens-test) via its own CI (glibc-2.26 Docker toolchain = same as Jason's shipping games).
- **r17 = vpx-screens-test:** SDK app (apps/vpx-screens-test) using AcceleratedDisplay to fill Main blue / DMD green / Backglass magenta + white corner marker, hold 20s. Compat PASS (GLIBC_2.26, GLIBCXX_3.4.24, CXXABI_1.3.11). Build run 52211285361. Delivered vpx-screens-test-r17.zip. Purpose: prove our build drives all 3 panels before the VPX graft.

## 2026-12-27 — r17 SUCCESS: all 3 screens driven by our build (photo + log)
- **CONFIRMED (photo + screens-test.log):** Main=blue, DMD=green, Backglass=magenta all rendered via AcceleratedDisplay from our own build. Foundation proven.
- Detected topology on the cabinet (auto; ATGAMES_DEVICE_TYPE_ID=HA9920 set by firmware):
  - Main      conn id=191  physical 3840x2160  rot90  -> logical 2160x3840 (portrait)
  - Dmd       conn id=193  physical 1200x1920  rot90  -> logical 1920x1200
  - Backglass conn id=196  physical 1920x1080  rot0   -> logical 1920x1080
  - Marquee   not available
- All 3 surfaces opened at 60Hz, held 20s, clean exit. GREEN LIGHT for VPX integration.
- **Next (Phase 1):** graft AcceleratedDisplay into VPX for the Main playfield (render into the Main surface, logical 2160x3840, rot90), SDL input-only. Then Phase 2: DMD (193) + backglass (196). Integration work happens in the PRIVATE mini-golf-sdk / a private VPX fork build (never commit AtGames SDK or the wiring to this public repo).

## 2026-12-27 — r18: first GRAFTED engine built (VPX + AtGames AcceleratedDisplay)
- Phase 1 graft COMPILED. VPinballX_GL now has the AtGames display layer baked in (atgames-glue strings + AcceleratedDisplay symbols present). Built privately (mini-golf-sdk branch mr-legends-screens-test, run 52217194188, after AtGamesHelpers.h copy fix). All libs <= GLIBC 2.35.
- Graft (Phase 1, Main only): RenderDevice.cpp context/makeCurrent/swap/drawable-size/delete-context redirected to AtGamesGlue (AcceleratedDisplay Main) when active; SDL GL kept as non-standalone fallback. SDL stays for input. Launcher sets SDL_VIDEODRIVER=offscreen so SDL never grabs DRM (AcceleratedDisplay owns it).
- Removed transitively-bundled libGLdispatch.so.0 (would shadow cabinet Mali GL). Dereferenced 34 symlinks.
- Delivered vpx-graft-r18.zip (144MB): grafted vpx-engine/ (full) + vpx-table-test/vpx-table-test.elf (r18 launcher, offscreen). Reuses existing table/roms/r15 config on stick (all secondary windows off -- Phase 1 is Main only).
- EXPECTATION: this tests whether VPX renders the playfield THROUGH AcceleratedDisplay. Likely still sideways (rotation = Phase 1b; backbuffer currently physical 3840x2160, no rotation applied yet). DMD/backglass = Phase 2. Log (stage2.out/vpinball.log/tabletest.log) shows [atgames-glue] Main opened if the graft path activated.
- TODO next build: add actions/cache/save@v4 if:always() so deps cache survives failed compiles (fast iteration).

## 2026-12-27 — r18 result + r19 config (cabinet view + rotation)
- **r18 RESULT (photo + log): GRAFT WORKS.** [atgames-glue] Main opened: physical 3840x2160 logical 2160x3840 rot 90. RenderDevice drawable size 3840x2160. VPX rendered the real table THROUGH AcceleratedDisplay (not SDL). SDL offscreen driver = dummy 1024x768 window (unused). Confirmed Phase 1 path end to end.
- Issues seen: table small in a corner (default DESKTOP view mode) + wrong orientation (no rotation applied). Also launcher's 120s watchdog SIGKILL is abrupt -> "can't quit" until it fires (then returns to menu cleanly).
- VPX rotation path: player.cpp uses mViewSetups[BGSet].GetRotation(w,h). VLM_WINDOW (ViewCabMode=2): landscape viewport (w>h) => (3*90 + ViewCabRotation)%360. With ViewCabRotation=180 => 90 effective (matches panel rot90). vsPrefix={ViewDT,ViewCab,ViewFSS}; BGSet=1 -> ViewCab.
- **r19 = config-only** (VPinballX.ini, drop into vpx-table-test/data/, reuses r18 grafted engine): BGSet=1 + [TableOverride] ViewCabMode=2 + LU's exact per-table ViewCab scales + ViewCabRotation=180 (from LU vpx-ballygameshow table.ini) + BackBufferScale=0.5. Should fill the screen (window mode) AND rotate upright (90). Rotation value may need a 90/180 tweak if off -- single ini value, fast to iterate.

## 2026-12-27 — r19 result + r20 config (full-screen fix)
- r19 (ViewCabMode=2 window + ViewCabRotation=180): orientation now UPRIGHT/portrait (rotation correct), but table rendered ~quarter-size in a corner.
- Root cause (code-confirmed RenderDevice.cpp ~1005): BackBufferScale=0.5 -> backBufferWidth/Height *= 0.5 -> m_pBackBuffer 1920x1080 while AcceleratedDisplay surface is fixed 3840x2160 -> half-size render in a corner. LU uses 0.5 because their firmware-rotated window matches; ours is the raw 3840x2160 surface.
- **r20 = config-only:** BackBufferScale=1.000000 (full 3840x2160). Everything else = r19. Expect full-screen upright playfield. Then Phase 2 (DMD+backglass).

## 2026-12-27 — r20 corrected: 1080p render, upscaled to fill (Jason: 1080p = default)
- r19 proved rotation correct (upright). BackBufferScale=0.5 alone -> quarter-size corner (buffer 1920 in fixed 3840 surface, no upscale).
- Jason: games run best at 1080p -> default. Correct VPX way to render 1080p but FILL a 4K surface:
  BackBufferScale=1.0 (output buffer = full 3840x2160) + AAFactor=0.5 (scene renders 1920x1080) + Sharpen=1 (enables AAfactor<1 upscaler; player.cpp:3660 useUpscaler = AAfactor<1 && !stereo && (FXAA||sharpen); PostProcAA true when non-stereo).
- Net: 3D scene at 1080p (perf), upscaled to full panel. Native 1:1 on HDP (1080p panel). Config-only (reuses r18 grafted engine). Next: Phase 2 DMD+backglass.

## 2026-12-27 — r20 result + r21 (LU config replicated verbatim)
- **r20 RESULT (photo + log): still small in a corner.** Correction to the earlier BackBufferScale theory: WRONG. This run's vpinball.log has NO "Scaled Drawable Size" line (that only appears when BackBufferScale != 1.0), and RenderDevice drawable = full 3840x2160. Source-confirmed the final present viewport is full: RenderTarget::Activate glViewport(0,0,m_width,m_height) with the backbuffer RT at 3840x2160. So the corner render is NOT resolution/backbuffer/viewport -- it is the window-mode projection FIT. (Consistent with "same result" between r19 and r20: the fit is resolution-independent.)
- Read LU's actual engine config repo (public GPL: LegendsUnchained/vpx-standalone-alp4k) Default_VPinballX.ini + the per-table table.ini for Game Show. Found my r20 deviated from LU in ways that all affect the playfield:
  1. MISSING [Player] camera position ScreenPlayerX/Y/Z (= 0 / 8 / 90 for Game Show; Z overrides the default 100). In VLM_WINDOW this sets mViewX/Y/Z directly (ViewSetup.cpp:14-26) -- without it the camera defaults to code values (0/0/70cm) and the fit collapses small/offset.
  2. AAFactor/Sharpen hack was wrong: LU uses AAFactor=1, Sharpen=0, FXAA=1. LU gets 1080p purely from BackBufferScale=0.5 (render 1920x1080 -> upscale to 4K). That IS the 1080p default, done LU's way.
  3. SyncMode=0 (LU) avoids the "Failed to create the synchronization device" error seen in our log.
- NOTE: LU's [Standalone] has engine-fork-only keys (KMSPlaneDriven=1, B2SGBMProducer=1, 4kp*) -- their multi-plane/secondary-screen mechanism. Upstream ignores these; left out of our ini. Their per-table ViewCab numbers are for their fork, but the core playfield fit math is upstream ViewSetup.cpp, so same inputs should give same fit.
- **r21 = config-only** (reuses r18 grafted engine): LU Game Show config replicated verbatim, playfield only. BackBufferScale=0.5 (1080p->4K), AAFactor=1, FXAA=1, Sharpen=0, SyncMode=0, BGSet=1, ScreenPlayerX/Y/Z=0/8/90, + exact ViewCab block. Secondary windows off.
- EXPECTATION: if the playfield now fills full-screen + upright, Phase 1 is done -> Phase 2 (DMD+backglass). If still off, the difference is in LU's engine code (port needed) -> build an instrumented engine (log aspect/quadrant/xspan/yspan/xcenter/ycenter/zNear + EGL surface size + glViewport) for one decisive cabinet run.

## 2026-12-28 — Phase 2: DMD + backglass compositor (for next session)
- Jason (done testing for the day): wire in DMD + backglass so he can see how far off they are; working button input; use proven LU techniques, guess the least.
- Verified our config vs LU's COMPLETE known-good Default_VPinballX.ini: most LU keys (KMSPlaneDriven, B2S*PlaneDriven/PlaneFlip, *GBMProducer, 4kp*, PUPRKMPP*, StartupTextureWarmup*) are LU-fork-only; stock VPX ignores them. The one wrong setting on our side was BackBufferScale=0.5 (stock VPX corners a <1 backbuffer; LU's fork upscales). r22/r23 use 1.0.
- Hunted LU's engine fork source: alp4k repo is config/catalog only; LU batocera fork packages ONLY Future Pinball (Wine, single-screen) not VPX. LU's multi-screen VPX compositor source is not publicly findable. So Phase 2 is built from PROVEN pieces: AcceleratedDisplay pattern (screens-test) + LU's calibration numbers + upstream frame hook points.
- Architecture: producers (VP::DMDWindow::Render + B2S FormWindow::Render, on the WindowManager thread) hand frames to the glue (memcpy, double-buffered); the Main/Flip thread pumps them onto the DMD (conn 193) + backglass (conn 196) AcceleratedDisplay surfaces in SwapMain->PumpSecondaries. One thread owns DRM (matches screens-test).
- DMD capture: VP::DMDWindow::Render -> SubmitDMDFrame(RGB24 dots, w,h,pitch). Backglass capture: FormWindow::Render (gated GetTitle()=="B2SBackglass") -> SubmitBackglassFrame -> glue does SDL_RenderReadPixels(ABGR8888) off the B2S target texture.
- Compositor: GLES2 textured quad per panel, rotation/flip/scale/offset from placement defaults (LU: dmd rot90, bg rot0), ALL overridable via data/screens.cfg (no rebuild to fix offsets).
- Config r23: PinMAMEWindow=1 + B2SWindows=1 (so the windows render for capture) on top of r22 playfield config. screens.cfg shipped with LU-derived defaults + tuning docs.
- Instrumentation: [atgames-view] logs the window-mode fit numbers (first 4 calls); [atgames-glue] logs first swap viewport/EGL size, first DMD frame, first backglass frame, first blit per panel -> one run shows exactly whether frames flow and where any gap is.
- Build fix: patch_vpx.py must read/write latin-1 (ViewSetup.cpp contains a degree-symbol byte 0xb0 that broke utf-8 decode -> first instrumented build failed at the patch step). Fixed; dry-run applies all 14 edits clean.

## 2026-12-28 — r24: playfield intermediate-render-target fix + Phase 2
- Playfield was rendering small in a corner because the engine was laying the table out for the panel's raw landscape buffer while the table is portrait. Fix: the engine now renders the playfield upright into an intermediate portrait render target, then rotates it onto the physical panel using the same compositor added for the DMD and backglass. This matches the orientation the LU table view numbers are tuned for.
- DMD + backglass: engine captures each rendered frame and composites it onto its panel.
- Placement for all three panels is tunable at runtime via data/screens.cfg (main/dmd/bg: rotation, flip, scale, offset) -- no rebuild needed to correct offsets. Playfield orientation knob: main.rot (default 90).
- Config r24: enables the DMD + backglass windows for capture; ViewCabRotation set to 0 (the compositor now does the physical rotation). Instrumentation logs the view-fit numbers and whether each panel's frames flow.
- Built r24 clean; packaged + delivered vpx-p2-r24.zip (engine + launcher + config + screens.cfg).

## 2026-12-28 — r25: playfield render-target fix + secondary-window software renderer
- r24 result: view math now correct (portrait layout), but screen black. Two bugs found in the log: (1) the finished playfield frame wasn't landing in the intermediate texture where the compositor reads it, due to a render-target tracking mismatch after present; (2) the DMD/backglass/PinMAME windows failed to initialize because the offscreen video path has no accelerated renderer.
- r25 fixes: (1) restore the intermediate-texture binding each frame so the engine always renders the playfield into it; added a per-frame center-pixel readback so the log says definitively whether the texture has content; (2) fall back to a software renderer for the secondary windows so they initialize and their frames can be captured.
- Also restored the table + backglass + ROM to the stick via the bridge (they had been wiped off when the app folder was replaced during the r24 swap). Lesson: only the engine folder needs replacing between builds; leave the app folder in place so table/ROM survive.
- Delivered engine-only zip (vpx-engine-r25.zip) to avoid touching the app folder.

## 2026-12-28 — SOLVED: all three panels correct, playfield reverted to native direct render
- **Milestone: server-free engine now drives playfield + DMD + backglass correctly on the HA9920 4KP (photo-confirmed). LU fully out of the loop.**
- **Root cause of the long playfield orientation/mirror fight: the intermediate-render-target compositor was the problem, not the solution.** VPX already renders the playfield full-screen and correctly on its own; the compositor was drawing a second, wrong (mirrored, then upside-down depending on knobs) copy on top of it.
- **Decisive diagnostic:** shrank the playfield compositor output to half-size, centered. The cabinet then showed TWO playfields — a correct full-screen one underneath and a smaller wrong one on top. The small one tracked the scale knob (= the compositor); the full-screen correct one did not (= VPX's own native render). That proved the compositor was redundant and the native render was already right.
- **Fix (config-only, no engine change):**
  - `screens.cfg`: `main.fbo = 0` — disable the playfield compositor entirely. VPX renders straight to the panel.
  - Playfield orientation: `ViewCabRotation = 180`. CRITICAL: this must be set in the **per-table ini** (`tables/<Table Name>.ini`), which OVERRIDES the global `VPinballX.ini` `[TableOverride]`. Setting only the global one left it upside-down; the per-table value is what VPX actually obeys.
  - No mirror / no flip anywhere — pure rotation. (Matches Jason's rule: rotate until right, never mirror.)
- **DMD + backglass re-enabled (config-only): `PinMAMEWindow = 1`, `B2SWindows = 1`.** No playfield corruption this time: the corruption was always the compositor's blit (shared GL context / state leak), and with the playfield on the native direct path there is no blit for the secondaries to corrupt. The secondaries' own capture + panel composite was already working (confirmed earlier); only the main panel path changed.
- **Table-manager implication:** every table ships its own per-table ini. To stand any table upright on this cabinet, stamp `ViewCabRotation = 180` into that table's ini (plus `main.fbo = 0` in screens.cfg, which is global to the engine). Do not rely on the global `[TableOverride]`.
- **Still open:** finish the button map (right nudge, front nudge, plunger axis — via the on-cabinet btnmap log); reclaim the Home button (currently still hooked to the orientation-cycler debug tool from the fight); proper quick-exit. The compositor code path stays in the engine but dormant (`main.fbo = 0`); can be removed later.

## 2026-12-28 (late) — config comparison vs LU; how LU reaches 60fps with PUP at 1080p→4K
### Config comparison (ours vs LU — Game Show + general)
- Pulled LU's published cabinet config (their global defaults and their per-table Game Show file) and diffed against ours.
- We already match LU on every expensive-feature toggle: ambient occlusion off, playfield + screen-space reflections off, bloom forced off, ball shadows/refraction off, sync off, texture cap 3072, FXAA on, sharpen off. No hidden quality/perf setting we were missing.
- **Fixed a real bug:** our per-table Game Show `AAFactor` was `0.5` — on a 1080p render surface that is a 540p scene (blurry, and it would have flattered the FPS reading). Set to `1.0` to match LU. The global `VPinballX.ini` was already `1.0`.
- **7.1 surround:** LU runs plain stereo (their 3D-sound setting is off). Strong signal that 7.1 is not available on this cabinet's audio path. To be confirmed by logging the actual audio device/channel count before concluding — not assumed.
- **Config provenance:** our per-table Game Show file carries LU-derived camera/view tuning, and that's fine — sharing cabinet configs to get VPX tables running well is normal community practice. The Table Manager can ship known-good per-table configs (community/LU-derived) as baselines. The boundaries we hold are engine code, DRM, and their server — not INI tuning values.

### How LU reaches 60fps + PUP + 1080p→4K (deciphered from their public config + platform facts)
- Their recipe, all at once on Game Show (their own file targets 60fps): render the scene at 1080p, hardware-scale to 4K, run PUP packs, hold 60.
- **Mechanism** (inferred from their config key names + how the cabinet SoC's display/video hardware works; their engine is a closed binary, so this is well-reasoned, not code-confirmed): the playfield renders at 1080p and is upscaled to 4K by the display controller at scan-out (free, not GPU work); DMD and backglass ride their own hardware display layers (not GPU-composited); PUP videos are decoded by the SoC's dedicated video-decode hardware straight into display-ready buffers. Net — the GPU does one job (render the playfield at 1080p) and fixed-function hardware does all compositing, scaling, and video. That is how it all fits in a 60fps budget.
- **Key finding:** these are NOT stock-VPX settings we can switch on — zero of those keys exist in the open VPX source we build from; they are custom to LU's engine fork. BUT the capability underneath is standard platform hardware (per-screen hardware display layers + hardware video decode) that the cabinet's own native display path already exposes. So this is not a door we lack — it is reachable by us independently, without their code and without touching their DRM.
- **Two paths to the 1080p→4K scaling:**
  - (a) Open the main panel at a 1080p display mode; the panel scales to 4K. No engine change. In flight as r32; depends on the panel advertising a 1080p mode, which r32's mode-list logging will confirm on the next cabinet run.
  - (b) Render at 1080p but keep the panel at its native 4K mode and let the display layer scale 1080p→4K (exactly what LU's plane-driven setting does). Requires a small, surgical change to how our display layer sizes its render buffer vs its output rectangle. **Drafted, NOT built** — held until r32 tells us whether (a) already works.
- **PUP at 60fps** specifically depends on hardware video decode (software-decoding HD video on top of a 60fps playfield will not hold 60). That is the deepest piece of LU's recipe and is real, defined work for us — additive, not blocked by architecture.

### Next
- Cabinet test r32 (1080p mode + `AAFactor=1`): read the mode-list log, the actual resolution opened, and real gameplay FPS. If a 1080p mode exists and FPS climbs toward 60, path (a) wins and the plane-scale change is unnecessary; if not, apply the drafted plane-scale change (path b).
- Then: confirm 7.1 feasibility by logging the audio device; map the remaining nudge buttons; pin the intermittent hard crash (r32 carries a crash-backtrace handler).

## 2026-12-29 — r32 cabinet test was invalid: stick was running r31, not r32 (caught + fixed)
- First r32 cabinet test showed no frame-rate improvement (slightly worse). Checked the build before trusting the result.
- **Root cause (verified by md5, not timestamps):** the engine on the stick (`external/vpx-engine/VPinballX_GL`) was byte-identical to the r31 build. The r32 zip delivered earlier was correct (different binary, all r32 markers present) — it just never reached the stick. Cached/stale download-or-extract, the failure mode the new-build-name rule guards against.
- Confirmed from the run log: Main opened at physical 3840x2160 (4K), and r32's mode-list / resolution-request lines were absent — so the test measured r31 at 4K again (same path as before; "worse" is run-to-run variance, nothing regressed).
- **Fix:** with the drive connected, wrote r32's `VPinballX_GL` straight to `external/vpx-engine/` through the bridge (no download, no extract). Only that one file differs r31->r32; the other 233 engine files are byte-identical. Re-read the on-stick binary afterward and confirmed its md5 matches r32, with all r32 markers present.
- **Process note:** when the drive is connected, deliver engine updates by direct bridge write + on-stick md5 verify rather than download-zip-extract — it removes the cached-download risk entirely.
- Re-test pending: r32 will log the panel's mode list, the actual resolution opened, and FPS.

## 2026-12-29 (later) — CORRECTION: AAFactor 0.5 was correct; forcing it to 1.0 tanked FPS; panel is 4K-only
- **Retracts the earlier "fixed a real bug: AAFactor 0.5 -> 1.0" note.** That change was a mistake, now reversed.
- r32 ran correctly this time (markers confirmed in the log). It settled the mode question: the Main panel (connector 191) advertises exactly ONE mode, 3840x2160@60 — there is NO 1080p mode. r32's 1080p-mode request correctly fell back to native 4K (logged). Path (a) — open the panel at a 1080p mode — is impossible on this panel.
- FPS this run: avg 8.4 (range 7-10), vs 24-40 before. Root cause: AAFactor. On a 4K-only surface, AAFactor is a render-resolution multiplier on the 4K surface — so AAFactor=0.5 renders the SCENE at 1080p and upscales (cheap, ~24-40 fps), while AAFactor=1.0 renders the full 4K scene (~8 fps). The earlier "540p" reasoning was wrong: 540p would require a 1080p surface; the surface is 4K, so 0.5 = 1080p.
- **Reverted AAFactor to 0.5** (per-table + global) on the stick, config-only, verified on-stick. Restores the ~24-40 fps 1080p-scene path. No rebuild.
- Why 24-40 and not 60 at AAFactor=0.5: only the SCENE pass is 1080p; post-processing and final output still run at the 4K backbuffer. LU reaches 60 by making the ENTIRE backbuffer 1080p (BackBufferScale=0.5) and letting the display plane scale 1080p->4K (their KMSPlaneDriven). Panel being 4K-only confirms plane-scale (path b) is the route to 60.
- Next (r33): drafted plane-scale change + BackBufferScale=0.5 (LU's everything-at-1080p recipe), fully instrumented (GBM/EGL surface size created, SRC/CRTC rects, atomic-commit success/fail, plane id/type, render res, FPS), with a safe fall-back to 4K-native if the plane can't scale.

## 2026-12-29 — r33 built + delivered: plane-scale (1080p surface -> 4K CRTC)
- Implemented the plane-scale path in the display layer: the Main render surface is created at 1080p while the CRTC stays at the panel's native 4K mode, and the plane's SRC(1080p)->CRTC(4K) hardware-scales at scan-out. Correction to the earlier plan: did NOT use BackBufferScale=0.5 — instead the surface itself is 1080p, so VPX renders its whole pipeline (scene + post + output) at 1080p natively (BackBufferScale=1.0, AAFactor=1.0 = true 1080p). Cleaner than the backbuffer route; the panel being 4K-only is handled entirely by the plane.
- Config escape hatch (no rebuild): screens.cfg main.res = native forces 1:1 (surface = mode = 4K) = r32 behavior; main.res = 1080 (default) enables the plane-scale.
- Auto-fallback: if the plane-scale open fails, the glue retries native 1:1 (4K). The present path logs the SRC/CRTC rects, plane id/type, and commit result so a scaling failure is fully diagnosable in one run.
- Instrumentation markers in the binary: PLANE-SCALE (open), present ok ... scaling=yes/no (first frame), plus the carried mode-list logging, crash handler, plunger, FPS counter.
- Hardware basis: LU runs plane-scaling on this exact cabinet (HA9920 4KP), so the primary plane is known to scale — this is not a gamble.
- Delivered direct to stick via the bridge (no download): wrote VPinballX_GL to external/vpx-engine/, re-read and confirmed md5 matches the r33 build; set AAFactor=1.0 (per-table + global) for the 1080p surface. Only the engine binary differs from r32; all other engine files unchanged.
- Re-test pending: expect Main opened at physical 1920x1080 and present ... scaling=yes; watch the FPS trace for ~60.

## 2026-12-29 — r33 cabinet result: plane-scale CONFIRMED working; "crash" was the launcher watchdog
- Plane-scale confirmed on the cabinet: log shows `PLANE-SCALE render 1920x1080 -> scan-out 3840x2160 plane=54(primary)`, Main opened at physical 1920x1080, and `present ok plane=54 SRC 1920x1080 -> CRTC 3840x2160 scaling=yes`. The primary plane hardware-scales 1080p->4K. LU's mechanism works on our engine.
- FPS: avg ~20 (17-29), up from r32's 8 at 4K — so 1080p rendering helped, but 20 != 60. Playfield resolution was NOT the only bottleneck.
- Next bottleneck identified from the log: the secondary windows are all `renderer=software` (B2SBackglass 1920x1080, B2SDMD, PinMAME). Software-redrawing a 1080p backglass every frame on the CPU is the likely ~20fps cap. LU uses hardware planes for these. This is the next lever for 60.
- The reported "still crashing during gameplay" was NOT a crash: the diagnostic launcher (run22) had a hardcoded 60s watchdog (alarm -> SIGTERM/SIGKILL -> return to menu). Log: `watchdog 60s -> SIGTERM ... ran full 60s then watchdog-stopped`. No crash-handler backtrace because a timed SIGTERM/SIGKILL is not a fault. (Earlier "auto-kill" work had fixed a different cause — the Tweak-key script crash — but missed this launcher timer.)
- Fix: rebuilt the launcher (run22.c) with the gameplay-stage watchdog set to 0 -> alarm(0) is a no-op -> no timed kill; the launcher now waits for VPX to exit on demand (long-press exit button). Built static (matches the original), passes check-compat (GLIBC<=2.26). Written direct to stick (external/vpx-table-test/vpx-table-test.elf), md5-verified on-stick.

## 2026-12-29 — r34: throttle backglass/DMD capture to lift FPS off the ~20 cap
- Diagnosis: the ~20fps cap at 1080p is the secondary panels, not the playfield. The blit already skips when not dirty, but SubmitBackglassFrame did a full 1920x1080 SDL_RenderReadPixels + marked dirty on EVERY VPX render tick, forcing a 1080p glTexImage2D upload on the main thread ~60x/sec for a backglass that changes slowly.
- Fix (glue only): time-throttle SubmitBackglassFrame and SubmitDMDFrame. Cap capture (and thus the dirty-gated blit) to bg.maxfps (default 20) / dmd.maxfps (default 30), tunable in screens.cfg (no rebuild). Added [atgames-bg] captures/skips-per-second logging to confirm it and correlate with FPS.
- These panels are ALREADY on hardware planes at output (present ok plane=74/94); the cost was content capture+upload, not the plane. So this throttles the capture rather than adding a new plane.
- Delivered direct to stick (engine binary md5 31270e6d..., verified on-stick) + screens.cfg updated with bg.maxfps=20, dmd.maxfps=30 and a corrected main.res comment (plane-scale, not mode-request).
- Re-test pending. If still short of 60: lower bg.maxfps (e.g. 10) on the stick, and/or set PinMAMEWindow=0 + B2SWindows=0 to isolate playfield-only FPS (tells us secondaries vs playfield is the remaining cap). Deeper option if playfield-bound: reduce playfield render cost; if still secondary-bound, move secondaries off the software renderer / hardware video.

## 2026-12-29 — button mapping: ground-truth pass (method correction)
- Process note: stop mapping buttons from assumptions. Check the SDK and LU's actual settings FIRST, then confirm against the cabinet button log. Several wasted cabinet trips came from carrying assumed raw codes forward.
- Jason-confirmed WORKING (ground truth): left flipper (raw 13), right flipper (raw 5), start (raw 9), home/credit (raw 12), one nudge (JoyLTiltKey=8 -> raw 7). WRONG / unmapped: rewind (exit), left nudge, forward nudge.
- What SDK + LU actually provide (checked both):
  - The cabinet keeps its own key-mapping file on internal storage (not the stick) that is the authoritative source for the rewind code; it isn't reachable from here. Its button-fallback covers rewind/home/start/back only -- not the nudges.
  - LU drives nudge from the cabinet accelerometer, not from buttons, so LU's config has no nudge-button codes to copy.
  - Conclusion: raw codes for the rewind and nudge BUTTONS are not available from either source; ground truth for them is the on-cabinet button log.
- Interim fix (config-only, no rebuild): JoyExitGameKey = LongPress:10 (long-press START, a confirmed button) so quit works without the rewind code. The broken rewind exit (LongPress:15 -> raw 14) was an assumed code that isn't a real button. Nudge keys left unchanged (JoyLTiltKey=8 stays) so the working nudge isn't broken.
- A working exit also fixes the log-wipe: clean exit + safe eject retains the log (power-off was losing the unsynced file). Next run: press rewind, left nudge, forward nudge in order (3x each) up front; the surviving log gives their raw codes -> set them config-only.

## 2026-12-29 — r35: flip-not-reconfigure present + on-screen FPS + timing split + durable button log
- LU ground-truth pass (their public config repo). Confirmed how LU reaches 60fps on this cabinet: two levers, both in their shipped default config. (1) Render the scene at 1080p (BackBufferScale=0.5 = 3840x2160 x 0.5). (2) Present each surface by FLIPPING its KMS plane instead of reconfiguring it every frame (KMSPlaneDriven=1 + per-surface PlaneFlip=1; their comment: "flips it rather than reconfiguring the CRTC"). Everything else matched ours (SyncMode 0, FXAA 1, AAFactor 1, MaxTexDimension 3072, DisableAO 1, SSRefl/PFReflection 0).
- Our present path did the expensive thing every frame: re-set the plane's CRTC rect, SRC rect and blend + a drmModeGetCrtc ioctl, then a blocking atomic commit. That full per-frame plane re-validation (plane scaling is costly to re-check) is a fixed per-frame cost independent of resolution — consistent with r33 being ~20fps even at 1080p.
- r35 fix (engine): once the first commit latches the plane geometry, steady-state presents swap FB_ID only (fast path), skipping the re-validation and the ioctl. Applies to main + aux planes. A flip-commit error falls back to a full reconfigure so one bad commit can't freeze the panel. screens.cfg flip.enable=0 forces the old full path for A/B triage in one session.
- We already render at 1080p via the r33 plane-scale (1080p surface -> 4K plane), so we did NOT also set BackBufferScale=0.5 — stacking it would drop to 540p. Plane-scale is our equivalent of LU's render-at-1080p lever; the new lever here is the flip present. Both of LU's levers are now present.
- Instrumentation (every build carries what proves/disproves the next question):
  - On-screen FPS readout (lower-left, 7-seg, tunable via fps.corner/fps.rot/fps.scale) — live gameplay feedback. The existing [atgames-fps] log is unchanged.
  - [atgames-frametime] once/sec: avg frame ms vs present ms vs render ms — localizes whether the remaining cost is in present or render.
  - flip.enable toggle for on/off comparison against the overlay.
  - Durable fsync'd button log (data/buttons.log): rewind/left-nudge/front-nudge raw codes now survive a power-off.
- Button-mapping correction to the prior entry: LU's docs/config DO define nudge BUTTON ids (left/front/right) and map them to the tilt keys — the earlier note that LU had no nudge-button codes was imprecise. But LU's ids live in a different input enumeration than our raw-joystick path (our confirmed left-flipper code equals their left-nudge id), so they are NOT directly portable. Ground truth for our raw codes is still the on-cabinet button log — now power-off-proof.
- Build run 52650571158 (private CI). Delivery pending: write engine binary direct to stick + md5 verify when the drive is connected; overlay + flip default on, so no screens.cfg change is required to activate them.

## 2026-12-29 — r37: non-blocking page-flip present (the 60fps lever)
- Instrumentation payoff: the r36 frametime split localized the bottleneck. On the playfield-correct baseline (plane-scale, flip off, overlay off) the main present was ~22-30ms per frame while render was only ~12-15ms -> the render thread was stalling on a blocking atomic commit (waiting for vblank), not GPU- or CPU-bound. Render is already fast enough for 60.
- This also corrected two earlier wrong calls: (1) the FB-only "flip" did NOT reduce the present (present stayed ~27ms with flip on), so flip-vs-reconfigure was never the lever; (2) the playfield corruption (stale top / live bottom) was the on-screen FPS overlay, not the flip or the plane — confirmed because it persisted with flip off and vanished with the overlay off (fps.osd=0). Baseline playfield now renders correctly.
- r37 fix: submit the main (Primary plane) steady-state commit as a non-blocking page-flip (DRM_MODE_ATOMIC_NONBLOCK | PAGE_FLIP_EVENT) so the commit returns immediately and the next frame's render overlaps the pending flip. A page-flip handler frees the buffer the flip replaced; a bounded drainFlip() completes the previous flip before each new commit (no EBUSY, vblank-paced). Full plane props are kept so the 1080p->4K scaler survives (the FB-only flip can't be used on a scaling plane). First frame stays a blocking modeset; aux planes stay blocking (throttled, not the bottleneck).
- Buffer lifecycle: hold currentBo + boToRelease across one flip, released by the handler; drainFlip bounded to ~50ms so a lost event drops one frame instead of hanging. Toggle: screens.cfg present.nonblock=0 reverts to the blocking commit.
- Also this session: full button map resolved from a ground-truth 5/10/15-press protocol on the cabinet button log -- left nudge (raw14->JoyLTiltKey=15), right nudge (raw7->JoyRTiltKey=8), forward/center nudge (raw0->JoyCTiltKey=1), rewind (raw6->JoyPauseKey=7); written config-only. Guaranteed exit is HOME pressed 3x (force-quit in our glue, independent of VPX's JoyExitGameKey, which never exited on any button).
- Delivered direct to stick (engine md5 df809d74..., verified on-stick) + screens.cfg present.nonblock=1. Config: plane-scale, flip off, overlay off. Re-test pending: expect the [atgames-fps] trace to climb toward 60 and [atgames-frametime] present to drop well below frame time; if it tears/stalls, present.nonblock=0 reverts.

## 2026-12-30 — r38/r39/r40: present bottleneck fully isolated -> it is CPU/GPU serialization, not the present mechanism
- r38 added eglSwapInterval(0) (our engine never set it; Mali GBM default is vsync-on). On-cabinet: zero change — frame still ~33ms (30fps), present still ~22ms. So neither the non-blocking commit (r37) nor the swap interval was the lever.
- r39 instrumentation: split the single "present" figure into drain / swap / lock / commit, plus a count of distinct scanout buffers (bopool), logged once/sec. Also added an opt-in async-flip lever (present.asyncflip, default off, with retry-without-async fallback).
  - Result (cabinet): drain ~0.5ms, lock ~0.0ms, commit ~0.0ms, bopool 8. ALL of the ~17ms is inside the GL swap (glFlush + eglSwapBuffers). The atomic commit is genuinely instant; the buffer pool is deep (8), not starved. Every lever chased in r37/r38 was aimed at the wrong step.
- Resolution test: dropped the scene render resolution by 4x — zero change to the swap time. So the swap cost is NOT pixel/fragment bound. (Reverted; it only costs sharpness.) Note: our plane-scale already renders the scene at the same 1080p the reference 60fps package renders at, so we were never above their resolution to begin with.
- r40 added an opt-in glFinish-before-present timer (diag.gpufinish) to measure true GPU frame time isolated from any swap wait.
  - Result (cabinet): gpu ~17ms, and with the GPU drained first the swap drops to ~0. So eglSwapBuffers was never a vsync wait — it was blocking on the GPU to finish the frame. The frame is GPU-bound at ~17ms, and it runs SERIALLY with the ~12ms of CPU prep (12 + 17 ≈ 29 -> 33ms -> 30fps).
- Root cause (verified against the reference 60fps package's own engine log): same engine, same sync mode (VSM_NONE), same frame loop, same 1080p render. The only difference is the present. Our present (eglSwapBuffers + gbm front-buffer lock) requires the GPU to finish before it returns, so CPU and GPU cannot overlap. The reference build presents via an engine-owned EGL path (swap_interval=0, async page-flip) that returns without waiting, so its GPU renders frame N while the CPU prepares N+1 -> ~max(12,17) ≈ 17ms -> ~60fps.
- Conclusion / next lever: make our present non-blocking w.r.t. the GPU (present with ~1 frame latency; finish the just-rendered buffer asynchronously via a fence and commit it the next iteration) so CPU and GPU overlap. Two candidate routes: (A) hand-roll the async present in our display layer; (B) switch the engine to its native frame-pacing mode (designed for exactly this overlap) + feed it a real 60Hz refresh (the grafted display currently reports refresh rate 0) + flush the GPU early at submit. Plan: try B first (lower risk, engine-native), fall back to A. Instrumentation already in place (present-split + gpu timer) proves/disproves overlap in one run.
- Build state: r40 on the stick (engine md5 17bb2897...), BackBufferScale reverted to 1.0, diag.gpufinish on for the measurement run that produced the GPU number above. No fix shipped yet — awaiting go-ahead on route A vs B.

## 2026-12-30 — r42-r46: Path A (pipelined present) — overlap works, custom scanout buffers don't display (ceiling)
- Goal: break the CPU/GPU serialization found earlier (CPU ~12ms + GPU ~17ms run serially -> ~30fps). Approach: render each frame into our own ring of scanout buffers and page-flip the one finished a frame ago, so the CPU prepares frame N+1 while the GPU renders frame N.
- Result on the overlap: IT WORKS. With the pipeline on, frame rate rose ~30 -> ~40fps and the present figure dropped from ~22ms to ~9-11ms. CPU and GPU are overlapping. All behind a screens.cfg toggle (present.pipeline), default off, with automatic fallback to the blocking path.
- Result on display: the playfield was BLANK through the pipeline across every variant tried: ARGB buffers (r42), 3 vs 4 slots, native-visual format (r43), and forced XR24/XRGB8888 LINEAR + 4 slots to match the reference engine exactly (r45).
- Decisive test (r46): fill a scanout buffer with solid RED and present it (no blit at all). Screen stayed BLACK. The log confirmed the frame was committed to the playfield plane cleanly (present ok, no AddFB/commit errors). So it is NOT the blit and NOT a silent present failure -- our own gbm_bo + dma_buf EGLImage buffers, rendered via FBO, simply do not scan out on this Mali/libmali, even for a plain clear.
- Why: the GPU renders fine (that is the working 30fps). The failing step is the GPU->display hand-off for THIS buffer type. The gbm_surface + eglSwapBuffers buffers DO scan out (the 30fps path proves it) but eglSwapBuffers blocks on GPU completion, which is what forced the custom-buffer approach in the first place. The reference engine squares this with an owned-EGL + render-slot setup whose scanout detail is not in its logs and whose source is not public (its repo is tables/config only).
- Diagnostic note for the future: glReadPixels on these FBOs is unreliable here -- the working (displaying) run reads the render target back as 0,0,0,0 too. Use the physical screen (e.g. a solid-color clear) as ground truth, not readbacks.
- Decision: shipped state is the solid 30fps (present.pipeline off). The overlap path is proven; the only blocker is making our own scanout buffers display, which needs a reference-engine detail we can't see. Fastest unlock is asking AtGames/LU directly rather than more blind cabinet iteration. 60fps parked, not abandoned.
- Instruments left in the engine (all behind default-off toggles): present.pipeline (ring pipeline), present.asyncflip, diag.gpufinish (true GPU-time timer), diag.ringclear (solid-red scanout test), present-split logging (drain/flush/eglswap/lock/commit + bopool).
