# Media codecs

Bliss OS can use several codec paths for video and audio playback (platform codecs, FFMPEG-based plugins on many x86 trees, and hardware codecs when the GPU/VPU exposes them).

## During install

The Aaropa / Calamares option screens may offer codec-related checkboxes (for example FFMPEG / Codec2 defaults). For a first install, the documented “safe” sets on Bass/Bliss installer notes often include enabling FFMPEG Codec2 as default when unsure. Do not enable every experimental option at once.

## After install

- Try a few video apps (Photos, VLC, browsers). If only one app fails, the app is the problem.
- Hardware decode depends on Mesa/VAAPI support for your GPU; Intel and AMD are the usual wins.
- If everything software-decodes and fans spin, check that you did not boot a pure software GL path by accident ([graphics](display-graphics/README.md)).

## Related boot / HAL options

Some trees expose media or stagefright-related properties; prefer installer defaults unless a release note tells you to switch. For audio output issues see [Audio](audio.md), not this page.
