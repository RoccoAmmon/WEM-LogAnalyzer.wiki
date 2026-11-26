# Agent-Einstellungen

> 🇩🇪 [Deutsch](#-deutsch) | 🇬🇧 [English](#-english)

---

## 🇩🇪 Deutsch

Der WEM-Agent schreibt beim Start seine Konfiguration in das Log. Der Analyzer liest diese Werte aus und zeigt sie auf der Registerkarte **Agent-Einstellungen** an.

### Kategorien

| Kategorie (Anzeige) | Quelle im Log | Inhalt |
|---|---|---|
| **Start-Information** | `LogAgentStartupValues` | Startwerte des Agents |
| **Agent-Optionen** | `LogOptionState` | Optionszustände des Agents |
| **Erweiterte Optionen** | `LogAdvancedOptions` | Erweiterte Einstellungen des Agents |
| **Spezialordner** | `LogAgentSpecialFolders` | Spezialordner des Agents |

### Spalten

| Spalte | Bedeutung |
|---|---|
| **Zeile** | Zeilennummer im Log |
| **Zeit** | Zeitstempel des Eintrags |
| **Kategorie** | Eine der vier Kategorien oben |
| **Einstellung** | Name der Einstellung |
| **Wert** | Wert der Einstellung |

Einstellungen ohne Wert (z. B. `Broker Service Name ->`) werden trotzdem angezeigt. So ist sichtbar, dass sie leer sind.

### Nutzen

- Prüfen, ob der Agent die erwartete Konfiguration verwendet
- Konfigurationen zweier Logs vergleichen, z. B. zwischen Benutzern oder Hosts
- Leere Werte finden, die zu Fehlern in den Bereichen führen können

---

➡️ Weiter: [[Konfiguration & Pfade|Konfiguration]]

---

## 🇬🇧 English

When the WEM agent starts, it writes its configuration to the log. The analyzer reads these values and shows them on the **Agent-Einstellungen (agent settings)** tab.

### Categories

| Category (display) | Source in the log | Content |
|---|---|---|
| **Start-Information** (startup information) | `LogAgentStartupValues` | Startup values of the agent |
| **Agent-Optionen** (agent options) | `LogOptionState` | Option states of the agent |
| **Erweiterte Optionen** (advanced options) | `LogAdvancedOptions` | Advanced agent settings |
| **Spezialordner** (special folders) | `LogAgentSpecialFolders` | Special folders of the agent |

### Columns

| Column | Meaning |
|---|---|
| **Zeile** (line) | Line number in the log |
| **Zeit** (time) | Timestamp of the entry |
| **Kategorie** (category) | One of the four categories above |
| **Einstellung** (setting) | Name of the setting |
| **Wert** (value) | Value of the setting |

Settings without a value (e.g. `Broker Service Name ->`) are still shown. This makes it visible that they are empty.

### Use

- Check whether the agent uses the expected configuration
- Compare the configuration of two logs, e.g. between users or hosts
- Find empty values that can lead to errors in the areas

---

➡️ Next: [[Configuration & Paths|Konfiguration]]
