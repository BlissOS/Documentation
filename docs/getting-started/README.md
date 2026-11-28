---
icon: material/rocket-launch
---
# Getting Started

This page is for first-time Bliss OS users. You do not need to know Linux or Android internals.

## What you will do

1. Check that your PC can run Bliss OS.
2. Download a Bliss OS ISO and write it to a USB drive.
3. Install Bliss OS with the on-USB installer (Aaropa / Calamares).
4. Finish first boot, then optionally add Google apps or MicroG.

## Step 1: Check your hardware

Read [Hardware requirements](../knowledgebase/hardware-requirement.md).

Most recent Intel and AMD x86_64 PCs work. You need enough free disk space for Android (see that page) and a USB stick of at least 4 GB (8 GB is safer).

## Step 2: Pick a build

On [blissos.org](https://blissos.org), download the **vanilla** ISO for your machine class (Generic is the usual choice). Vanilla means Google apps are **not** baked in. You can add Google apps or MicroG later with Recovery.

If you see Go, Surface, or Zenith variants and are unsure, see [Bliss OS variants](../knowledgebase/other-bliss-variant/README.md).

## Step 3: Write the ISO to USB

Follow [Using the Bootable Installer](../installation/auto/bootable-installer.md) from the start through flashing (balenaEtcher, Rufus, or Ventoy).

Disable **Secure Boot** in your firmware if it is on. Bliss OS does not support Secure Boot.

## Step 4: Install

Still on that installer page: boot the USB, choose **Install BlissOS**, pick a bootloader (GRUB is fine for most people), then walk through Calamares. Prefer **ext4** unless you know you need something else.

When install finishes, remove the USB and reboot into Bliss OS from the hard disk menu.

## Step 5: First boot checklist

- Complete the setup wizard.
- Connect Wi‑Fi or Ethernet.
- Open **Settings → Blissify** if you want to customize status bar, lock screen, and related options. See [Blissify](../using/blissify.md).
- Optional: install [Google apps](../using/google-apps.md) **or** [MicroG](../using/microg.md) (pick one), using [Install a zip in Recovery](../using/install-zip-in-recovery.md).
- Optional: try [Dual Shade](../using/dual-shade.md), [UI Style](../using/ui-style.md), or [GameNative-x64](../using/gamenative.md).

## Bliss OS and Bass

Bliss OS is the community Android-on-PC project. **Bass** is the commercial product line from the same broader team (enterprise and contract hardware work, plus paid addons). Much of this Bliss OS release builds on open-source **Bass-Core** work. For product or contract needs, see [Bass OS](https://bassos.navotpala.tech/). Community install help stays on this site and in our [feedback channels](../feedback/README.md).
