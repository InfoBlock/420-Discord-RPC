## [1.2.5] - 2026-12-07

### Hinzugefügt
- **Konfiguration neu laden** (`ReloadConfigFromDisk()`, `InitializeConfigWatcher()`) ergänzt: Manuelle Änderungen an `%LocalAppData%\420-clan-rpc\config.json` werden per `FileSystemWatcher` (mit Entprellung) automatisch übernommen und können zusätzlich über **Konfiguration neu laden** im Tray-Menü angewendet werden.
- **Dynamisches Tray-Icon-Badge** (`BuildStatusTrayIcon()`, `UpdateTrayIconBadge()`) ergänzt: Zeichnet einen farbigen Statuspunkt unten rechts auf das Tray-Icon (`Verbunden` = Grün, `Getrennt` = Rot, `Deaktiviert` = Grau, `Aktualisierung läuft...` = Blau).
- **Pre-Releases & Rollback-Backup** (`IncludePreReleases`, `TrySelectTargetRelease()`, `RollbackToBackupExe()`) ergänzt: Ermöglicht die Berücksichtigung von GitHub-Pre-Releases über **Pre-Releases einschließen**, legt vor Updates eine Sicherung `420 Clan.exe.bak` an und bietet **Vorherige Version wiederherstellen (Rollback)** im Tray-Menü.

### Geändert
- **Statusübersicht** (`BuildStatusSummary()`) um Angaben zu `Pre-Releases einschließen` und `Rollback-Backup vorhanden` erweitert.
