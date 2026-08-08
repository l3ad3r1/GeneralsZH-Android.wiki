# GeneralsZH-Android

C&C Generals Zero Hour running natively on Android tablets (arm64-v8a) via DXVK→Vulkan.
Both engines — Zero Hour and the original Generals — ship in one APK.

## Wiki contents

- **[Bugs](Bugs)** — known issues, root causes, and fix status across supported devices
- **[Roadmap](Roadmap)** — prioritized plan for what's next

## Current release

**v0.11** (08/08/2026) — **one APK for every device**, on DXVK Native 1.9.2b:
[download](https://github.com/l3ad3r1/GeneralsZH-Android/releases/tag/v0.11)

The old Mali/Vulkan split is gone. It existed only to give Vulkan 1.3 devices
DXVK 2.6, and that turned out to be the wrong dividing line — 2.6 crashes before
gameplay on Adreno while 1.9.2b plays on both GPUs tested.

> **Never uninstall to upgrade** — that deletes `Android/data/me.generalsx.zh/`
> including your GameData. Install over the top with `adb install -r`.
>
> **Signature note:** v0.11 is signed with the project release key. If your
> install came from a **Vulkan** build (v0.10-vulkan or earlier) it was signed
> with a different key, so `install -r` will fail and the only way past is an
> uninstall — which costs GameData. Back up first. Upgrading from a Mali build,
> or installing fresh, is unaffected.

## Verified device status

| Device | GPU / stack | Status |
|---|---|---|
| TCL NXTPAPER (9469X) | Mali-G57 MC2, Vulkan 1.1.177, DXVK Native 1.9.2b | ✅ **Playable** — full missions and skirmish, mods, menu 29–30 FPS at 2200×1440 |
| Samsung Galaxy S24 Ultra | Adreno 750, Vulkan 1.3 | ✅ **Playable** on v0.11 — Zero Hour skirmish at 30 FPS, Generals reaches the mission intro. Was menu-only while the Vulkan build shipped DXVK 2.6 ([#4](https://github.com/l3ad3r1/GeneralsZH-Android/issues/4)) |

Both devices play on v0.11. The S24's earlier "menu only" status was never a
hardware limit — it was the DXVK version the Vulkan build shipped, and moving
everything to 1.9.2b resolved it ([#4](https://github.com/l3ad3r1/GeneralsZH-Android/issues/4),
closed).

## Mods

`.gib` archives load. **Rise of the Reds** and **ShockWave** are both playable
with their own menus, factions, UI and skirmishes, and there is an in-app mod
downloader. RotR's black-building bug is fixed as of v0.10.

**Generals Continue** carries both the original Generals and the Zero Hour
campaigns, running on the Zero Hour engine — 28 USA, 23 GLA and 20 China
missions plus the 12 Generals Challenge maps, all inside `.gib`. Missions are
tested working. It supersedes installing the original Generals game data
separately.

One caveat: the engine reads only archives and videos from a `-mod` directory,
so a mod's loose files are ignored. For Generals Continue that means the
campaign `.bik` cinematics under `Data/Movies/` do not play — the missions
themselves are unaffected. Project Raptor is hit harder, since its skirmish AI
script ships loose.

## Deeper technical writeups

`docs/STATE.md` in the repo is the working-state summary — read it before picking
the work back up. Per-issue investigations live under `docs/port/`, notably
`KNOWN_ISSUE_BLACK_MODELS.md`.
