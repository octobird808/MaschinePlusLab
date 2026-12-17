# Maschine+ Lab auf Deutsch

Auf einer Maschine+ mit NativeOS-MAS 2.4.0 und Maschine 3.7.3 lief TAL-NoiseMaker 5.0.6 als Linux-VST3. Unter **User → Instruments → NoiseMaker** erschienen Presets mit Grafik. Die [Fallstudie](NOISEMAKER.md) beschreibt die einzelnen Prüfungen vom Scan bis zur Anzeige.

- Ein erfolgreicher Scan garantierte noch keinen Ton. Entscheidend war, ob Maschine das Modul tatsächlich laden konnte.
- Das eigene [Mapping](mapping.json) umfasst elf Seiten mit je acht Reglerplätzen. Für die eigenen Instrument-Presets haben wir den vollständigen VST3-Klangzustand eingebettet.
- Die [Wertetabelle](labels.json) dokumentiert die Texte für 30 Parameter. Die Anzeige erforderte eine Anpassung am Plug-in. Die JSON-Datei dient als Referenz.
- Zwei Grafikpfade waren beim Erfolg vorhanden. Welcher allein genügt, ist offen.
- Für [MIDI Record-Arm pro Sound](MIDI.md) gibt es einen Testplan. Der untersuchte MCP-Katalog bot keinen direkten Schalter.

## Einstieg für KI-Assistenten

> Lies README.md und AGENTS.md in diesem Repository. Prüfe, welche Beobachtungen zu meinen Versionen passen. Trenne Messungen und Vermutungen. Schlage zuerst eine rein lesende Prüfung vor und erläutere, woran ich Erfolg erkenne. Ändere nichts am Gerät oder Projekt.

Das Repository enthält Dokumentation und eigene Referenzdaten. Plug-in, Presets und Grafiken sind separat bei den jeweiligen Anbietern zu beziehen.
