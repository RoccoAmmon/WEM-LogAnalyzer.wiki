# 📊 WEM-LogAnalyzer - Wiki

> 🇩🇪 [Deutsch](#-deutsch) | 🇬🇧 [English](#-english)

---

## 🇩🇪 Deutsch

Willkommen im Wiki des **WEM-LogAnalyzer**. Dieses PowerShell-Skript wertet Citrix WEM Agent-Logs (`*_wem.log`) mit einer grafischen Oberfläche aus. Es zeigt pro WEM-Funktion, welche Aktionen angewendet oder ausgeschlossen wurden, und wo Fehler und Warnungen auftreten.

**Sprache:** Die Oberfläche ist auf Deutsch. Die Namen der WEM-Funktionen werden aus dem Log übernommen.

---

### 📚 Inhaltsverzeichnis

#### Erste Schritte
- [[Installation & Voraussetzungen|Installation]]
- [[Schnellstart|Schnellstart]]
- [[Bedienung der GUI|GUI-Bedienung]]

#### Auswertung im Detail
- [[Ansichten je WEM-Funktion|WEM-Funktionen]]
- [[Agent-Einstellungen|Agent-Einstellungen]]

#### Konfiguration & Betrieb
- [[Konfiguration & Pfade|Konfiguration]]
- [[Export: HTML & CSV|Export]]

#### Referenz
- [[Architektur & Aufbau|Architektur]]
- [[Troubleshooting|Troubleshooting]]
- [[FAQ|FAQ]]
- [[Changelog|Changelog]]

---

### 🎯 Übersicht

| Eigenschaft | Wert |
|---|---|
| **Version** | 1.0.0 |
| **Eingabe** | Citrix WEM Agent-Log (`*.log`, `*_wem.log`) |
| **PowerShell** | 5.1+ |
| **Plattform** | Windows 10/11, Windows Server |
| **Lizenz** | MIT |

---

### 🚀 Quicklinks

```powershell
# GUI starten
.\WEM-LogAnalyzer.ps1

# GUI mit direkt geöffnetem Log
.\WEM-LogAnalyzer.ps1 -LogPath 'C:\Logs\Max.Mustermann_wem.log'
```

---

## 🇬🇧 English

Welcome to the wiki of the **WEM-LogAnalyzer**. This PowerShell script analyzes Citrix WEM agent logs (`*_wem.log`) with a graphical user interface. For each WEM function it shows which actions were applied or excluded, and where errors and warnings occur.

**Language:** The interface is in German. The names of the WEM functions are taken from the log.

---

### 📚 Table of Contents

#### Getting Started
- [[Installation & Voraussetzungen|Installation]]
- [[Schnellstart|Schnellstart]]
- [[Bedienung der GUI|GUI-Bedienung]]

#### Analysis in Detail
- [[Ansichten je WEM-Funktion|WEM-Funktionen]]
- [[Agent-Einstellungen|Agent-Einstellungen]]

#### Configuration & Operations
- [[Konfiguration & Pfade|Konfiguration]]
- [[Export: HTML & CSV|Export]]

#### Reference
- [[Architektur & Aufbau|Architektur]]
- [[Troubleshooting|Troubleshooting]]
- [[FAQ|FAQ]]
- [[Changelog|Changelog]]

---

### 🎯 Overview

| Property | Value |
|---|---|
| **Version** | 1.0.0 |
| **Input** | Citrix WEM agent log (`*.log`, `*_wem.log`) |
| **PowerShell** | 5.1+ |
| **Platform** | Windows 10/11, Windows Server |
| **License** | MIT |

---

### 🚀 Quick Links

```powershell
# Start the GUI
.\WEM-LogAnalyzer.ps1

# GUI with a log opened directly
.\WEM-LogAnalyzer.ps1 -LogPath 'C:\Logs\Max.Mustermann_wem.log'
```

