# Installation

> 🇩🇪 [Deutsch](#-deutsch) | 🇬🇧 [English](#-english)

---

## 🇩🇪 Deutsch

### Voraussetzungen

- Windows 10/11 oder Windows Server mit PowerShell 5.1 oder neuer
- Zugriff auf die WEM-Agent-Logdatei (`*.log`)
- Für die Auswahl aus einer Freigabe: Lesezugriff auf den Ordner mit den `*_wem.log`-Dateien
- Keine Module, keine Abhängigkeiten

### Skript beziehen

```powershell
git clone https://github.com/RoccoAmmon/WEM-LogAnalyzer.git
cd WEM-LogAnalyzer
```

Alternativ die Datei `WEM-LogAnalyzer.ps1` aus dem [neuesten Release](https://github.com/RoccoAmmon/WEM-LogAnalyzer/releases) herunterladen.

### Ausführungsrichtlinie und Netzlaufwerke

Liegt das Skript auf einem Netzlaufwerk oder in einer UNC-Freigabe (`\\server\share`), blockiert Windows es häufig mit der Meldung „ist nicht digital signiert“. Die Lösung:

```powershell
# Lokal kopieren
Copy-Item '\\server\share\WEM-LogAnalyzer.ps1' 'C:\Tools\WEM-LogAnalyzer.ps1'

# Sperre (Zone-Markierung) entfernen
Unblock-File 'C:\Tools\WEM-LogAnalyzer.ps1'
```

Ist die Richtlinie per GPO gesetzt (`Get-ExecutionPolicy -List` zeigt `MachinePolicy`), lässt sie sich nicht mit `Set-ExecutionPolicy` oder `-Scope Process` überschreiben. Dann hilft nur ein lokaler Pfad oder ein Aufruf mit `-ExecutionPolicy Bypass` durch die zuständige Administration.

---

➡️ Weiter: [[Schnellstart|Schnellstart]]

---

## 🇬🇧 English

### Requirements

- Windows 10/11 or Windows Server with PowerShell 5.1 or newer
- Access to the WEM agent log file (`*.log`)
- For selection from a share: read access to the folder containing the `*_wem.log` files
- No modules, no dependencies

### Get the script

```powershell
git clone https://github.com/RoccoAmmon/WEM-LogAnalyzer.git
cd WEM-LogAnalyzer
```

Alternatively, download `WEM-LogAnalyzer.ps1` from the [latest release](https://github.com/RoccoAmmon/WEM-LogAnalyzer/releases).

### Execution policy and network drives

If the script lives on a network drive or UNC share (`\\server\share`), Windows often blocks it with the message "not digitally signed". The fix:

```powershell
# Copy locally
Copy-Item '\\server\share\WEM-LogAnalyzer.ps1' 'C:\Tools\WEM-LogAnalyzer.ps1'

# Remove the block (zone marker)
Unblock-File 'C:\Tools\WEM-LogAnalyzer.ps1'
```

If the policy is set by GPO (`Get-ExecutionPolicy -List` shows `MachinePolicy`), `Set-ExecutionPolicy` or `-Scope Process` cannot override it. Then only a local path or a call with `-ExecutionPolicy Bypass` approved by your administration helps.

---

➡️ Next: [[Schnellstart|Schnellstart]]
