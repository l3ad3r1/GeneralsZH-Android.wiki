# GeneralsZH-Android

C&C Generals Zero Hour running natively on Android tablets (arm64-v8a) via DXVK→Vulkan.
Both engines — Zero Hour and the original Generals — ship in one APK.

## Wiki contents

- **[Bugs](Bugs)** — known issues, root causes, and fix status across supported devices
- **[Roadmap](Roadmap)** — prioritized plan for what's next

## Current release

**v0.10** (08/08/2026) — two builds, one per GPU class:

| Build | For | Download |
|---|---|---|
| Mali | Vulkan 1.1 / Mali-G57 class, DXVK Native 1.9.2b | [v0.10-mali](https://github.com/l3ad3r1/GeneralsZH-Android/releases/tag/v0.10-mali) |
| Vulkan | Vulkan 1.3, DXVK 2.6 | [v0.10-vulkan](https://github.com/l3ad3r1/GeneralsZH-Android/releases/tag/v0.10-vulkan) |

> **Never uninstall to upgrade** — that deletes `Android/data/me.generalsx.zh/`
> including your GameData. Install over the top with `adb install -r`.
>
> v0.10 raised `versionCode` from 1 to 10, so **older builds can no longer be
> installed over it**. Going back now needs an uninstall, which costs GameData.

## Verified device status

| Device | GPU / stack | Status |
|---|---|---|
| TCL NXTPAPER (9469X) | Mali-G57 MC2, Vulkan 1.1.177, DXVK Native 1.9.2b | ✅ **Playable** — full missions and skirmish, mods, menu 29–30 FPS at 2200×1440 |
| Samsung Galaxy S24 Ultra | Adreno 750, Vulkan 1.3, DXVK 2.6 | ⚠️ **Menu only** — boots and renders menus on both engines, crashes before gameplay ([#4](https://github.com/l3ad3r1/GeneralsZH-Android/issues/4)) |

The S24 was previously listed here as stable. That is no longer accurate and was
in any case recorded against a much older build — on v0.10 it reaches the main
menu and dies entering a skirmish. The crash is **not** a v0.10 regression; it
was confirmed present in v0.9's engine by A/B on the same device.

The Mali build is the one to use if you have the choice.

## Mods

`.gib` archives load. **Rise of the Reds** and **ShockWave** are both playable
with their own menus, factions, UI and skirmishes, and there is an in-app mod
downloader. RotR's black-building bug is fixed as of v0.10.

## Deeper technical writeups

`docs/STATE.md` in the repo is the working-state summary — read it before picking
the work back up. Per-issue investigations live under `docs/port/`, notably
`KNOWN_ISSUE_BLACK_MODELS.md`.
