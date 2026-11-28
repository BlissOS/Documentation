---
icon: material/puzzle
---
# MicroG

MicroG is a free reimplementation of popular Google service APIs. On Bliss OS you install it with a recovery zip from the Bliss-Bass MicroG installer fork.

Do **not** install MicroG and [Google apps](google-apps.md) on the same system.

This installer is maintained for Bass and Bliss-family x86 builds and released open source.

## Download

1. Open [Bliss-Bass/microg-unofficial-installer Releases](https://github.com/Bliss-Bass/microg-unofficial-installer/releases).
2. Download the asset whose name contains **`x86_64`** and ends with **`signed.zip`**.
3. Do **not** use `arm64`, `armeabi`, or `universal` zips on Bliss OS x86_64 PCs.

Example pattern:

`microg-unofficial-installer-*-x86_64-*-signed.zip`

## Install

1. Copy that zip to **Download** or a USB stick.
2. Follow [Install a zip in Recovery](install-zip-in-recovery.md).
3. Reboot to Android.

## After flashing

1. Open the **microG Settings** app (name may vary slightly).
2. Run self-check / enable the components you need (device registration, Cloud Messaging, and so on) as the app recommends.
3. Install an app store that works with MicroG if you want one (for example a store listed in microG docs). This guide does not pick a store for you.

## Tips

- If self-check fails, confirm you flashed the **x86_64** signed build, not universal.
- After major Bliss OS upgrades, you may need to flash a newer MicroG zip again. Read the release notes for that installer version.
