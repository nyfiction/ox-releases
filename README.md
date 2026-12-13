# Ox and OxLite

![The Ox window](screenshot.png)

**Ox** is a channel strip for the Mac: an Audio Unit effect with filters, a gate, a four-band equaliser with a live
spectrum, a compressor, drive, a limiter and the output, all with live displays. Its three-fader QUICK mode sets the
gate, compressor and limiter for voice, guitars, bass or drums in one move, and over 40 factory presets cover vocals,
instruments, drums, the mix bus and mastering.

**OxLite** has all of Ox's sound behind just the QUICK panel: pick the source, set GATE, COMP and GAIN, and watch the
meters, the spectrum and the gate, compressor and loudness displays. Presets saved in one open in the other.

![The OxLite window](screenshot-lite.png)

## Requirements

- macOS 12 or later
- A Mac with Apple Silicon (M1 or later)
- A music app that loads Audio Unit effect plug-ins

## Download

**[Download the latest version](https://github.com/nyfiction/ox-releases/releases/latest)**: one zip for Ox, one for OxLite. Each
contains the installer, a READ ME FIRST, a Getting Started guide and the licences of the libraries it uses.

## Installing the first time ("Open Anyway")

The installer isn't signed with a paid Apple developer certificate, so macOS stops it the first time:

1. Double-click the installer (.pkg). macOS says it "can't be opened" or that Apple "could not verify" it.
   Click **Done** (not "Move to Trash").
2. Open **System Settings > Privacy & Security** and scroll down to the **Security** section. Next to a
   note about the installer, click **Open Anyway**.
3. Confirm with your password or Touch ID, then click **Open Anyway** again.
4. Follow the installer. It asks for your Mac's password because it installs for all users.
5. If your music app was open, quit it completely (Cmd-Q) and open it again.

Then load **Ox** or **OxLite** as an Audio Unit effect; they are listed under **NY**.

## Source code

Ox and OxLite are open source (MIT licence): their code is in https://github.com/nyfiction/NY, with the libraries
they share with the other NY audio apps.

## Credits

Ox and OxLite were created by **Nir Yaniv**. They are built with **MakeASound**, the audio plug-in library by
**Eyal Amir**, and his libraries eacp (the window and its graphics), Miro, EADataStructures, ESIMD and
ResEmbed (MIT licence); Apple's AudioUnitSDK (Apache License 2.0); and NY's own EffectsCore (every sound) and
MeterViews (the live displays) libraries. Their licence texts are in each zip's Licenses.txt.
