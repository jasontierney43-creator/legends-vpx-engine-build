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

## 2026-12-30 — r47: LINEAR-modifier fix ruled out; 60fps attempt concluded (ceiling confirmed)
- Hypothesis: our scanout buffers were allocated with an unspecified modifier and the legacy framebuffer assumed LINEAR, so a tiled/compressed layout could scan out as black. Fix: allocate with gbm_bo_create_with_modifiers(LINEAR) + build the FB with drmModeAddFB2WithModifiers(LINEAR), and log the BO's actual modifier.
- Result (cabinet): still black (solid-red scanout test). The log settled it: ring BO modifier was ALREADY 0x0 (LINEAR) with plain creation (the primary plane offers no AFBC, so gbm hands back LINEAR anyway), framebuffers built via AddFB2WithModifiers with no errors (fb=220..223), frame committed to plane 54 cleanly. So the modifier was never the cause.
- Net: we have now matched every VISIBLE reference-engine parameter -- XR24 format, LINEAR layout, 4 scanout slots, modifier-aware framebuffer, clean non-blocking plane commit -- and our own gbm_bo + dma_buf EGLImage buffers still do not scan out on this Mali/libmali, even for a plain clear. The CPU/GPU overlap itself works (30->40fps); the only unsolved piece is the GPU->display hand-off for self-allocated buffers, and the remaining difference from the reference engine is its owned-EGL buffer mechanism, which is not exposed in its logs and whose source/binary are not available to us (binary is DRM-protected; using it is out of scope).
- Decision: 60fps parked (not abandoned). Shipped state = solid 30fps (present.pipeline off), a complete working engine (3 screens, correct orientation, buttons, exit). All pipeline instruments remain in the engine behind default-off toggles (present.pipeline, present.asyncflip, diag.gpufinish, diag.ringclear, present-split logging) for a future attempt if new information surfaces.
- Architecture note (verified): the reference per-table .elf is a Go DRM launcher/wrapper, not the engine; it execs a separate VPinballX_GL-<ver>-alp4k engine binary that lives with the main app on the thumb drive (External Apps model), DRM-locked to signed tables.

