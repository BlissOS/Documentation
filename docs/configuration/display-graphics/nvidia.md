# NVIDIA GPUs

NVIDIA on Bliss OS is **supported but limited** compared with Intel and AMD. Expect more trial and error. Proprietary Android NVIDIA stacks from phones do not apply here; Bliss OS uses the open Mesa/Nouveau/NVK-oriented PC path where available.

## Expectations

- Many setups work for the desktop UI with Mesa.
- Some machines need explicit gralloc/HWC pairs.
- Vulkan (`VULKAN=nouveau` / NVK) may lag hardware support or stay incomplete on a given Mesa revision.
- Hybrid NVIDIA Optimus laptops are especially awkward; prefer the Intel/AMD iGPU output when possible.

## Things to try

Edit the boot command line ([kernel parameters](../kernel-parameters.md)):

1. Start from defaults once.
2. `GRALLOC=gbm` or `GRALLOC=minigbm` with a matching `HWC=drm` / `HWC=drm_minigbm`.
3. Older notes sometimes mentioned `GRALLOC=gbm_hack` for Nouveau-era glitches; treat it as a last resort on current trees.
4. Software fallback for “at least show UI”: see SwiftShader / Lavapipe options under [Graphics options](../../knowledgebase/graphics-explain.md) (`EGL` / `VULKAN` software values). Performance will be poor.

## Tips

- Always capture `lspci -nn | grep -i nvidia` in bug reports.
- If only a blinking cursor appears, boot a debug entry and test GRALLOC/HWC pairs from [graphics troubleshooting ideas](https://docs.blissos.org/knowledgebase/troubleshooting/graphics-troubleshooting/).
