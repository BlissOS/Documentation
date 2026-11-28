---
icon: material/update
---
# Updates

How you update depends on how you installed and what Bliss OS published for your channel.

## USB installer (keep data)

1. Download the newer Bliss OS ISO.
2. Flash it to USB the same way as [Getting Started](../getting-started/README.md).
3. Boot the USB installer.
4. Choose the existing Bliss OS partition and **do not format** userdata when the installer offers to keep data (wording varies; read each Calamares step).
5. Finish, remove USB, reboot.

Always back up important files before an OS upgrade.

## OTA (when enabled)

Some builds ship an updater that checks a Bliss update URL. If **Settings** shows a system update entry:

1. Connect to the network.
2. Check for updates and follow on-screen steps.
3. Keep power connected on devices with a battery.

If no updater appears, use the USB method above.

## After updating

- Flash [Google apps](google-apps.md) or [MicroG](microg.md) again only if the upgrade removed them or release notes say to.
- Re-check [UI Style](ui-style.md) / [Blissify](blissify.md) if theme or shade options reset.
