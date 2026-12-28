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

## 2026-12-27 — DISPLAY ARCHITECTURE cracked (from Jason's own game hot-dawgs)
- **Definitive screen map, HA9920 / 4KP** (from hot-dawgs debug-log.txt):
  - main/playfield: connector 191, 3840x2160, **rot90**
  - dmd:            connector 193, 1200x1920, **rot90**
  - backglass:      connector 196, 1920x1080, rot0
- **How the cabinet drives 3 screens:** NOT standard SDL multi-window. SDL/KMSDRM sees only ONE display (the playfield). Mechanism:
  - Playfield = one SDL window pinned to the main connector via env `ForceConnectID=191`, rotated 90 by the cabinet's AtGames-PATCHED libSDL2 (/usr/lib/aarch64-linux-gnu, RUNPATH). Reads ForceConnectID at SDL_Init.
  - DMD + backglass = driven OUTSIDE SDL via AtGames SDK `AtGames::openAcceleratedDisplay()` -> DRM atomic (backend "atgames-atomic-shared"), pushing images straight to connectors 193/196.
  - AtGames env vars: ForceConnectID, ATGAMES_SCREENS_ROLES, ATGAMES_DEVICE_TYPE_ID, ATGAMES_SCREENS_CARD, SDL2_DISPLAY_PLANE_TYPE.
  - The AtGames display code (AtGamesScreens/DisplayRoles/openAcceleratedDisplay) is compiled INTO each of Jason's games from his SDK (mini-golf-sdk). Games link stock libSDL2-2.0.so.0 + libdrm/libgbm/libEGL/libGLESv2.
- **Why our VPX is wrong:** bundles its own stock SDL2 (ignores ForceConnectID/rotation) -> playfield sideways; never calls openAcceleratedDisplay -> DMD/backglass blank. This is exactly what LU's VPX FORK patches.
- **Paths forward:** (1) Playfield orientation+playable: use cabinet's AtGames libSDL2 + ForceConnectID=191 (rot90) + LU Joy* input map. ABI risk if cabinet SDL < our 2.32 (instrument: log cabinet SDL version). (2) DMD+backglass: integrate AtGames openAcceleratedDisplay into VPX (LU-fork-level work; needs AtGames SDK display source from Jason's codespace).
