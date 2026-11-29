# Audio

Bliss OS uses Linux sound drivers plus an Android audio HAL. Most Intel and AMD machines work with defaults. When they do not, use the steps below (adapted from long-standing [docs.blissos.org sound troubleshooting](https://docs.blissos.org/knowledgebase/troubleshooting/sound-issues/)).

## Quick checks

1. Confirm the panel is not muted and media volume is up in Quick Settings.
2. Try headphones and the built-in speaker.
3. Disable any AudioFX / equalizer app that might be grabbing the output.
4. Reboot once after first install; some HDA codecs only settle after a cold boot.

## Pick another audio HAL (boot option)

Current Bliss OS builds can expose more than one primary audio HAL. You can switch with a kernel command-line value (see [kernel parameters](kernel-parameters.md)):

- `AUDIO_PRIMARY=x86` - common x86 HAL path
- `AUDIO_PRIMARY=x86_celadon` - Celadon-oriented path used as default on some newer lines

Set one, reboot, and test again.

## Intel DSP driver selection

On some Intel laptops, the firmware/DSP binding matters. Older docs used:

```text
snd-intel-dspcfg.dsp_driver=1
```

or `=2`. Try one value at a time on the kernel command line if internal speakers stay silent while HDMI audio works (or the reverse).

## Inspect cards from a root shell

```sh
su
cat /proc/asound/cards
ls -l /dev/snd
lsmod | grep snd
```

If several `snd_*` modules are loaded but you hear nothing, note the card index that matches speakers vs HDMI. Advanced users historically forced an output device with properties such as `hal.audio.out` and restarted `audioserver`; prefer HAL / cmdline switches first on current builds.

## Still broken?

File a report with `cat /proc/asound/cards`, `lspci` audio lines, and whether HDMI works. See [Feedback](../feedback/README.md).
