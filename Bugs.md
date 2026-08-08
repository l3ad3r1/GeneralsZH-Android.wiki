# Known Bugs

Status key: ✅ Fixed &nbsp; ⚠️ Workaround in place, root cause needs a proper fix &nbsp; 🔴 Open

For full raw investigation logs behind any of these, see `WORKLOG.md` and
`HANDOVER_TCL_NXTPAPER.md` at the repo root, and
`docs/WORKDIR/phases/PHASE06_ANDROID_PORT.md` / `PHASE07_TCL_SWIFTSHADER_PORT.md`.

---

## 🔴 DXVK 2.6 crashes before gameplay on Adreno — both engines

**Affects:** The Vulkan build (DXVK 2.6) on Galaxy S24 Ultra / Adreno 750.
Reproduced on v0.10. The Mali build (DXVK Native 1.9.2b) is unaffected.

**Symptom:** Boots and renders menus correctly, then `SIGSEGV` at fault address
`0x2000000001` inside DXVK's allocator before any gameplay is reached.

Two approach paths, one fault — both end in
`dxvk::DxvkResourceAllocationPool::alloc()`:

- **Zero Hour** — entering skirmish setup, via text rendering:
  `Render2DSentenceClass::Render` → `DX8Wrapper::Draw` →
  `D3D9DeviceEx::UpdateFixedFunctionVS` → `D3D9ConstantBuffer::AllocSlice`
- **Generals** — earlier, on swapchain creation:
  `DX8Wrapper::End_Scene` → `D3D9SwapChainEx::PresentImage` →
  `Presenter::createSwapChain` → `DxvkMemoryAllocator::importImageResource`

**Was previously mis-recorded as Generals-only.** Zero Hour is affected too.

**Not a regression.** Confirmed by A/B on device: v0.9's `libmain.so` swapped
into the v0.10 APK crashes at the same point, same fault address, same
backtrace, only the BuildId differing. Every other library in the two APKs is
byte-identical, so the engine was the sole variable.

`0x2000000001` is not a plausible heap pointer, so the pool is being handed a
corrupt or uninitialised value rather than running out of memory.

**Status:** Open — [issue #4](https://github.com/l3ad3r1/GeneralsZH-Android/issues/4).
The S24 is a menu-only device until this is fixed.

---

## ✅ Fixed — Rise of the Reds buildings rendered solid black (v0.10)

**Affects:** Every Android build before v0.10, RotR only.

**Symptom:** The Russian coal power plant and barracks drew as solid black
silhouettes while casting correct shadows. Everything else in the mod rendered
fine.

**Root cause:** `DDSFileClass::Get_4x4_Block()` had **no DXT3 case** — it
returned without writing anything, so every DXT3 texture reached the GPU as an
all-zero surface. DXT1 and DXT5 were implemented; DXT2, DXT3 and DXT4 were not.

These devices cannot sample DXT directly, so *every* texture goes through that
decompression path — which is why it bit here and never on desktop. Only RotR
was affected because its building textures are DXT3; vanilla and ShockWave are
DXT1/DXT5 throughout.

**How it was finally caught:** by locking each bound texture at draw time and
reading its texels back off the GPU, then correlating against the source format
in the archive — 22/22 DXT1 and 6/6 DXT5 held real data, 5/5 DXT3 were 100%
zero. Everything the engine *reported* about those textures was healthy
(`init=1`, `missing=0`, correct dimensions and format) while the surface was
entirely empty. Full trail in `docs/port/KNOWN_ISSUE_BLACK_MODELS.md`.

---

## ✅ Fixed — `-noshadowvolumes` did nothing in release builds (v0.10)

**Affects:** Every release build before v0.10.

**Symptom:** The launcher's "Disable shadow volumes" switch, on by default, had
no effect. Stencil shadow volumes stayed enabled.

**Root cause:** two independent faults. The command-line entry sat inside
`#if defined(RTS_DEBUG)`, so in a release build the flag arrived in argv,
matched no parameter and was skipped. Even with that fixed, two later
assignments overwrote the value after the command line was parsed —
`GameLOD::setStaticLODLevel()` from the LOD table, and the `OptionPreferences`
path from `Options.ini`.

**Fix:** moved the entry out of the debug block, and added an
`m_shadowsForcedOff` latch that both assignment sites honour.

**Note:** anything previously credited to this switch was not actually caused by
it — it was inert the whole time.

---

## ✅ Fixed — launch crash on every Android device (Scudo double-free)

**Symptom:** App crashes instantly on launch with `Scudo ERROR: invalid chunk state
when deallocating address ...` / `Fatal signal 6 (SIGABRT)`, regardless of whether
GameData was found.

**Root cause:** `SDL_GetAndroidExternalStoragePath()` / `InternalStoragePath()` /
`CachePath()` all return a pointer SDL owns and caches internally (`SDL_strdup`'d
once, returned again on every subsequent call) — not a fresh allocation. `main()` in
`SDL3Main.cpp` was calling `SDL_free()` on these five times. That corrupted SDL's
cache; the next call handed back a poisoned pointer, and Android 14+'s Scudo
allocator caught the resulting double-free and aborted the process.

**Fix:** Removed all five erroneous `SDL_free()` calls. Landed in `main` at
`GeneralsMD/Code/Main/SDL3Main.cpp` (commit `a1e461c27`).

---

## ✅ Fixed — in-game crash after 1–5 minutes on portrait-native panels (DXVK swapchain race)

**Symptom:** `SIGSEGV` in `dxvk::DxvkResourceAllocationPool::alloc()`, usually during
the main-menu shellmap cutscene or shortly into a skirmish map load.

**Root cause:** `SDLActivity` derived its own screen orientation at runtime rather
than respecting the manifest's `landscape` setting. On a portrait-native panel (e.g.
Galaxy S24 Ultra, TCL NXTPAPER), that orientation mismatch meant the Vulkan surface's
transform never matched the panel's native rotation, so every `vkQueuePresentKHR`
returned `VK_SUBOPTIMAL_KHR`. DXVK's presenter treats that as "recreate the
swapchain" — tens of times per second. That churn reliably lost a free-list race in
the allocator and crashed.

