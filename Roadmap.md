# Roadmap

Prioritized, in rough execution order.

**Where things stand (v0.10, 08/08/2026):** the Mali lane is the good one — DXVK
Native 1.9.2b on the real Mali driver plays full missions and skirmishes, runs
mods, and holds 29–30 FPS in menus. The Adreno lane has regressed in usefulness:
it boots and renders menus but reaches no gameplay on DXVK 2.6.

That inverts the old priority order. This roadmap used to be organised around
getting *any* Mali device working via SwiftShader; that problem was solved a
different way, and the open work is now Adreno plus productization.

**Success criterion for every item:** the Mali build must never regress — it is
the only fully playable configuration today.

---

## 1. Fix the Adreno / DXVK 2.6 crash — biggest loss of device coverage

**Why:** The S24 Ultra is a menu-only device. Both engines die in
`dxvk::DxvkResourceAllocationPool::alloc()` at fault address `0x2000000001`,
Zero Hour entering skirmish setup and Generals on swapchain creation. Adreno is
the mainstream Android GPU, so this is the single biggest limit on who can
actually play.

**Known:** not a v0.10 regression — v0.9's engine crashes identically in an A/B
on the same device. `0x2000000001` is not a plausible heap pointer, so the pool
is receiving a corrupt or uninitialised value rather than exhausting memory.

**Plan:** determine what differs between DXVK 2.6's allocator and the 1.9.2b
path that Mali uses successfully. Either an allocator change 2.6 introduced, or
an engine call pattern 2.6 rejects and 1.9.2b tolerated. Cheapest early
experiment: try the Mali lane's DXVK Native 1.9.2b on the Adreno device — if it
plays, the fault is specific to 2.6 rather than to the engine, which decides the
whole approach.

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

## 3. Productize the Mali build flavor

**Why:** The Mali APK is still assembled by a packaging script that grafts DXVK
Native 1.9.2b onto a fresh Gradle build. It works and it is guarded
(`--require-dex-string`), but it is a manual step outside the normal build.

**Plan:** turn the pinned patch sets into a real Android product flavor so both
variants come out of one `assembleRelease`.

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

---

## Parked — SwiftShader software rasteriser

The original plan for Mali devices was to put SwiftShader in front of DXVK. That
was superseded: DXVK Native 1.9.2b runs on the real Mali driver and plays the
game, which is strictly better than a software rasteriser measured at ~1 FPS in
menus.

The SwiftShader work is not in any shipped build. The findings are kept in
[Bugs](Bugs) — falsely-advertised Vulkan capabilities, the binary-patch
integration, the performance measurements — because they are real and would
matter if the path is ever revived for a device DXVK Native cannot reach. Do not
treat those entries as current work.
