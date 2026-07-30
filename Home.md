# GeneralsZH-Android

C&C Generals Zero Hour running natively on Android tablets (arm64-v8a) via DXVK→Vulkan.

## Wiki contents

- **[Bugs](Bugs)** — known issues, root causes, and fix status across supported devices
- **[Roadmap](Roadmap)** — prioritized plan for what's next

## Verified device status

| Device | GPU | Status |
|---|---|---|
| Samsung Galaxy S24 Ultra | Adreno (Vulkan 1.3, native) | ✅ Stable — `v0.3-android` release |
| TCL NXTPAPER tab (9469X) | ARM Mali-G57 MC2 (Vulkan 1.1.177, no BC textures) | ✅ Native Mali hardware preview — correct menu at 29–30 FPS, 2200×1440 |

The TCL build uses DXVK Native 1.9.2b plus d3d8to9. The engine's existing
software DDS path expands unsupported DXT1/3/5 textures before upload. Full
skirmish/replay soak and Android lifecycle validation remain open, so the Mali
APK is published as a prerelease.

See `docs/WORKDIR/phases/PHASE06_ANDROID_PORT.md` and
`PHASE07_TCL_SWIFTSHADER_PORT.md` in the repo for full technical writeups.
