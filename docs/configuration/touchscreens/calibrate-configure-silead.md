# Calibrate and configure Silead touchscreens

Some low-cost Windows tablets use **Silead** touch controllers. Bliss OS can include Silead firmware under `vendor/silead` style paths when the device tree ships it.

## Symptoms

- Touch completely missing
- Axes swapped or inverted
- Touch works on Windows but not in Bliss OS (missing firmware or wrong fw name)

## What to try

1. Confirm the device really is Silead (`dmesg` / `lspci` / Android `getevent` while touching).
2. Ensure the matching firmware blob is present for your digitizer variant. Wrong firmware often yields no touches rather than a clear error.
3. Calibration: if an in-tree or Settings calibration tool exists on your build, run it; otherwise use a third-party Android calibration app only as a last resort.
4. Compare with [iptsd calibration](calibrate-configure-iptsd.md) only if you are on a Surface-class device (different stack).

## Reporting bugs

Include: device model, `dmesg` lines mentioning silead/gsl, whether Windows touch works, and Bliss OS build ID. See [Feedback](../../feedback/README.md).
