# Intel GPUs

Intel iGPUs are among the best-supported GPUs on Bliss OS (Mesa `iris` / related paths, ANV Vulkan on supported gens).

## Defaults

Leave graphics options unset unless something is wrong. Auto-detection usually picks a working gralloc and composer pair.

## If the display is wrong

Try these on the kernel command line (see [kernel parameters](../kernel-parameters.md)), one experiment at a time:

1. `GRALLOC=minigbm` with `HWC=drm_minigbm` (or a `*_celadon` HWC variant if your build lists it)
2. `GRALLOC=gbm` with `HWC=drm`
3. Older troubleshooting sometimes used `GRALLOC=gbm_hack` for broken iris/nouveau-era paths; prefer minigbm/gbm first on current trees

Vulkan: only set `VULKAN=intel` or `VULKAN=intel_hasvk` (older Intel) when debugging. See [Graphics options](../../knowledgebase/graphics-explain.md#vulkan).

## Tips

- External monitors: test the internal panel alone first, then add HDMI/DP.
- Very new Intel dGPUs (DG1/DG2 class) may be less tested; report `lspci` GPU lines if they fail.
- More background: [docs.blissos.org graphics troubleshooting](https://docs.blissos.org/knowledgebase/troubleshooting/graphics-troubleshooting/) (older option names; map them using the current graphics-explain page).
