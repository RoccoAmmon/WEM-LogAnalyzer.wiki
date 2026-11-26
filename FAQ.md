# FAQ

> 🇩🇪 [Deutsch](#-deutsch) | 🇬🇧 [English](#-english)

---

## 🇩🇪 Deutsch

### Verändert der Analyzer die WEM-Logs?

Nein. Die Logdatei wird nur gelesen. Geschrieben wird ausschließlich die Exportdatei, die man beim Export selbst wählt.

### Welche WEM-Versionen werden unterstützt?

Die Erkennung basiert auf Meldungsmustern im Log. Getestet wurde mit einem eigenen Testlog. Andere Versionen können abweichende Meldungen schreiben. Dann fehlen Einträge oder werden falsch zugeordnet.

### Warum zeigt der Export weniger Einträge als das Log?

Der Export übernimmt die aktuell sichtbaren Einträge aus **Alle Einträge**. Schnellfilter, Suche und die Option zu dynamischen Einträgen wirken also auch auf den Export.

### Warum ist eine WEM-Funktion leer?

Das Log enthält keine Einträge zu dieser Funktion. Die Registerkarte **Alle Einträge** zeigt, welche Bereiche im Log vorkommen.

### Wo landen die Exporte?

Der Speichern-Dialog öffnet im Ordner der geladenen Logdatei. Der Dateiname ist vorgeschlagen, kann aber geändert werden.

### Kann ich mehrere Logs gleichzeitig auswerten?

Die Lauf-Auswahl wertet mehrere Aktualisierungsläufe innerhalb eines Logs aus. Für den Vergleich zweier Logs gibt es die Registerkarte **Vergleich**.

### Wo melde ich Fehler oder Wünsche?

Im [GitHub-Repository](https://github.com/RoccoAmmon/WEM-LogAnalyzer/issues) als Issue. Dabei keine echten Namen oder Pfade aus der eigenen Umgebung veröffentlichen.

---

➡️ Zurück: [[Home|Home]]

---

## 🇬🇧 English

### Does the analyzer change the WEM logs?

No. The log file is only read. The only file written is the export file that you choose when exporting.

### Which WEM versions are supported?

Recognition is based on message patterns in the log. Testing was done with an own test log. Other versions may write different messages. Then entries can be missing or assigned to the wrong area.

### Why does the export show fewer entries than the log?

The export takes the entries currently visible in **Alle Einträge** (all entries). Quick filters, search and the option for dynamic entries also apply to the export.

### Why is a WEM function empty?

The log contains no entries for this function. The **Alle Einträge** (all entries) tab shows which areas occur in the log.

### Where are the exports saved?

The save dialog opens in the folder of the loaded log file. The file name is suggested but can be changed.

### Can I analyse several logs at once?

The run selector analyses several refresh runs within one log. To compare two logs, use the **Vergleich** (comparison) tab.

### Where do I report bugs or request features?

As an issue in the [GitHub repository](https://github.com/RoccoAmmon/WEM-LogAnalyzer/issues). Do not publish real names or paths from your own environment.

---

➡️ Back: [[Home|Home]]
