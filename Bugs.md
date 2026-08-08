# Known Bugs

Status key: ⚠️ Workaround or avoidance in place, root cause not fixed &nbsp; 🔴 Open

Only live issues are listed. Fixed bugs are removed once they ship — the write-ups
stay in this page's git history, and the ones with a long investigation trail have
their own docs under `docs/port/` in the repo.

For full raw investigation logs behind any of these, see `WORKLOG.md` and
`HANDOVER_TCL_NXTPAPER.md` at the repo root, and
`docs/WORKDIR/phases/PHASE06_ANDROID_PORT.md`. Current working state and the
per-issue investigations live in `docs/STATE.md` and `docs/port/`.

---

## ⚠️ Workaround — Mali GPUs have no BC/DXT texture support

**Affects:** Every ARM Mali GPU generation, as an IP-level limitation — not specific
to the G57 or to this driver version.

**Symptom:** Directly uploading the game's DXT-compressed DDS textures would
produce missing or invalid textures.

**Root cause:** Measured via the same native probe: `BC1_RGB_UNORM`, `BC1_RGBA_UNORM`,
`BC2_UNORM`, and `BC3_UNORM` all report `optimalTilingFeatures = 0` on Mali — not
even sampling support. Mali implements ETC2 and ASTC instead of S3TC/BC. Generals
ships DXT-compressed `.dds` textures throughout its `.big` archives. **This cannot be
fixed by a driver update; it is an ARM Mali hardware/IP limitation with no
exceptions across any Mali generation.**

**Workaround:** The legacy renderer reports DXT1/3/5 unavailable through D3D8/9.
That activates the engine's existing `DDSFileClass::Copy_Level_To_Surface`
software decoder, expanding textures before RGBA upload. Correct textures and
colors are verified on the TCL. The remaining risk is increased memory use;
long skirmish/replay soak testing is tracked as follow-up work.

**Consequence worth knowing:** because *every* texture goes through that software
decoder on Mali, any gap in it is fatal rather than cosmetic. That is exactly how
the black-buildings bug happened — `Get_4x4_Block()` had no DXT3 case, so DXT3
textures decoded to nothing, and every DXT3 texture reached the GPU as an
all-zero surface. Fixed in v0.10; full investigation in
`docs/port/KNOWN_ISSUE_BLACK_MODELS.md`.

---

## ⚠️ Loose files in a mod directory are ignored

**Affects:** Any mod shipping content outside a `.gib`/`.big` archive.

**Symptom:** The engine reads only archives and videos from a `-mod` directory,
so loose files are silently skipped — no error, the content simply is not there.

**Impact by mod:**
- **Project Raptor** — ships `Data/Scripts/SkirmishScripts.scb` loose (3.3 MB of
  skirmish AI), so the AI may not work.
- **Generals Continue** — much less affected than first assumed. Its campaigns,
  maps and INI are all inside `.gib` and load fine (28 USA, 23 GLA, 20 China
  campaign missions plus 12 Generals Challenge maps, all verified present and
  the missions tested working). Only 116 loose files under `Data/` are skipped,
  mostly campaign `.bik` cinematics — so the symptom is missing mission videos,
  not missing missions.
- Mods packing everything into `.gib` (Rise of the Reds, ShockWave) are
  unaffected.

---

## ⚠️ Mali extended soak and lifecycle validation

**Affects:** The `v0.4-mali` lane.

**Status:** Main menu rendering, colors, text, textures, touch navigation, D3D8,
and D3D9 device gates are verified on physical TCL hardware. The device owner
also completed a full mission successfully without a reported crash or rendering
failure. Extended replay soak, suspend/resume, thermal behavior, and memory growth
from DXT-to-RGBA expansion remain to be measured.

---

## Process pitfalls worth recording (not code bugs, but repeat-cost mistakes)

- **A signature mismatch (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`) should always be
  resolved by signing with the correct keystore for that device, never by
  `adb uninstall`.** Uninstalling deletes the app's `Android/data/<pkg>/` directory,
  including any manually-staged GameData — this happened once during the TCL work
  and was mistakenly diagnosed as "the Android port needs different game data," which
  is false; the port consumes unmodified original PC game files, proven by the S24
  Ultra build using the exact same source tree.
- **`adb push` into an app's external files directory does not guarantee the app can
  read it.** It was pushed as `shell`-owned mode `2770`; the app was not in the
  relevant group on the TCL, so the engine reported "no GameData dir found" despite
  the data being present and byte-correct. Always `chmod -R 777` the pushed directory
  (or otherwise confirm group readability) after pushing, and re-verify after any
  fresh push.
- **A texture can report perfectly healthy and still be empty.** Chasing the
  black buildings, the engine reported the texture bound, `init=1`,
  `missing=0`, right dimensions, right format — and the GPU surface was 100%
  zero. Every draw-time property matched a mesh that rendered correctly. The
  only thing that settled it was locking the texture and reading the actual
  texels back. When state inspection says "identical" but behaviour differs,
  stop comparing state and read the bytes.
- **Bisect with a control, or a null result means nothing.** Two experiments in
  that investigation returned "still black" and were both misread — one because
  the override silently never applied, one because it was run in a different
  build from the experiment it was being compared against. Every override now
  gets a second, *known-good* target changed the same way in the same build: if
  the control does not visibly change, the experiment did not run.
- **`versionCode` bumps are one-way on modern Android.** v0.10 went from 1 to
  10; older builds can no longer install over it, `-d` is refused for
  non-debuggable packages, and the only way back is an uninstall that destroys
  GameData. Plan A/B tests around this before bumping.
- **To A/B an engine change, graft the old library into the NEW shell.** Keeping
  the current `versionCode` sidesteps the downgrade block entirely and needs no
  uninstall. This is the inverse of the release rule (never build a release on
  an old base — it ships stale `classes.dex`) and is safe precisely because it
  is only for testing.
- **Not all app data can be backed up.** `Android/data/<pkg>/files/` contains
  app-owned subdirectories (mode `770`, app uid) that `adb` as `shell` cannot
  read, and `run-as` fails on a non-debuggable package. An "uninstall, we have a
  backup" plan can therefore still lose data — check what is actually readable
  before relying on it.
- **Verify diagnostics are stripped from the finished artifact, not the source.**
  `-DGX_TRACE_MESH` gates a per-mesh trace and a per-texture `LockRect` readback.
  Grep the built APK for the log tags (`GX-MESH`, `GX-TEXEL`, `GX-STAGE`,
  `GX-SHADOW`) — all must be zero.
- **A sleeping screen fakes a passing test.** An automated device run reported
  "no crash" purely because the display had timed out and the taps went nowhere.
  `svc power stayon true` for the duration, and screenshot each step rather than
  trusting a process-is-alive check.
- **Any binary patch to a shared library must be length-preserving.** Inserting even
  one byte shifts every subsequent ELF offset and breaks `dlopen` outright
  (`.dynamic section header was not found`) — and can silently un-align earlier,
  unrelated patches (this happened once: it de-aligned the double-free NOP patch,
  which would have reintroduced the very first bug in this list, invisibly). Pad
  with NUL bytes to preserve length; never grow or shrink a patched file.
