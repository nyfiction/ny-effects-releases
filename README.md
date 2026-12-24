# NY Effects

![Ox, OxLite, Eeq, Deep, DeepFuzz and DeepMorph](screenshot.png)

All of NY's effect plug-ins for the Mac (Audio Units) in **one installer**. Tick the ones you want:

- **[Ox](https://github.com/nyfiction/ox-releases)**: a channel strip with filters, a gate, a four-band equaliser, a compressor, drive and a
  limiter, all with live displays.
- **[OxLite](https://github.com/nyfiction/ox-releases)**: the sound of Ox behind three faders.
- **[Eeq](https://github.com/nyfiction/eeq-releases)**: a resonance EQ that does the sweeping for you: it listens, finds the frequencies that
  ring, and cuts them.
- **[Deep](https://github.com/nyfiction/deep-releases)**: a bass shaper that follows every note: fuller lows, smoother mids, even loudness.
- **[DeepFuzz](https://github.com/nyfiction/deepfuzz-releases)**: a live synth fuzz for bass guitar: your clean low end, a synth that follows your
  notes, and a fuzz.
- **[DeepMorph](https://github.com/nyfiction/deepmorph-releases)**: a live cycle shaper for bass, voice and any instrument that plays one
  note at a time: it redraws every cycle of the sound in another shape, also an octave down.

They are free and open source.

## Download

**[Download the latest version](https://github.com/nyfiction/ny-effects-releases/releases/latest)**: one file (.pkg). It includes a
Getting Started guide for each plug-in and the licences of the libraries they use.

**Requirements**: macOS 12 or later, a Mac with Apple Silicon (M1 or later), and a music app that loads Audio Unit effect
plug-ins.

**On Windows?** Each plug-in's own page, linked above, has a Windows (VST3) installer.

## Installing

1. Double-click the downloaded file. It is signed and checked by Apple.
2. One screen lists the plug-ins, all ticked: untick any you don't want.
3. It asks for your Mac's password because it installs for all users.
4. If your music app was open, quit it completely (Cmd-Q) and open it again. The plug-ins are listed under **NY**.

The guides are in **Applications > NY Plug-ins**; the small **?** in each plug-in's window opens its guide too.

## Updating

Each plug-in also has its own page, and a new version appears there first. You can mix the two: this installer and the
single ones update the same plug-ins. If your Mac already has a newer version of one, this installer leaves it as it is, and
its box can't be ticked.

## Source code

The plug-ins are open source (MIT licence): their code is in https://github.com/nyfiction/NY, with the libraries they share
with the other NY audio apps.

## Credits

The plug-ins were created by **Nir Yaniv**. They are built with **MakeASound**, the audio plug-in library by **Eyal Amir**, and
his libraries eacp (the windows and their graphics), Miro, EADataStructures, ESIMD and ResEmbed (MIT licence); Apple's
AudioUnitSDK (Apache License 2.0); and NY's own libraries. The licence texts come with the installer.
