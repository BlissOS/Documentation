# VirGL / virtio-gpu (VMs)

When Bliss OS runs in QEMU/KVM (or similar) with **virtio-gpu**, the guest can use virtio graphics and, when the host allows it, Venus Vulkan / VirGL-style acceleration.

## Defaults

Bliss OS often auto-selects minigbm paths suited to VMs (including arcvm-oriented minigbm variants). Prefer defaults before overriding.

## Useful overrides

See [kernel parameters](../kernel-parameters.md) and [Graphics options](../../knowledgebase/graphics-explain.md):

- `GRALLOC=minigbm` (or the VM-oriented minigbm backend your build documents)
- `VULKAN=virtio` when you need to force the Venus HAL for debugging
- Host must expose virtio-gpu (and 3D if you want acceleration). A plain VGA/Cirrus device will be slow or broken for Android UI.

## Hypervisor checklist

- **QEMU/KVM:** virtio-vga / virtio-gpu with 3D as your host stack supports; enough guest RAM (4 GB+ comfortable).
- **VirtualBox:** older Bliss docs required careful display adapter choices (VMSVGA vs VBoxVGA eras). Prefer testing QEMU/KVM for graphics bring-up when you can.
- Full VM walkthrough: [Preparing a Virtual Machine](../vm-setup.md) and [Install on a VM](../../installation/vm.md).
