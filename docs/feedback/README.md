---
icon: material/thumbs-up-down-outline
---

# Feedback

Use this section when the docs do not answer your question, or when something is broken on your hardware.

[blissos.org/about](https://blissos.org/about) notes that public images for the new tree may still be catching up. Say which **build ID / ISO name** you are on (or that you built from source), and whether you are on an **archived** SourceForge image vs a current tree build.

## Where to go

| Goal | Place |
|---|---|
| Report a bug with tracking | [GitHub Issues](github-issue.md) |
| Quick questions, live chat | [Messaging platforms](messaging.md) (Telegram, Discord, Matrix) |
| Forum-style discussion | [XDA threads](xda.md) |
| Docs typos / missing pages | [Contribute to the Documentation](../development/contribute-to-the-documentation.md) |

## What to include in a good report

1. **Bliss OS version** (Settings → About, or the ISO filename).
2. **PC model** (or hypervisor name if a VM).
3. **What you expected** vs **what happened**.
4. **Steps to reproduce**.
5. Hardware IDs when it is a driver issue: output of `lspci` and `lsusb` (root shell or live USB).
6. For install/boot failures: photo or text of the GRUB/Recovery line you booted, plus any `DEBUG=` boot attempt.

Do not paste passwords, Google account tokens, or full `bugreport` zips into public chat without scrubbing.

## Related docs before you file

- [FAQs](../faq.md)
- [Hardware requirements](../knowledgebase/hardware-requirement.md)
- [Compatibility list](../knowledgebase/compatibility-list.md)
- [Graphics](../configuration/display-graphics/README.md) / [Audio](../configuration/audio.md) if those match the symptom
