# Roadmap

Prioritized, in rough execution order.

**Where things stand (v0.10, 08/08/2026):** the Mali lane is the good one — DXVK
Native 1.9.2b on the real Mali driver plays full missions and skirmishes, runs
mods, and holds 29–30 FPS in menus. The Adreno lane has regressed in usefulness:
it boots and renders menus but reaches no gameplay on DXVK 2.6.

That inverts the old priority order: the open work is now Adreno plus
productization, not Mali feasibility.

**Success criterion for every item:** the Mali build must never regress — it is
the only fully playable configuration today.

---

## 1. Root-cause the DXVK 2.6 allocator crash (optional — issue closed)

**Why:** Worked around rather than fixed — v0.11 sidesteps it by shipping 1.9.2b
everywhere. Both engines die in
`dxvk::DxvkResourceAllocationPool::alloc()` at fault address `0x2000000001`,
Zero Hour entering skirmish setup and Generals on swapchain creation. Adreno is
the mainstream Android GPU, so this is the single biggest limit on who can
actually play.

**Known:** not a v0.10 regression — v0.9's engine crashes identically in an A/B
on the same device. `0x2000000001` is not a plausible heap pointer, so the pool
is receiving a corrupt or uninitialised value rather than exhausting memory.

**First experiment done — 1.9.2b plays on Adreno.** The Mali APK re-signed for
the S24 (a single-variable test: the two APKs differ only in their DXVK
libraries) reaches skirmish setup, starts a match, and held 30 FPS through a
4:42 soak with no fatal signals. So the fault is specific to DXVK 2.6's
allocator, not the engine, the GPU or the driver.

**Build split: decided and shipped.** v0.11 moves every device to DXVK Native
1.9.2b and drops the Mali/Vulkan split entirely — one APK, one DXVK. Adreno is
playable as a result.

**Remaining (issue #4 is closed as avoided, not fixed):** root-cause DXVK 2.6
separately, at whatever priority it deserves now that nothing depends on it. One
loose end worth picking up cheaply: **Generals on Adreno was never re-tested
under 1.9.2b** — it crashed there under 2.6 via the swapchain path, and only
Zero Hour was exercised afterwards. Diff `DxvkResourceAllocationPool` between 2.6
and 1.9.2b; `0x2000000001` is a corrupt or uninitialised value, not exhaustion.
Check upstream DXVK for a known fix first. Worth revisiting only if 2.6 offers
something 1.9.2b does not — which has never been measured.

**Tracked as** [issue #4](https://github.com/l3ad3r1/GeneralsZH-Android/issues/4).

## 2. Extended soak, lifecycle and thermal validation on Mali

**Why:** Full missions and skirmishes are verified, but only in short sessions.
The failure modes that matter for a shipped build — memory growth from
DXT-to-RGBA expansion, suspend/resume, thermal throttling, repeated restarts —
are still unmeasured.

**Plan:** replay soak with memory sampling, background/foreground cycling, and
long sessions under thermal load. This is the gate on calling the Mali build
"stable" rather than "playable".

**Tracked as** [issue #1](https://github.com/l3ad3r1/GeneralsZH-Android/issues/1)
and [issue #2](https://github.com/l3ad3r1/GeneralsZH-Android/issues/2).

## 3. Productize the build flavor

**Why:** The APK is still assembled by a packaging script that grafts DXVK
Native 1.9.2b onto a fresh Gradle build. It works and it is guarded
(`--require-dex-string`), but it is a manual step outside the normal build.

**Now simpler:** with the Mali/Vulkan split gone there is only one output to
produce, so this is a matter of making `assembleRelease` emit the shipping APK
directly rather than reconciling two flavors.

**Tracked as** [issue #3](https://github.com/l3ad3r1/GeneralsZH-Android/issues/3).

## 4. Loose mod files are not read

**Why:** The engine reads only archives and videos from a `-mod` directory, so
`Data/Scripts/SkirmishScripts.scb` never loads. Affects Generals Continue and
Project Raptor — their AI may not work. Mods that pack everything into `.gib`
(Rise of the Reds, ShockWave) are unaffected, which is why this went unnoticed.

## 5. Audit the release path for silently-inert switches

**Why:** `-noshadowvolumes` shipped for several releases doing nothing — its
command-line entry was inside `#if defined(RTS_DEBUG)`, and two later
assignments would have overwritten it anyway. It is unlikely to be the only
launcher option with that shape.

**Plan:** for each launcher switch, confirm on device that the flag reaches the
engine *and* survives to the point of use. A flag that parses is not a flag that
takes effect.

## 6. Upstream the genuine engine fixes

**Why:** The DXT2/DXT3/DXT4 decode gap in `DDSFileClass::Get_4x4_Block()` is not
Android-specific — it is a real hole in the shared W3D code that any platform
falling back to software DDS expansion would hit. Same for the
`-noshadowvolumes` release-build gap.

**Plan:** offer both back to `fbraz3/GeneralsX`, separated from the
Android-specific packaging work.
