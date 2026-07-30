# Known Bugs

Status key: ✅ Fixed &nbsp; ⚠️ Workaround in place, root cause needs a proper fix &nbsp; 🔴 Open

For full raw investigation logs behind any of these, see `WORKLOG.md` and
`HANDOVER_TCL_NXTPAPER.md` at the repo root, and
`docs/WORKDIR/phases/PHASE06_ANDROID_PORT.md` / `PHASE07_TCL_SWIFTSHADER_PORT.md`.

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

## 🔴 Audio: OpenAL initializes but produces no sound

**Affects:** All Android builds (S24 Ultra included) — pre-existing, unrelated to
this session's work.

**Symptom:** `TheAudio done (musicLoaded=1)` logs successfully during engine init;
no sound is heard during play.

**Status:** Not investigated this session. Likely an Oboe backend / OpenAL routing
issue specific to the Android audio glue. See Roadmap.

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
- **Any binary patch to a shared library must be length-preserving.** Inserting even
  one byte shifts every subsequent ELF offset and breaks `dlopen` outright
  (`.dynamic section header was not found`) — and can silently un-align earlier,
  unrelated patches (this happened once: it de-aligned the double-free NOP patch,
  which would have reintroduced the very first bug in this list, invisibly). Pad
  with NUL bytes to preserve length; never grow or shrink a patched file.
