---
icon: material/controller
---
# GameNative-x64

GameNative is an Android app for running many PC / Android games and a Linux environment on x86_64. On Bliss OS you install it like any other **user app** (sideload an APK or install from a store that carries it).

Core GameNative features work that way. **Bass: Lineout** adds optional automation addons and **Linux Services** (scheduled / boot Linux jobs tied into the product image). Those Bass pieces are **not** part of Bliss OS. For Bass product docs, see [Bass documentation](https://github.com/Bliss-Bass/Documentation).

## Install

1. Get a current **x86_64** GameNative APK from the project's official release channel (check Bliss OS or Bass release notes for the link your build recommends).
2. Allow install from that source if Android asks.
3. Open GameNative and complete its first-run setup (Linux environment download can be large; use Wi‑Fi or Ethernet).

## What works on Bliss OS

- GameNative's own game / compatibility features as the upstream app provides.
- The Linux environment and terminal flows that ship inside GameNative itself.

## What Bliss OS does not include

- Bass **Linux Services** (boot/cron Linux jobs managed as a system addon).
- Other Bass automation addons that wrap GameNative for kiosk or fleet images.

If you need those, that is Bass commercial territory, not a missing Bliss OS toggle.

## Tips

- Freeform / desktop windowing on Bliss OS pairs well with GameNative windows; see [UI Style](ui-style.md) if you use Glass freeform effects.
- Keep GameNative updated when the project publishes fixes for new Android versions.
