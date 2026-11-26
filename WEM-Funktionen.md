# Ansichten je WEM-Funktion

> 🇩🇪 [Deutsch](#-deutsch) | 🇬🇧 [English](#-english)

---

## 🇩🇪 Deutsch

Der Analyzer ordnet jeden Eintrag einem Bereich zu. Für die Bereiche **Anwendungen**, **Netzlaufwerke**, **Dateisystem** und **Externe Aufgaben** gibt es je eine Registerkarte. Die Zuordnung erfolgt über die Bereichsnamen im Log.

### Aufbau einer Bereichs-Registerkarte

Oben steht die Tabelle der Elemente. Unten stehen die Einzelaktionen des markierten Elements.

| Spalte | Bedeutung |
|---|---|
| **Element** | Name des Elements (z. B. Anwendung, Laufwerk, Datei) |
| **Id** | Kennung aus dem Log, sofern vorhanden |
| **Status** | Status des Elements, siehe [[Bedienung der GUI|GUI-Bedienung]] |
| **Fehler** | Anzahl der Fehler des Elements |
| **Warnungen** | Anzahl der Warnungen des Elements |
| **Gefiltert** | Anzahl der Filtertreffer für das Element |
| **Zugewiesen** | Zugewiesene Elemente aus dem Log (Kurzliste) |
| **Einträge** | Anzahl der Logeinträge zu diesem Element |

Die Detailtabelle unten zeigt pro Aktion die Spalten Zeile, Zeit, Ebene, Status und Meldung. So ist erkennbar, was angelegt oder ausgeführt wurde und an welcher Stelle ein Fehler auftrat.

### Angewendete und ausgeschlossene Aktionen

- **Angewendete Aktionen**: Baum nach Kategorie, mit allen Elementen, die angewendet wurden
- **Ausgeschlossene Aktionen**: Baum mit allen Elementen, die gefiltert oder übersprungen wurden

Ein Doppelklick auf einen Knoten öffnet den zugehörigen Logeintrag.

### Schnellfilter

Der Schnellfilter oben (z. B. **Netzlaufwerke**) zeigt in der Tabelle **Alle Einträge** nur die Einträge dieses Bereichs.

---

➡️ Weiter: [[Agent-Einstellungen|Agent-Einstellungen]]

---

## 🇬🇧 English

The analyzer assigns each entry to an area. The areas **Applications (Anwendungen)**, **Network drives (Netzlaufwerke)**, **File system (Dateisystem)** and **External tasks (Externe Aufgaben)** each have their own tab. The assignment uses the area names in the log.

### Layout of an area tab

The table of elements is at the top. The individual actions of the selected element are shown below.

| Column | Meaning |
|---|---|
| **Element** | Name of the element (e.g. application, drive, file) |
| **Id** | Identifier from the log, if present |
| **Status** | Status of the element, see [[GUI usage|GUI-Bedienung]] |
| **Fehler** (errors) | Number of errors of the element |
| **Warnungen** (warnings) | Number of warnings of the element |
| **Gefiltert** (filtered) | Number of filter hits for the element |
| **Zugewiesen** (assigned) | Assigned items from the log (short list) |
| **Einträge** (entries) | Number of log entries for this element |

The detail table below shows, per action, the columns line, time, level, status and message. This shows what was created or executed and where an error occurred.

### Applied and excluded actions

- **Applied actions (Angewendete Aktionen)**: tree by category, with all elements that were applied
- **Excluded actions (Ausgeschlossene Aktionen)**: tree with all elements that were filtered or skipped

Double-clicking a node opens its log entry.

### Quick filter

The quick filter at the top (e.g. **Netzlaufwerke**) limits the **Alle Einträge** (all entries) table to the entries of that area.

---

➡️ Next: [[Agent settings|Agent-Einstellungen]]
