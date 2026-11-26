# Schnellstart

> 🇩🇪 [Deutsch](#-deutsch) | 🇬🇧 [English](#-english)

---

## 🇩🇪 Deutsch

### In 4 Schritten zur ersten Auswertung

#### 1. Skript starten
```powershell
.\WEM-LogAnalyzer.ps1
```

#### 2. Log laden
Es gibt drei Wege:

| Weg | Vorgehen |
|---|---|
| **Automatisch** | Schaltfläche „Automatisch laden“ lädt die Datei unter `$script:AutoLogPath` (Standard `D:\WEMLog\%username%.log`). Fehlt sie, erscheint ein Hinweis und ein Dateidialog |
| **Auswahlfeld** | Oben bei „Gefundene Logs“ eine `*_wem.log`-Datei aus der Freigabe wählen. Die Auswahl lädt die Datei sofort |
| **Dialog** | Über die Schaltfläche zum Öffnen eine beliebige Logdatei wählen |

#### 3. Ergebnis prüfen
- **Übersicht**: Kennzahlen des Laufs, Einstieg für die Fehlersuche
- **Fehler und Warnungen**: alle auffälligen Einträge
- **Anwendungen / Netzlaufwerke / Dateisystem / Externe Aufgaben**: was je WEM-Funktion angelegt, geändert oder fehlgeschlagen ist

#### 4. Details ansehen
Doppelklick auf einen Eintrag öffnet das Detailfenster mit der vollständigen Meldung. Mit der Suche lassen sich Einträge zu einem Benutzer, Pfad oder Fehlertext finden.

### Export

Über die Export-Funktion wird ein HTML-Bericht oder eine CSV-Datei erstellt. Details: [[Export: HTML & CSV|Export]]

---

➡️ Weiter: [[Bedienung der GUI|GUI-Bedienung]]

---

## 🇬🇧 English

### First analysis in 4 steps

#### 1. Start the script
```powershell
.\WEM-LogAnalyzer.ps1
```

#### 2. Load a log
There are three ways:

| Way | Procedure |
|---|---|
| **Automatic** | The "Automatisch laden" (auto load) button loads the file at `$script:AutoLogPath` (default `D:\WEMLog\%username%.log`). If it is missing, a message and a file dialog appear |
| **Drop-down** | Select a `*_wem.log` file from the share under "Gefundene Logs" (found logs). The selection loads the file immediately |
| **Dialog** | Use the open button to pick any log file |

#### 3. Check the result
- **Overview (Übersicht)**: key figures of the run, starting point for error analysis
- **Errors and warnings (Fehler und Warnungen)**: all conspicuous entries
- **Applications / Network drives / File system / External tasks**: what was created, changed or failed per WEM function

#### 4. View details
Double-click an entry to open the detail window with the full message. Use the search to find entries by user, path or error text.

### Export

The export function creates an HTML report or a CSV file. Details: [[Export: HTML & CSV|Export]]

---

➡️ Next: [[GUI-Bedienung|GUI-Bedienung]]
