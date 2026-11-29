# Bliss OS Go

Go builds target PCs that only meet the lower end of [hardware requirements](../hardware-requirement.md): still **x86_64-v2**, but with less RAM and slower storage.

## What changes

- Android side tweaks aimed at memory and responsiveness on small devices
- Same general LTS-style kernel family as Generic on many release lines (check the release notes for your ISO)

## When to pick Go

- Roughly 2-4 GB RAM class machines that struggle on Generic
- Older laptops that boot Generic but stutter in the launcher

## When not to

- 8 GB+ machines: use Generic (or Zenith if you need a newer kernel)
- Surface devices that require linux-surface: use [Surface](surface-builds.md)

Always read the ISO filename / release notes so you do not flash an archived generation by mistake while public images are in flux ([blissos.org](https://blissos.org/)).