**Fix:** `SDL_SetHint(SDL_HINT_ORIENTATIONS, "LandscapeLeft LandscapeRight")` before
SDL video init, locking the *reported* orientation to landscape and eliminating the
transform mismatch (and the recreate storm with it). Landed in `main`
(`SDL3Main.cpp`, same commit as above). A three-instruction binary patch to the
shipped `libdxvk_d3d9.so` presenter (treat `VK_SUBOPTIMAL_KHR` as success rather than
"recreate") is also in the released APK as defense in depth — see `WORKLOG.md`.

Verified: 8+ minute idle-menu soak and full skirmish/campaign play with zero
swapchain recreations, versus a prior survival time of 6–260 seconds.

---

## ✅ Fixed — Mali Vulkan 1.1 cannot run the normal DXVK 2.6 lane

**Affects:** Any device with an ARM Mali GPU (confirmed on Mali-G57 / MediaTek
MT8781, "Helio G99"-class SoCs). Does not affect Adreno (Qualcomm) devices.

**Symptom:** Engine boots fully — GameData loads, archives load, audio inits — then
exits cleanly at D3D device creation. `GetAdapterDisplayMode returned
D3DFMT_UNKNOWN`, and the engine reports its generic "Please make sure you have
DirectX 8.1 or higher installed" message.

**Root cause:** Measured directly off the device with a native probe (see
`vkprobe.c`, repo root) rather than trusting Android's `android.hardware.vulkan.*`
feature flags, which report what the *loader* advertises, not the device. The Mali
driver's actual `VkPhysicalDeviceProperties.apiVersion` is 1.1.177; the bundled DXVK
fork requires 1.3. **No driver update can fix this on Mali** — see the next bug,
which is the same root cause with no possible fix at all.

**Fix:** The Mali preview uses DXVK Native 1.9.2b and d3d8to9 on the real Mali
Vulkan driver. Unsupported optional device features are no longer requested,
and persistent `VK_SUBOPTIMAL_KHR` presentation is accepted instead of
rebuilding the swapchain every frame. Verified on a TCL NXTPAPER 9469X at
29–30 FPS in the animated main menu.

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

---

> **The three SwiftShader entries below are parked, not current.** The shipping
> Mali build uses DXVK Native 1.9.2b + d3d8to9 on the real Mali driver, which
> passed the hardware gate and plays full missions. SwiftShader was the earlier
> software-rasteriser attempt and is not in any shipped build. Kept because the
> findings are real and would matter if that path is ever revived.

## ⚠️ SwiftShader integration is a local binary patch, not a proper build integration

**Symptom:** None visible to a player — internal/process concern.

