# Sensors

PC hardware rarely matches a phone’s sensor pack. Bliss OS exposes what the kernel and HALs can see: often accelerometer-less desktops, sometimes lid switches, ambient light, or tablet IMUs on 2-in-1s.

## What to expect

- Many desktop apps never need sensors.
- Auto-rotate needs a working accelerometer (common on convertibles, rare on towers).
- Magnets / hall sensors may appear as lid or tablet-mode keys depending on the DSDT and drivers.

## If an app asks for sensors you do not have

- Deny the permission, or use an app that does not require that sensor.
- Advanced users sometimes use sensor simulation modules; those are unofficial and outside this guide.

## Surface and tablets

Microsoft Surface-class devices may need the Surface Bliss OS variant and `iptsd` touch tuning. See [Surface builds](../knowledgebase/other-bliss-variant/surface-builds.md) and [Calibrate iptsd](touchscreens/calibrate-configure-iptsd.md).
