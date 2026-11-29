# Bliss OS Zenith

Zenith builds chase newer kernels and a newer stack for hardware that LTS kernels do not support yet, or for users who want the newest stable kernel line Bliss OS offers on that channel.

## What to expect

- Newer kernel → better chance on new Wi‑Fi / GPU / NVMe
- More frequent rebuilds when that channel is active
- Slightly higher risk of regressions than Generic LTS-oriented images

## When to pick Zenith

- CPU/GPU/Wi‑Fi that only works with a new upstream kernel
- You are comfortable filing good bug reports

## When not to

- You want the most conservative PC image: prefer Generic
- Low-RAM machines: prefer [Go](go-builds.md)

Confirm the Zenith ISO matches the Android generation you intend to run. Archived SourceForge builds will not OTA onto the new xylobium tree.
