# GeneralsZH-Android

C&C Generals Zero Hour running natively on Android tablets (arm64-v8a) via DXVK→Vulkan.

## Wiki contents

- **[Bugs](Bugs)** — known issues, root causes, and fix status across supported devices
- **[Roadmap](Roadmap)** — prioritized plan for what's next

## Verified device status

| Device | GPU | Status |
|---|---|---|
| Samsung Galaxy S24 Ultra | Adreno (Vulkan 1.3, native) | ✅ Stable — `v0.3-android` release |
| TCL NXTPAPER tab (9469X) | ARM Mali-G57 (Vulkan 1.1, no BC textures) | ⚠️ Renders via SwiftShader software Vulkan — proof of concept, not shippable yet (see Roadmap) |

See `docs/WORKDIR/phases/PHASE06_ANDROID_PORT.md` and `PHASE07_TCL_SWIFTSHADER_PORT.md` in the repo for full technical writeups, and `WORKLOG.md` / `HANDOVER_TCL_NXTPAPER.md` at the repo root for the complete raw investigation logs.
