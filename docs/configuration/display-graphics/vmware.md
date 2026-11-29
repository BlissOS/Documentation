# VMware SVGA

Running Bliss OS under **VMware** Workstation/Player uses the VMware virtual GPU (vmwgfx) when the guest drivers bind correctly.

## Expectations

- UI can work for testing; it is not as polished as bare metal Intel/AMD.
- 3D / Vulkan support depends on Mesa vmwgfx support in your Bliss OS Mesa revision.
- Prefer allocating 4 GB+ RAM and multiple vCPUs.

## Tips

- Install VMware tools only if you know they help your guest; Android guests do not use the same tools as Linux VMs.
- If the screen stays black, try boot options from [Graphics options](../../knowledgebase/graphics-explain.md) with `GRALLOC=minigbm` first (minigbm lists `vmwgfx` among backends on many trees).
- For day-to-day graphics debugging, QEMU/KVM + virtio-gpu is often easier; see [VirGL / virtio](virtio.md).

Also see [Preparing a Virtual Machine](../vm-setup.md).
