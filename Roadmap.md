# Roadmap

Prioritized, in rough execution order.

**Where things stand (v0.11, 08/08/2026):** one build, one DXVK. DXVK Native
1.9.2b runs on both GPUs tested — the TCL's Mali-G57 and the S24's Adreno 750 —
with Zero Hour playing skirmishes and Generals reaching the mission intro on
both. Mods work. The Mali/Vulkan split is gone.

So device feasibility is no longer the open question. What remains is long-run
validation and productization.

**Success criterion for every item:** neither device regresses — both are
playable configurations now, not just the TCL.

---

## 1. Extended soak, lifecycle and thermal validation

**Why:** Full missions and skirmishes are verified on both devices, but only in
short sessions. The failure modes that matter for a shipped build — memory growth from
DXT-to-RGBA expansion, suspend/resume, thermal throttling, repeated restarts —
are still unmeasured.

**Plan:** replay soak with memory sampling, background/foreground cycling, and
long sessions under thermal load, on both devices. This is the gate on calling
the build "stable" rather than "playable".

**Tracked as** [issue #1](https://github.com/l3ad3r1/GeneralsZH-Android/issues/1)
and [issue #2](https://github.com/l3ad3r1/GeneralsZH-Android/issues/2).

## 2. Productize the build flavor

**Why:** The APK is still assembled by a packaging script that grafts DXVK
Native 1.9.2b onto a fresh Gradle build. It works and it is guarded
(`--require-dex-string`), but it is a manual step outside the normal build.

**Now simpler:** with the Mali/Vulkan split gone there is only one output to
produce, so this is a matter of making `assembleRelease` emit the shipping APK
directly rather than reconciling two flavors.

**Tracked as** [issue #3](https://github.com/l3ad3r1/GeneralsZH-Android/issues/3).

## 3. Loose mod files are not read

**Why:** The engine reads only archives and videos from a `-mod` directory, so
`Data/Scripts/SkirmishScripts.scb` never loads. Affects Generals Continue and
Project Raptor — their AI may not work. Mods that pack everything into `.gib`
(Rise of the Reds, ShockWave) are unaffected, which is why this went unnoticed.

## 4. Audit the release path for silently-inert switches

**Why:** `-noshadowvolumes` shipped for several releases doing nothing — its
command-line entry was inside `#if defined(RTS_DEBUG)`, and two later
assignments would have overwritten it anyway. It is unlikely to be the only
launcher option with that shape.

**Plan:** for each launcher switch, confirm on device that the flag reaches the
engine *and* survives to the point of use. A flag that parses is not a flag that
takes effect.

## 5. Upstream the genuine engine fixes

**Why:** The DXT2/DXT3/DXT4 decode gap in `DDSFileClass::Get_4x4_Block()` is not
Android-specific — it is a real hole in the shared W3D code that any platform
falling back to software DDS expansion would hit. Same for the
`-noshadowvolumes` release-build gap.

**Plan:** offer both back to `fbraz3/GeneralsX`, separated from the
Android-specific packaging work.

---

## Not planned — root-causing the DXVK 2.6 allocator crash

DXVK 2.6 faulted in `DxvkResourceAllocationPool::alloc()` at `0x2000000001` on
Adreno, killing Zero Hour entering skirmish setup and Generals on swapchain
creation. v0.11 sidesteps it entirely by shipping 1.9.2b everywhere, and
[issue #4](https://github.com/l3ad3r1/GeneralsZH-Android/issues/4) is closed as
avoided rather than fixed.

Nothing depends on 2.6, so this is not scheduled work. It only becomes relevant
if 2.6 offers something 1.9.2b does not — which has never been measured — or if
a future device needs it. Both backtraces and the full diagnosis are on the
issue.