**Detail:** The current SwiftShader substitution (see PHASE07) works by patching a
fixed string offset in the shipped `libdxvk_d3d9.so` (`"libvulkan.so"` →
`"libvk_sw.so"`, same byte length) and bundling a hand-built `libvk_swiftshader.so`.
This is reproducible but fragile: it must be redone by hand against every new
`libdxvk_d3d9.so` build, it is not gated by a runtime driver check (so it would need
manual reapplication to avoid affecting Adreno devices if ever merged as-is), and the
SwiftShader source patches (see next entry) live only in a local working tree, not a
repo this project controls.

**Fix path:** See Roadmap items 1 and 3.

---

## 🔴 Several SwiftShader Vulkan feature capabilities are falsely advertised

**Affects:** The TCL/SwiftShader proof-of-concept build only.

**Symptom:** Device creation succeeds, but downstream behavior for any code path that
actually exercises the falsely-advertised feature is unverified and has already
caused at least one confirmed crash (below). "No crash" does not mean "correct" on
this build.

**Root cause:** To get DXVK's device creation past `VK_ERROR_FEATURE_NOT_PRESENT`,
several `VkPhysicalDeviceVulkan11/12/13Features` and extension-feature fields were
mocked to report `VK_TRUE` in SwiftShader's own source, without SwiftShader actually
implementing the underlying functionality. One of these (`nullDescriptor` from
`VK_EXT_robustness2`) was **confirmed** to cause a real crash: DXVK, correctly
trusting the advertised capability, wrote a descriptor with a null buffer handle,
and SwiftShader — which has no null-descriptor handling at all — dereferenced it
(`vk::Buffer::getOffsetPointer` on a null `this`). Fixed by withdrawing the false
claim and letting DXVK fall back to its own dummy-resource path (which is what the
feature being *correctly reported unsupported* is for).

**Still falsely advertised, not yet exercised or fixed:**
- `transformFeedback` / `geometryStreams` (`VK_EXT_transform_feedback`) — SwiftShader
  has no transform-feedback implementation at all, and `geometryStreams`
  additionally requires geometry shaders, which SwiftShader also lacks
  (`geometryShader` reports unsupported in the base feature set).
- `VK_EXT_extended_dynamic_state3` fields — not implemented; wrong pipeline state
  could mean garbled or missing geometry if DXVK relies on any of them.
- `memoryPriority` (`VK_EXT_memory_priority`) — lowest risk, this is hint-only.

**Fix:** Audit the whole mock block in SwiftShader's `libVulkan.cpp` (search for
"Fake DXVK required features"). For each claimed feature, verify SwiftShader
actually implements it; if not, report it unsupported and confirm DXVK's fallback
path works correctly rather than crashing or rendering incorrectly.

---

## 🔴 SwiftShader fallback performance is below playable

**Affects:** The TCL/SwiftShader proof-of-concept build only.

**Symptom:** Roughly 5–8 FPS against a 30 FPS target at the main menu on a
MediaTek Helio G99. Skirmish/campaign performance is untested and expected to
be worse.

**Root cause:** This is CPU software rasterization, not a bug — SwiftShader trades
correctness/portability for raw throughput, and this SoC's CPU is not designed
for that workload. The native DXVK 1.9.2b Mali preview is now the recommended
path for the tested TCL; SwiftShader remains a compatibility and diagnostic
fallback.

---

## ⚠️ Mali extended soak and lifecycle validation

**Affects:** The `v0.4-mali` lane.

**Status:** Main menu rendering, colors, text, textures, touch navigation, D3D8,
and D3D9 device gates are verified on physical TCL hardware. The device owner
also completed a full mission successfully without a reported crash or rendering
failure. Extended replay soak, suspend/resume, thermal behavior, and memory growth
from DXT-to-RGBA expansion remain to be measured.

---

## ✅ Fixed — Audio: OpenAL initialized but produced no sound

**Affects:** Android builds before the audio/video work landed.

**Symptom:** `TheAudio done (musicLoaded=1)` logged successfully during engine
init; no sound during play.

**Status:** Fixed — audio is recorded as verified in `docs/STATE.md`, alongside
touch, mouse and video. See `HANDOVER_AUDIO_VIDEO_STREAMING.md` at the repo root
for the streaming/codec work.

---

## ✅ Fixed — placeholder launcher icon

**Symptom:** App icon was a generic gold-star placeholder explicitly marked "replace
before any public build" in the source.

**Fix:** Replaced with the game's own eagle/shield/sword emblem (sourced from the
original `GeneralsZH.ico`), adaptive-icon foreground + legacy fallback mipmaps, white
background. Commit `3e783ca3a` and follow-up `3e783ca3a`/icon-color-correction
commits on `main`.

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
