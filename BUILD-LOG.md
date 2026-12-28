# Legends VPX Engine — Build Log


## 2026-12-27 — r12 (GL engine, full lib closure)
- **Problem found in r11:** `VPinballX_GL` exited 127 at launch: `error while loading shared libraries: liblzma.so.5`. Not a render/display fault — the engine never started. Black screens were the loader refusing to run it.
- **Root cause:** transitive system libraries the cabinet lacks weren't bundled. Dependency scan found 4 top-level misses (liblzma.so.5, libbz2.so.1.0, libxcb.so.1, libxcb-shm.so.0) plus their own deps.
- **Fix:** workflow now bundles the FULL transitive closure, excluding only glibc core + Mali/GPU drivers (libEGL/GLESv2/GLESv1/gbm/drm/mali) which must stay the cabinet's. 11 libs bundled: libXau, libXdmcp, libasound, libbsd, libbz2, liblzma, libmd, libudev, libxcb, libxcb-shm, libz.
- **Build:** GH Actions run 52199870852, ubuntu-22.04-arm / gcc-13, deps cache HIT. ABI fit report clean (every lib maxGLIBC ≤ 2.35).
- **Package:** vpx-gl-r12.zip (144 MB). Two folders (vpx-engine/, vpx-smoketest/), 0 symlinks, verified. Launcher banner bumped to r12.
