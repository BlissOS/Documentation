---
icon: material/theme-light-dark
---
# UI Style

UI Style is the Bliss OS theme engine from open-source **retro-style** (also used on Bass). It adds theme packs, a tablet-style system bar, and optional Glass effects for freeform windows.

This is **not** the same as [Blissify](blissify.md) Appearance (Monet / fonts). Open UI Style from the system Settings path below.

Technical background: [vendor/retro-style](https://github.com/Bliss-Bass/retro-style). Dual Shade is required for the floating panels; see [Dual Shade](dual-shade.md).

## Open UI Style

Look under one of these (label can vary slightly by build):

- **Settings → System → UI style**
- **Settings → Display → Appearance → UI style**

## What you can change

### Theme packs

Packs cover Material You / Material 3 looks, older Android eras (for example Holo, Lollipop, Pie), and palette packs (Nord, Dracula, and similar). A pack can change colors, dark mode, fonts, shapes, icons, and shade/bar colors.

Pick a pack, apply it, and wait for the UI to refresh. If something looks stuck, reboot once.

### Tablet system bar

Optional bottom bar laid out like classic Android tablets: navigation on the left, apps/tasks in the middle, tray (notifications, status, clock) on the right. Works with the theme packs.

### Glass / freeform

On freeform (desktop-style) windows, builds with Glass support can soften window backgrounds with blur and transparency. Intensity and related options live with UI Style / retro-style settings. Blissify Display options still affect status bar and QS chrome.

## Tips

- Try one pack before stacking many custom toggles.
- Large-screen / freeform use is where UI Style and Dual Shade shine together.
- Designers adding packs should use the vendor theme tools and `THEME_SPEC`; that stays out of this user guide.
