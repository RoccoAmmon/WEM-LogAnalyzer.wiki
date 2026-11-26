# Export: HTML & CSV

> 🇩🇪 [Deutsch](#-deutsch) | 🇬🇧 [English](#-english)

---

## 🇩🇪 Deutsch

Über die Export-Funktion lassen sich die Ergebnisse weitergeben oder archivieren. Ohne geladenes Log erscheint der Hinweis „Bitte zuerst ein WEM-Log laden.“

### HTML-Bericht

- Dateiname vorgeschlagen: `WEM-Bericht.html`
- Enthält den Bericht als Tabellen
- Nach dem Speichern öffnet sie sich im Standardbrowser
- Enthaltene Abschnitte u. a.: Fehler-Ursachen, Fehler und Warnungen, Anwendungen / Netzlaufwerke / Dateisystem / Externe Aufgaben, Agent-Einstellungen, Ablaufphasen

### CSV-Datei

- Dateiname vorgeschlagen: `WEM-Eintraege.csv`
- Trennzeichen Semikolon, Kodierung UTF-8
- Spalten: Zeile, Zeit, Ebene, Bereich, Klasse, Methode, Meldung
- Es werden nur die Einträge exportiert, die aktuell in **Alle Einträge** sichtbar sind. Schnellfilter, Suche und die Option zu dynamischen Einträgen wirken also auch auf den Export

### Hinweis

Die Exporte schreiben nur die gewählte Zieldatei. Das Original-Log wird nicht verändert.

---

➡️ Weiter: [[Architektur|Architektur]]

---

## 🇬🇧 English

Use the export function to share or archive the results. Without a loaded log, the message "Bitte zuerst ein WEM-Log laden." (please load a WEM log first) appears.

### HTML report

- Suggested file name: `WEM-Bericht.html`
- The file contains the report as tables
- After saving, it opens in the default browser
- Included sections, among others: error causes, errors and warnings, applications / network drives / file system / external tasks, agent settings, processing phases

### CSV file

- Suggested file name: `WEM-Eintraege.csv`
- Semicolon as separator, UTF-8 encoding
- Columns: line, time, level, area, class, method, message
- Only the entries currently visible in **Alle Einträge** (all entries) are exported. Quick filters, search and the option for dynamic entries also apply to the export

### Note

Exports only write the chosen target file. The original log is not changed.

---

➡️ Next: [[Architecture|Architektur]]
