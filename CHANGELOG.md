## [1.2.7] - 2026-12-08

### Hinzugefügt
- **Status-Vorlagen-Untermenü** (`StatusPreset`, `StatusPresets`, `ActivePresetName`, `SelectStatusPreset()`, `RebuildPresetSubmenu()`) ergänzt: Verwaltet Status-Vorlagen mit `Name`, `Details` und `State` in `config.json` (inklusive *Standard*, *Convoy / Tour*, *Chill / Lounge* und *AFK*) und ermöglicht den direkten Wechsel im Tray-Menü unter **Status-Vorlage**.
- **Konfigurations-Backup, Export & Import** (`CreateConfigBackupInternal()`, `BackupConfigFile()`, `ExportConfigFile()`, `ImportConfigFile()`) ergänzt: Erstellt Zeitstempel-Backups in `%LocalAppData%\420-clan-rpc\backups\config-backup-JJJJMMTT-HHmmss.json` und erlaubt das Exportieren sowie Importieren von `config.json`-Dateien inklusive Sicherheitsabfrage und automatischem Vorab-Backup.
- **Konfigurationsmodell-Synchronisation** (`ApplyConfigModel()`, `BuildConfigModel()`, `NormalizePresets()`) ergänzt: Validiert und normalisiert Vorlagen beim Laden, Speichern, Neuladen und Importieren.

### Geändert
- **Konfigurations-Reset** (`ResetConfigToDefaults()`) legt vor dem Zurücksetzen automatisch ein Konfigurations-Backup an.
- **Statusübersicht** (`BuildStatusSummary()`) um die aktuell gewählte Status-Vorlage (`Aktive Status-Vorlage`) ergänzt.
