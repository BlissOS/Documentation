# AMD GPUs

AMD APUs and discrete Radeon GPUs generally work well with Mesa on Bliss OS (`amdgpu`, RADV Vulkan).

## Defaults

Boot without manual `GRALLOC` / `HWC` / `VULKAN` overrides first.

## If the display is wrong

Try, one change at a time ([kernel parameters](../kernel-parameters.md)):

1. `GRALLOC=minigbm` + `HWC=drm_minigbm` (or celadon-named drm_minigbm variants)
2. `GRALLOC=gbm` + `HWC=drm`
3. For Vulkan debugging only: `VULKAN=radeon` (RADV). Prefer auto-select otherwise.

## Tips

- Hybrid laptops (AMD + NVIDIA): start with the AMD output; NVIDIA passthrough on Android-x86 trees is a separate, harder problem ([NVIDIA](nvidia.md)).
- Black screen on a brand-new card: confirm the Bliss OS Mesa/kernel age supports that GPU, then file `lspci -nn` with your report.
