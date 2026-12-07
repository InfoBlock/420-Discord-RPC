## [1.2.6] - 2026-12-07

### Hinzugefügt
- **Eigenes Benachrichtigungs-Popup mit Logo** (`LogoToastForm`, `ShowLogoToast()`) ergänzt: Zeigt Meldungen in einem kompakten Popup mit dem Clan-Logo an (`ShowWithoutActivation`, automatisches Schließen und sauberes Dispose in `Cleanup()`).
- **Backup-Verzeichnis öffnen** (`OpenBackupsFolder()`) im Tray-Menü ergänzt, um `%LocalAppData%\420-clan-rpc\backups` direkt im Explorer zu öffnen.
- **Erweiterte Statusübersicht** (`BuildStatusSummary()`, `FormatUptime()`, `GetBackoffStatusSummary()`, `GetRollbackBackupSummary()`, `GetLatestConfigBackupSummary()`, `RecordNotice()`) ergänzt: Enthält nun Laufzeit (Uptime), Backoff-Status, Rollback-Backup (`420 Clan.exe.bak`), den neuesten Konfigurations-Backup-Stand sowie die letzte Status- oder Fehlermeldung.
- **Eingebettetes Clan-Logo für Basis-Icon** (`TryLoadEmbeddedClanLogoIcon()`) ergänzt: Lädt bevorzugt eingebettete `420_clan.ico` / `420_clan.png`-Ressourcen als Basis für Tray-Icon, Status-Badge und Logo-Popup.

### Geändert
- **Tray-Benachrichtigungen** (`ShowTrayNotification()`) aktualisieren vor der Anzeige das Tray-Icon-Badge, protokollieren Hinweise über `RecordNotice()` und nutzen das Logo-Popup.
