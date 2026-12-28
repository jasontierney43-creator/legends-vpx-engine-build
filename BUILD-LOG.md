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
