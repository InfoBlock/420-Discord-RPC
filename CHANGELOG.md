## [1.2.9] - 2026-12-09

### Hinzugefügt
- **Konfigurations-Backups direkt im Menü wiederherstellen:** Neues Untermenü **Backup wiederherstellen**, das vorhandene `config-backup-*.json`-Dateien auflistet und nach Bestätigung (inkl. automatischem Sicherheits-Backup des aktuellen Stands) wiederherstellt.
- **Vorlagen duplizieren & Reihenfolge ändern:** Im **Status-Vorlage**-Untermenü lassen sich die aktive Vorlage jetzt direkt duplizieren (`(Kopie)` / `(Kopie N)`) sowie nach oben oder unten verschieben.
- **Erweiterte Status-Vorschau in der Statusübersicht:** `BuildStatusSummary()` enthält nun zusätzlich Position und Namen der aktiven Vorlage, die gerenderten `Details`- und `State`-Zeilen, Asset-/Button-Infos sowie den aktiven Zeitmodus inklusive Startzeitstempel.

### Geändert
- `SyncTrayUi()` aktualisiert nun auch das **Backup wiederherstellen**-Untermenü und berücksichtigt beim Verschieben von Vorlagen die aktuelle Position in der Liste.
