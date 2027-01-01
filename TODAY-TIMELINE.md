# VPX Engine — Working/Broken Timeline (built from the build log, cross-checked against the conversation)

Scope: the 3-screen rendering history. "WORKING" = you confirmed it on the cabinet. "BROKE" = a regression, with the cause.

## The one fact that explains everything
- **`main.fbo = 0` (direct render) = CORRECT.** VPX draws the playfield full-screen and upright straight to the panel on its own; the display plane hardware-scales 1080p→4K.
- **`main.fbo = 1` (the FBO blit / compositor) = BROKEN.** Every mirror, shear, and double-playfield this project ever had came from that blit drawing a second, wrong copy over VPX's correct one.

---

## WORKING states (cabinet-confirmed)
| When | Build | What worked | FPS |
|---|---|---|---|
| Dec 27 | r15 | Real ROM table (Game Show) renders full-color on the playfield, single-window (all secondary windows off) | — |
| Dec 27 | r17 | All 3 panels driven by our build (test pattern: main/dmd/backglass) via AcceleratedDisplay | — |
| Dec 28 | (direct-render fix) | **All 3 panels correct at once** — playfield + DMD + backglass, correct orientation, via DIRECT render (`main.fbo=0`). DMD/backglass re-enabled with no corruption. | — |
| Dec 29 | r33 | Plane-scale confirmed: render 1080p → hardware-scale to 4K on the primary plane | ~20 |
| Dec 30 | r45 (ring OFF) | Your words: "working table… solid 30fps playfield with everything working" | ~30 |
| Dec 30 eve | r34, then r40 | **Confirmed tonight: single playfield, correct orientation, all 3 screens.** r40 adds the HOME×3 exit. | ~20 |

## BROKE states (regressions + cause)
| Build | Symptom | Cause |
|---|---|---|
| r13/r14 | Black screen | Secondary SDL windows failed to init on bare KMSDRM |
| r18–r24 | Playfield small in corner / wrong orientation | Window-fit + the FBO compositor drawing a wrong copy |
| Dec 28 (pre-fix) | TWO playfields (one correct full-screen, one small wrong) | The FBO compositor blit — proven redundant by the shrink test |
| r37 (and again tonight) | "Stale top / live bottom" double | The on-screen FPS overlay (`fps.osd=1`) corrupting the shared GL context |
| r42–r47 | Playfield BLANK through the ring | Self-allocated scanout buffers (gbm_bo + dma_buf) don't scan out on this Mali — even a solid-red clear stayed black |
| r50 (tonight) | DOUBLE playfield | Switched to a LANDSCAPE FBO + straight copy (the blit again) |
| r52 (tonight) | Cabinet HARD CRASH / reboot | In-fence present (`present.infence=1`) — the display driver can't take a handed-off IN_FENCE_FD |
| tonight | Mirror + vertical-strip shear | r40/r45 engine run with `main.fbo=1` (the blit) on mismatched config |

---

## The frame-rate story (why we're at ~20–30, not 60)
Fully diagnosed at r38–r40 with on-cabinet GPU timing:
- The playfield frame is **GPU-bound at ~17 ms** and runs **serially** with **~12 ms of CPU prep** → ~29–33 ms → **~30 fps**.
- Lowering render resolution did **not** reduce GPU time → the ~17 ms is geometry/draw-call bound (this table), not pixel/fill bound. So resolution cuts won't help the playfield GPU cost.
- **60 fps requires CPU/GPU overlap** (present without waiting for the GPU). The reference (LU) engine does this with an owned-EGL render-slot path we cannot see.
- Our **ring overlap (Path A) WORKS** (30→40 fps, present dropped ~22ms→~9-11ms) — but its self-allocated buffers **don't display** on this Mali. That's the wall for 60.

### The image-safe lever that's left (for 30→~40)
- The ~12 ms CPU prep includes the **secondary (DMD/backglass) capture**. Throttling that harder frees CPU time in the serial budget → frame time drops toward ~25 ms (~40 fps).
- This touches **only capture rate**, never the display/scanout/blit path — so it **cannot** reintroduce a double playfield, mirror, or shear.

---

## LOCKED — never re-enable without a verified rebuild (these each cost cabinet time)
- `main.fbo = 1` (FBO blit) → mirror/shear/double
- `present.directscanout = 1` → blank/mirrored (buffers don't scan out)
- `present.infence = 1` → cabinet crash/reboot
- `fps.osd = 1` → double (overlay corrupts GL context) — read FPS from the `[atgames-fps]` log instead
- the landscape FBO (r50) → double
- the ring display path on this Mali → blank

## Confirmed-good baseline to build from
- Engine **r40** `17bb289703ac66135672d546053d18c7` (direct render + HOME×3 exit)
- `screens.cfg`: `main.fbo=0`, `main.res=1080`, `main.rot=90`, flips=0, `dmd.maxfps=30`, `bg.maxfps=20`, `fps.osd=0`
- `VPinballX.ini` `b170d6eddf0fe14f9750b51a233ea774`
