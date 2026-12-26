# Maschine+ Lab auf Deutsch

## LVX Control 1.0.0 · OctobirdFX

Steuere das Meris LVX auf Maschine+ als Instrument oder Stereo-Effekt. Das Panel folgt den Presetwechseln am Pedal und bietet Zugriff auf die Modifier, den 16-Step-Sequencer und sechs Expression-Zuordnungen.

[**LVX Control 1.0.0 herunterladen (ZIP)**](https://github.com/octobird808/MaschinePlusLab/releases/download/lvx-control-v1.0.0/LVX-Control-1.0.0-MaschinePlus.zip) · [Installation](LVX-Control-DE.md) · [SysEx-Referenz (EN)](LVX-SYSEX.md) · [Parametertabellen](LVX-PARAMETERS.md) · [CSV](LVX-PARAMETERS.csv)

## PILL-X-STRETCH 1.0.0 · OctobirdFX

**PILL-X-STRETCH ist eine Portierung von [PaulXStretch](https://sonosaurus.com/paulxstretch/) für Maschine+ Standalone durch OctobirdFX.** Nasca Octavian Paul entwickelte das ursprüngliche PaulStretch. Xenakios schuf darauf aufbauend PaulXStretch, das Jesse Chappell von [Sonosaurus](https://github.com/essej/paulxstretch) weiterentwickelt hat.

Nimm direkt auf der Maschine+ in Stereo auf, wähle in der Wellenform einen Ausschnitt und dehne wenige Sekunden zu einer langen Klangfläche. Beende die Aufnahme vor dem Speichern, damit der Take im Projekt erhalten bleibt.

[**Version 1.0.0 für Maschine+ herunterladen (ZIP)**](https://github.com/octobird808/MaschinePlusLab/releases/download/pill-x-stretch-v1.0.0/PILL-X-STRETCH-1.0.0-MaschinePlus.zip) · [Installation und Beta-Upgrade](PILL-X-STRETCH-DE.md)

Das Preset **Default** erscheint unter **User → Effects → PILL-X-STRETCH**. Du findest es mit **Pitch → Granular** und **Spectral → Stretch**. Das ZIP enthält die SPLIT-Grafiken, den Generator für das achtseitige SPAN-Panel und den Quellcode.

![SPLIT-Logo, Wellenform und Effects-Browser-Grafik](https://github.com/octobird808/MaschinePlusLab/releases/download/pill-x-stretch-v1.0.0/SPLIT.png)

*Gerenderte Vorschau. Das Panel setzt eine kompatible CreativeCave-Installation für 3.7.3 voraus. Für das Browserbild ist separater Zugriff auf das interne Benutzerprofil erforderlich.*

## TAL-NoiseMaker

Auf einer Maschine+ mit NativeOS-MAS 2.4.0 und Maschine 3.7.3 lief TAL-NoiseMaker 5.0.6 als Linux-VST3. Unter **User → Instruments → NoiseMaker** erschienen Presets mit Grafik. Die [Fallstudie](NOISEMAKER.md) beschreibt die einzelnen Prüfungen vom Scan bis zur Anzeige.

- Ein erfolgreicher Scan garantierte noch keinen Ton. Entscheidend war, ob Maschine das Modul tatsächlich laden konnte.
- Das eigene [Mapping](mapping.json) umfasst elf Seiten mit je acht Reglerplätzen. Für die eigenen Instrument-Presets haben wir den vollständigen VST3-Klangzustand eingebettet.
- Die [Wertetabelle](labels.json) dokumentiert die Texte für 30 Parameter. Die Anzeige erforderte eine Anpassung am Plug-in. Die JSON-Datei dient als Referenz.
- Zwei Grafikpfade waren beim Erfolg vorhanden. Welcher allein genügt, ist offen.
- Für [MIDI Record-Arm pro Sound](MIDI.md) gibt es einen Testplan. Der untersuchte MCP-Katalog bot keinen direkten Schalter.

## MidiPatch · VST3 0.5.1 und Panel 0.5.3

Im grafischen **PLUG-IN → PANEL** überspringen Source (Regler 1) und Target (Regler 5) deaktivierte Ports. Lua liest die Schalter unter SETTINGS → MIDI etwa alle 240 ms aus. Das funktioniert ohne Netzwerk und ohne MCP. In der normalen Parameterliste können weiterhin alle Plätze erscheinen.

| Auswahl im Panel | Zuständiger Schalter |
|---|---|
| Source | Zugehöriger Eingang |
| Target für ein externes Gerät | Zugehöriger Ausgang |
| Target USB In | Eingang USB MAS+ |
| Target Internal 1 bis 4 | Gleichnamiger Eingang |

**Vor Änderungen Route ausschalten.** None steht am Listenanfang für eine leere Auswahl. Off bedeutet, dass der zugewiesene Port deaktiviert ist. Die Zuordnung bleibt erhalten. Bei eingeschalteter Route kann die Übertragung nach der Freigabe wieder anlaufen.

Am **iConnectivity mio4** wechseln beide Regler direkt zwischen EC4 und Octopad. Drei deaktivierte Anschlüsse dazwischen entfallen. Name und Zeiger bewegen sich gemeinsam. MiniMidi war im Test der letzte aktive Eingang. Das Plug-in kürzt die Anzeige um das Präfix „mio4 “ und die selbst ergänzte Nummer. Ziffern in GR-1 und USB 2 bleiben erhalten.

### Routing und Aufnahme

Mit der direkten DIN-Route konnte der Musiker in einer anderen Group aufnehmen, während der externe Synthesizer weiterspielte. Die externe Sequenz wurde dabei weder aufgezeichnet noch wechselte der Fokus. Beim internen Weg über USB In blieben beide Probleme bestehen.

Vier virtuelle Eingänge **Internal 1 bis 4** stehen allen Instanzen gemeinsam zur Verfügung. Beim Laden erzeugt ein separater Hilfsprozess die Ports. Ein Neustart war dafür im letzten Test nicht erforderlich. Fehlt ein Eingang am Pad, zuerst unter SETTINGS → MIDI → Input prüfen, ob er aktiviert ist.

MIDI IN zeigt passende Kanaldaten auch bei ausgeschalteter Route an. MIDI OUT bestätigt die Übergabe an ALSA. Version 0.4.1 behebt die dunklen LEDs bei manuell eingestellten Reglern. Die [MidiPatch-Fallstudie](MIDIPATCH.md) enthält den Testaufbau und die Messwerte. Die [REC-Messreihe](MIDI.md) zeigt, warum wir die selektive Aufnahme für interne Klänge weiter untersuchen.

## Einstieg für KI-Assistenten

> Lies README.md und AGENTS.md in diesem Repository. Prüfe, welche Beobachtungen zu meinen Versionen passen. Trenne Messungen und Vermutungen. Schlage zuerst eine rein lesende Prüfung vor und erläutere, woran ich Erfolg erkenne. Ändere nichts am Gerät oder Projekt.

Das Repository enthält Dokumentation und eigene Referenzdaten. Die Version 1.0.0 von PILL-X-STRETCH findest du unter Releases. TAL-NoiseMaker, Presets und zugehörige Grafiken erhältst du bei den jeweiligen Anbietern.
