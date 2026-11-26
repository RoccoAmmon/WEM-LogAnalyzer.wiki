# Troubleshooting

> 🇩🇪 [Deutsch](#-deutsch) | 🇬🇧 [English](#-english)

---

## 🇩🇪 Deutsch

### Skript startet nicht: „nicht digital signiert“

Die Ausführungsrichtlinie blockiert Skripte von Netzlaufwerken oder UNC-Pfaden. Prüfen mit:

```powershell
Get-ExecutionPolicy -List
```

Ist die Richtlinie per Gruppenrichtlinie (`MachinePolicy`) gesetzt, lässt sie sich nicht mit `Set-ExecutionPolicy` umgehen. Lösungen:

1. Skript lokal kopieren und die Sperrmarkierung entfernen:
   ```powershell
   Copy-Item "\\Server\Share\WEM-LogAnalyzer.ps1" "C:\Tools\WEM-LogAnalyzer.ps1"
   Unblock-File "C:\Tools\WEM-LogAnalyzer.ps1"
   ```
2. Ein Start mit `-ExecutionPolicy Bypass` nur, wenn das durch die Richtlinien der Organisation erlaubt ist.

Details: [[Installation|Installation]].

### Hinweis: „Share nicht erreichbar“ oder „Share nicht lesbar“

Die Freigabe aus `$script:WemLogShare` ist nicht erreichbar oder der Benutzer hat kein Leserecht. Pfad und Berechtigung prüfen. Die Meldung steht in der Statusleiste.

### Hinweis: „Automatisch zu ladende Datei nicht gefunden“

Die Datei unter `$script:AutoLogPath` fehlt. Der Analyzer zeigt die Meldung und öffnet einen Dateidialog. Pfad anpassen oder Datei wählen. Siehe [[Konfiguration & Pfade|Konfiguration]].

### Hinweis: „Keine WEM-Einträge in der Datei gefunden.“

Die Datei enthält keine erkennbaren WEM-Meldungen. Häufige Ursachen: Es ist keine `*_wem.log`-Datei, oder die Datei ist leer.

### Leere Registerkarten

Eine Registerkarte ist leer, wenn das Log zu dieser Funktion keine Einträge enthält. Ein Blick auf **Alle Einträge** zeigt, ob es Meldungen zu dem Bereich gibt. Ein aktiver Schnellfilter oder eine Suche kann die Anzeige ebenfalls leeren.

### Lange Ladezeit

Große Logs brauchen Zeit. Ein Testlog benötigte in der Entwicklungsfassung etwa 3,3 s zum Parsen und 4,8 s zur Analyse. Bei Bedarf nur das benötigte Log laden und den Lauf über die Lauf-Auswahl eingrenzen.

### Fehler melden

Bitte einen Issue im [GitHub-Repository](https://github.com/RoccoAmmon/WEM-LogAnalyzer/issues) anlegen. Dabei keine echten Benutzer-, Server- oder Domainnamen veröffentlichen.

---

➡️ Weiter: [[FAQ|FAQ]]

---

## 🇬🇧 English

### Script does not start: "not digitally signed"

The execution policy blocks scripts from network drives or UNC paths. Check with:

```powershell
Get-ExecutionPolicy -List
```

If the policy is set by Group Policy (`MachinePolicy`), `Set-ExecutionPolicy` cannot override it. Options:

1. Copy the script locally and remove the block mark:
   ```powershell
   Copy-Item "\\Server\Share\WEM-LogAnalyzer.ps1" "C:\Tools\WEM-LogAnalyzer.ps1"
   Unblock-File "C:\Tools\WEM-LogAnalyzer.ps1"
   ```
2. Start with `-ExecutionPolicy Bypass` only if your organisation's policies allow it.

Details: [[Installation|Installation]].

### Message: "Share nicht erreichbar" (share not reachable) or "Share nicht lesbar" (share not readable)

The share from `$script:WemLogShare` cannot be reached, or the user has no read permission. Check the path and permissions. The message appears in the status bar.

### Message: "Automatisch zu ladende Datei nicht gefunden" (file for auto load not found)

The file at `$script:AutoLogPath` is missing. The analyzer shows the message and opens a file dialog. Adjust the path or pick a file. See [[Configuration & Paths|Konfiguration]].

### Message: "Keine WEM-Einträge in der Datei gefunden." (no WEM entries found in the file)

The file contains no recognisable WEM messages. Common causes: it is not a `*_wem.log` file, or the file is empty.

### Empty tabs

A tab is empty if the log contains no entries for that function. **Alle Einträge** (all entries) shows whether there are messages for the area. An active quick filter or search can also empty the view.

### Slow loading

Large logs take time. On a test log, the development version needed about 3.3 s for parsing and 4.8 s for analysis. If needed, load only the required log and narrow the run with the run selector.

### Report a bug

Please open an issue in the [GitHub repository](https://github.com/RoccoAmmon/WEM-LogAnalyzer/issues). Do not publish real user, server or domain names.

---

➡️ Next: [[FAQ|FAQ]]
