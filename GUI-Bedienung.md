# GUI-Bedienung

> 🇩🇪 [Deutsch](#-deutsch) | 🇬🇧 [English](#-english)

---

## 🇩🇪 Deutsch

### Kopfzeile

| Bereich | Funktion |
|---|---|
| **Lauf-Auswahl** | Bei mehreren Aktualisierungsläufen (Refresh) im Log einen Lauf wählen. Der Eintrag zeigt Startzeit, Anzahl Einträge und Anzahl Warnungen/Fehler |
| **Gefundene Logs** | Auswahlfeld mit den gefundenen Log-Dateien. Die Schaltfläche „Aktualisieren“ liest die Liste neu |
| **Suche** | Freitext. Durchsucht bei den Einträgen Meldung, Klasse und Name, bei den Baumansichten die Aktionen und Elemente |
| **Schnellfilter** | Alle, Probleme (ohne reine Event-Einträge), Nur Fehler, sowie je eine Schaltfläche pro Bereich (Anwendungen, Netzlaufwerke, Dateisystem, Externe Aufgaben, Filter, Event-Trigger) |
| **Statusleiste** | Zeigt den Ladezustand und Rückmeldungen, z. B. „Exportiert: …“ |

### Registerkarten

| Registerkarte | Inhalt |
|---|---|
| **Übersicht** | Zusammenfassung des geladenen Laufs |
| **Fehler und Warnungen** | Alle Einträge mit Fehler- oder Warnstatus, mit Ursache und Kontext |
| **Fehler-Ursachen** | Fehler nach Ursache gruppiert, mit Anzahl, betroffenen Bereichen und Elementen, erster Zeile und Erklärung |
| **Anwendungen**, **Netzlaufwerke**, **Dateisystem**, **Externe Aufgaben** | Je WEM-Funktion eine Registerkarte, siehe [[Ansichten je WEM-Funktion|WEM-Funktionen]] |
| **Angewendete Aktionen** | Baumansicht der Aktionen, die angewendet wurden |
| **Ausgeschlossene Aktionen** | Baumansicht der Aktionen, die gefiltert oder übersprungen wurden |
| **Filter** | Filter aus dem Log mit Typ, Id, Name, letztem Ergebnis, Anzahl True/False und letzter Zeile |
| **Event-Trigger** | Trigger mit Id, Name, Status, Aktion und Zeile |
| **Agent-Einstellungen** | Konfigurationswerte des Agents, siehe [[Agent-Einstellungen|Agent-Einstellungen]] |
| **Bereiche und Zeitleiste** | Ablaufphasen mit Start, Dauer, Status, Anzahl Einträge, Warnungen und Fehlern. Unten die Einträge der gewählten Phase |
| **Alle Einträge** | Vollständige Logliste mit Zeile, Zeit, Ebene, Bereich, Klasse, Methode und Meldung |
| **Vergleich** | Gegenüberstellung zweier geladener Logs (siehe unten) |

### Status

**Elemente** (Spalte Status in den Bereichs-Registerkarten):

| Status | Bedeutung |
|---|---|
| **Angewendet** | Mindestens eine Aktion wurde ausgeführt |
| **Fehler** | Ein Fehler oder eine fehlgeschlagene Aktion ist vorhanden |
| **Gefiltert** | Ein Filter hat das Element ausgeschlossen |
| **Entfernt** | Das Element wurde entfernt |
| **Bereits ausgeführt** | Das Element war im aktuellen Lauf schon erledigt |
| **Übersprungen** | Die Aktion wurde nicht ausgeführt |
| **Verarbeitet** | Das Element wurde verarbeitet, ohne Aktion |
| **Zugewiesen, nicht verarbeitet** | Das Element ist dem Benutzer zugewiesen, wurde aber nicht verarbeitet |

**Aktionen** (Einträge in den Baumansichten und in der Detailtabelle):

| Zustand | Bedeutung |
|---|---|
| **OK** | Aktion erfolgreich |
| **Warnung** | Aktion mit Warnung |
| **Fehler** | Exception oder „Target not found“ |
| **Bereits ausgeführt** | Aktion war schon erledigt |
| **Übersprungen** | Nur bei Anmeldung (nicht bei Refresh) oder „Skipping execution“ |

### Bedienung

- **Doppelklick** auf einen Eintrag in der Tabelle öffnet das Detailfenster. In den Baumansichten öffnet ein Doppelklick auf einen Knoten den Eintrag ebenfalls.
- In den Bereichs-Registerkarten zeigt die Auswahl eines Elements unten die Einzelaktionen mit Zustand, Zeile und Meldung.
- **Vergleich**: Zwei Logs laden und die Registerkarte öffnen. Pro Element steht Status und Fehleranzahl von A und B nebeneinander. Die Spalte **Vergleich** zeigt `gleich`, `geändert`, `nur in A` oder `nur in B`. Gleiche Elemente stehen am Ende.

---

➡️ Weiter: [[Ansichten je WEM-Funktion|WEM-Funktionen]]

---

## 🇬🇧 English

### Header bar

| Area | Function |
|---|---|
| **Run selection** | If the log contains several refresh runs, pick one. The entry shows start time, number of entries and number of warnings/errors |
| **Found logs (Gefundene Logs)** | Drop-down with the log files found. The "Aktualisieren" (refresh) button rereads the list |
| **Search (Suche)** | Free text. Searches message, class and name in the entry views, and actions and elements in the tree views |
| **Quick filter** | All, Probleme (problems, without pure event entries), Nur Fehler (errors only), plus one button per area (Anwendungen, Netzlaufwerke, Dateisystem, Externe Aufgaben, Filter, Event-Trigger) |
| **Status bar** | Shows load state and messages, e.g. "Exportiert: …" (exported) |

### Tabs

| Tab | Content |
|---|---|
| **Übersicht** (overview) | Summary of the loaded run |
| **Fehler und Warnungen** (errors and warnings) | All entries with error or warning status, with cause and context |
| **Fehler-Ursachen** (error causes) | Errors grouped by cause, with count, affected areas and elements, first line and explanation |
| **Anwendungen**, **Netzlaufwerke**, **Dateisystem**, **Externe Aufgaben** | One tab per WEM function, see [[Views per WEM function|WEM-Funktionen]] |
| **Angewendete Aktionen** (applied actions) | Tree view of the actions that were applied |
| **Ausgeschlossene Aktionen** (excluded actions) | Tree view of the actions that were filtered or skipped |
| **Filter** | Filters from the log with type, id, name, last result, count true/false and last line |
| **Event-Trigger** | Triggers with id, name, state, action and line |
| **Agent-Einstellungen** (agent settings) | Agent configuration values, see [[Agent settings|Agent-Einstellungen]] |
| **Bereiche und Zeitleiste** (areas and timeline) | Processing phases with start, duration, status, number of entries, warnings and errors. Below: the entries of the selected phase |
| **Alle Einträge** (all entries) | Complete log list with line, time, level, area, class, method and message |
| **Vergleich** (comparison) | Side-by-side comparison of two loaded logs (see below) |

### Status

**Elements** (column Status in the area tabs):

| Status | Meaning |
|---|---|
| **Angewendet** (applied) | At least one action was executed |
| **Fehler** (error) | An error or failed action exists |
| **Gefiltert** (filtered) | A filter excluded the element |
| **Entfernt** (removed) | The element was removed |
| **Bereits ausgeführt** (already run) | The element was already completed in the current run |
| **Übersprungen** (skipped) | The action was not executed |
| **Verarbeitet** (processed) | The element was processed without an action |
| **Zugewiesen, nicht verarbeitet** (assigned, not processed) | The element is assigned to the user but was not processed |

**Actions** (entries in the tree views and the detail table):

| State | Meaning |
|---|---|
| **OK** | Action succeeded |
| **Warnung** (warning) | Action with a warning |
| **Fehler** (error) | Exception or "Target not found" |
| **Bereits ausgeführt** (already run) | Action was already completed |
| **Übersprungen** (skipped) | "Nur bei Anmeldung (nicht bei Refresh)" (logon only, not at refresh) or "Skipping execution" |

### Usage

- **Double-click** an entry in a table to open the detail window. In the tree views, double-clicking a node opens its entry as well.
- In the area tabs, selecting an element shows its individual actions below with state, line and message.
- **Comparison**: load two logs and open the tab. For each element, status and error count of A and B are shown side by side. The column **Vergleich** (comparison) shows `gleich` (equal), `geändert` (changed), `nur in A` or `nur in B`. Equal elements are listed last.

---

➡️ Next: [[Views per WEM function|WEM-Funktionen]]
