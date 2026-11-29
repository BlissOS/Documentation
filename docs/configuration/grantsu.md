# Grant superuser (root) or a debug shell

Bliss OS builds may include a root solution such as **KernelSU** (exact app depends on the image). Root is powerful: only grant it to apps you trust.

## Granting root to an app

1. Open the root manager app that shipped with your build (often KernelSU).
2. Find the app in the list.
3. Allow root / superuser for that app.
4. Open the app again and confirm it received `su`.

If the manager is missing, your image may be unrooted by design. Do not install random “one-click root” APKs from the web.

## Debug shell without an app

- **On device:** install a terminal, grant it root, then run `su`.
- **ADB:** enable USB debugging or wireless debugging in Developer options, then `adb shell` and `su` if authorized.
- **Recovery / live USB:** use the Aaropa live environment tools when you cannot boot Android.

Editing boot configs from Android often needs root. Example patterns are in [kernel parameters](kernel-parameters.md).

## Remount system (advanced)

Some guides still say “remount system read/write.” On modern dynamic-partition images that may be restricted or temporary. Prefer `adb root` / `adb remount` on debug builds, or flash a change as a zip, instead of fighting a read-only system partition.
