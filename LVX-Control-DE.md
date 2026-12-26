# LVX Control 1.0.0 · OctobirdFX

[ZIP für Maschine+ herunterladen](https://github.com/octobird808/MaschinePlusLab/releases/download/lvx-control-v1.0.0/LVX-Control-1.0.0-MaschinePlus.zip) · [English](LVX-Control.md) · [SysEx-Referenz auf Englisch](LVX-SYSEX.md)

**LVX Control Inst** belegt einen Instrumentenplatz ohne eigene Klangerzeugung. **LVX Control FX** schleift Stereo durch und lässt sich hinter einem Instrument einsetzen. Den Audioweg durch das Meris LVX richtest du separat ein.

## Installation

1. Sichere die SD-Karte und die vorhandenen Controller-Dateien. Schalte Maschine+ aus und öffne die Karte am Rechner. Übernimm die Inhalte von `Native Instruments/VST` und `Native Instruments/User Content` aus dem ZIP in die gleichnamigen SD-Ordner. Lass die VST3-Ordner vollständig.
2. Für die SysEx-Seiten brauchst du das Panel. Verwende eine Kopie deiner kompatiblen [CreativeCave-Basis](https://photogeen.github.io/creativecave-plugins/) für 3.7.3 ohne frühere LVX-Integration. Führe im entpackten Ordner mit Python ab 3.9 den folgenden Befehl aus. Wähle einen neuen Ausgabeordner. Führe die erzeugten Ordner Scripts, stylesheets und pictures mit `Native Instruments/Maschine Resources/Custom/3.7.3` auf der Karte zusammen. Erhalte andere Anpassungen.
3. Wirf die Karte sicher aus und starte Maschine+. Aktiviere Custom VSTs unter Settings → Advanced. Scanne zuerst die Plug-ins und danach User Content. Unter **User → Instruments** und **User → Effects** findest du beide Varianten über **OctobirdFX → Midi Editor → Meris**.
4. Für die optionalen Grafiken brauchst du bestehenden Zugriff auf das interne Benutzerprofil. Kopiere beide Produktordner aus `Browser/image/octobirdfx/` nach `/home/ni-maschine/.config/Native Instruments/NI Resources/image/octobirdfx/`. Behalte Kleinschreibung und .meta-Dateien bei und wähle das Produkt erneut aus.

```sh
python3 Panel/generate.py "/Pfad/zu/Custom/3.7.3" "./LVX-panel"
```

## Erster Start

Verbinde MIDI in beide Richtungen. **LVX Control** startet auf Kanal 1 ohne Ziel. **OctobirdFX** sucht einen eindeutigen Ausgang namens mio4 LVX oder Mio LVX und wählt Kanal 15. Beide Presets starten in PREVIEW. Prüfe das Ziel und aktiviere nur eine LIVE-Instanz pro Pedal. Öffne PLUG-IN → PANEL. Sichere gewünschte Änderungen am Pedal, aktiviere dort die Ausgabe von Program Changes und wechsle das Preset. Nummer und Name sollten im Display erscheinen.

Die oberen Tasten wählen die Module, die Pfeile ihre Unterseiten. Tap Filter und Q sind bei Multi Filter automatisch verfügbar. Die SysEx-Regler senden nach einer kurzen Drehpause den kompletten Bearbeitungsstand ohne Speicherbefehl. Ungemeldete Änderungen am Pedal können dabei verloren gehen.

Getestet mit Maschine+ 3.7.3, mio4 und Meris LVX. Für den Rückbau stelle die gesicherten Ressourcen wieder her, entferne nur die beiden neuen Plug-ins und ihre Produktordner und wiederhole beide Scans.
