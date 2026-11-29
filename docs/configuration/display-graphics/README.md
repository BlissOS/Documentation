# Display and graphics

Bliss OS inherits a configurable PC graphics stack (Mesa, gralloc, hardware composer, Vulkan HALs). Most machines boot with automatic defaults. Use this section when you need to understand or override those defaults.

## Start here

1. Read [Graphics options explanation](../../knowledgebase/graphics-explain.md) for `EGL`, `GRALLOC`, `HWC`, and `VULKAN` values.
2. Learn how to edit the boot command line: [kernel parameters](../kernel-parameters.md).
3. Then open the page for your GPU class:

| GPU / setup | Guide |
|---|---|
| Intel | [Intel GPUs](intel.md) |
| AMD | [AMD GPUs](amd-radeon.md) |
| NVIDIA | [NVIDIA GPUs](nvidia.md) |
| QEMU/KVM virtio | [VirGL / virtio](virtio.md) |
| VMware | [VMware SVGA](vmware.md) |

## Symptoms that point at graphics

- Black screen or blinking cursor after the boot logo
- Scrambled colors or tearing that never settles
- UI starts only with a “software” / SwiftShader style boot entry
- Apps crash when opening anything 3D

Change **one** of `GRALLOC` / `HWC` / `VULKAN` at a time, test, then save the working line in GRUB or rEFInd.
