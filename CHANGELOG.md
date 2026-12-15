# Changelog

Alle wichtigen Änderungen an **420 Clan Rich Presence** (`InfoBlock/420-discord-rpc`) werden in dieser Datei dokumentiert.

## [1.3.3] - 2026-12-15

### Hinzugefügt
- **Versions-Rollback (`RollbackToBackupExe`):** Stellt die vorherige `.exe` aus `420 Clan.exe.bak` über ein Hintergrund-Batch-Skript (`_rollback_420_rpc.bat`) wieder her und startet die Anwendung neu.
- **Bereinigung veralteter Update-Dateien (`CleanupStaleUpdateArtifacts`):** Löscht beim Programmstart übrig gebliebene Dateien wie `420.Clan.exe.new`, `_update_420_rpc.bat` und `_rollback_420_rpc.bat`.
- **Zentrales Aufräumen beim Beenden (`Cleanup`):** Gibt beim Schließen der App Timer, `FileSystemWatcher`, `DiscordRpcClient` (inkl. Löschen der Präsenz), Single-Instance-Mutex/Event-Handles, Branding-Bilder/-Icons und `HttpClient` sauber frei.

### Geändert
- **Oberfläche & Präsenz-Steuerung:** Bereiche (Übersicht, Status-Vorlagen, Einstellungen, Wartung, Über 420 Clan) verfeinert, Datums-/Zeitauswahl für benutzerdefinierte Startzeitpunkte auf die aktuelle Zeit begrenzt sowie Zeichen- und UTF-8-Byte-Prüfung mit Live-Vorschau im `PresetEditorForm` ergänzt.
- **Saisonales Branding:** Wechselt Icons, Logos und Discord-Asset-Keys (`420_clan`, `420_clan_halloween`, `420_clan_christmas`) automatisch passend zum aktuellen Datum.
