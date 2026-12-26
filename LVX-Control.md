# LVX Control 1.0.0 · OctobirdFX

[Download for Maschine+](https://github.com/octobird808/MaschinePlusLab/releases/download/lvx-control-v1.0.0/LVX-Control-1.0.0-MaschinePlus.zip) · [Deutsch](LVX-Control-DE.md) · [Meris LVX SysEx reference](LVX-SYSEX.md)

Control a physical Meris LVX from standalone Maschine+. **LVX Control Inst** occupies an instrument slot and generates no audio. **LVX Control FX** passes stereo audio through, so you can put it after an instrument. Route audio through the physical pedal separately.

## Install

1. Back up your SD card and custom resources. With the Maschine+ powered down, mount the card on a computer. Merge the ZIP's `Native Instruments/VST` and `Native Instruments/User Content` into the corresponding card folders. Keep both VST3 bundles intact.
2. **Hardware panel.** Use a copy of your compatible [CreativeCave](https://photogeen.github.io/creativecave-plugins/) Custom/3.7.3 folder without a previous LVX patch. From the extracted package run the command below with Python 3.9 or later. Choose a new output directory. Merge the generated Scripts, stylesheets and pictures into `Native Instruments/Maschine Resources/Custom/3.7.3` on the card. Preserve other customizations. The panel provides the virtual SysEx pages.
3. Eject the card, start Maschine+, enable Custom VSTs and rescan them under Settings → Advanced. Rescan User Content. Look under **User → Instruments** or **User → Effects**, vendor **OctobirdFX**, type **Midi Editor → Meris**.
4. **Optional artwork.** With existing authorized access to the internal user profile, copy both product folders from `Browser/image/octobirdfx/` into `/home/ni-maschine/.config/Native Instruments/NI Resources/image/octobirdfx/`. Keep the lowercase folder names and include the .meta files. Reselect the product.

```sh
python3 Panel/generate.py "/path/to/Custom/3.7.3" "./LVX-panel"
```

## First connection

Connect MIDI in both directions before loading the plug-in. **LVX Control** opens with no target on channel 1. **OctobirdFX** looks for a unique mio4 LVX or Mio LVX output on channel 15. Both open in PREVIEW. Verify the destination, enable LIVE on one instance per pedal and open PLUG-IN → PANEL. Save wanted edits on the pedal, then switch to a stored preset with MIDI Program Change transmission enabled. Check its number and name in the header.

Use the top buttons to choose a module and the arrows to step through its pages. LVX → Sync includes input matching and manual reads. Read Slot requests stored data when you turn Read. Keep the requested slot aligned with the active pedal preset. Multi Filter enables Tap Filter and Q automatically. Under MOD, Seq Setup → SysEx TX controls all manual SysEx writes. Auto requires a successful preset sync following a Program Change. The editor sends whole edit buffers without a Save command. Unreported edits on the pedal can be overwritten.

Tested on Maschine+ 3.7.3 with a mio4 and Meris LVX. The public generator was checked against a compatible 3.7.3 base. Custom panel variants can differ. To roll back, restore the backed-up resources, remove only these two plug-ins and their product folders, then rescan.