## 2026-12-30 (eve) — LOCKED-SETTINGS registry + overlay double-playfield re-tripped
- Problem: the "double playfield" returned while chasing 60fps. Burned several cabinet runs re-testing BackBufferScale (0.5 vs 1.0) and the ring (present.pipeline on/off) — all a dead end. Ground truth this run: VPX renders ONE playfield (FBO fill bbox = single, full 1920x1080); the ring OFF still doubled; the test-pattern path was clean. So the duplicate is added in the on-screen path, not the render or the ring.
- Root cause (already documented at r37, 2026-12-30): the on-screen FPS overlay. It rebinds the physical surface + changes GL state in VPX's shared context -> "stale top / live bottom" double playfield. It was re-enabled this session to watch FPS while tuning, which re-introduced the exact bug r37 had solved.
- Fix (config-only, no rebuild): fps.osd = 0. FPS is read from the [atgames-fps] log instead of the overlay. present.pipeline restored to 1 (the known-good ~40fps overlap). Same engine (r50, md5 c40c19ac...). This returns to the confirmed-good state: 3 screens correct, playable, ~40fps.
- PROCESS FIX (Jason's call): settings that reintroduce a solved bug are now marked LOCKED in a header block at the top of screens.cfg (travels with the file) AND here:
  * fps.osd = 0           LOCKED — =1 => double playfield (overlay corrupts shared GL context). r37 + this entry.
  * present.infence = 0   LOCKED — =1 => cabinet hard-crash/reboot (display driver can't take a handed-off in-fence). r52.
  * present.directscanout = 0  LOCKED — =1 => blank/mirrored playfield; self-allocated scanout buffers don't display on this GPU. r42-r51.
  * present.pipeline = 1  SAFE/GOOD — ring overlap ~40fps, no image bug (=0 => ~30fps).
  * BackBufferScale 0.5 gives NO fps gain (render is not pixel-bound, r38) — keep 1.0.
- Rule going forward: before changing any present.*/fps.*/display setting to chase fps, check the LOCKED list first. Do not re-test a LOCKED setting without a new reason recorded here.

## 2026-12-30 (eve) — engine MISMATCH on stick found; restored proven r40 baseline
- CRITICAL: mid-debug, md5 of the engine actually on the stick was 0abf6f74... (14,837,728 bytes) — matches NONE of our builds (not r40/r50/r51/r52). An unknown binary had replaced the r50 (c40c19ac) we believed was running. This likely polluted tonight's results: config reasoning assumed r50's code while an unverified binary ran. Lesson: md5-verify the engine on EVERY delivery AND before trusting any cabinet result, not just after a write.
- Decision: stop tuning against an unknown binary. The double-playfield rides with the r50 "landscape-FBO + straight copy" change (60-chase); the proven single-playfield path is the PORTRAIT FBO + rotate-blit from r34-r40 (BUILD-LOG r37: "Baseline playfield now renders correctly"). Restored r40 (md5 17bb2897, 14,830,976 bytes) — portrait FBO, no ring code, most-instrumented of the good builds (diag.gpufinish + present-split).
- Config pairing (already on stick): main.fbo=1 (r40 portrait-FBO path), main.res=1080 (plane-scale 1080p->4K), main.rot=90, fps.osd=0 (LOCKED). r40 has no present.pipeline code so that line is ignored. Expect: single correct playfield on all 3 screens, ~30fps. 60 to be re-chased later WITHOUT the landscape FBO.
- Pending: Jason to confirm single playfield on cabinet.

## 2026-12-30 (eve) — RESTORED r45 as the known-good baseline (from conversation review)
- Went back through the actual conversation (not the summary) at Jason's direction. Ground truth recovered:
  * The confirmed WORKING state was r45 engine (md5 f2ed9fe5) with present.pipeline=0 (ring OFF). Jason's words that session: "working table... solid 30fps playfield with everything working." All 3 screens, single, correct.
  * r45 is portrait-FBO + rotate-blit + XR24 LINEAR (r44/r45 format fix kills the stride shear) + srcTopDown=true (r30 fix kills the mirror). So r45 is single, correct, NOT mirrored.
  * The ring (present.pipeline=1) is what went BLANK on r45 — not doubled. Ring off = the good 30fps path.
  * The mirrored "...758" image was a SEPARATE earlier (pre-r30) build, not r45. Don't conflate.
  * The DOUBLE playfield came in later with r50's LANDSCAPE-FBO + straight-copy change (60-chase). That change is the culprit, confirmed by Jason: "comes back when you chase 60."
  * Also confirmed earlier (turn ~390): DMD/backglass secondary rendering caused flicker; r34 throttle + r30 fix tamed it. r45 runs them throttled (dmd.maxfps=30, bg.maxfps=20).
- Deployed: engine f2ed9fe5 (r45) + screens.cfg {main.fbo=1, present.pipeline=0, present.directscanout=0, present.infence=0, main.flipx=0, main.flipy=0, main.rot=90, main.res=1080, fps.osd=0, dmd.maxfps=30, bg.maxfps=20}. Both md5/verified on stick.
- BASELINE LOCK (engine+config are a SET; never split): r45 f2ed9fe5 + the config above = single correct 3-screen playfield, ~30fps. Any 60 attempt starts from here and must NOT reintroduce the landscape FBO (r50) or the ring display path (blank on this Mali).
- Pending: Jason to confirm single correct playfield.

## 2026-12-30 (eve) — ✅ CONFIRMED-GOOD BASELINE (Jason: "single render screen in the correct orientation")
- After a long night of failed attempts, Jason confirmed a SINGLE, correct-orientation playfield with this COMPLETE MATCHED TRIO. Deployed and md5-verified on stick together:
  * Engine:        r34  md5 31270e6d3fc7297f4bac9add523d3659  (pre-ring)
  * screens.cfg:   md5 df1d2578fb3bf30422ca68bdd7f5bdc1   (KEY: main.fbo = 0)
  * VPinballX.ini: md5 b170d6eddf0fe14f9750b51a233ea774
- THE ROOT-CAUSE LESSON (what cost the whole night): the FBO blit (main.fbo=1) is the source of every mirror / shear / double-playfield symptom. VPX renders a correct, full-screen playfield STRAIGHT to the panel on its own (direct render, main.fbo=0, plane-scales 1080p->4K). The FBO blit was "a wrong overlay on top of it" (per the r34 config's own comment). Direct render = no blit = nothing to mirror, shear, or double.
- WHY r45/r50 kept failing tonight: both are ring-era engines whose render is GATED behind the FBO (main.fbo=0 -> black), so they FORCE the broken FBO-blit path. r50 additionally switched to a landscape FBO (the doubling). The exact ini that once matched r45's FBO path is not intact in saved files, so r45 could not be reproduced clean.
- LOCKED / DO-NOT-SPLIT: these three files are a SET. Do not mix an engine from one era with configs from another (that produced the mirror+shear repeatedly tonight). FPS here is ~20 (r34 pre-ring, plane-scale). 
- FUTURE 60-CHASE RULE: must keep main.fbo=0 (direct render) OR solve the FBO-blit correctly in a rebuild FIRST (verified single on cabinet) before any ring/landscape work. Do NOT reintroduce main.fbo=1 blit, the landscape FBO (r50), the ring display path (blank on this Mali), in-fence (crashes), or the fps.osd overlay (corrupts) — see earlier LOCKED-settings entries.
- Open item (not tonight): regain the ~30fps (r45) and 60 goal from THIS baseline, via a clean rebuild that keeps direct render. Jason's time on the cabinet is done for tonight.

## 2026-12-30 (eve) — baseline refined r34 -> r40 (same image, adds the exit)
- r34 rendered the single correct playfield but PREDATES the HOME x3 force-quit (added r36), so there was no working exit — unusable as a daily baseline.
- Verified in source: r40's direct-render path (main.fbo=0 -> skip FBO blit -> swapAcceleratedDisplay) is byte-identical logic to r34's, so r40 renders the SAME correct single playfield. r40 also has the HOME x3 exit ([atgames-exit] HOME x3 -> exit(0)).
- NEW LOCKED BASELINE (matched set):
  * Engine:        r40  md5 17bb289703ac66135672d546053d18c7  (direct-render + HOME x3 exit)
  * screens.cfg:   main.fbo=0, main.res=1080, main.rot=90, flips=0, dmd.maxfps=30, bg.maxfps=20, fps.osd=0, flip.enable=0, present.nonblock=1, diag.gpufinish=0
  * VPinballX.ini: md5 b170d6eddf0fe14f9750b51a233ea774
- KEY: main.fbo=0 (direct render) stays. The FBO blit (main.fbo=1) is the mirror/shear/double source — never re-enable without a verified rebuild. Exit = press HOME 3x quickly.
- Pending: Jason to confirm r40 renders single+correct AND HOME x3 exits.

## 2026-12-30 (eve) — image-safe FPS candidate on the direct-render baseline (for one cabinet test)
- Assignment (Jason): build that improves FPS without new image failures/double playfields; + working/broken timeline (TODAY-TIMELINE.md); + cross-platform FPS checklist (VPX-FPS-CHECKLIST.md).
- Finding from the checklist: we ALREADY have every major standard VPX lever (AO/reflections/bloom/supersampling off, 1080p render). Not missing low-hanging fruit. The deep bottleneck (CPU/GPU serial present, ~30fps) needs overlap the ring can't display on this Mali — so 60 is not reachable by settings.
- The one image-safe lever that moves our number: harder secondary (DMD/backglass) capture throttle — it's half the ~12ms CPU prep in the serial budget, and touches only capture rate (never render/display), so it cannot double/mirror/fail the image.
- CANDIDATE (deployed + md5-verified, matched set):
  * Engine: r40 17bb289703ac66135672d546053d18c7 — UNCHANGED (direct render main.fbo=0 + HOME x3 exit) → image stays the confirmed-good single correct playfield.
  * screens.cfg: main.fbo=0, bg.maxfps=10 (was 20), dmd.maxfps=20 (was 30), fps.osd=0. ← the FPS lever.
  * VPinballX.ini: view/camera settings BYTE-IDENTICAL to confirmed-good (ScreenPlayer 0/8/90, ViewCabMode=2, ViewCabRotation=180) so image can't change; ADDED image-safe perf toggles (MSAASamples=0, BallTrail=0, RaytracedBallShadows=0, DynamicAO=0, MaxPrerenderedFrames=0, MaxTexDimension=3072); FIXED button map (JoyExitGameKey=LongPress:10, JoyLTiltKey=15, JoyRTiltKey=8, JoyCTiltKey=1, JoyPauseKey=7).
- Expectation: image unchanged (view settings identical, direct-render path untouched); FPS improves from the throttle. Realistic landing ~mid-30s (in the 30-40 target); not guaranteed. Confirm on cabinet: image still single+correct AND FPS (read from [atgames-fps] log, overlay stays off).
- NOT done (would break image or not reachable): the ring/overlap (blank on Mali), landscape FBO (double), in-fence (crash), fps.osd overlay (double). 60fps remains blocked on the present-overlap problem.

## 2026-12-30 (eve) — CORRECTION: ring scanout buffers DO display (red-screen r48 supersedes r46/r47)
- The r42–47 entries concluded "our own gbm_bo/dma_buf ring buffers don't scan out on this Mali" based on r46's solid-red test showing BLACK. THAT CONCLUSION IS WRONG — superseded by r48.
- r46 was a FALSE NEGATIVE: main.fbo=0 gated out the entire ring-render block, so the red clear never executed. Black = nothing drawn, not a display failure.
- r48 (corrected, main.fbo=1): the ring buffer cleared to RED DID show red on the panel; coherency readback GL=255,0,0,255 confirmed. => self-allocated ring scanout buffers DO display + page-flip to screen on this cabinet.
- IMPLICATION for the 60fps path: scanout is NOT the ring's blocker. The ring overlap already hit ~40fps AND the buffers display. The remaining unsolved piece is rendering VPX's CORRECT single image INTO the ring slot without the double (r50 landscape-FBO blit) / mirror (r51 direct-scanout). That's a render-target-binding problem, not a hardware scanout limit — more tractable. Ring path odds revised UP (~50%).
- Do NOT re-cite "buffers don't scan out" as a reason to avoid the ring. The real work is correct-content-into-slot.

## 2026-12-30 (eve) — app #2 (ring-test harness) + app #1 CPU-governor lever, both on stick
- TWO-TRACK setup delivered. Both md5-verified on stick; app #1 engine (r40 17bb2897) + configs byte-identical/untouched.
- APP #2 (RISK TRACK) external/vpx-ring-test/vpx-ring-test.elf md5 476f0621eb0186735b2713397fe41e8e:
  * Standalone harness, NO VPX. Renders an asymmetric white "F" into its own ring of scanout slots and presents via non-blocking atomic page-flip (pipeline), cycling slots = LU's overlap method in isolation. In-fence path does not exist in this branch's display layer (cannot be engaged).
  * Reads: the "F" on the playfield screen. upright+single = method works on this Mali; mirrored/sideways = orientation bug (the r51 flip, fixable); doubled = still a content-into-slot problem; blank = buffers don't present via this path. FPS + per-second trace in data/ring-test.log. Red marker = GL surface origin corner (orientation reference).
  * Tunable (data/ring-test.cfg, no rebuild): present.pipeline, present.nonblock, diag.gpufinish, main.res, hold.seconds. Holds 30s, returns to menu.
  * Separate folder + own launcher; never touches vpx-engine/vpx-table-test.
- APP #1 CPU LEVER (SAFE TRACK) external/vpx-table-test/vpx-table-test.elf md5 77498843798fd54b5be490277a09a578:
  * Launcher-only change (engine + all configs byte-identical). Idea #1 isolated: force CPU governor=performance before launching the engine. Logs each cpufreq policy's governor+max_freq BEFORE, sets performance, re-logs governor+cur_freq AFTER -> baseline + confirmation + big/little core map (for a future affinity step). In data/tabletest.log.
  * Governor is system-wide and persists until reboot.
- ISOLATION NOTE for testing: run APP #2 FIRST (or reboot between), because once APP #1 sets performance it stays set, which would also affect a later APP #2 run.
- Pending: Jason to run both; report the F (app #2) + FPS from logs (both).

## 2026-12-30 (eve, cont.) — app #1 CPU track switched from governor to big-core affinity; baseline ini md5 corrected
- DECISION (Jason): a system-wide CPU governor change is NOT how a sandboxed app (LU) gets frame rate — it needs elevated privilege the app sandbox wouldn't have, and the platform wouldn't let an app alter native-software clocking. Dropped the governor lever entirely.
- Framing locked in: app #2 = GPU track (overlap/async present, the "F" harness); app #1 = CPU track.
- APP #1 launcher r23 (md5 7df66b664641e2f8efbec07ee6bd8cbd) replaces the governor build (77498843...) in app #1's slot:
  * Big-core affinity lever (per-process, no system-wide effect): builds the affinity mask from cpufreq with NO hardcoded CPU numbers -- finds the global max cpuinfo_max_freq, unions related_cpus of every policy matching it (the A76 big cluster). Child sets sched_setaffinity just before execv, so the engine + every thread it spawns inherit the mask; nothing else on the system is touched.
  * Subset safety: pins only when 1 <= big < total_online; otherwise leaves affinity at default (never worse than baseline). Requested + effective Cpus_allowed logged.
  * Read-only CORE MAP logged (per-cluster CPU lists + max_freq + /proc/cpuinfo part ids 0xd05=A55 / 0xd0b=A76) -> proves the mask picked the right cores, and preps future CPU ideas.
  * Engine r40 (17bb2897...), screens.cfg (main.fbo=0, bg.maxfps=10) and VPinballX.ini all byte-identical/untouched; only the launcher elf changed.
- BASELINE CORRECTION: confirmed-good app #1 config ini is md5 b7d8b7b733c8cb942a5a096f2af5d69a (NOT b170d6ed..., which was an earlier r33 snapshot). Diff b170d6ed->b7d8b7b7 is only image-safe perf toggles (MSAA/BallTrail/RaytracedBallShadows/DynamicAO off, MaxPrerenderedFrames=0, MaxTexDimension=3072) + control map (JoyPauseKey=7, tilt keys, exit LongPress:10). None touch render correctness; main.fbo=0 governs that and is intact. Treat b7d8b7b7 as the app #1 baseline ini going forward.

## 2026-12-30 (late) — CORRECTION: confirmed baseline is the r34 TRIO, not r40/b7d8b7b7
- My earlier entries this session (incl. the "baseline ini = b7d8b7b7" note above) were WRONG. Verified against the transcript (turns 874-875):
  * At turn 874 the COMPLETE MATCHED r34 TRIO was delivered: engine r34 md5 31270e6d3fc7297f4bac9add523d3659 (pre-ring, direct render) + screens.cfg md5 df1d2578fb3bf30422ca68bdd7f5bdc1 (main.fbo=0, main.res=1080, main.rot=90, bg.maxfps=20) + VPinballX.ini md5 b170d6eddf0fe14f9750b51a233ea774.
  * At turn 875 Jason confirmed it: "single render screen in the correct orientation." THIS is the confirmed-good baseline.
- r40 (17bb2897), screens.cfg 268d40c4 (bg.maxfps=10) and ini b7d8b7b7 were the UNCONFIRMED "image-safe FPS candidate" built AFTER turn 875 (the new build Jason was about to test when the convo turned hypothetical). Never confirmed to render correctly. Do NOT treat any of them as baseline.
- ACTION: app #1 restored to the exact confirmed r34 trio (engine 31270e6d + screens.cfg df1d2578 + ini b170d6ed), with the r23 big-core-affinity launcher (7df66b66) as the ONLY change on top. This isolates the affinity variable against the render Jason actually verified. Expect ~20fps (the confirmed trio's rate), single correct playfield on all 3 screens.
- The image-safe config changes (MSAA/BallTrail/RaytracedBallShadows/DynamicAO off, MaxPrerenderedFrames=0, MaxTexDimension=3072, bg.maxfps 20->10) remain a SEPARATE, not-yet-confirmed candidate to layer in later one variable at a time -- not bundled into app #1.
- LESSON (again): trust the transcript over the running summary for version/md5 facts. The summary had drifted to r40-as-baseline; Jason's memory (r34) was correct.

## 2026-12-31 (late) — upstream vpinball/standalone recon (chasing the RK3588 README lead)
- Pulled vpinball standalone branch and read it directly. Findings:
  * README DOES list RK3588 as a supported Linux target ("x64/arm, incl. RaspberryPi and RK3588"). Does NOT mention ALP 4K or AtGames (that part of the forwarded summary was embellished).
  * __RK3588__ is a dead define: set by cmake -DBUILD_RK3588=ON but used in ZERO #ifdefs. Upstream "RK3588 build" = generic aarch64 + GLES 3.0 + panfork-mesa (open Mali driver) + mali-g610-firmware environment. No chip-specific render/display code to borrow.
  * DRIVER DIFFERENCE (key): upstream RK3588 targets panfork-mesa; our cabinet runs the proprietary libmali blob. Upstream's vsync/frame-pacing assumptions don't transfer to the blob.
  * Frame-pacing: VideoSyncMode enum = NONE(0) VSYNC(1) ADAPTIVE(2) FRAME_PACING(3) INVALID(4). Upstream DEFAULT (unset SyncMode) = FRAME_PACING(3), a CPU/GPU overlap pipeline (OnIdle phases Collect/Submit/Finish). Present path = SDL_GL_SwapWindow; FRAME_PACING sets SDL_GL_SetSwapInterval(0) + software uSleep pacing + WaitForVSync.
- CORRECTION to the mid-dig idea of flipping to SyncMode=3: NOT the key. Our own log (r38-r40 root-cause) already proved the 60fps reference (LU) runs the SAME SyncMode=0 (VSM_NONE) we do and still hits 60 — the only difference is the PRESENT (async KMS plane-flip vs our blocking eglSwapBuffers+bufferlock). SyncMode=0 is LOCKED/deliberate (avoids "failed to create the synchronization device" error; matches reference). Do NOT flip SyncMode to chase fps — unproven on our graft and likely re-triggers that error.
- Conclusion: recon closed doors, opened none. No upstream RK3588 trick, no free frame-pacing win, no upstream KMS-plane-flip code to borrow (upstream swaps via SDL). Reinforces app #2 (hand-rolled non-blocking async page-flip / ring) as the correct and necessary path, matching LU's "flip the plane, don't reconfigure the CRTC" method.
- New small to-do surfaced: our grafted display reports refresh rate 0 -> feed it a real 60Hz so any frame timing has a correct clock (relevant whichever present path wins).

## 2026-12-31 (late) — SDK display-layer recon: root cause confirmed at source; app #2 pattern validated
- Mined the pristine AtGames SDK (sdk-external-apps-0.3.0) display layer + its README directly.
- ROOT CAUSE confirmed at source: the pristine SDK present (AcceleratedDisplay.cpp presentAtomic) does a BLOCKING atomic commit in steady state -> drmModeAtomicCommit(fd, req, flags, nullptr) with flags=0 (only the first primary frame uses ALLOW_MODESET). No DRM_MODE_ATOMIC_NONBLOCK, no DRM_MODE_PAGE_FLIP_EVENT. Plus all 3 screens' commits serialize behind one global g_drmCommitMutex, so Main+DMD+backglass blocking waits stack. This IS the ~22ms present. The SDK ships it blocking; LU replaced it. SDK README documents only this one present path and says nothing about async/60fps.
- APP #2 VALIDATED at source: our modified AcceleratedDisplay.cpp non-blocking path uses the CORRECT pattern -> flags = DRM_MODE_ATOMIC_NONBLOCK | DRM_MODE_PAGE_FLIP_EVENT with userData + pageFlipHandler; per-ring-slot EGL fence; submitPipelineFrame implements a 1-frame-latency pipeline (present last frame's finished buffer while this frame's GPU work is in flight; clientWaitSync on pending fence + drainFlip both ~0 when overlap works); drainFlip bounded (64 iters / 50ms) so a lost vblank event can't hang the render thread. DRM mechanism is sound.
- Therefore app #2's OPEN RISK is NOT the present mechanism/flags -- it is content-into-ring-slot correctness (black/mirrored/coherency). The code is already instrumented for it (ring center-pixel read + GL-vs-gbm_bo_map coherency split). This is empirical -> the "F" cabinet test answers it; no doc can.
- Upstream/driver note already on file: upstream RK3588 = panfork-mesa; cabinet = libmali blob. No upstream KMS-plane-flip code to borrow (upstream swaps via SDL).
- CONCLUSION: DRM kernel docs downgraded from fix-finder to optional cross-check. Only narrow residual value: (a) multi-plane page-flip event demultiplexing on the shared DRM fd, (b) atomic OUT_FENCE vs EGL clientWaitSync. Real next gate = run the F test.

## 2026-12-31 (late) — DRM/KMS atomic + rockchip research: app #2 pattern validated against kernel docs
- Validated our non-blocking present against primary sources (libdrm/kernel/dri-devel):
  * Per-CRTC events: atomic delivers ONE flip-complete event per CRTC in a commit. user_data disambiguation is valid for us because we do ONE commit per screen; page_flip_handler2/crtc_id is only needed when a single commit spans multiple CRTCs (we don't). Our version-2 handler keyed on the state pointer is correct.
  * EBUSY rule: a 2nd NONBLOCK commit while one is pending returns -EBUSY; must drain the previous flip first. Our drainFlip() does this -> correct.
  * Ring/1-frame-latency is the documented way to sustain full rate ("flip submitted after vblank N completes during vblank N+1"; use as many buffers as needed). Our ring design matches.
- Trap avoided: DRM_MODE_ATOMIC_NONBLOCK (return now, flip at vblank; what we use; fine) is NOT DRM_MODE_PAGE_FLIP_ASYNC (immediate, tearing). rockchip does NOT support async page flip -> never add PAGE_FLIP_ASYNC, it would be rejected. LOCKED: do not use PAGE_FLIP_ASYNC on this hardware.
- Dead end closed: atomic OUT_FENCE is semantically identical to the flip-completion event we already use -> no benefit to switching. Do not pursue OUT_FENCE.
- UNVERIFIED (do not treat as fact): possible driver-level cross-port page-flip serialization on older rockchip kernels. The one primary source found is about AXI-clock-scaling modesets (page flips don't wait there) and does NOT address older-kernel behavior or name a version. Tied to the cabinet's exact kernel; only the cabinet can answer.
- TEST PLAN refinement: run the F test PLAYFIELD-ONLY first (one screen/plane) to isolate overlap + content-into-slot from any multi-screen/kernel-version effect. Then add DMD+backglass; degradation only with all 3 live would point at the cross-port unknown.
- Conclusion: no code change needed before the F test; app #2's DRM usage is correct by the book.

## 2026-12-31 (late) — exhaustive source hunt CLOSED: VPXS 4KP engine is a closed binary; method fully reconstructed from public config
- Settled where LU's engine comes from, three ways:
  1. LU project doc (vpx4kpproject.adoc): says VPXS is "not developed by us," links to stock upstream vpinball/vpinball/tree/master/standalone.
  2. GitHub code search repo:vpinball/vpinball "KMSPlaneDriven" = 0 results (code/commits/PRs/all).
  3. Global GitHub search "KMSPlaneDriven" = 20 hits, ALL Default_VPinballX.ini config files in vpx-standalone-alp4k forks (+ our BUILD-LOG). ZERO engine source files anywhere.
- CONCLUSION (airtight): the VPXS 4KP engine implementing the 60fps method is a CLOSED, unpublished binary (UUID-locked / DRM beta per LU's own doc). Its source is not public anywhere. Permanent wall; further searching will not surface it. Do not re-hunt for it.
- METHOD reconstructed from public config keys (what to match): KMSPlaneDriven + KMSPlaneAtomic = atomic KMS plane flip (flip plane, don't reconfigure CRTC) = our app #2; per-surface PlaneDriven/PlaneFlip + B2SGBMProducer = plane-flip EVERY surface (playfield/DMD/backglass/PUP), backglass rendered into a GBM buffer (NOT readpixels+upload); PUPDedicatedRenderThread = PUP on own thread; BackBufferScale=0.5 + SyncMode=0 = render 1080p->4K, no engine vsync (pacing via plane flips).
- NEW ACTIONABLE GAP: we plane-flip only the PRIMARY (app #2) and still CPU-capture DMD/backglass (readpixels cost). LU plane-drives ALL surfaces + GBM-producer backglass. => next architectural step AFTER app #2's F test, IF 3-screen doesn't hold 60: plane-drive the secondaries + switch backglass to a GBM producer.
- Sources read this session now comprehensive: upstream standalone source, AtGames SDK (source+docs), DRM/rockchip kernel docs, LU public config + project doc, SDK sample apps, upstream changelog. Nothing public left unread.

## 2026-12-31 (morning) — cabinet test results + app #1 r24 rebuild
- APP #2 (ring F test) RESULT: locked 60.0 fps for full 30s (1802 frames), ring ON + non-blocking flip, single CLEAN F (no double/shear/black). BREAKTHROUGH: non-blocking atomic page-flip overlap = one correct image at steady 60 on the primary plane. ONLY defect: F rotated 90deg CCW (plane rot90; harness not applying the engine path's rotation). Orientation = transform fix, not a frame-rate/integrity problem.
- APP #1 (this morning, r23 launcher + restored b170d6ed config) FAILED usefully: r34 engine has NO HOME x3 exit + old/wrong button map -> Jason could not exit -> power-off -> log truncated at engine launch (NO affinity line, NO fps). Also config had no BallTrail key -> trails ON (Jason saw them). Core map captured: big cores = cpu1,2,3,4 (A76 0xd0b) in policy1[1,2]@2352MHz + policy3[3,4]@2304MHz; little = cpu0,5,6,7 (A55 0xd05) policy0@1800MHz. Exposed affinity-mask bug: exact-global-max match would pin only cpu1,2.
- APP #1 r24 REBUILT + DEPLOYED (md5s): launcher vpx-table-test.elf = e615349d8bf9bfb63d3e730748a8cbb5 (affinity now selects A76 by part id 0xd0b -> pins cpu1-4); engine = r50 c40c19ac319e389f728c3dcd8c483c18 (Phase-2; has HOME x3 exit + glue logPresentSplit per-sec timing); config = r50+ b7d8b7b733c8cb942a5a096f2af5d69a (correct buttons, BallTrail=0, exit LongPress:10, pause=7); screens.cfg main.fbo=0 (df1d2578, bg.maxfps=20).
- Exit now covered 2 ways: engine HOME x3 + correctly-mapped LongPress:10. No separate launcher watchdog built (engine HOME x3 suffices; evdev watchdog deemed unnecessary/risky). 1080p knob: edit BackBufferScale 1.0->0.5 in data/VPinballX.ini (no rebuild).
- NEXT: app #2 harness rebuild (orientation fix + GPU-load sweep + motion) via CI, then VPX integration.

## 2026-12-31 (morning) — app #2 r2 built (orientation + GPU-load sweep + motion) + delivered
- ring-test r2 (CI run 52999337998, elf md5 7f9ce2c66faa82fd1b417b0da3129024, GLIBC<=2.17, on stick):
  * ORIENTATION: `orient` cfg knob (deg CW), default 90 to counter r1's 90deg-CCW F. Dial 0/90/180/270 in data/ring-test.cfg, no rebuild.
  * GPU-LOAD SWEEP: fragment-heavy fullscreen pass, iters/pixel ramps 0->load.max(4096) over load.steps(5) across the run. Each [ring-fps] line tagged with load level. Tests whether the ring OVERLAP holds 60 under real GPU work (r1's static F was ~free, so 60fps proved the present mechanism but NOT overlap-under-load).
  * MOTION: F slides (tearing/stutter check). Auto-returns to menu after 30s (no trap).
- Purpose: de-risk BEFORE VPX integration -- confirm orientation fix + that overlap survives load, in the cheap harness. If it sails to 60 under heavy load, VPX integration debugs one thing (wiring) not five.
- NEXT after this test: VPX table through the ring path (orientation applied), then plane-drive DMD/backglass (separate step).

## 2026-12-31 (midday) — app #2 r4: two-stage FBO->slot path (de-risk the content-into-slot binding)
- WHY: the r42-r48 record shows the ring present MECHANISM works (scanout displays, overlap ~40fps on a real table) but VPX's CORRECT image into the ring slot is unsolved (r50 landscape-FBO DOUBLED, r51 direct-scanout MIRRORED). The app #2 F-harness got a clean 60 ONLY because it drew straight into the slot -- it never exercised the engine's render->copy->slot path. Jason's call (B): reproduce + solve that copy in the fast harness BEFORE engine work, instead of spending cabinet runs on an engine coin-flip.
- WHAT r4 ADDS (behind scene.enable, default 1): render the pattern into a normal texture scene FBO, then BLIT scene->ring slot via a textured quad whose transform is fully cfg-tunable: scene.transpose (portrait vs landscape scene FBO), blit.transpose, blit.rot (0/90/180/270 CW), blit.flipx, blit.flipy. This mimics VPX's output binding; the transform is exactly the step the engine got wrong. All tunable on the stick -> the single+upright transform is found with NO rebuild, and that transform is the engine fix.
  * Corner color markers (TL=red TR=green BL=blue BR=yellow) + the asymmetric F -> double/mirror/rotation unambiguous in a photo AND in a [scene-readback] of the scene FBO (reliable: normal texture FBO, unlike the gbm/dma_buf slot whose readback the log flagged unreliable).
  * scene.enable=0 = the r3 direct path, byte-identical (known-good 60) for comparison.
- DEFAULTS aim for CORRECT on run 1: scene.enable=1, scene.transpose=0, blit.transpose=0, blit.rot=90, blit.flipx=1, blit.flipy=0 (the analog of the direct path's winning orient=90/flipx=1). present.pipeline=1, nonblock=1, gentle load sweep 0..256, motion on.
- BUILD (GitHub Actions, mini-golf-sdk branch mr-legends-screens-test, run 53017942813, 54s): vpx-ring-test.elf md5 f5be30118cbcc229b781c22319529703, aarch64, max symbol GLIBC_2.17 (<=2.26 OK). Delivered zip vpx-ring-test-r4.zip md5 11618a19f5fa6754f07f0e5bcd274f19 (external/ USB layout; inner files carry no release number).
- CHANGE-LIST vs app #2 r3: ONLY apps/vpx-ring-test/src/main.cpp (added two-stage path + blit shader + scene FBO + corner markers + readback; direct path unchanged) and apps/vpx-ring-test/ring-test.cfg (added r4 knobs). No engine, no app #1, no SDK display-layer change. App #1 untouched.
- Pending: Jason runs r4; report which outcome (single+upright / doubled / mirrored / rotated) + the [scene-readback] corner lines + fps. The winning blit transform -> ports into the engine as the content-into-slot fix.

## 2026-12-31 (early afternoon) — app #2 r4 RESULT: content-into-slot produces a SINGLE clean image (de-risk PASS); orientation 180deg off -> fix blit.rot=270
- FIRST r4 attempt accidentally ran r3 (stick still had r3 elf 0cd1da70 + r3 cfg, timestamped before the r4 delivery). Caught by reading the stick back (elf md5 + log banner "r3" + no [scene-readback]). FIX to process: r4 written DIRECTLY to the stick via the device bridge and md5-verified ON THE STICK (elf f5be3011, banner "r4", cfg has r4 knobs) before the run. Verify at the point of truth (the stick), not the artifact produced.
- r4 ran clean (log banner r4, cfg(r4) line, TWO-STAGE path ON, scene FBO 1920x1080). KEY RESULT: the scene->slot textured-quad blit produces ONE single clean image -- NO doubling. This resolves the ~50% unknown (r50 landscape-FBO doubled; the textured-quad copy does not). Content-into-slot is a tractable transform problem, confirmed.
- fps through the two-stage path == direct path (60 @0/36 iters, ~53 @73, ~40 @109, ~16 @256) -> the blit/copy adds negligible cost; ring overlap holds through the copy.
- ORIENTATION: default blit (transpose=0 rot=90 flipx=1) put the image 180deg rotated on the panel. Proven by corner markers (scene TL=red,TR=green,BL=blue,BR=yellow -> panel: yellow TL, green BL, red+blue TR, red BR = scene TL<->panel BR, TR<->BL = pure 180deg rotation, no mirror; F in photo is a 180-rotated, non-mirrored, correctly-proportioned F). DERIVED fix (not guessed): a 180deg net error is cancelled by changing blit.rot 90->270 regardless of knob sign; flip parity unchanged (net is a pure rotation). Applied as cfg-only to the stick (blit.rot=270), verified on stick. elf unchanged (r4 f5be3011).
- INSTRUMENT NOTES for next rebuild (not blocking): (a) drawF's red origin marker co-locates with the blue BL corner marker -> a spurious red appears next to blue; remove the origin marker in the two-stage path. (b) scene-readback samples the extreme corner (x=W-3) but the right-side markers are inset to ~0.93; move readback sample points onto the marker centers so TR/BR read true.
- PENDING: re-run with blit.rot=270 -> expect red TL, green TR, blue BL, yellow BR, upright readable F. That transform is then the engine's content-into-slot fix to port.

## 2026-12-31 (early afternoon) — ✅ app #2 r4 CONFIRMED: content-into-slot SOLVED (single + correct orientation)
- Jason confirmed on cabinet (blit.rot=270 run, log 12:58, verified: banner r4, cfg(r4) blit.rot=270, TWO-STAGE ON): UPRIGHT readable F, single, markers all correct -> red TL, green TR, blue BL, yellow BR. (Expected spurious red origin dot beside blue BL present; cosmetic, drawF origin marker to be removed next rebuild.)
- CONTENT-INTO-SLOT TRANSFORM (the engine fix to port): render scene into a texture FBO, then copy to the ring slot via a TEXTURED-QUAD BLIT with texcoord transform transpose=0, rot=270(CW), flipx=1, flipy=0. This is the piece r50 (landscape-FBO straight copy -> doubled) and r51 (direct-scanout -> mirrored) got wrong; the textured-quad blit with this transform is single + correct on this Mali/libmali.
- fps through the two-stage path == direct path (60 @0/36 iters, ~53 @73, ~40 @109, ~27 @146, ~22 @182, ~16 @256) -> the blit/copy is ~free; ring overlap holds through it. (Load curve is the harness's synthetic sweep; real-table fps still to be measured in the engine.)
- NET de-risk outcome: the ring present mechanism (proven earlier) + correct single-image content-into-slot (proven now) both work in isolation. Remaining unknown moves to the engine: wire VPX's real scene render through this textured-quad blit (rot=270/flipx=1) into the ring slot, keep direct-render correctness, then measure real-table fps. Secondary surfaces (DMD/backglass plane-drive + GBM producer) remain a later step.
- Process win: r4 delivered to the stick via the device bridge and verified ON THE STICK before each run (elf md5 + cfg read-back), after the first attempt silently ran the old r3.

## 2026-12-31 (afternoon) — app #2 r5: harness now uses the ENGINE's REAL copy routine (value transfers 1:1)
- WHY: r4 proved the method but used a SEPARATE harness blit, so its rot=270/flipx=1 was in the harness's convention, not the engine's -> couldn't drop straight into the engine. Jason's call: redo app #2 with the engine's actual copy code so whatever lands correct IS the engine value.
- WHAT: replaced the harness blit with the engine's Placement + buildQuad + drawTexturedQuad copied VERBATIM from AtGamesGlue.cpp (only GL-program globals renamed g_e* to avoid colliding with the load shader). Scene FBO = LANDSCAPE physical size (== engine g_mainFbo); scene drawn upright (no origin dot); srcTopDown=true (ring slot scans top row first, exactly as the engine passes). Transform via ring.rot/ring.flipx/ring.flipy = Placement.rotDeg/flipX/flipY. Readback now samples marker centers. Load sweep + fps + corner markers kept.
- So: the ring.* values that land single+upright in r5 are the LITERAL values to drop into the engine ring-path Placement. Only residual is VPX's own auto-rotate orientation of g_mainFbo, confirmable only when VPX runs.
- BUILD (Actions run 53023847073, 43s): vpx-ring-test.elf md5 fab315328ea2f2fbca01796e7d923e52, aarch64, max GLIBC_2.17. Written DIRECTLY to the stick via bridge and verified ON THE STICK (md5 + banner r5 + cfg). Delivered zip vpx-ring-test-r5.zip.
- CHANGE-LIST vs app #2 r4: only apps/vpx-ring-test/src/main.cpp (engine copy routine in, harness blit out) + ring-test.cfg (ring.* knobs). No engine, no app #1, no SDK change.
- Pending: run (default ring.rot=90/flipx=0/flipy=0) -> read markers (red TL, green TR, blue BL, yellow BR) + F upright; dial ring.* if off. Winning values -> engine ring Placement.

## 2026-12-31 (afternoon) — ✅ app #2 r5 CONFIRMED: exact engine content-into-slot value found
- Jason confirmed on cabinet (r5, ring.rot=270 run, log 13:25; verified: banner r5, cfg(r5) ring.rot=270, drawTexturedQuad rotDeg=270 flipX=0 flipY=0 srcTopDown=1): UPRIGHT readable F, single, markers all correct (red TL, green TR, blue BL, yellow BR). Scene readback perfect.
- Because r5 uses the ENGINE's own copy routine (buildQuad/drawTexturedQuad verbatim), the value transfers 1:1. **ENGINE CONTENT-INTO-SLOT VALUE (locked): Placement rotDeg=270, flipX=0, flipY=0, keepAspect=false, scale=1, off=0, srcTopDown=true**, copying g_mainFbo (landscape physical size) into the ring slot.
- fps through the engine copy routine: 60 @0/36 iters, 53 @73, 36 @109, down to ~16 @256 -- same curve; copy adds negligible cost, overlap holds.
- Residual (unchanged): VPX fills g_mainFbo via its own auto-rotate, only confirmable when VPX runs -> keep the engine transform cfg-tunable (ring.*) for one dial if VPX's orientation differs from the harness's upright content.
- NEXT: engine port -- change AtGamesGlue.cpp ring branch from the straight copy (rotDeg=0) to rotDeg=270/flipX=0/flipY=0, exposed as cfg keys ring.rot/ring.flipx/ring.flipy (default 270/0/0). New engine build; app #1 untouched. Awaiting Jason's go on the change-list.

## 2026-12-31 (afternoon) — engine r54 built + deployed: ring content-into-slot fix (first real-table ring test)
- Engine r54 (fork build, Actions run 53025881125, 9m55s): VPinballX_GL md5 a471eef429c12df5f175cc4202534272, 14,816,944 bytes, max GLIBC_2.34 (SAME profile as known-good r34 -> cabinet runs it), ring-transform + HOME x3 exit both confirmed in the binary (strings).
- SOURCE CHANGE (AtGamesGlue.cpp only): ring branch straight copy (rotDeg=0, the r50/r51 double/mirror) -> rotDeg=g_ringRot/flipX=g_ringFlipX/flipY=g_ringFlipY, defaults 270/0/0, exposed as screens.cfg ring.rot/ring.flipx/ring.flipy. Value proven by app #2 r5 using this exact drawTexturedQuad routine. Direct path, FBO creation, DMD/backglass, present mechanism all byte-identical.
- DEPLOY (option A, Jason's choice -- into app #1's slot with backups; app #1's r34 restorable):
  * BACKED UP on stick: vpx-engine/VPinballX_GL.r34bak = 31270e6d (the r34 that was live); vpx-table-test/data/screens.cfg.r34bak = df1d2578 (baseline). (VPinballX_GL.r50 backup also still present.)
  * DEPLOYED on stick (all md5-verified ON THE STICK): vpx-engine/VPinballX_GL = r54 a471eef4; vpx-table-test/data/screens.cfg = f0b82a4c (main.fbo=1, present.pipeline=1, present.nonblock=1, ring.rot=270/flipx=0/flipy=0, LOCKED: fps.osd=0/present.infence=0/present.directscanout=0). VPinballX.ini unchanged = b7d8b7b7.
- RESTORE TO r34 BASELINE: copy VPinballX_GL.r34bak -> VPinballX_GL and screens.cfg.r34bak -> screens.cfg.
- PENDING cabinet run: first real VPX table (Bally Game Show ROM) through the ring. Expect single + upright playfield; watch [atgames-fps] for real-table fps and [atgames-glue] ring copy transform line. If orientation off (VPX auto-rotate differs from harness), dial ring.* (cfg-only). Exit = HOME x3.

## 2026-12-31 (afternoon) — r54 real-table ring test: orientation SOLVED, fps 41, but double playfield = RING overlap; reverted to r34
- r54 ran a real VPX table (Bally Game Show) through the ring. RESULTS (cabinet + tabletest.log):
  * ORIENTATION: single + upright, all 3 screens correct, at ring.rot=270/flipX=0/flipY=0. Content-into-slot transform CONFIRMED on a real table. (first-try, no dial.)
  * FBO fill bbox = x 0..1900 y 20..1064 of 1920x1080 => VPX renders ONE playfield; the double is NOT in VPX's render.
  * fps = ~41 (steady 37-42) via the ring overlap -- well above the ~20-30 blocking baseline, not 60.
  * BUT the "2nd playfield" double returned (intermittent; visible to Jason, not in every still frame).
- ISOLATION TEST (cfg-only, present.pipeline=0, ring OFF): double GONE -> single playfield. => the DOUBLE is injected by the RING overlap (multi-slot pipeline), NOT the FBO blit (the blit alone renders single). NOTE: pipeline=0 also flips srcTopDown (engine passes srcTopDown=pipelined) -> orientation wrong in that test; that is a CONFOUND of the test, not a new bug. With the ring ON, orientation is correct.
- CONCLUSION: ring overlap = the only path above baseline fps (41 vs 20-30) AND the source of the double. The no-VPX app#2 harness could not surface this (it has no VPX sharing the GL context during the overlap). Next work = off-cabinet: why does the engine ring double when the harness ring did not? Suspect VPX GL-context/ GPU sharing during the 1-frame overlap. Instrument the next build to pin the mechanism in ONE cabinet run.
- REVERTED to r34 baseline (Jason's call): vpx-engine/VPinballX_GL = 31270e6d (r34), vpx-table-test/data/screens.cfg = df1d2578 (main.fbo=0 direct). Verified ON THE STICK. r54 + backups (.r34bak, .r50) remain on the stick for the next attempt.

## 2026-12-31 (late afternoon) — ROOT-CAUSE research: ring double = RK3588 GPU<->display cache NON-COHERENCY under load
- Verified the ring code (SDK AcceleratedDisplay.cpp) is logically correct: 4-slot ring (kRingSize=4), LINEAR XR24 EGLImage/dma_buf slots, fence-gated (clientWaitSync on pending before flip), one page-flip per frame, standard cur/pending advance. Runtime log (r54 ring-on): "ring ready: 4 slots 1920x1080", all 4 slot centers show valid playfield content, main plane present SRC 1920x1080 -> CRTC 3840x2160 (4K, plane-scaled). Same ring the harness used clean -> NOT a static stride/format/logic bug.
- LEADING ROOT CAUSE (well-grounded hypothesis, not yet proven on-cabinet): RK3588 Mali GPU is NOT cache-coherent with the VOP2 display (rk3588 DT has no dma-coherent on the GPU node; RK3588 Mali documented non-IO-coherent; cf. NVIDIA EGL dma-buf-import stale-read bug). The ring's EGLImage fence waits for GPU render COMPLETION, which on non-coherent HW != GPU-L2 flushed to the RAM the VOP2 scans. Each slot is reused every 4 frames and still holds an older playfield in RAM; under heavy GPU load the new frame's writes have not drained to RAM by scan-out -> VOP2 reads new+stale = TWO playfields.
- WHY ENGINE-SPECIFIC (and harness clean): harness had ~zero GPU load at locked 60fps -> slots drained to RAM long before scan-out. Real table saturates the GPU at ~41fps -> slot written just before scan -> cache not drained -> stale remnant shows. Load-dependent, matches observed.
- PROVE IT (cfg-only on r54, no rebuild): diag.bomap=1 logs GL-read vs gbm_bo_map (CPU/RAM) of the slot -> GL=new but mem=stale confirms the gap. present.ringflush=1 (glFinish before commit) -> if double vanishes, confirmed (glFinish too slow to keep).
- FIX DIRECTION (keeps overlap + ~41fps): allocate ring slots uncached/write-combined so GPU writes go straight to RAM, OR add DMA_BUF_IOCTL_SYNC cache-maintenance on the slot between render and flip. Likely the undocumented part of the reference engine's owned-EGL buffer mechanism.
- Cabinet currently on r34 baseline (reverted earlier). r54 + backups remain on stick.

## 2026-12-31 (late afternoon, cont.) — COHERENCY TEST set up: present.ringflush=1 on r54 (cfg-only, no rebuild)
- Jason's steer: check the post-test research before inventing new theories. Did so. The research ALREADY explains the harness-clean / engine-double split as GPU-LOAD-dependent cache non-coherency (harness ~0 GPU load at locked 60 => slots drain to RAM before scan-out; real table saturates GPU at ~41fps => slot written just before scan, Mali not cache-coherent with VOP2 => VOP2 reads new-over-stale = two playfields). This ARGUES AGAINST today's three-planes theory (if it were plane contention, load wouldn't matter; harness was clean because zero-load, not because one plane).
- KEY GAP found: the decisive test for the coherency theory — present.ringflush=1 (glFinish-drain the slot before each flip) — was NEVER run. The stick cfg had diag.bomap=1 only, and diag.bomap reads the slot on the CPU AFTER the fence (already drained), so it cannot see scan-out-time staleness. Calling coherency "disproven" earlier was an overclaim; it is UNTESTED.
- VERIFIED AT POINT OF TRUTH (not package): live engine on stick D:\external\vpx-engine\VPinballX_GL md5 = a471eef429c12df5f175cc4202534272 = r54 (14816944 bytes); binary contains present.ringflush knob + "[atgames-glue] ring copy transform" + HOME x3 exit. (Resolves prior ambiguity: r54 is live, NOT r34; r34bak/r50 are backups.)
- CHANGE (cfg-only, scope-tight): D:\external\vpx-table-test\data\screens.cfg — ADDED one line `present.ringflush = 1` after present.nonblock. Every other line byte-identical (verified: md5 of all non-ringflush lines unchanged d8af9663...). On-stick readback confirms the line present + all LOCKED (fps.osd=0, present.infence=0, present.directscanout=0) and ring values (present.pipeline=1, diag.bomap=1, nonblock=1, ring.rot=270/flipx=0/flipy=0, main.fbo=1, main.res=1080) intact. On-stick cfg md5 23bd4933...
- present.ringflush=1 wired at AcceleratedDisplay.cpp:1224 => glBindFramebuffer(p.fbo)+glFinish() before drainFlip/presentAtomic.
- OUTCOME LOGIC (one cabinet run; tabletest.log captures bomap + present-split fps alongside):
  * Double VANISHES => GPU-load cache non-coherency CONFIRMED. glFinish too slow to ship (serializes); real fix keeps ~41fps = uncached/write-combined ring slots OR DMA_BUF_IOCTL_SYNC cache-maintenance between render and flip.
  * Double STAYS => coherency ruled out (full GPU drain before flip didn't help => content in RAM is fine, problem is in the display/scanout path). Next = instrumented build: per-frame plane-commit logging to split plane-contention vs VPX GL-context.
- Engine UNCHANGED. Revert = delete the one ringflush line.

## 2026-12-31 (evening) — COHERENCY CONFIRMED + LU engine reverse-engineered (Alien Star package)
### Cabinet result: present.ringflush=1 => SINGLE playfield (double GONE)
- Jason ran r54 with present.ringflush=1. Result: only ONE playfield (double eliminated). => GPU-LOAD CACHE NON-COHERENCY CONFIRMED: our hand-rolled ring slot was being scanned out before the GPU's writes reached the RAM the VOP2 reads; glFinish-draining the slot before each flip fixes it. NOT the planes, NOT VPX context, NOT the transform. The buffer handoff.
- glFinish is too slow to ship (serializes, tanks fps) — it is the DIAGNOSTIC. The real fix must get pixels to the scanout buffer without a full stall (see LU RE below).
- NEW orientation observation (not a regression): with a single clean frame finally visible, the ring path's TRUE orientation showed = 90deg CW off (playfield flippers/apron on the LEFT). Previously masked by the double. FIX (cfg-only): ring.rot 270 -> 180. Reasoning (not a guess): rotDeg is CW (AtGamesGlue.cpp:98); app#2 harness landed UPRIGHT at 270; live VPX auto-rotates g_mainFbo +90 CW vs the harness pattern, so 270 shows 90-off; 270-90 = 180. Physical mount identical harness vs table, so it cancels. On stick now: ring.rot=180 + ringflush=1 (md5 7442618f), engine r54 unchanged. Pending real-table confirm of single+correct.

### REVERSE-ENGINEERED LU's engine from _vpx-alienstar.zip (had it locally; never fully mined before — Jason was right)
- Package: vpx-alienstar.elf (26.9MB, LU's real engine), VPinballX.ini (54KB full config), vpinball.log (218KB RUNTIME log). Mined the log + config in detail.
- LU PLAYFIELD path (vpinball.log 32-47): "KMS plane-driven playfield" => SDL skips its EGL surface; owned EGL 1.4 on a gbm_surface; swap_interval=0; async_pageflip=1; probes AFBC, falls back to LINEAR XR24; "initialized 4 persistent render slots at 1920x1080 for direct KMS scanout". => OUR RING ARCHITECTURE MATCHES LU'S (4 LINEAR XR24 slots, owned EGL, no vsync, direct scanout). We got the hard part right.
- LU AUX path (DMD/backglass) — DIFFERENT from ours: each is a KMSDRM window with its own gbm_surface+crtc; KmsGbmProducer = 3 persistent GBM PRODUCER slots per surface (fmt 0x34325258=XR24); KmsPlanePresenter = guarded ATOMIC page flips after an initial modeset, with "shared DRM event coordination on the SDL KMSDRM fd"; VOP2 plane scaling (scale 0.750). Ours = CPU readpixels+glTexImage2D upload + blocking blit, ring on primary only.
- LU config (VPinballX.ini): KMSPlaneDriven=1, B2SGBMProducer=1, PUPGBMProducer=1, BackBufferScale=0.5 (render 1080p->4K), SyncMode=0 (no engine vsync), every surface *PlaneDriven=1/*PlaneFlip=1, PUPGBMProducerSlots=3. Note: "Direct KMS scanout from the decoder is unstable -- keep this off" (PUP decoder only).
- KEY INSIGHT: LU does NO glFinish and NO explicit cache-flush anywhere in the playfield path. They avoid the coherency double by using GBM-producer / gbm_surface buffers where the driver (Mesa/libmali) manages the GPU->scanout handoff + fencing correctly. OUR double comes from hand-rolling dma_buf + EGLImage + FBO slots and flipping them ourselves, bypassing the driver's buffer management, on a GPU that is not cache-coherent with the display.
- Binary symbol probe (nm -D / readelf) returned nothing — elf likely stripped / statically links gbm/egl; loose end, but the runtime log + config already reveal the method. Follow-up: ldd/strings for linked libs if needed.

### CONVERGENCE / direction
- The ringflush result + the LU RE agree: ring architecture is correct; the double is the manual buffer->scanout handoff; LU's fix is the GBM-producer path (driver-managed), not a glFinish.
- REAL FIX (keeps ~41fps, replaces glFinish): move our ring slots from hand-rolled gbm_bo_create+EGLImageKHR+FBO to the canonical gbm_surface + eglSwapBuffers + gbm_surface_lock_front_buffer path (or add proper dma-buf cache maintenance). This IS the "build it the LU way" that Jason proposed — now evidence-based, not a guess. Decision pending: implement as app #3 (clean, LU-arch) vs fold into the engine.

## 2026-12-31 (evening, cont.) — orientation pinned to ring.rot=0; coherency fix holds (single, under load)
- ring.rot=180 test (ringflush=1): SINGLE clean playfield under load (coherency fix confirmed again) BUT upside-down (flippers at top). My "180, not a guess" call was wrong — the physical mount inverted the sense; it was effectively 50/50 and I picked wrong (Jason called it).
- ORIENTATION now pinned by TWO real-table points (no longer reasoning): ring.rot=270 => flippers LEFT (90 off); ring.rot=180 => UPSIDE DOWN (180 off). Both => correct = ring.rot=0 (flippers bottom). 180 from upside-down = 0; 270 + the other 90 = 360 = 0. Agree.
- Prepped cfg: ring.rot=0, ringflush=1 kept, all else intact (md5 db42c4bd). NOT yet on stick — drive was in the cabinet (folder not accessible). Deploy + verify-on-stick pending drive reattach to the PC.
- Coherency status unchanged: ringflush=1 (glFinish) is the diagnostic that holds the single image; real fix = drive the existing SDK gbm_surface path (already used by the direct/main.fbo=0 path: gbm_surface_create+eglCreateWindowSurface+gbm_surface_lock_front_buffer at AcceleratedDisplay.cpp ~1349/1370/1489) NON-BLOCKING, instead of the hand-rolled gbm_bo+EGLImage+FBO ring (~733-837). Spec next.

## 2026-12-31 (evening) — gbm_surface path test, CFG-ONLY on r54 (no rebuild)
- Found in the glue (AtGamesGlue.cpp 770-854): present.pipeline=0 makes acquirePipelineFbo return 0, so the glue blits g_mainFbo -> FBO 0 with the ring.* transform and calls swapAcceleratedDisplay = the gbm_surface/driver-managed path (eglSwapBuffers + lock_front_buffer + non-blocking presentAtomic). So the gbm_surface fix is reachable CFG-ONLY on r54 - no r55 build needed to test it.
- On stick (md5 6f9b18cc), engine r54 unchanged:
  present.pipeline=0, present.ringflush=0, present.nonblock=1, main.fbo=1, main.res=1080, ring.rot=0, ring.flipx=0, ring.flipy=1. LOCKED intact.
- VERIFIED going in: ring.rot=0 gives single+correct on the pipeline path (Jason, cabinet); pipeline=0 routes through swapAcceleratedDisplay (read in glue); pipeline=0 went single once before (build log 450).
- NOT VERIFIED (test will decide):
  * ring.flipy=1 is the correct orientation for the srcTopDown=false (pipeline=0) path. Derived from buildQuad vs the proven mapping, BUT an orientation derivation was wrong once this session (the 180 call), so treat as a candidate. If wrong -> flipy 1<->0, cfg only.
  * fps of pipeline=0 + nonblock=1 (overlap on the gbm_surface swap). Unknown until measured; present-split log captures it.
- Test question: does the gbm_surface path give single + correct + good fps WITHOUT glFinish. If fps is poor, the r55 rebuild (add overlap to the swap path) is the next step; if good, no rebuild needed.

## 2026-12-31 (evening) — gbm_surface path VALIDATED + route B (frame pacing) test, CFG-ONLY on r54
### gbm_surface path result (pipeline=0, ring.rot=0/flipx=0/flipy=0, ringflush=0)
- Jason: single, correct orientation, stable through a FULL GAME. No glFinish. Orientation pinned by cabinet: 270=flippers-left, 180=upside-down, flipy=1=mirrored, flipx=1+flipy=1=upside-down => correct = rot=0/flipx=0/flipy=0 (defaults).
- fps from stage2.out: ~28 (render 26-30). frametime ~35ms = present ~22ms + render ~13ms, SERIALIZED (no overlap). eglswap ~18-20ms is the block (eglSwapBuffers waits on GPU finish). vsync already off (eglSwapInterval=0 when nonblock=1). This is the exact ceiling BUILD-LOG:219 predicted for the eglSwapBuffers+gbm-lock path.
- So: correctness SOLVED on a stable path at ~28fps. 60 needs CPU/GPU overlap.

### Route B (Jason's memory from last night, confirmed): VPX native frame pacing
- The overlap mechanism is ALREADY in r54: patch_vpx.py lines 56-75 add glFlush() right after render submit, so the GPU renders the frame while the CPU runs physics before present. Comment: "Only overlaps in VSM_FRAME_PACING." Dormant at SyncMode=0.
- Verified from VPinballX.ini comments (LU's + ours): SyncMode 3 = Frame Pacing ("targets real time simulation, low latency, dynamically adjusts framerate"). LU ships SyncMode=0 (they overlap via their own async present, not frame pacing) - so route B is OUR distinct lever.
- Our VPinballX.ini had SyncMode=0 and NO RefreshRate/MaxFramerate keys -> VPX logged "maximum FPS: 0, display FPS: 0". Frame pacing had no target.
- CHANGE (cfg-only on r54, VPinballX.ini [Player], from baseline md5 b7d8b7b7 -> ea31b4ba): SyncMode 0->3, added RefreshRate=60, MaxFramerate=60. screens.cfg unchanged (gbm_surface correct-orientation state).
- OPEN UNKNOWN: whether VPX reads RefreshRate from the ini or always queries SDL (headless driver => 0). The log's "display FPS" line decides: 60 => ini took + frame pacing has its target (cfg-only win possible); still 0 => needs a patch to feed refresh (rebuild).
- Test question: does fps climb from ~28 toward 60 with frame pacing, orientation/single still holding. Pull stage2.out after: [atgames-fps], [atgames-frametime] (does present stop serializing with render?), and the "display FPS" line.

## 2026-12-31 (evening) — r55 BUILT + deployed: route B frame-pacing (feed 60Hz + keep VSM_FRAME_PACING)
- Why route B cfg-only failed before: standalone engine HARDCODES hasVSync=false for frame pacing (RenderDevice.cpp ~1161, the #else of #ifndef __STANDALONE__), so SyncMode=3 always downgrades to ADAPTIVE(2); and player.cpp windowed path hardcodes m_refreshrate=0. Confirmed in vpinball@standalone source.
- r55 changes (committed mini-golf-sdk mr-legends-screens-test 44d0485; built via build-vpx-fork run 53051992219, success ~6.5min):
  * AtGamesGlue: new GetMainRefreshHz() -> g_main.refreshHz (60) [symbol verified in binary].
  * patch_vpx.py player.cpp: windowed m_refreshrate=0 -> = GetMainRefreshHz() when glue active.
  * patch_vpx.py RenderDevice.cpp: standalone hasVSync=false -> = AtGamesGlue::Active() (keeps frame pacing, no downgrade). WaitForVSync is null-guarded no-op in standalone (no crash); pacing timer-based + the existing glFlush-after-submit hook gives CPU/GPU overlap.
  * Verified on fresh checkout + one patch run: all 3 edits land exactly once (no double-include; the Phase-1 RD block already adds the glue include).
- r55 binary md5 = d24dbba4d7bcbdb273f918605253a4fc (14,833,712 bytes, aarch64, GLIBC<=2.34). r54 (a471eef4) backed up on stick as VPinballX_GL.r54bak.
- DEPLOYED + verified on stick: VPinballX_GL = d24dbba4. VPinballX.ini SyncMode=3/RefreshRate=60/MaxFramerate=60. screens.cfg unchanged (pipeline=0 gbm_surface, ring.rot=0/flipx=0/flipy=0 = correct single+upright, ringflush=0).
- TEST QUESTION: does frame pacing now STAY mode 3 (log "Synchronization mode: 3", "display FPS: 60") and does fps climb above ~28 toward 60, staying single+correct. Pull stage2.out after: Synchronization mode line, atgames-fps, atgames-frametime (overlap?).
- If flat even with pacing engaged => Jason's fallback: app #2 + LU async-ring (LU uses SyncMode=0 + async ring, NOT frame pacing).

## 2026-12-31 (evening) — r56: FIX route-B refresh-inject location (fair frame-pacing test)
- r55 result was invalid: frame pacing ENGAGED (Synchronization mode: 3, hasVSync patch worked) but display FPS still 0 and fps got WORSE (~23 vs ~28). Cause: I injected the refresh feed in Player::Init's early window-setup block (~line 425), BEFORE InitPin3D opens the display, so AtGamesGlue::Active() was false there -> m_refreshrate stayed 0. Frame pacing with no target just added ~16ms pacing delay (render+rest 12->28ms).
- Also learned: patch_vpx.py edit() ASSERTS "expected 1 match" and aborts on mismatch (fail-loud) -> my earlier dirty-tree verifies aborted at the already-patched CMakeLists before reaching later edits. On a FULLY pristine checkout (what CI does) all 8 blocks apply; verified clean.
- r56 change (patch_vpx.py only; glue + RenderDevice hasVSync unchanged from r55): moved the refresh inject to just before the maxFramerate calc (player.cpp ~1432), AFTER InitPin3D -> glue active -> m_refreshrate = GetMainRefreshHz() (60) -> m_maxFramerate = 60, display FPS = 60.
- Built: mini-golf-sdk mr-legends-screens-test; build-vpx-fork run 53054481840 success. r56 md5 = 4406da26edb9d6395adde53696830de4 (14,816,976 bytes, GLIBC<=2.34). r55 (d24dbba4) backed up on stick as VPinballX_GL.r55bak.
- Deployed + verified on stick: engine 4406da26; VPinballX.ini SyncMode=3/RefreshRate=60/MaxFramerate=60; screens.cfg pipeline=0 gbm_surface correct-orientation (rot=0/flipx=0/flipy=0), ringflush=0.
- FAIR TEST QUESTION: with display FPS now 60 + frame pacing (mode 3), does fps climb above the ~28 gbm_surface baseline (overlap working) or stay flat/worse (frame pacing not the path). Pull stage2.out: "Synchronization mode: 3 ... maximum FPS: 60, display FPS: 60"; atgames-fps; atgames-frametime (render+rest should drop back from ~28 toward ~12 if pacing stops over-sleeping).
- If flat/worse with a real target => route B exhausted => app #2 + LU async-ring.

## 2026-12-31 (evening) — ROUTE B EXHAUSTED (fair test) -> reverted to gbm_surface ~28 baseline
- r56 fair test: log confirms "Synchronization mode: 3 ... maximum FPS: 60, display FPS: 60" (refresh fed correctly this time). Result: fps ~22-23 (WORSE than ~28 gbm_surface baseline). frametime ~43ms, present ~19ms, render+rest ~24-26ms (pacing overhead stays; glFlush overlap nets no win). Log also: "Failed to find a display mode matching the requested refresh rate [60]" (CreateWnd@652) -> VPX vsync machinery has no real SDL mode to pace against on this headless/grafted setup, so frame pacing mis-paces.
- VERDICT: route B (VPX VSM_FRAME_PACING) is exhausted. Even correctly targeted it hurts fps here, and it was never LU's method (LU = SyncMode 0 + async ring).
- REVERTED cabinet to best CORRECT result: VPinballX.ini SyncMode 3->0 (engine stays r56; route-B code is dormant at SyncMode=0). Back to gbm_surface path: single, correct orientation, stable, ~28fps. screens.cfg unchanged (pipeline=0, rot=0/flipx=0/flipy=0, ringflush=0).
- NEXT (Jason's fallback): app #2 + LU async-ring from scratch. LU's actual 60fps method (vpinball.log): owned EGL on gbm_surface, swap_interval=0, async_pageflip=1, 4 persistent LINEAR XR24 render slots for direct scanout; render slot N+1 while slot N async-flips. Our hand-rolled ring hit ~41 but doubled (coherency); gbm_surface path is correct but serialized (~28). Target = async multi-slot overlap ON driver-managed buffers.

## LU01 (2027-01-01 UTC / 2026-12-31 eve CT) — follow LU's config exactly, bridge gaps with docs
Directive (Jason): stop improvising a lookalike. Match LU byte-for-byte where their value
is known; bridge only true gaps with RK3588/Mali/VPX/SDK docs. "Use their settings and configs."
Also: LU01's engine is what we're BUILDING to match LU — don't judge keys against the old graft.

ENGINE LU01: md5 7e34bbb9b6a74566fb15eda7ec0fc472, GLIBC<=2.34, banner "build LU01 LU-CLONE".
  Change vs r56: added per-slot coherency forcer ring.cohere {none/finish/readpx/glflush} +
  load-PERIODIC coherency verdict log (forcer-before-read, timed). Default ring.cohere=none =>
  with the knob off, engine behavior == r56. Superset, not a rewrite (our ring already IS LU's
  4-slot LINEAR XR24 direct-scanout architecture; see initPrimaryRing).

KEY FINDING: our ini already matched LU on ALL effects keys (DisableAO/SSRefl/PFReflection/
  Refraction/ForceBloomOff/BallTrail/RaytracedBallShadows/DynamicAO/MaxPrerenderedFrames/
  MaxTexDimension/CacheMode/AAFactor/FXAA). The ONE big divergence: BackBufferScale ours 1.0
  vs LU 0.5 => 4x the GPU fill. Double is GPU-LOAD-triggered => this is the likely whole cause.
  LU01 ini: BackBufferScale=0.5, +AlphaRampAccuracy=10, +DisableLightingForBalls=0 (match LU).

PRESENT PATH (bridge): LU KMSPlaneDriven=1 -> our ring (screens.cfg present.pipeline=1).
  LU async_pageflip=1 -> present.asyncflip=1 (atomic async may fall back on rockchip BSP; logged).
  Coherency race: textbook DRM in-fence is a CONFIRMED cabinet crash (present.infence LOCKED=0),
  so LU wins the race via low load (0.5 scale) instead; ring.cohere={readpx,finish} = doc-grounded
  backup, stick-toggleable (no rebuild).

ON-CABINET (one session, cfg edits only): (1) as-shipped pipeline=1 + 0.5 + cohere=none + async=1
  -> single+fast? (2) if doubles: cohere=readpx. (3) if still: cohere=finish (proves the fence).
  Logs: per-sec present-split, periodic COHERENCY verdict+cohms, async accept/fallback, banner.
Not yet deployed (stick not attached). Package: /home/claude/lu01-deploy/LU01.zip.

## LU01 CLEAN-ROOM (from scratch) — 2027-01-01 UTC / 2026-12-31 eve CT
Per Jason: start from scratch, carry nothing from the old graft except document-proven facts.
Built stock vpinball@standalone (HEAD afc7c38) + ONLY a new lu_playfield_display module
(reconstructed from LU's Alien Star log + libdrm/Mali/EGL docs), grafted by a clean patch.

ENGINE: md5 51c88925b5325fd7b3472aaade890308, GLIBC<=2.34, banner "LU01 clean-room playfield
build ... direct KMS scanout". Workflow: build-vpx-lu.yml. Sources: lu-engine/. First build
compiled clean (10m32s, no errors).

METHOD (playfield phase 1, faithful to LU's log): skip SDL's GL context; own EGL 1.4 on SDL's
SHARED kmsdrm drm_fd+gbm_device (DrM master); 4 LINEAR XR24 render slots @1920x1080
(BackBufferScale 0.5); VPX back buffer re-pointed at the current slot each frame (renders
DIRECT into the slot, NO blit); present = atomic async page-flip (SRC 1920x1080 -> CRTC panel,
NO rotation), shared-fd flip drain; initial legacy drmModeSetCrtc then atomic; restore crtc on exit.
Bugs caught by pre-build checks (before any CI): (1) was opening own drm fd -> not DRM master ->
would reject every commit; fixed to share SDL's fd. (2) patch flipped all CRLF->LF (fake 4750-line
diff); fixed to preserve EOL -> real diff is 43 ins/1 del.

NOT YET: cabinet test (orientation + async-flip timing are the two confirm items), LU's complete
ini config applied, and phase 2 aux screens (KmsGbmProducer/KmsPlanePresenter). No stick attached.

## LU01 CLEAN-ROOM APP PACKAGED (from scratch, self-contained) — 2027-01-01 UTC
Corrected course after grafting LU01 into vpx-engine/vpx-table-test (reused old files = violated
from-scratch). Reverted vpx-engine to r56 (md5 4406da26). Built LU01 as its OWN app folder.

PACKAGE: lu01-r1.zip (299MB, 254 files) -> extracts to D:\external\lu01\. Self-contained, reuses
NOTHING from the old engine-era folders.
  - lu01.elf   (md5 749432ee, GLIBC<=2.17) — fresh clean launcher apps/lu01, execs the engine per
    the recovered contract: LD_LIBRARY_PATH=engine; VPinballX_GL -Play <table> -PrefPath data.
    NO sdk/old-graft deps. Built via build-external-app.yml (app=lu01). Fixes this session: C++11
    (GCC5.4 image), RUNTIME_OUTPUT_DIRECTORY+SUFFIX .elf (dist layout), PinMAMEPath absolute.
  - engine/VPinballX_GL (md5 51c88925, GLIBC<=2.34, clean-room LU01) + 77 libs + shaders/scripts.
  - tables/Bally Game Show v1.29.vpx, pinmame/roms/gs_lu4.zip, data/VPinballX.ini (fresh, LU effects).
DELIVERED to Jason as a zip for his USB workflow (bridge per-file 25MB cap can't take the 170MB
table / 63MB libavcodec). Phase 1 = PLAYFIELD ONLY (direct KMS scanout). Aux screens = phase 2.
Awaiting cabinet logs (data/vpinball.log + data/lu01-launch.log): single/orientation/fps.

## LU01 package corrected -> lu01-r2.zip — 2027-01-01 UTC
Jason's audit caught two missing app files in r1. Bare-minimum app file set (per his hot-dawgs
sample, MINUS COPYRIGHT.txt and MINUS CHECK-FILES.bat): <app>.elf, <app>.png, <app>.xml,
external_controller_db.txt.
r1 was missing: lu01.png (640x960 menu tile; made one in the house VPX-Table-Test style) and
external_controller_db.txt (copied from sdk/controls/). Added both + an empty logs/.
"html" Jason asked about = the VPX engine's own assets (engine/assets/vpx.html, engine/scripts/
vbsdoc_outdated.html) -- already present inside engine/; no app-level html exists on the stick.
SHIPPED: lu01-r2.zip (299MB). Supersedes r1. engine md5 51c88925, launcher 749432ee. Awaiting logs.

## LU01 launcher crash FIXED (stick-path) — 2027-01-01 UTC
First cabinet run of lu01 CRASHED. logs/output.txt showed: the AtGames front-end (retrofe) copies the
app's small files to /tmp/retrofe and runs lu01.elf FROM THERE, leaving big engine/ + tables/ on the
USB. My launcher self-located via /proc/self/exe -> base=/tmp/retrofe -> exec /tmp/retrofe/engine/
VPinballX_GL = "No such file or directory" -> abort. (This is why stock vpx-table-test HARDCODED the
stick path.) FIX: launcher appDir() now returns hardcoded "/media/usb0/external/lu01". Rebuilt
lu01.elf (md5 f2eb22adc143607fdabbf6a0acc1c496, GLIBC<=2.17, baked path=/media/usb0/external/lu01,
no /tmp). Deployed ONLY lu01.elf to the stick via the bridge (16KB, under the cap) + verified md5 on
stick -- no re-zip/re-extract needed. LOCKED LEARNING: cabinet runs external apps from /tmp/retrofe;
launchers MUST hardcode /media/usb0/external/<app> for engine/table/data, never self-locate.
Awaiting relaunch logs (logs/output.txt, data/vpinball.log, data/lu01-launch.log).

## LU01 r3 — EGL platform-display fix + gs_lu4 restored + FPS instrumentation — 2027-01-01 UTC
Second cabinet run (EGL-less lu01) crashed. Log root-causes, all now fixed in ONE build:

1. **EGL (the real crash):** lu module used legacy `eglGetDisplay(gbm_device)` -> Mali returned
   EGL_NO_DISPLAY -> lu bailed -> VPX fell back to stock SDL -> died on the 3-screen cabinet.
   FIX: `eglGetPlatformDisplayEXT(EGL_PLATFORM_GBM_KHR, gbm_dev)` first, legacy fallback, per-step
   EGL logging. Verified on cabinet earlier that legacy path fails; platform path is the documented
   Mali/GBM requirement.

2. **ROM gs_la3 vs gs_lu4 — SOLVED + LOCKED:** the table SCRIPT hardcodes cGameName="gs_la3"
   (verified in the .vpx). The ROM name is OVERRIDDEN to the LU-4 family by the BACKGLASS:
   the .directb2s carries `<GameName Value="gs_l4" />`, which B2S applies at data-load (before any
   window) -> VPinMAME loads gs_lu4 (u27-lu4.rom, present in gs_lu4.zip). Without the .directb2s
   (r1/r2 had none) only the script's gs_la3 survives -> wants gshw_u27.l3 (NOT in gs_lu4.zip) -> fail.
   FIX: ship the real .directb2s (59MB) + per-table ini + pinmame/ini/gs_la3.ini. gs_lu4.zip ALONE is
   sufficient (Dec-31 vpx-table-test proved it; r13's extra gs_la3.zip was belt-and-suspenders).

3. **Aux-window crash — LOCKED (already solved r13-r15):** secondary SDL windows
   (B2SWindows/PinMAMEWindow/FlexDMD/PUP) = "glCheckFramebufferStatus 0" on this one-KMSDRM-window
   cabinet. Confirmed in SOURCE: FormBackglass/FormDMD honor B2SWindows=0 by loading the data
   (ROM name still applied) then RETURNING before creating the SDL window. So B2SWindows=0 gives
   gs_lu4 AND no aux window. DO-NOT-CHANGE for phase 1: B2SWindows=PinMAMEWindow=FlexDMDWindow=
   PUPWindows=0.

4. **gamecontrollerdb copy crash:** pre-placed data/gamecontrollerdb.txt so VPX skips the exFAT
   std::filesystem copy that threw "Operation not permitted".

5. **FPS instrumentation added to lu module:** FIRST-PRESENT marker + ~1Hz
   `FPS=.. (frames/flipOk/flipFail/asyncReject)`, so ONE cabinet run yields the FPS number, not just
   a render. (prior builds logged the render path but no FPS.)

Engine (EGL-only, pre-FPS): md5 65f2ea3b62752dc6b44991dae2dc88c9, GLIBC<=2.34, banner + EGL-fix
strings verified. Rebuilding with FPS instrumentation now (new md5 to verify on the stick).
Deploy plan: bridge-push only the DELTAS onto the stick's existing lu01 folder — new VPinballX_GL,
data/VPinballX.ini, data/gamecontrollerdb.txt, tables/*.directb2s (59MB, fileUuid path), tables/
*.ini, pinmame/ini/gs_la3.ini — then verify engine md5 on the stick (point of truth).

## LU01 r3 DEPLOYED + VERIFIED on stick (D:\external\lu01) — 2027-01-01 UTC
Bridge-deployed DELTAS only (rest of the 300MB folder already on the stick from r2). All md5-verified
by staging back OFF the stick (point of truth):
- engine/VPinballX_GL      md5 47c096a951987b2c1e211cac2545342d  (EGL platform-display fix + FPS instr)
- tables/...v1.29.directb2s  59,526,693 bytes (md5 ac207583... = LU catalog) -> sets gs_lu4
- tables/...v1.29.ini        md5 3fa62f7d... (per-table camera/view)
- data/VPinballX.ini         md5 7e3608a3... (B2SWindows/PinMAMEWindow/FlexDMD/PUP = 0)
- data/gamecontrollerdb.txt  md5 22933126... (72B; replaced empty 0B; dodges exFAT copy crash)
- pinmame/ini/gs_la3.ini     md5 73e1bc9c...
Launcher lu01.elf on stick unchanged (f2eb22ad, hardcoded /media/usb0/external/lu01) - correct.
Prior stick engine was 14753784 (old EGL-less); now 14749568 (new). NOT a filename reuse - same
engine name, new content, verified by md5 (per the no-silent-reuse rule: md5 is the identity).

WHAT THE NEXT CABINET RUN'S LOGS SHOULD SHOW (one run answers all of these):
- data/vpinball.log: "[lu-playfield] eglGetPlatformDisplayEXT(GBM_KHR) -> ok"  (EGL now engages)
- "[lu-playfield] EGL x.y initialized" + "owned EGL context current"
- "[lu-playfield] FIRST PRESENT to panel (slot flip ok) renderW=1920 renderH=1080 panelW=3840 panelH=2160"
- "[lu-playfield] FPS=NN.N (frames=.. flipOk=.. flipFail=.. asyncReject=..)"  (~1/sec) <- the FPS number
- VPinMAME: "put_GameName newVal=gs_lu4" + "Game found: ... Game Show (LU-4 Europe)" + roms load (no NOT FOUND)
- NO "Failed to initialize window" / "glCheckFramebufferStatus 0" (aux windows are off)

## LU01 r4 — atomic modeset fix (ENOSPC) — 2027-01-01 UTC
r3 cabinet run: EGL FIX CONFIRMED WORKING (eglGetPlatformDisplayEXT(GBM_KHR)->ok, EGL 1.4 context,
4 LINEAR XR24 slots built, connector 191/crtc 68/plane 54). Died on ONE new thing:
"initial drmModeSetCrtc failed: No space left on device" (ENOSPC) -> module bailed -> VPX fallback
-> "Glad failed". Cause: legacy drmModeSetCrtc can't scale; a 1920x1080 fb against the 3840x2160
mode is sub-mode -> VOP2 ENOSPC. FIX (scope = initial modeset only): atomic modeset
(DRM_MODE_ATOMIC_ALLOW_MODESET) with mode blob + CRTC ACTIVE + connector CRTC_ID + plane
src 1920x1080 -> crtc 3840x2160 (same scaling the per-frame flips use). Per-frame FlipSlot unchanged.
Engine r4 md5 acfe975d2ac8d9d23b6e59040f0bdfb8, GLIBC<=2.34, "atomic modeset ok" present, legacy
string removed. Deployed to stick + md5-verified by stage-back. Backglass/configs from r3 unchanged
(already verified). LOCKED: initial modeset MUST be atomic w/ plane scaling, never legacy setcrtc.

## CORRECTION (LU01 r5 work) — ROM cause and r4 crash cause — 2027-01-01 UTC
SUPERSEDES the r3 "ROM ... SOLVED + LOCKED" entry and the directb2s claims in r3: THOSE WERE WRONG.
- REAL ROM CAUSE: app #1's table was patched 2026-12-28 ~16:46 CST. Exactly 2 bytes differ from the LU-catalog
  table (offsets 170572592-3: "a3"->"u4"), i.e. script cGameName "gs_la3" -> "gs_lu4". Patched md5
  60edd0d85f2b01a2d3263aa5ac8cdb5e (read off D:\external\vpx-table-test); original d45a0ad6.... The patch was never
  logged. lu01 was given the unpatched original. The .directb2s does NOT set the ROM (r4 run disproved it).
- LOCKED: Game Show on gs_lu4.zip requires table md5 60edd0d8....
- r4 CRASH CAUSE (source): Player::RenderStaticPrepass calls SDL_GL_MakeCurrent(window, m_sdl_context); our patch
  leaves m_sdl_context null, which releases the owned context -> glCheckFramebufferStatus = 0. Not a size mismatch.
- r5 also fixes, found by reading ahead (not yet seen on cabinet): Player::Init resets back buffer to 3840x2160;
  direct-to-FBO scanout is vertically mirrored (the r51 symptom); no GPU-finished wait before a flip; stale slot
  binding; GL cleanup ran with no context. PAGE_FLIP_ASYNC removed (already LOCKED as unsupported).

## LU01 r5 DEPLOYED + md5-verified off the stick — 2027-01-01 UTC (Dec 31 late, CST)
- engine/VPinballX_GL 456a2b37ff5cbf722409e7d0e9721f25 (14,763,088 B, Actions run 53096515722)
- data/VPinballX.ini 707c88c7421ea904a8bc37db765d79b0 (added GamepadOverride=0 + app #1 Joy* map; JoyExitGameKey omitted:
  stock has no LongPress and 10 is Start). tables/*.vpx 60edd0d8... (gs_lu4). lu01.elf f2eb22ad unchanged. Rest unchanged.
- HOME x3 exit (raw 12, 3 presses in 2s) approved by Jason; restores CRTC, syncs logs, exits.
- NOT in r5: analogue plunger, nudge sensor, DMD/backglass.
- New log lines: button raw=, PIXELS (GL vs memory at 5 points), FPS with gpu/vblank/commit waits, CRASH backtrace.
- UNVERIFIED until cabinet run: everything after prerender (orientation, coherency, fps).

## MILESTONE: LU01 r5 cabinet run — locked 60.0 FPS, single, not mirrored — 2027-01-01 11:55 CST
- 149 one-second readings, all 60.0 after the first; 9,079 flips, 0 failed, 0 dropped; ~6 ms/frame spare (vblank wait).
- GL vs memory matched at every sampled point (no coherency fault). HOME x3 exit worked.
- SCOPE of that number: playfield only, desktop view, no game in play. Not yet measured: cabinet view, live game, 3 screens.
- Jason: single image, not mirrored, wrong orientation, score display at lower left, nudge + coin OK, start did not start a game.
- Orientation cause (source): lu01 ini lacked [Player] BGSet=1 -> VPX desktop view. LOCKED: BGSet=1.
- Start: presses reached the engine (raw 9). Display showed "FACTORY SETTING" and lu01 had no nvram. Likely cause, not proven.
- LOCKED (the working recipe): owned context kept current, slot-sized back buffer, final quad Y-negated, 1-frame fence
  latency, 4 LINEAR slots, non-blocking atomic flip without PAGE_FLIP_ASYNC.

## LU01 r6 DEPLOYED + md5-verified off the stick — 2027-01-01
- engine f91d84238dd614b8ab51fdc3159c98c0 (run 53177091675): HOME x3 now closes the table normally so PinMAME saves
  nvram; 8s watchdog. Display code unchanged from r5.
- data/VPinballX.ini 0765dd59459cf7a1c5d5be2d9e06f95d: + BGSet=1, ScreenPlayerX/Y/Z 0/8/90 (app #1 values).
- pinmame/nvram/gs_lu4.nv fae0a71cc0cb0281791d6fd8ce09c049: copied from app #1 on the stick.

## LU01 r6 cabinet run — upright, correct picture, but 42 FPS — 2027-01-01 12:14 CST
- Jason's photo: single, upright, full screen. Flippers work. HOME x3 closed cleanly, nvram rewritten.
- FPS 42.0-44.1 (68 readings), 0 dropped. GPU-bound: ~23.7 ms/frame, vblank wait 0.
- CAUSE (source + log): internal render was 3840x2160, not 1080p. VPX reads BackBufferScale only from [Standalone]; lu01
  had it in [Player] (ignored), and the table ini (copied from app #1) set 1.0, which overrides the main ini. LU logs
  "Scaled Drawable Size: 1920x1080"; ours never did. CORRECTION: r5's 60.0 was therefore ALSO a 4K internal render.
- LOCKED: BackBufferScale = 0.5 in [Standalone] AND in every table ini. Check for the "Scaled Drawable Size" log line.

## LU01 r7 DEPLOYED + md5-verified off the stick — 2027-01-01
- engine c7c65ae266bc320e9fcec70c249ec2fd (run 53179233504): + analogue plunger (new lu_plunger.cpp: pullrod_gsensor
  ABS_DISTANCE -> Player::MechPlungerIn, per-pull log). Display and exit code unchanged from r6.
- data/VPinballX.ini cfbc78fff1da8b3c3be686fd1fc9210a: BackBufferScale moved to [Standalone]; PlungerAxis=0.
- tables/*.ini 7863aa91aa4bc829abbc2816495995aa: BackBufferScale 1.0 -> 0.5.
- Plunger bench-tested with simulated sensor events only; real pull and r7 FPS UNVERIFIED until the cabinet run.

## 2027-01-01 — LU01 r7 RESULT (Game Show v1.29, playfield only)
- Mean 41.9 FPS (min 39.8, max 44.2, 233 readings), 0 dropped, clean exit. Frame 23.9 ms = CPU ~13 ms + GPU wait ~10.7 ms.
- Analogue plunger CONFIRMED (7 full pulls, all released fast).
- 1080p render CONFIRMED in the log, FPS unchanged from r6 (42.3). The "4K render causes the 42 FPS" claim was WRONG.

## 2027-01-01 — LU01 r8 BUILT + DEPLOYED, NOT YET TESTED ON THE CABINET
Engine VPinballX_GL 2a27ebd7cb7e48f261a578ea833db0d8 (14,880,976 B, run 53184803867, GLIBC <= 2.34). md5-verified by reading back off the stick.
Findings that led here:
- LU's Game Show entry is NOT the stock table: v1.29 + Fidiko mod v1.0.0 patch (58be2b0f...). Patched with the jojodiff crate -> c44d9597d4013334178c3c2af3c9f358. Script already uses gs_lu4.
- LU sets Refraction=0 and RaytracedBallShadows=0. Stock VPX reads NEITHER, so our copied lines did nothing. Game Show has 5 primitives on 4 refraction probes (a whole-picture copy mid-frame each). Alien Star has 23 ray-traced-shadow lights.
Changes:
1. Backglass + DMD: SDL GPU renderer -> 3 LINEAR XR24 GBM buffers -> VOP2 scaling -> atomic flips on planes 94/74, one shared render thread. 1440x810->1920x1080; 792x1412->1056x1882 at (81,22). Same numbers as LU's log.
   Differences from LU, on purpose: no flip events (SDL and the playfield share one DRM fd); the DMD is rotated in one GPU draw instead of two; backglass pictures stay on the GPU instead of being re-uploaded on every repaint (stock behaviour).
2. [Player] Refraction and RaytracedBallShadows are now honoured.
3. Timing: PASSES (GPU ms per pass, every 20 s), DRAWS (per draw call, at 30 s and 120 s, short freeze), STATS, HW clocks/temps, THREADS, [lu-aux] per screen.
4. Window manager Stop() waits for the render thread; windows unregister before they are freed.
5. Three tiles: lu01 (stock v1.29), lu01-gameshow-mod, lu01-alienstar. Shared engine/tables/pinmame in lu01, separate data folders.
Settings: LU's backglass/DMD keys, WindowRenderer=1, HighDPI=0, ZeDMD/Pixelcade/DOFPlugin=0, BallAntiStretch=1, B2SWindows 0->1. LU's table.ini byte-for-byte for the mod (1d732ca0) and Alien Star (ec906773), LU's alienstar table.vbs (85cb8f40).
Unchanged: engine libraries, lu01.elf, stock Game Show vpx/ini/directb2s, gs_lu4 nvram.

### r8 first cabinet run (13:15) — Alien Star and Game Show Mod both aborted at start; stock LU01 tile not run
- Cause: new data folders had no gamecontrollerdb.txt. VPX creates it with std::filesystem::copy, which sets permissions and fails on the USB stick ("Operation not permitted") -> uncaught exception. NOT the tables, backglass or DMD: neither run reached the first frame.
- Fix: gamecontrollerdb.txt (72 B, 22933126...) placed in data-alienstar and data-gameshow-mod. Engine and all other files unchanged.
- LOCKED: every new PrefPath folder MUST ship with VPinballX.ini AND gamecontrollerdb.txt (the only two files VPX copies itself).
- Seen in the log: GPU governor=performance, 900 MHz = its maximum. A low GPU clock is ruled out as the cause of 42 FPS.

## 2027-01-01 — LU01 r8 RESULT: 60 FPS ON ALL THREE SCREENS, TWO TABLES (MILESTONE)
Same engine as deployed (2a27ebd7...), runs 13:21 and 13:24, both clean exits, plunger fine, 0 dropped frames, 0 flip failures, 0 backglass/DMD errors.
| Table | mean | median | readings >= 58 | lowest |
| Alien Star v3.0.2 | 59.6 | 60.0 | 94% of 151 | 45.5 (draw-timing freeze) |
| Game Show Fidiko mod | 59.7 | 60.0 | 97% of 145 | 41.0 (draw-timing freeze) |
- Every Game Show dip after startup lines up with our own timing samples. Alien Star: 4 of 9 do, 1 is startup, 4 are small (56-57).
- GPU is nearly full: load 93-98% at 900 MHz; a drained frame is ~16-17 ms (scene ~11-12, tonemap ~2.1, AA ~1.5). Little headroom for heavier tables or PuP video.
- Score screen on Game Show: each repaint costs ~108 ms CPU on the shared aux thread (max ~6 repaints/s). Playfield not affected; scores may look slow. Likely SDL scanline digit drawing (FillPath) - not yet measured.
- CAUSE OF THE OLD 42 FPS NOT ISOLATED: r8 changed refraction AND the table (mod vs stock). Stock v1.29 tile (lu01) has not been run on r8. Alien Star was never run on r7.
- LOCKED until disproved: Refraction=0, RaytracedBallShadows=0 (LU values, now honoured).

## LU01 r9 (2027-01-01) - built and on the stick, NOT YET RUN on the cabinet

### Places where we differ from, or cannot confirm, what LU does
Jason asked for these to be noted in case LU did something for a reason. Check here first if the feature misbehaves.

1. **PUP Packs started by the older `PuPlayer.Init screen,"folder"` call.** Standard VPX ignores the folder name, so the
   pack never loads and no video plays (Stranger Things starts its pack this way; LU's own table.vbs for it does too).
   r9 change: the first `Init` call loads the pack named in the call. `PUPPinDisplay::Init`, file PUPPinDisplay.cpp.
   KNOWN: LU lists this table as needing the PUP Pack. NOT KNOWN: how LU's engine loads it; we have no LU source.
   UNDO: remove that one edit; packs started with `B2SInit` are not affected either way.
2. **Where the dot-matrix display lands.** LU's notes give the rule (dark rectangle in the artwork, shape within 25%) but
   not the code. Ours also requires artwork on all four sides, because without that it picked the black strip ABOVE the
   red box in LU's own Stranger Things dmdframe.png. With it: inside the box and centred (196,352, 1520x380).
   NOT TESTED on Judge Dredd backglass v2.1 (file not here yet).
3. **Timing freezes are off by default** (`LuTimingSamples = 1` turns them back on).
4. **Score digits drawn in one call** instead of one per line. Compared on 400 shapes: identical, except that solid patches one pixel wide, which the old code dropped, are now filled.

### Agreed with Jason
- Processor-specific build and newer Mali driver: NOT in r9. One separate test each, after r9 works.
- HDP support (1080p playfield; our fast path only accepts 3840x2160 today): right after r9 works on the 4KP.

### r9 build
- Engine e61146915a28ea63dc41455d2f70df9b (14,918,408 B), run 53195939540, source a2785e4, GLIBC <= 2.34, VPX afc7c38. Replaces r8 2a27ebd7... Engine libraries, shaders, scripts unchanged (compared file by file).
- New: several pictures per screen (B2S art, PUP video, dot-matrix), LU's dot style, DMDFrame, per-table BackBufferScale (0.666666 -> 2560x1440), PUP packs started by script, Mali driver version in the log ([lu-perf] DRIVER).
- Checked off the cabinet: all edited files compile clean; stacking, turning, hiding and fallback run with a stand-in display under a memory checker. NOT checked off the cabinet: real video decoding speed, FPS, late-made windows.
- On the stick: lu01-strangerthings tile + table e99b9d3f..., LU's table.ini/table.vbs/dmdframe.png, jd_l1 ROM and Judge Dredd settings. Judge Dredd tile held back until its table and backglass arrive.
- STLE.UltraDMD: only black.png and scoreboard-background.jpg copied; the script's other lines that name a picture there are commented out.
- Alien Star and Game Show use the same new engine: re-run one of them to catch any step backwards.

### r9 - all four test tables on the stick (2027-01-01, 15:40)
- Judge Dredd v4.1 (2d79a25c...) and backglass "full dmd 2" (b6c526ac...): both match LU's checksums. Renamed on the stick to "Judge Dredd (Bally 1993) v4.1". Display opening on this artwork: 90,386 976x244 of 1158x651, checked by eye.
- Judge Dredd has NO plunger object (launch button only). Nothing was mapped to PlungerKey, so the ball could not have been launched. Judge Dredd only: JoyPlungerKey = 1 and JoyCTiltKey = 0 (front NUDGE launches; no centre nudge). Not LU's setting: LU leaves JoyPlungerKey empty by default and how it launches here is unknown.
- Judge Dredd "left fire" and "super game" buttons are not mapped yet.
- Stranger Things PUP videos: the unpacked older copy from Pin Up Popper, NOT LU's STLEpup.rar (encrypted, no password). All folders and files the script names are present.

### r9 - 7.1 (SSF) test, Alien Star only (2027-01-01, 15:55)
- CORRECTION to the old "7.1 surround" note: Jason says his 4KP HAS 7.1. LU's Sound3D=0 default was not evidence against it; LU's Alien Star package and May ini use Sound3D=5 (SSF).
- Changed on the stick: data-alienstar/VPinballX.ini gets Sound3D = 5 (21f4c36a...); lu01-alienstar.elf c6da5173... also records the sound hardware and open channel counts to data-alienstar/sound-probe.log. Engine e6114691... and the other three tables unchanged (stereo).
- Difference from LU: their newer engine plays through miniaudio (BASS skipped); ours uses BASS. Same setting, different player.
- UNDO: remove the Sound3D line.
- Next build, pending Jason's yes: D-pad up (hat 0 up on "ATG game console"; VPX ignores hats) launches the ball on tables without a plunger; Judge Dredd front NUDGE back to a nudge.

### r9 RESULT (2027-01-01 evening, all four tables ran, engine e6114691 confirmed on the stick)
| Table | Average FPS | Seconds at 58+ | Graphics chip |
|---|---|---|---|
| Stranger Things | 59.7 | 94% | 99% |
| Judge Dredd (2560x1440) | 53.5 (52.7 lowest) | 0% | 99% |
| Alien Star (SSF on) | 59.8 | 95% | 97% |
| Game Show mod | 60.0 | 99% | 90-92% |
- No dropped frames, screen errors or crashes; all closed normally with HOME x3. Jason: PUP worked, SSF worked, all felt good.
- Judge Dredd is limited by the graphics chip (main processor thread ~50% busy). LU lists 56 for it. Stranger Things is at the limit of BOTH: ~16.6 ms of processor work per frame.
- Mali kernel driver on the cabinet: g13p0-01eac0.
- Sound: cabinet has an 8-channel USB device (ICUSBAUDIO7D); system mixer opens it with 8 channels. The record shows the mixer, not how many channels our engine feeds it; the SSF result rests on Jason's ears.
- OPEN: Stranger Things callouts do not quiet the music. Cause in stock VPX, not a config: (a) PUPPinDisplay playpause/playresume are "Not implemented" (seen in the log, 2 and 5 times); (b) SendMSG FN 11 (volume) only stores the number in PUPScreen and never reaches what is already playing. The script asks for music at 40 during a callout and back to 80 after 2.2 s.

## VPX Liberty r10 -- 2027-01-01 (the LU01 engine, renamed by Jason)

**Name:** the project and engine are now **VPX Liberty**. Folder names on the stick are still `lu01*` for this build.

**Changed**
- Loading screen on all three panels (3D-rendered US flag + Liberty Bell), shown before the table file is read. `engine/loading/{playfield,dmd,backglass}.jpg`, stored turned the way each panel scans. Logged as `[liberty-loading]`.
- PUP sound: volume, pause, resume and stop now act on the running music (stock VPX only stored them or said "Not implemented"); looping music no longer grows memory.
- D-pad reaches VPX as extra buttons: ini value 25 up, 26 right, 27 down, 28 left.
- Judge Dredd: `JoyPlungerKey = 25` (D-pad up launches), `JoyCTiltKey = 1` (front NUDGE nudges again).
- Two table pictures per run (20 s, 60 s) saved to the data folder as `table-picture-1/2.png`, for the menu tiles.
- New tiles and names for every table; two extra comparison tiles: `lu01-judgedredd-driver` (Mali g13p0 driver, tried in a child process first, falls back and logs it) and `lu01-strangerthings-cpu` (same source, `-mcpu=cortex-a76.cortex-a55`).

**Unchanged:** all 77 engine libraries, every table file, ROMs, PUP pack, Alien Star / Game Show / Stranger Things settings, all five older launchers.

**md5:** VPinballX_GL 56cfb64c07ce1c09503e60f19cdf4083, VPinballX_GL-a76 487699bfe77ab8bf98912c49c4f38827 (read back from the stick). CI run 53218962900.

**Checked off-cabinet only:** music control against real audio/video files, D-pad logic, picture scaling, compile. **Not yet proven on the cabinet:** the loading screen's display hand-over, the g13 driver, callout ducking in Stranger Things.

**Planned next (Jason):** HDP support; then a table manager that lists LU's tables with pictures, sends the user to the download pages and packs the files to the stick over wifi; one small self-contained folder per table with one shared engine.

### r10 cabinet results -- 2027-01-01 evening
- Judge Dredd: normal 53.5 fps; with the g13p0 driver 55-57 in the same scene, then 60 (the normal tile reached 58 there). GPU 99% in both. LU lists 56.
- Stranger Things: normal 60.0, processor build 60.0; same main-thread load (63%) and same work per frame (10.4 ms). **The processor build gives no gain.** Against r9 both are lighter (15.2 -> 10.4 ms per frame); the PUP loop fix is the likely cause, not proven.
- PUP volume, pause and resume act on playing music (log).
- **Loading screen never showed.** Cause: `SDL_Init(VIDEO)` ran before `SplashShow`, and a DRM file opened while someone else is master can never be given master later without root, so the retry was useless.
- **D-pad never reached VPX.** VPX opens only the first joystick ("ATG game console"); no hat event came from it. Front NUDGE did not launch because r10 had put it back to nudging.
- Note: `logs/output.txt` is appended by every run. Always split by run before averaging.

## VPX Liberty r11 -- 2027-01-01
**Changed:** both engine files; four wheel icons now use the real table pictures taken on the cabinet.
- `SplashShow` runs before `SDL_Init`, reopens the device for every try (max 2 s) and logs who holds the display; any screen not reached early gets its picture when the engine opens it.
- `lu_dpad`: D-pad read from every input device (hat, arrow keys, d-pad buttons); every press logged with its device as `[lu-input]`.
- `LuPullLaunch` ([Standalone], **off**): a fast plunger release also presses the launch button. Waiting for Jason's yes.
**Unchanged:** all libraries, tables, ROMs, settings, launchers, loading pictures, driver folder.
**md5:** VPinballX_GL 90d57a6e079517d2865e381ac3ee7108, VPinballX_GL-a76 6c5f6782925d3d9f66757e0f783d4b5c (read back from the stick). CI run 53233850042.

## VPX Liberty r11 — cabinet results (2027-01-01, 4KP)
- D-pad up launches the ball on both Judge Dredd tiles (log: D-PAD now: UP, then play).
- Judge Dredd, normal driver: 53.8 fps average, steady (52.4 min). Newer driver g13p0: 54.2 average, 48.9 to 57. Its dips came with heavier scenes (up to 52k triangles); the normal run never reached those scenes, so the dips are not proven to be the driver. GPU 99% on both at 2560x1440. LU lists 56 fps for this table.
- Alien Star 59.9 fps, Game Show mod 60.0 fps.
- Loading pictures: playfield only. Display control refused for the first 2.2 s on every run; the DMD and backglass are not opened until the table is running. To fix in r12.
- SSF bug found on Alien Star: 13 sounds fail to load with Sound3D=5 (BASS error 21). They match stereo recordings; BASS 3D sounds must be mono. Judge Dredd has 15 stereo sounds and Game Show v1.29 has 31, so SSF must not go on for all tables until the engine handles stereo files.
- Alien Star and Game Show wheel icons remade from cabinet screenshots and put on the stick.

## VPX Liberty r12 (2027-01-01, on the stick, not yet played)
Engine md5 fba5af292f737f2cf468e48e828030f4, source commit fcac2fc.
- Loading pictures: DMD and backglass now go up together with the playfield, through the engine's own display file. The useless 2 s wait at start is gone.
- Surround: stereo sounds are mixed to one channel at load. Tested with the real BASS library: 15 of 15 Judge Dredd stereo sounds failed the old way and load the new way.
- New setting [Standalone] LuSurround: 1 = SSF if the cabinet plays with 6 or more channels, else stereo, decided at every start; 0 = always stereo. Set to 1 for every table.
- Judge Dredd: BackBufferScale 0.666666 -> 0.5 (1080p), Jason's choice; differs from LU. LuPullLaunch = 1.
- No longer built: the RK3588-only engine (no gain measured).
- New tiles: lu01-alice, lu01-fireball, lu01-abracadabra. All table and backglass files match LU's checksums. LU's own view settings and picture sizes.

## VPX Liberty r13 (built for both boards, NOT on the stick)
Source commit 1f107af. Screens found by lu_screens (4KP, HA9919, two-screen cabinets), tested against 5 simulated cabinets. Starts without gbm_bo_create_with_modifiers, which the RK3399 driver r18p0 does not have. Logs glibc version and memory.

## RK3399 cabinet facts (Cabinet Check build 1, 2027-01-01, HA8819, firmware 53.75.15)
- glibc 2.29, libstdc++ up to GLIBCXX_3.4.25, Buildroot 2018.02, kernel 4.4.194, libdrm present. The engine needs glibc 2.34/2.35.
- 2.0 GB memory, 1.43 GB available at app start. GPU Mali-T860 4 cores, 800 MHz, governor performance. CPU 2 x 1.8 GHz + 4 x 1.3 GHz.
- Driver r14p0 (wayland variant linked; the front end names the gbm variant "for application"). No gbm_bo_create_with_modifiers.
- Screens: DSI-1 91 / controller 64 / layer 58 = playfield; eDP-1 93 / controller 83 / layer 80 = backglass. Atomic available.
- The menu keeps control of the display (drmSetMaster: EINVAL for 12 s). The AtGames SDK never asks for it and draws anyway. LOCKED: do not wait for or require DRM master on the 3399.
- Buttons, D-pad, plunger (0..65): same numbers as the 4KP. HOME = 316.
- USB drive is mounted noexec. Sound card is a 2-channel codec (rt5651), so LuSurround gives stereo there.

## 2027-01-01 (late evening): r14, first VPX Liberty build for the RK3399 (HA8819)

**Cabinet check build 2 (run twice, same results)**
- Playfield (connector 91): 1280x720 enlarged to 1920x1080 by the screen hardware is accepted; engine-style atomic flips 59.4 to 59.6 per second, 0 refused.
- Backglass (connector 93): enlarging is refused (ERANGE). Full 1920x1080 only.
- Plunger: pullrod_gsensor axis 25 moved 0 to 65.
- USB drive is noexec: programs and libraries are refused from it; /tmp allows both (979 MB free).

**LOCKED for the RK3399 (each one reintroduces a solved problem if changed)**
- Do not wait for or require DRM master. Engine and launcher skip it; `SDL_KMSDRM_REQUIRE_DRM_MASTER=0` must be set or SDL refuses the screen.
- Backglass plane scale is forced to 1.0.
- Engine and libraries run from /tmp/vpx-liberty/engine, never from the USB drive.
- Build on glibc 2.28 (workflow build-vpx-lu-3399, manylinux_2_28). No system library is shipped.

**What changed**
- Engine r14: the rules above, only when the board is an rk3399.
- SDL (3399 build only): 12 driver functions not proven on that cabinet became optional (lu-engine/sdl_old_gbm.py).
- Launcher (Alice, Fireball and Abra Ca Dabra tiles only): picks engine-3399 and data-<table>-3399 on an rk3399; the RK3588 path is the same as before.
- FFmpeg (3399 build only): trimmed to the formats PUP packs use; no PNG video decoder.
- libudev: whether the cabinet has it is unknown; an empty stand-in is used only if it is missing, and the launch log says which.

**Unchanged:** the 4KP engine (r12) and the five other tiles.
**State:** on the stick, 36 of 36 files read back with matching md5. NOT yet run on a cabinet.

### r14 cabinet result, RK3399 (HA8819), Alice, 1280x720 playfield, 1920x1080 backglass
- Started first time. Loading pictures on both screens, playfield and backglass correct (Jason), 8 of 8 plunger pulls full range, HOME x3 clean exit, no flip failures, no GL errors.
- FPS over 128 readings: avg 24.3, min 22.9, max 25.1.
- GPU bound: Mali-T860 at 800 MHz, load 96-99%, about 40 ms per frame. CPU about 17-25 ms per frame (script 5, physics 3.5-12.6, submit 5.5-7.8).
- Temperature 42C max, about 900 MB free, loading 17 s. libudev is present on the cabinet, so the stand-in was not used.
- Backglass costs 7-36 ms of GPU each time it changes, but it changes rarely (0 to 2 per second).
- No per-pass GPU timing in this build, so which effect costs most is not known yet.

## 2027-01-01 23:45: r16, self-running speed test for the RK3399 (tile lu01-speedtest)
- Jason's floor for the 3399: 1280x720 at a locked 30 FPS. 540p and 360p runs are measurements only.
- 16 runs of Alice, settings in lu01/data-speedtest-3399/plan.txt, results in RESULTS.txt, one folder per run with log and picture.
- New engine switches, all from the environment, so no other tile is affected: LU_TEST_DETAIL (time per step and object), LU_TEST_HALF (16-bit pixel programs), LU_TEST_TILE (background drawn inside the picture, depth not written out), LU_TEST_SMALLBUF (R11F_G11F_B10F instead of RGBA16F), LU_TEST_NOSTATIC, LU_TEST_LOCK (30 FPS lock).
- Always on: the FPS line also counts for how many refreshes each picture stayed (1/2/3/4+).
- Checked before shipping: 87 of 87 drawing programs compile and link in 32 and 16 bit; series logic with a stand-in engine (crash and early stop included); 8 files read back from the stick.
- Changed on the stick: engine-3399/VPinballX_GL (r14 -> r16) and the new tile. Unchanged: every 4KP file, all engine-3399 libraries. NOT yet run on a cabinet.

### r16 speed test, first try on the RK3399: all 16 runs ended before the table loaded
- Cause (Claude's omission): the run folders had no gamecontrollerdb.txt. VPX then copies it with std::filesystem::copy, the USB drive answers "Operation not permitted", and VPX ends. Nothing about the tested settings was measured.
- LOCKED: every settings folder (PrefPath) on the USB drive must already hold gamecontrollerdb.txt and VPinballX.ini. These are the only two files VPX copies this way.
- Fix: the test tile writes the file into each run folder itself, and ends the series when the first two runs fail, with the reason in RESULTS.txt. Only lu01-speedtest.elf changed (md5 5269f3ea0cb1c979638d6a5e8b9805e6). The engine r16 is unchanged.

## 2027-01-02 00:10: r16 speed test results, RK3399, Alice (16 of 16 runs finished), plus Fireball and Abra Ca Dabra by hand

| Run | Avg FPS |
|---|---|
| 720p as shipped (r14 settings) | 25.2 |
| 720p, 16-bit pixel programs ("lighter maths") | 35.2 |
| 720p, FXAA off | 31.7 |
| 720p, R11F_G11F_B10F buffer | 26.4 |
| 720p, background drawn inside the picture | 25.4 |
| 720p, MaxTexDimension 1024 | 25.1 |
| 720p, no ready-made background | 13.5 |
| 720p, all savings | 53.0 (lowest 52.4) |
| 720p, all savings except lighter maths | 32.1 |
| 720p, same, locked to 30 | 29.5 (404 of 414 pictures stayed exactly 2 refreshes) |
| 540p as shipped / all savings / all except maths | 40.9 / 59.8 / 47.2 |
| 360p as shipped | 59.8 |

GPU ms per step at 720p as shipped: scene 23.3-24.1, tonemap 8.6-8.9, FXAA 9.7-9.9, bulb light buffer about 2.

**Decided by the data**
- REJECTED: R11F_G11F_B10F buffer. Gains about 1 FPS alone and visibly tints white cards and wood yellow-green.
- REJECTED: drawing everything fresh (13.5 FPS). The ready-made background stays.
- No gain: 1024 textures, background inside the picture. Keep 2048.
- Lighter maths: no visible fault in Alice at 720p (picture very slightly darker). Dark diamond and tray are the attract mode blinking, also seen in 4 runs with normal maths.

**Bugs found**
- FXAA=0 shows the table mirrored: the Y flip (patch 12) sits only in DrawFullscreenTexturedQuad; with FXAA off the tonemap quad is the last pass. Affects no shipped table (all use FXAA=1). To fix.
- Main thread is not kept on a fast core: Fireball and Abra Ca Dabra ran it on cores 0-3 (1200 MHz) for part or all of the readings. Alice's first run was on core 4.

**Tables played by hand (r14 settings, r16 engine)**
- Fireball: avg 19.9, min 18.8, max 21.0. Backglass redrawn 5-16 times a second; calm third 20.5 FPS, busy third 19.5 FPS.
- Abra Ca Dabra: avg 14.6, min 13.7, max 15.4. CPU "submit" 48-50 ms per frame against 5.5 on Alice, 5 buffer updates per frame, mali-utility thread at 35%. Likely the driver copying a large shared vertex buffer on each small update; not proven yet.
- Both clean: no flip failures, temperature 54C max, about 600 MB free.

## VPX Liberty r17, RK3399 only (2027-01-02, ON the stick, not yet run on the cabinet)
Engine source 8915ca7, launcher later in the same branch. `lu01/engine-3399/VPinballX_GL` md5 9c751cea6a6b913641b8344eac3286db. Libraries unchanged. 4KP engine read back: fba5af292f737f2cf468e48e828030f4 (r12, unchanged), all 8 of its settings files unchanged.
- New, each its own setting under [Standalone], all forced off on any board that is not an RK3399: LuLighterMaths, LuOwnBuffers, LuFastCores, LuFrameLock (2 = steady 30), LuRedrawChanged, LuChipFinish, LuChipSmoothing (2/4).
- Table tiles: first three on, LuRedrawChanged on, FXAA 0, chip finish and chip smoothing off until the cabinet test.
- LOCKED: lighter maths must keep places, distances, texture coordinates and the see-through value in 32 bits (lists in lu_tune.cpp). Without them Fireball's playfield is white (light falloff = distance to the 4th power) and Abra Ca Dabra's plastics lose their glow (alpha 0.9999 becomes 1). r16's "lighter maths" had this fault; Alice does not show it. LuLighterMaths = 2 is the old way, for measuring only.
- Mirror fault with FXAA = 0 fixed. Each moving part has its own vertex block.
- Redraw only what changed (lu_redraw): drawing lists of two pictures compared, changed areas on a 32-dot grid, both picture buffers and the 4 screen slots brought up to date by age. Ball positions are ignored for objects without a shadow light.
- Finish in the chip: needs two outputs with read-back; the chip is asked (FRAGMENT_SHADER_FRAMEBUFFER_FETCH_MRT_ARM) and it switches itself off if not. The whole table is then drawn upside down.
- Off-cabinet test (x86 build, software drawing, 16-bit numbers honoured), tables playing themselves, quick repaint against full repaint: Alice 178+ checks, Fireball 183+, Abra Ca Dabra 277+, none wrong. Painted in play: Alice about 12-29 %, Fireball 13 %, Abra 5 %. Speed cannot be judged there.
- NOT testable off-cabinet: chip edge smoothing, the ARM form of the read-back, real speed.
- Tests: `lu01-speedtest` 34 runs, 3 tables play themselves, per-picture work against 16.33 / 32.7 ms, picture check on the real chip, speed limits, chip counters (asked, not forced). `lu01-driver18`: Mali r18p0 user driver (Rockchip, md5 0bd0d3086ca8a5226c1ff06769aff61d, needs glibc 2.17) from the stick, in memory only, tried in a child process; 13 runs. Cabinet kernel half is r8p0 / interface 10.6. Check the licence terms before sharing Liberty with it.

### r17 cabinet results, RK3399 (2027-01-02, 34 runs, tables playing themselves, 800 MHz throughout, 36-47 C)
| 720p, average FPS | Alice | Fireball | Abra Ca Dabra |
|---|---|---|---|
| as before (r14 settings) | 25.0 | 20.2 | 14.2 |
| the six savings | 27.9 | 19.7 | 13.8 |
| six + only what changed | 59.5 | 59.5 | 59.3 |
| six + finish in the chip | 29.5 | 20.5 | 12.9 |
| six + both | 59.2 | 58.9 | 59.0 |
| 1080p, six + only what changed | 56.7 | 55.8 | 58.7 |
- Redraw only what changed is the gain. Shown after exactly one refresh: 1126 of 1131 / 1127 of 1132 / 1117 of 1127. Work within 16.33 ms: 79 / 83 / 96 %. Picture check on the real chip (both on): 0 of 79 wrong.
- Chip counters are allowed. Chip active at 60 FPS: Alice 44 %, Fireball 55 %, Abra 36 % (one 2 s sample each).
- FAULT: lighter maths still removes the glow of Abra's plastics on the real chip (all 7 pictures with it, none of 3 without). The fix only worked with Mesa. Alice's L/I/C bumpers are also dark in every lighter-maths picture looked at; not proven. The picture check cannot see this: both sides use the same maths. With the fix it is also slow (Alice six: 27.9 against 50.2 the old way). Plan: lighter maths off. "Only what changed" without it has NOT been measured.
- Finish in the chip: possible on r14, no useful gain; stays off. Its "chip" times are not reliable (29.5 FPS with 5.8 ms).
- Chip smoothing 4x: works, Alice 58.1. Steady 30 at 1080p with it: 28.2 / 29.4 / 29.9. Soft shadows 13.5, reflections 25.9 (neither uses only-what-changed).
- r18 driver: loads, makes a context, aborts inside the driver right after the 4 screen buffers, both runs. Dropped.

- 2027-01-02 10:40: lighter maths switched off (LuLighterMaths = 0) in the three RK3399 table tiles on the stick, at Jason's OK. Settings only; engine-3399 still 9c751cea, 4KP engine still fba5af29. Next: he plays all three; read speed and pictures from their logs.

### RK3399, Jason playing, lighter maths OFF (2027-01-02 ~10:45, r17, 720p; first 6 s left out)
| | avg FPS | lowest second | pictures on time | chip load avg | painted avg |
|---|---|---|---|---|---|
| Alice (51 s) | 58.8 | 50.9 | 98.4 % | 60 % | 11 % |
| Fireball (136 s) | 59.0 | 49.1 | 98.7 % | 46 % | 8 % |
| Abra Ca Dabra (97 s) | 58.2 | 30.8 | 97.9 % | 33 % | 3 % |
- Pictures right: Abra's plastics glow, Alice's L/I/C bumpers lit. So both faults came from lighter maths.
- Chip load with the (repaired) lighter maths in the self-test: Alice 51 (painted 8), Fireball 52 (9), Abra 36 (4). No gain visible. The old form was fast (Alice whole redraw 50.2 against 27.9) but wrong on other tables. To be worth it, it must be redone and judged on the real chip.
- Dips: Alice only in the light show before/after a game (24-28 % painted, 14-18 areas). Abra two bursts of 2 s with 15-37 % painted, 350-500 draws, submit 25 ms: the main program sending objects is the limit there, not the maths. Fireball single late pictures, cause not known.
