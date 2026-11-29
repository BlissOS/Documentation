# Difference between Bliss OS and BlissRoms

People often meet **BlissRoms** on phones and **Bliss OS** on PCs. Both come from the BlissLabs / Bliss community, but they are not the same product.

## BlissRoms (phones and similar)

- Targets mobile devices with device-specific trees.
- Ships as a custom Android ROM for supported handsets.
- Lives mainly under BlissRoms org repos and device maintainers.

## Bliss OS (PCs)

- Targets **x86_64** PCs and related form factors (laptops, mini PCs, tablets, VMs).
- Adds the PC stack: kernels, Mesa, DRM graphics options, Aaropa/Calamares installer, PC-oriented Settings (Blissify), freeform / desktop pieces, and optional Dual Shade / UI Style.
- Pulls heavily from Android-x86 heritage, **Android-Generic**, and open-source **Bass-Core** work. See [blissos.org/about](https://blissos.org/about).

Beside x86 support, Bliss OS differs in installer, boot path, graphics command-line options, and PC desktop features that phone BlissRoms builds do not need.

## How Bass fits

**Bliss OS** is the public community OS. **Bass** is the commercial product line (branded images, contract hardware, paid addons). Shared open-source work (trees, kernels, graphics, installer pieces, Dual Shade, retro-style) can move from Bass back into Bliss OS. Commercial-only addons stay on Bass.

## Practical takeaway

| | BlissRoms | Bliss OS |
|---|---|---|
| Hardware | Phones / mobile SOCs | x86_64 PCs |
| Installer | Recovery / device-specific | Aaropa ISO + Calamares (current tree) |
| Docs | BlissRoms channels | This site + [docs.blissos.org](https://docs.blissos.org/) (older generation) |

If you want Android on a PC, you want **Bliss OS**, not a phone BlissRoms zip.
