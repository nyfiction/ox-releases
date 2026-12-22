# Ox and OxLite

![Ox and OxLite](screenshot.png)

**Ox** is a channel strip for the Mac (Audio Unit) and Windows (VST3): an effect with filters, a gate, a four-band equaliser with a live
spectrum, a compressor, drive, a limiter and the output, all with live displays. Its three-fader QUICK mode sets the
gate, compressor and limiter for voice, guitars, bass, drums or a whole mix in one move, and over 40 factory presets cover vocals,
instruments, drums, the mix bus and mastering.

**OxLite** has all of Ox's sound behind just the QUICK panel: pick the source, set GATE, COMP and GAIN, and watch the
meters, the tone curve and drive, and the gate, compressor and loudness displays. Presets saved in one open in the other.

## Download

**[Download the latest version](https://github.com/nyfiction/ox-releases/releases/latest)**: one zip for the Mac and one for Windows.
Each holds one installer for both plug-ins (it lets you install just one), a READ ME FIRST, a Getting Started guide for
each and the licences of the libraries they use.

## Mac (Audio Unit)

**Requirements**: macOS 12 or later, a Mac with Apple Silicon (M1 or later), and a music app that loads Audio Unit
effect plug-ins. Download `Ox-<version>-macOS-AppleSilicon.zip`.

### Installing the first time ("Open Anyway")

The installer isn't signed with a paid Apple developer certificate, so macOS stops it the first time:

1. Double-click the installer (.pkg). macOS says it "can't be opened" or that Apple "could not verify" it.
   Click **Done** (not "Move to Trash").
2. Open **System Settings > Privacy & Security** and scroll down to the **Security** section. Next to a
   note about the installer, click **Open Anyway**.
3. Confirm with your password or Touch ID, then click **Open Anyway** again.
4. Follow the installer. It asks for your Mac's password because it installs for all users.
5. If your music app was open, quit it completely (Cmd-Q) and open it again.

Then load **Ox** or **OxLite** as an Audio Unit effect; they are listed under **NY**.

## Windows (VST3)

**Requirements**: Windows 10 or 11, 64-bit (Intel / AMD, or Arm), and a music app that loads VST3 effect plug-ins.
Download `Ox-<version>-Windows.zip`; one installer covers both kinds of PC.

The installer isn't signed with a paid certificate, so Windows SmartScreen may stop it the first time: click
**More info**, then **Run anyway**. It installs both plug-ins into C:\Program Files\Common Files\VST3 (choose
"Choose" on its Select Components page to install just one). If your music app was open, close it and open it again,
then insert **Ox** or **OxLite** as an effect; they are listed under **NY**.

## Source code

Ox and OxLite are open source (MIT licence): their code is in https://github.com/nyfiction/NY, with the libraries
they share with the other NY audio apps.

## Credits

Ox and OxLite were created by **Nir Yaniv**. They are built with **MakeASound**, the audio plug-in library by
**Eyal Amir**, and his libraries eacp (the window and its graphics), Miro, EADataStructures, ESIMD and
ResEmbed (MIT licence); Apple's AudioUnitSDK (Apache License 2.0); Steinberg's VST 3 SDK (MIT licence); and NY's own
EffectsCore (every sound) and MeterViews (the live displays) libraries. Their licence texts are in each zip's
Licenses.txt. VST is a trademark of Steinberg Media Technologies GmbH.

## Licence and trademarks

Ox and OxLite are free and open source, under the MIT licence: see [LICENSE](LICENSE). The libraries inside keep their own
licences: see [THIRD-PARTY-LICENCES.txt](THIRD-PARTY-LICENCES.txt).

All product and company names (macOS, Windows, Logic Pro, VST and others) are trademarks of their owners. They are named
only to say what the software works with; NY isn't affiliated with those companies or endorsed by them.
