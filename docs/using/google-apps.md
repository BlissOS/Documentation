---
icon: material/google
---
# Google apps

Bliss OS **release ISOs are vanilla**: they do not include Google Play services. To use the Play Store and Google apps, flash a Bliss OS GApps zip in Recovery after install.

Do **not** install Google apps and [MicroG](microg.md) on the same system.

## Download

Get the current **x86_64** Bliss OS GApps recovery zip from the Bliss OS download / release notes for your Android version (see [blissos.org](https://blissos.org) and the [BlissOS/vendor_gapps](https://github.com/BlissOS/vendor_gapps) releases when those are published).

Use the zip meant for your Bliss OS major version. Wrong-generation packages often fail in Recovery.

## Install

1. Copy the zip to the device **Download** folder or a USB stick.
2. Follow [Install a zip in Recovery](install-zip-in-recovery.md).
3. Reboot to Android.

## After flashing

1. Open the Play Store and sign in.
2. Update Play services if Play Store asks.
3. If Play Store is missing, confirm you flashed the x86_64 package for this OS version and that Recovery reported success.

## Tips

- Prefer flashing GApps on a fresh install when possible. Adding them later usually works, but a clean flash avoids odd Play setup states.
- Keep the zip file until you know Play Store works.
