---
icon: material/zip-box
---
# Install a zip in Recovery

Sometimes you need a **.zip** add-on: Google apps, MicroG, a fix, or an update. You install it from **Recovery**, a small menu that starts instead of Android.

These steps do **not** erase your apps or files unless the zip's own instructions say so.

Photos below were taken on a Bliss-family recovery flow (Bass Lineout documentation). Labels on Bliss OS should match closely; if a menu name differs slightly, pick the same idea.

## Before you start

You need:

- The **.zip** file. Write the exact file name down.
- A **keyboard** (USB or built-in). Bluetooth keyboards often do not work in Recovery.
- Power connected if the device has a battery.

Put the zip in one of these places:

- **On the device** (easiest): download with the browser into **Download**.
- **On a USB stick**: copy the zip on another computer, then plug the stick in **before** you enter Recovery.

## Keys

| Key | What it does |
|---|---|
| Up / Down | Move the highlight |
| Enter | Choose the highlighted line |
| Backspace or Esc | Go back |

Ignore the white **ERROR:** lines at the bottom of Recovery. They are normal noise on these builds.

## Step 1: Open the boot menu

1. Restart the device.
2. When the light blue boot menu appears, press **Down** so Android does not start on its own.
3. Highlight **Recovery modes** (wording may include Bliss OS) and press **Enter**.

![Boot menu with Recovery modes highlighted](images/recovery/01-grub-menu.jpg)

If Android started anyway, reboot and tap Down earlier.

## Step 2: Recovery Mode

Keep the highlight on **Recovery Mode** (not Debug) and press **Enter**.

![Recovery modes list](images/recovery/02-grub-recovery-modes.jpg)

## Step 3: Apply update

On the Recovery menu, choose **Apply update**.

![Recovery main menu](images/recovery/03-recovery-main-menu.jpg)

Do **not** choose Factory reset.

## Step 4: Where is the file?

- File on the device: **Choose from internal storage (/sdcard)**.

  ![Internal storage](images/recovery/04-apply-update-internal.jpg)

- File on USB: **Choose from usb**.

  ![USB](images/recovery/05-apply-update-usb.jpg)

Do not use **Apply from ADB** unless you are following a developer guide.

## Step 5: Find the zip

Open **Download** or the folder where you put the file, highlight the zip, and press **Enter**.

![Folder list](images/recovery/06-usb-folders.jpg)

![Choose zip](images/recovery/07-choose-zip.jpg)

## Step 6: Confirm

If asked to install anyway, choose **Yes**.

![Install anyway](images/recovery/08-install-anyway-yes.jpg)

Wait until you see a finished / success style message.

![Install done](images/recovery/10-install-done.jpg)

If you see aborted, note the on-screen reason, reboot to Android, and check the zip file name and path.

![Install aborted example](images/recovery/09-install-aborted.jpg)

## Step 7: Reboot

Go back to the main Recovery menu and choose **Reboot system now**.

## Next

- [Google apps](google-apps.md)
- [MicroG](microg.md)
