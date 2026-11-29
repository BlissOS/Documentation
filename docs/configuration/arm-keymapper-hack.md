# Making Panda / Mantis-style keymappers work

Some closed-source on-screen keymappers (historically names like Panda or Mantis) expect phone-like input paths. Bliss OS is a PC build with real keyboards and mice, so those apps often misbehave or refuse to run.

## Prefer open source

Use [XtMapper](https://github.com/Xtr126/XtMapper) when you need keyboard/mouse mapping. See the [FAQ keymapper entry](../faq.md#does-bliss-os-include-a-keymapper).

## If you still try a phone keymapper

Expect to:

1. Grant every accessibility / overlay / input permission it asks for (high risk: these apps can see all input).
2. Disable conflicting gesture navigation if the app captures touches incorrectly.
3. Accept that many builds simply will not work on x86_64 desktop windowing.

We do not document cracking, patching, or bypassing those apps’ license checks.

## Gamepads

Prefer a keymapper or game layer that states x86_64 / PC support. [GameNative-x64](../using/gamenative.md) covers a different class of PC gaming needs.
