# Recovery Mode

Recovery is a small menu that runs **instead of** Android. Use it to flash add-on zips (Google apps, MicroG, fixes) or to wipe data when you mean to.

## Enter Recovery

1. Reboot the PC.
2. At the GRUB (or rEFInd) menu, open the Bliss OS **Recovery modes** entry.
3. Choose **Recovery Mode** (not Debug, unless you were asked to).

Step-by-step with photos: [Install a zip in Recovery](../using/install-zip-in-recovery.md).

## Common actions

| Action | Use when |
|---|---|
| Apply update | Install a `.zip` from internal storage or USB |
| Factory reset | Erase userdata (apps and settings). Does not replace the system image by itself |
| Reboot system now | Leave Recovery |

Stay away from Factory reset unless you intend to wipe the device.

## Network ADB in Recovery

On builds that include the Bass-derived recovery networking fixes, enabling ADB in Recovery can show the device’s network address so you can connect over Ethernet/Wi‑Fi when USB ADB is awkward. Use a keyboard in Recovery; Bluetooth keyboards often do not work.

## Related

- [Google apps](../using/google-apps.md)
- [MicroG](../using/microg.md)
- [Updates](../using/updates.md)
