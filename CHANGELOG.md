## [1.2.8] - 2026-12-09

### Hinzugefügt
- **Status-Vorlagen-Editor** (`PresetEditorForm`, `EditCurrentStatusPreset()`, `CreateNewStatusPreset()`) ergänzt: Ermöglicht das Bearbeiten der aktiven Vorlage, das Anlegen neuer eigener Vorlagen sowie das Löschen zusätzlicher Vorlagen direkt über das Untermenü **Status-Vorlage** (`Aktuelle Vorlage bearbeiten...`, `Neue Vorlage anlegen...`).
- **Automatische Konfigurations-Backup-Retention** (`MaxConfigBackups = 15`, `EnforceConfigBackupRetention()`) ergänzt: Begrenzt die Dateien in `%LocalAppData%\420-clan-rpc\backups` auf die neuesten 15 `config-backup-*.json`-Sicherungen beim Erstellen neuer Backups sowie beim Programmstart.

### Geändert
- **Statusübersicht** (`BuildStatusSummary()`, `GetLatestConfigBackupSummary()`) zeigt nun die aktuelle Backup-Anzahl im Verhältnis zum Retention-Limit (`aktuell/15`) an.
