# Konfiguration & Pfade

> 🇩🇪 [Deutsch](#-deutsch) | 🇬🇧 [English](#-english)

---

## 🇩🇪 Deutsch

Der Analyzer wird über wenige Variablen am Anfang des Skripts und einen Parameter konfiguriert.

### Variablen am Skriptanfang

| Variable | Standard | Bedeutung |
|---|---|---|
| `$script:AutoLogPath` | `D:\WEMLog\%username%.log` | Datei, die die Schaltfläche „Automatisch laden“ öffnet. `%username%` wird durch den Benutzernamen ersetzt |
| `$script:WemLogShare` | `\\FILESERVER\WEMLog$` | Freigabe mit den `*_wem.log`-Dateien für das Auswahlfeld „Gefundene Logs“ |

Anpassen z. B. mit einem Editor. Die Werte stehen direkt am Anfang der Datei, in den ersten Zeilen.

```powershell
$script:AutoLogPath = 'D:\WEMLog\%username%.log'
$script:WemLogShare = '\\MeinServer\WEMLog$'
```

> Der Platzhalter `\\FILESERVER\WEMLog$` ist in der öffentlichen Fassung gesetzt und muss an die eigene Umgebung angepasst werden.

### Parameter

| Parameter | Beispiel | Wirkung |
|---|---|---|
| `-LogPath` | `.\WEM-LogAnalyzer.ps1 -LogPath "C:\Logs\user_wem.log"` | Öffnet die angegebene Datei direkt beim Start |

### Startverhalten

- Ohne `-LogPath` startet die GUI leer. Die Datei wird per Schaltfläche oder Auswahlfeld geladen.
- Ist das Skript nicht im STA-Modus, startet es sich selbst mit `powershell.exe -STA` neu. Die Parameter werden dabei übernommen.

### Sprache und Anzeige

Die Oberfläche und die Bezeichnungen sind auf Deutsch. Die Spaltennamen entsprechen den Feldern, die der Analyzer aus dem Log erzeugt.

---

➡️ Weiter: [[Export: HTML & CSV|Export]]

---

## 🇬🇧 English

The analyzer is configured with a few variables at the top of the script and one parameter.

### Variables at the top of the script

| Variable | Default | Meaning |
|---|---|---|
| `$script:AutoLogPath` | `D:\WEMLog\%username%.log` | File opened by the "Automatisch laden" (auto load) button. `%username%` is replaced by the user name |
| `$script:WemLogShare` | `\\FILESERVER\WEMLog$` | Share with the `*_wem.log` files for the "Gefundene Logs" (found logs) drop-down |

Adjust them in any editor. The values are in the first lines of the file.

```powershell
$script:AutoLogPath = 'D:\WEMLog\%username%.log'
$script:WemLogShare = '\\MyServer\WEMLog$'
```

> The placeholder `\\FILESERVER\WEMLog$` is set in the public version and must be replaced with your own environment.

### Parameter

| Parameter | Example | Effect |
|---|---|---|
| `-LogPath` | `.\WEM-LogAnalyzer.ps1 -LogPath "C:\Logs\user_wem.log"` | Opens the given file directly at startup |

### Startup behaviour

- Without `-LogPath` the GUI starts empty. Load a file with a button or the drop-down.
- If the script is not running in STA mode, it restarts itself with `powershell.exe -STA`. The parameters are passed on.

### Language and display

The interface and labels are in German. Column names match the fields the analyzer builds from the log.

---

➡️ Next: [[Export: HTML & CSV|Export]]
