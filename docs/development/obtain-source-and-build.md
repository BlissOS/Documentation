# Obtain the source code and build

Familiarize yourself with [AOSP source control tools](https://source.android.com/docs/setup/download/source-control-tools) first.

## Current line (Android 17 / xylobium-x86)

Use the public Bliss OS manifest:

- [BlissOS/platform_manifest `xylobium-x86`](https://github.com/BlissOS/platform_manifest/tree/xylobium-x86)

That branch's README covers host dependencies, `repo init` / `repo sync`, and build commands. Important public remotes for this line include:

- BlissOS forks such as `android_frameworks_base`, `android_packages_apps_Settings`, device/overlays, gapps
- [Ananda-Aropa/bootable_aaropa](https://github.com/Ananda-Aropa/bootable_aaropa) (`xylobium-x86`)
- [android-generic/device_generic_firmware](https://github.com/android-generic/device_generic_firmware) (`xylobium-x86`)
- [Bliss-Bass/dual-shade](https://github.com/Bliss-Bass/dual-shade) and [Bliss-Bass/retro-style](https://github.com/Bliss-Bass/retro-style)

This Documentation tree is intended to live at `Documentation/` in the synced workspace so feature docs sit next to the code.

Much of the x86 core for this generation comes from open-source **Bass-Core**. Commercial Bass addons and contract images are separate; see [Bass OS](https://bassos.navotpala.tech/).

## Older Bliss OS lines

- Bliss OS 14.x: [BlissRoms-x86/manifest `r11-x86`](https://github.com/BlissRoms-x86/manifest/tree/r11-x86)
- Bliss OS 15.x: [BlissRoms-x86/manifest `arcadia-x86`](https://github.com/BlissRoms-x86/manifest/tree/arcadia-x86)
- Bliss OS 16.x: [BlissOS/platform_manifest `typhoon-x86`](https://github.com/BlissOS/platform_manifest/tree/typhoon-x86)

Follow each manifest README for that generation's sync and build steps.
