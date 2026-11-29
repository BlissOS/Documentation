---
icon: octicons/question-16
---

# FAQs

Answers below mix current Bliss OS guidance with material long published on [docs.blissos.org](https://docs.blissos.org/) and [blissos.org](https://blissos.org/). Where the old docs site describes a previous generation, this page prefers the xylobium / Aaropa-era behavior.

## Does Bliss OS include a keymapper?

Yes. Current builds can ship [XtMapper](https://github.com/Xtr126/XtMapper), an open-source keyboard and mouse mapper. It is still early: mouse and keyboard first, gamepad work is ongoing. Prefer it over closed-source mappers that can see all input even outside games.

Older FAQ text on docs.blissos.org said no keymapper was included for security reasons. That was true before an open-source option existed.

## Why is my Wi‑Fi or Bluetooth not working?

Common causes:

1. **Driver not in the kernel / modules** for that card. Newer kernels help; some USB or rare PCIe devices still need out-of-tree modules.
2. **Firmware missing** for the NIC (especially Realtek and some Intel Wi‑Fi). Recovery and early boot networking need firmware available before `/android` is unmounted; on a normal boot, firmware usually comes from the system image.
3. **Airplane mode / SoftAP toggles** left on from a previous session.

What to try:

- Reboot once with a wired Ethernet dongle if you have one, then check Settings → Network.
- From a root shell, capture hardware IDs for bug reports: `lspci` and `lsusb` (see [Feedback](feedback/README.md)).
- Older docs mentioned `AUTO_LOAD=old` for pre-5.x kernels. On current Bliss OS kernels that flag is rarely useful; prefer filing the card IDs if the interface never appears.

Bluetooth often follows the same driver/firmware story as Wi‑Fi on the same chip.

## What GRALLOC and HWC should I choose?

For most PCs, leave the defaults. Bliss OS picks gralloc and hardware composer from your GPU at boot.

Only override when graphics are broken (black screen, flicker, scrambled UI). Then edit the boot command line (see [kernel parameters](configuration/kernel-parameters.md)) and try pairs that match your GPU class. Full option lists live in [Graphics options explanation](knowledgebase/graphics-explain.md).

Rough starting points (debug only):

- **Intel / AMD on Mesa:** try `GRALLOC=minigbm` with a matching `HWC=drm_minigbm` (or celadon variants), or `GRALLOC=gbm` with `HWC=drm`.
- **VMs with virtio-gpu:** defaults often already use minigbm / arcvm-oriented paths.

Change one thing at a time, test, then make the working line permanent in GRUB or rEFInd config.

## Can I use a custom resolution?

Yes, within what the kernel DRM driver and display allow.

- Prefer the resolution list in **Settings → Display** when Android shows the panel correctly.
- For forced modes, people use kernel / DRM-related command-line options or external tools; wrong modes can leave you with a black screen, so keep a known-good boot entry.
- In a VM, set the guest display size in the hypervisor first, then boot Bliss OS.

## Do I need `VULKAN=1` anymore?

Not in the old sense. On older Android-x86 trees, `VULKAN=1` forced a gralloc path that could use Vulkan. From Bliss OS 14.10 onward that flag was dropped as a required “Vulkan mode” switch.

On current trees, `VULKAN=` (when present) selects a **Vulkan HAL** (`intel`, `radeon`, `nouveau`, `virtio`, software fallbacks, and so on). Auto-detection is usually correct. Only set `VULKAN=` to debug or force a fallback. Details: [Graphics options explanation](knowledgebase/graphics-explain.md#vulkan).

## Why do some apps or games not work?

Typical reasons:

- **CPU / ABI:** builds target **x86_64-v2**. Older CPUs without that level will not run the OS at all.
- **ARM-only apps:** Bliss OS uses a native bridge (on recent lines, Google’s libndk_translation) to run many ARM APKs. Not every ARM app translates cleanly.
- **Graphics / DRM assumptions:** some games expect phone GPUs or Google Play services.
- **Missing Play services:** release images for this tree are **vanilla**. Install [Google apps](using/google-apps.md) or [MicroG](using/microg.md) if the app needs them (pick one).

For PC-oriented games, [GameNative-x64](using/gamenative.md) is a user-installable option.

## Is everything on Bliss OS open source?

Most of the OS is open source (AOSP, Mesa, kernels, installer, BlissLabs apps, Bass-Core pieces released to the commons). Some components are not, for example proprietary native-bridge blobs and optional Google apps you flash yourself. MicroG is a free alternative path for many Play APIs.

Bliss OS is the public community project. **Bass** is the commercial line for branded images and contract work; see [blissos.org/about](https://blissos.org/about).

## Can my PC or laptop run Bliss OS?

Check:

1. [Hardware requirements](knowledgebase/hardware-requirement.md) (x86_64-v2 and RAM/storage).
2. [Compatibility list](knowledgebase/compatibility-list.md) / [tested.blissos.org](https://tested.blissos.org/).
3. GPU class: Intel and AMD are the usual success stories; NVIDIA support is more limited.

[blissos.org](https://blissos.org/) may show public images as paused while the new tree lands. Archived SourceForge ISOs are a frozen previous generation: no OTA to the new tree. Prefer building or testing from current source when that matches your goal; see [Obtain the source](development/obtain-source-and-build.md).

## Why can’t I boot Windows (or another OS) after installing Bliss OS?

Usually the Bliss OS installer wrote a bootloader entry or altered the EFI boot order.

- Enter firmware boot menu (often F12 / Esc / F10) and pick Windows Boot Manager or your other OS once.
- In firmware setup, put the preferred OS first, or use the Bliss OS GRUB/rEFInd menu entry that chainloads Windows if one was added.
- If you told the installer to format the EFI system partition, other bootloaders can be wiped. Avoid formatting ESP; only mount it. Repair Windows boot with Windows recovery media if needed.

## I found a bug that is not in the documentation

That is expected. File it with logs and hardware IDs:

- [Feedback](feedback/README.md)
- [GitHub issues](feedback/github-issue.md)
- Collecting useful reports: start from Settings / developer options where available, and include `lspci` / `lsusb` / last_kmsg style outputs when asked

Older troubleshooting articles on docs.blissos.org (Wi‑Fi, sound, graphics) still have useful command ideas even when paths differ slightly on the new tree.
