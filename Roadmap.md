# Roadmap

Prioritized, in rough execution order. Items 1–7 all concern the TCL/Mali/SwiftShader
proof of concept (see [Bugs](Bugs) and `docs/WORKDIR/phases/PHASE07_TCL_SWIFTSHADER_PORT.md`);
item 8 is a pre-existing, unrelated gap. **Success Criterion for every item below:
the Samsung S24 Ultra build must never regress** — it is the one verified-stable
target today (`v0.3-android` release).

---

## 1. Vendor the patched SwiftShader source into a repo this project controls

**Why:** The swapchain-advertisement fix (un-guarding two `#ifndef __ANDROID__`
blocks in SwiftShader's `libVulkan.cpp` / `VkGetProcAddress.cpp`) currently lives
only in a local working tree on one development machine. It is not reproducible by
anyone else, not backed up, and not diffable against upstream SwiftShader.

**Plan:** Fork `google/swiftshader` (or vendor the specific commit as a submodule,
matching this project's existing pattern for `references/fbraz3-dxvk`), commit the
Android swapchain-advertisement patch as a tracked diff, and document the exact
upstream commit it's based on.

## 2. Audit every SwiftShader feature-capability mock — replace false claims with real fallback

**Why:** The `nullDescriptor` incident (see Bugs) proved that a mocked "supported"
capability SwiftShader doesn't implement is a live crash risk, not a shortcut — DXVK
trusts what it's told and has legitimate fallback paths for most of what it might
need to be told "no" about.

**Plan:** Go through every field set in SwiftShader's "Fake DXVK required features"
block (`libVulkan.cpp`, search for that comment) one at a time:
- Confirm whether SwiftShader's engine actually implements the feature.
- If yes, leave it `VK_TRUE` — it's a real capability, not a mock.
- If no, set it `VK_FALSE` and verify DXVK's fallback path actually produces correct
  output for that code path (not just "doesn't crash" — see item in Bugs about
  transform feedback and geometry-shader-dependent paths in particular).
- Do this before any further work depends on the current state being reliable.

## 3. Integrate SwiftShader into the CMake/Gradle Android build pipeline

**Why:** The current pipeline (binary-patch an already-built `libdxvk_d3d9.so`,
bundle a hand-built `libvk_sw.so`) is proof-of-concept-grade: manual, easy to
corrupt (see Bugs — the one-byte ELF insertion incident), and has to be redone by
hand against every new DXVK build.

**Plan:** Once item 1 lands, wire SwiftShader as a normal `externalNativeBuild` /
CMake dependency alongside the existing DXVK build, producing `libvk_sw.so` as a
first-class build artifact rather than a manually-patched string swap.

## 4. Decide the production Vulkan-loading strategy for Mali devices

**Why:** There are two structurally different ways to get SwiftShader in front of
DXVK, and the current approach (direct `dlopen`, requiring the swapchain-
advertisement patch from item 1) is one specific choice, not the only option.

**Options:**
- **Direct `dlopen` (current approach).** Requires the SwiftShader source patch from
  item 1. Simpler to reason about; no device-level configuration needed.
- **Android updatable-GPU-driver package.** Register SwiftShader as an updatable
  driver and let the Android Vulkan *loader* supply swapchain natively over
  `VK_ANDROID_native_buffer` — no SwiftShader source patch needed at all. Requires a
  **global device setting change** (`updatable_driver_production_opt_in_apps`),
  which needs explicit user consent and is harder to package/distribute cleanly.

**Plan:** Pick one before shipping a Mali build; don't ship both half-implemented.

## 5. Performance pass

**Why:** ~1 FPS at the main menu (measured) is not playable. Skirmish/campaign frame
rate — a much heavier draw load — is completely untested.

**Plan:**
- Establish sane defaults for software-rendered devices: lower default `Resolution`
  in `Options.ini`, more aggressive `TextureReduction`, consider `ShellMapOn = No`
  by default on this path to reduce menu-scene load.
- Run an actual skirmish-map soak test — menu-only FPS is not representative of real
  gameplay load, and is not a valid basis for a go/no-go call on this whole approach.
- If frame rate remains far below playable after tuning, that's the signal to
  seriously weigh item 7 (the DXVK 1.10.3 path) rather than continuing to invest in
  the SwiftShader path's performance.

## 6. Runtime device/driver gating

**Why:** Whatever ships must never touch the S24 Ultra's (or any Adreno device's)
native-driver path — that is the one thing in this whole project that is fully
verified working today.

**Plan:** Gate the SwiftShader substitution behind a runtime Vulkan-version probe
(query the real device driver, as `vkprobe.c` does, not the Android feature flags —
see Bugs for why that distinction matters) so it only activates on devices that
actually need it. Add this as an explicit release-gate check: confirm the S24 build
path is provably unaffected before every release that touches this code.

## 7. Re-evaluate native DXVK 1.10.3 + d3d8to9 — not recommended as a default path

**Why include it at all:** If item 5's performance pass shows SwiftShader can never
be made playable on typical Mali-class hardware, this is the alternative that keeps
hardware-accelerated rendering. It is **not** the current recommendation — it is a
larger, riskier undertaking on genuinely unexplored ground (DXVK has essentially no
prior art running on Mali, unlike the well-trodden Adreno path).

**What it would require, if pursued:**
- Backporting the DXVK Android build machinery (currently built against DXVK 2.6)
  onto DXVK 1.10.3, the last version that targets Vulkan 1.1-class devices — a
  substantial porting effort in its own right, since the WSI layer changed
  significantly between 1.x and 2.x.
- Integrating **d3d8to9** (a separate translation layer) since DXVK 1.10.3 has no
  native d3d8 frontend (that only exists in DXVK 2.x).
- A from-scratch BC texture handling layer, since Mali has zero hardware BC support
  at any driver version (see Bugs) — either decode BC→RGBA8 on upload (favorable
  given the device's typically large unified memory), or transcode BC→ASTC (Mali's
  native compressed format, lower memory but more transcode work).
- Workarounds for several Vulkan extensions DXVK 1.10.3 assumes that Mali drivers
  lack (`VK_EXT_vertex_attribute_divisor`, `VK_EXT_depth_clip_enable`,
  `VK_EXT_robustness2`, `VK_EXT_shader_demote_to_helper_invocation`).
- Re-applying the swapchain-recreate-on-`VK_SUBOPTIMAL_KHR` lesson from the S24 work
  — Mali-based tablets are typically portrait-native panels too, so the same
  landscape/transform mismatch would need the same fix.

## 8. Audio: OpenAL initializes but produces no sound (all Android devices)

**Why:** Pre-existing gap, unrelated to the TCL/SwiftShader work, present since the
first working Android build. Not investigated this session.

**Plan:** Needs its own investigation into the Oboe backend / OpenAL routing on
Android — out of scope for the current TCL effort but tracked here so it isn't lost.
