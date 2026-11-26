# Architektur

> 🇩🇪 [Deutsch](#-deutsch) | 🇬🇧 [English](#-english)

---

## 🇩🇪 Deutsch

Der WEM-LogAnalyzer ist ein einzelnes PowerShell-Skript mit WinForms-Oberfläche. Es sind keine Module und keine Installation nötig.

### Ablauf

| Schritt | Funktion | Aufgabe |
|---|---|---|
| 1. Einlesen | `Import-WemLogFile` | Liest die Datei (UTF-8) und startet die Analyse |
| 2. Analyse | `Get-WemAnalysis` | Erkennt Läufe, Einträge, Elemente, Aktionen, Filter, Trigger, Phasen und Einstellungen |
| 3. Anzeige | `Start-WemGui` / `New-WemForm` | Baut die Registerkarten und Tabellen auf |
| 4. Export | `Export-WemHtml`, `Invoke-WemExport` | Erzeugt HTML-Bericht und CSV |

### Analyse

- Jeder Logeintrag wird einer Ebene (Event, Warning, Exception) und einem Bereich zugeordnet
- Die Bereiche und die Elemente werden über Muster in den Meldungen erkannt
- Die Ergebnisse liegen als Objekte im Speicher. Die GUI-Tabellen werden daraus befüllt
- Die Einstellungen werden aus den Zeilen `LogAgentStartupValues`, `LogOptionState`, `LogAdvancedOptions` und `LogAgentSpecialFolders` gelesen

### Performance

Bei einem Testlog lag die Verarbeitung in der Entwicklungsfassung bei rund 6,2 s für das Parsen und 21,5 s für die Analyse. Nach der Optimierung sind es rund 3,3 s und 4,8 s. Die Werte hängen von Dateigröße und Rechner ab.

---

➡️ Weiter: [[Troubleshooting|Troubleshooting]]

---

## 🇬🇧 English

The WEM-LogAnalyzer is a single PowerShell script with a WinForms interface. No modules and no installation are required.

### Flow

| Step | Function | Task |
|---|---|---|
| 1. Read | `Import-WemLogFile` | Reads the file (UTF-8) and starts the analysis |
| 2. Analyse | `Get-WemAnalysis` | Detects runs, entries, elements, actions, filters, triggers, phases and settings |
| 3. Display | `Start-WemGui` / `New-WemForm` | Builds the tabs and tables |
| 4. Export | `Export-WemHtml`, `Invoke-WemExport` | Creates the HTML report and the CSV |

### Analysis

- Each log entry is assigned to a level (Event, Warning, Exception) and an area
- Areas and elements are detected by patterns in the messages
- The results are kept as objects in memory. The GUI tables are filled from them
- The settings are read from the lines `LogAgentStartupValues`, `LogOptionState`, `LogAdvancedOptions` and `LogAgentSpecialFolders`

### Performance

On a test log, the development version took about 6.2 s for parsing and 21.5 s for analysis. After optimisation it takes about 3.3 s and 4.8 s. The values depend on file size and computer.

---

➡️ Next: [[Troubleshooting|Troubleshooting]]
