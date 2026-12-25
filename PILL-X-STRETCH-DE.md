# PILL-X-STRETCH 1.0.0 für Maschine+

OctobirdFX hat [PaulXStretch](https://sonosaurus.com/paulxstretch/) für Maschine+ portiert. Nasca Octavian Paul entwickelte PaulStretch, Xenakios entwickelte PaulXStretch und Jesse Chappell von Sonosaurus führte die Entwicklung fort.

[Version 1.0.0 herunterladen](https://github.com/octobird808/MaschinePlusLab/releases/download/pill-x-stretch-v1.0.0/PILL-X-STRETCH-1.0.0-MaschinePlus.zip) · [Panel und technische Hinweise](PILL-X-STRETCH.md)

SHA-256 `9e24c665bb10924d30e5d94239e4f24acb52bec665634df46640161b58627bc7`

![Gerenderte Vorschau mit SPLIT und Wellenform](https://github.com/octobird808/MaschinePlusLab/releases/download/pill-x-stretch-v1.0.0/SPLIT.png)

## Effekt und Browser-Eintrag

Getestet mit NativeOS 2.4.0 und Maschine 3.7.3. Sichere Projekte, wichtige Aufnahmen und die SD-Karte. Schalte die Maschine+ sicher aus und öffne die Karte am Rechner. Übernimm diese beiden Elemente aus dem entpackten Release-ZIP in die gleichnamigen Pfade auf der SD. Erhalte andere Inhalte und verschiebe eine alte Plug-in-Version zuerst aus dem Scan-Ordner.

- `Native Instruments/VST/PILL-X-STRETCH.vst3/` als vollständigen Ordner
- `Native Instruments/User Content/PILL-X-STRETCH/Default.nksfx` als einziges Preset

## Optionales SPAN-Panel

Beim Wechsel von der Beta müssen das alte Panel und das Plug-in gemeinsam aktualisiert werden. Sichere den kompletten Ordner `Native Instruments/Maschine Resources/Custom/3.7.3`. Du brauchst eine kompatible [CreativeCave-Basis](https://photogeen.github.io/creativecave-plugins/) für 3.7.3, etwa DEXED, oder das unveränderte öffentliche 0.4.0-Panel. Führe im entpackten Ordner mit Python 3.9 oder höher diesen Befehl aus. Ersetze den ersten Pfad durch den Pfad zur lokalen Kopie. Der Zielordner muss neu sein.

```sh
python3 Panel/generate.py "/Pfad/zu/Custom/3.7.3" "./PILL-panel"
```

Bei einer abweichenden Beta-Integration verwende die Sicherung vor der Beta. Prüfe die Unterschiede. Übernimm die erzeugten Dateien PanelPage.lua und PanelPage.txt sowie den Ordner PillSpan05 mit ihrer Verzeichnisstruktur auf die Karte. Beide Paneldateien werden von mehreren Plug-ins genutzt. Erhalte eigene Anpassungen.

## Scans und erster Take

Wirf die SD sicher aus und starte die Maschine+. Aktiviere Custom VSTs unter Settings → Advanced und führe den Rescan aus. Scanne danach den Bibliotheksordner User Content. Öffne hinter einer Klangquelle **Browser → User → Effects → PILL-X-STRETCH → Default**. Vendor ist **OctobirdFX**. Beide Filter **Pitch → Granular** und **Spectral → Stretch** führen zum selben Preset.

Öffne PLUG-IN → PANEL. Wechsle die acht Seiten mit den Pfeiltasten neben den Displays. Stelle Max Sec ein, drücke REC, spiele eine Phrase und drücke STOP. Speichere das Projekt nach dem Aufnahmestopp. Eine neue Aufnahme oder das leere Default-Preset ersetzt den Take. Ohne SPAN liegen die Schalter auf den nativen Seiten 9–11.

## Optionales SPLIT-Artwork im Effects-Browser

Das Preset erzeugt den Eintrag. Für das Bild brauchst du zusätzlich bestehenden, autorisierten Dateizugriff auf das interne Benutzerprofil der Maschine+. Sichere einen vorhandenen Produktordner. Kopiere den Inhalt von `Browser/image/octobirdfx/pill-x-stretch/` aus dem ZIP in diesen internen Geräteordner.

```text
/home/ni-maschine/.config/Native Instruments/NI Resources/image/octobirdfx/pill-x-stretch/
```

Alle sechs PNGs und `pill-x-stretch.meta` müssen direkt darin liegen und für ni-maschine lesbar sein. Beachte die Kleinschreibung. Wähle das Produkt erneut aus. Falls nötig, speichere und starte das Gerät neu. Ohne diesen Zugriff kannst du das Preset mit Standardsymbol verwenden.

Teste alte Projekte als Kopie. Direct Playback und Rate entfallen. Für einen Rückbau stelle gesichertes Plug-in und Panel gemeinsam wieder her, entferne das neue Preset, stelle gegebenenfalls das vorherige Artwork wieder her und wiederhole beide Scans.
