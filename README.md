# 420 Clan Rich Presence

![](https://infoblock-cdn.netlify.app/assets/logos/420/420%20Clan%20RPC.jpeg)

[![GitHub Release](https://img.shields.io/github/v/release/InfoBlock/420-discord-rpc?display_name=tag&sort=semver)](https://github.com/InfoBlock/420-discord-rpc/releases/latest)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?logo=windows&logoColor=white)](#installation)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Ein leichtgewichtiges Windows-System-Tray-Tool auf Basis von **.NET 10 (Windows Forms)** und `DiscordRPC`, um die Discord Rich Presence für den **420 Clan** dauerhaft, stabil und komfortabel im Hintergrund zu verwalten.

## Funktionen

* **Discord Rich Presence:** Zeigt die Clan-Präsenz mit `Details`, `State`, Clan-Asset (`420_clan`), Versionshinweis im `LargeImageText` sowie optionalem **Discord-Beitreten-Button** (`420 Clan beitreten`) an.
* **Status-Vorlagen & Editor:** Verwaltet Vorlagen (`Name`, `Details`, `State`) in `config.json` (u. a. *Standard*, *Convoy / Tour*, *Chill / Lounge* und *AFK*), erlaubt den schnellen Wechsel im Tray-Untermenü **Status-Vorlage** und bietet einen Dialog zum **Bearbeiten**, **Neuanlegen** sowie **Löschen** zusätzlicher Vorlagen.
* **Dynamisches Tray-Icon & Logo-Popup:** Lädt bevorzugt eingebettete Clan-Logo-Ressourcen (`420_clan.ico` / `420_clan.png`), zeichnet unten rechts einen farbigen Statuspunkt (`Verbunden` = Grün, `Getrennt` = Rot, `Deaktiviert` = Grau, `Aktualisierung läuft...` = Blau) und zeigt Meldungen in einem kompakten Logo-Popup ohne Fokusverlust an.
* **Zeitstempel-Modi:** Wechselbar zwischen der Zeit seit Server-Gründung (24. August 2026, 18:58 Uhr MESZ) und der aktuellen Sitzungsdauer.
* **Smart-RPC-Reconnect-Backoff:** Bei Verbindungsabbrüchen oder Fehlern wird automatisch mit gestaffelten Intervallen (`15s`, `30s`, `60s`, `120s`) neu verbunden, während im verbundenen Zustand regelmäßig (`30s`) aktualisiert wird.
* **Single-Instance-Schutz:** Verhindert über einen Named Mutex das versehentliche mehrfache Starten der Anwendung.
* **Automatische & manuelle Updates:** Prüft beim Start und stündlich auf neue GitHub-Releases (`InfoBlock/420-discord-rpc`). Bei deaktivierten Auto-Updates erscheint ein direkter Hinweis im Menü (`Update verfügbar (<Tag>) – Jetzt installieren`), um das Update bei Bedarf gezielt anzustoßen.
* **Pre-Releases & Rollback-Backup:** Berücksichtigt optional Vorabversionen über **Pre-Releases einschließen**, legt vor Updates eine Sicherung `420 Clan.exe.bak` im Programmverzeichnis an und erlaubt das Wiederherstellen über **Vorherige Version wiederherstellen (Rollback)**.
* **Rate-Limit-Schutz:** Erkennt GitHub-API-Rate-Limits (`429` bzw. `403` mit `X-RateLimit-Remaining: 0` / `Retry-After`) und pausiert weitere Anfragen bis zum Reset-Zeitpunkt.
* **Konfiguration, Live-Reload, Backup-Retention & Export/Import:** Speichert Einstellungen in `%LocalAppData%\420-clan-rpc\config.json`, überwacht Änderungen automatisch per `FileSystemWatcher` (mit Entprellung), begrenzt Zeitstempel-Backups in `backups\` automatisch auf die neuesten **15** Sicherungen und bietet **Konfiguration neu laden**, **Konfiguration exportieren...**, **Konfiguration importieren...** (inklusive automatischem Sicherheits-Backup), Zugriff auf Ordner/`config.json`, Zurücksetzen auf Standardwerte sowie eine erweiterte Statusübersicht in die Zwischenablage.
* **Diagnoseprotokoll (`app.log`):** Optionales Logging mit automatischer Rotation ab **1 MB** nach `app.log.old`, direktem **Protokolldatei öffnen** inklusive Größenanzeige im Menü sowie **Protokolldatei leeren** (inklusive Backup).

## Tray-Menü im Überblick

* **Version / Status:** Zeigt die aktuelle Programmversion sowie den Verbindungsstatus (`Verbunden`, `Getrennt`, `Deaktiviert`, `Aktualisierung läuft...`).
* **Programmiert von InfoBlock / 420 Clan Discord öffnen / Release-Notes öffnen:** Öffnet das GitHub-Profil, den Discord-Invite oder die GitHub-Release-Seite zur aktuellen Version im Standardbrowser.
* **Rich Presence aktivieren / deaktivieren:** Schaltet die Discord-Präsenz ein oder aus und speichert den Zustand in `config.json`.
* **Presence aktualisieren:** Erzwingt einen frischen Verbindungsaufbau bzw. eine Aktualisierung des Status.
* **Status-Vorlage:** Untermenü zum Umschalten der Vorlagen sowie für **Aktuelle Vorlage bearbeiten...** und **Neue Vorlage anlegen...**.
* **Discord-Beitreten-Button:** Aktiviert oder deaktiviert den Einladungs-Button in der Rich Presence.
* **Sitzungsdauer anzeigen:** Schaltet zwischen Sitzungsdauer und Server-Alter um.
* **Automatische Updates:** Steuert, ob neue Releases automatisch heruntergeladen und installiert werden.
* **Pre-Releases einschließen:** Bezieht GitHub-Pre-Releases bei der Update-Suche mit ein.
* **Diagnoseprotokoll (app.log):** Aktiviert oder deaktiviert das Schreiben von Diagnoseeinträgen.
* **Mit Windows starten:** Richtet den Autostart über `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` ein oder entfernt ihn.
* **Konfigurationsordner öffnen:** Öffnet `%LocalAppData%\420-clan-rpc` im Windows-Explorer.
* **Backup-Verzeichnis öffnen:** Öffnet `%LocalAppData%\420-clan-rpc\backups` im Windows-Explorer.
* **Konfigurationsdatei öffnen:** Öffnet `%LocalAppData%\420-clan-rpc\config.json` direkt im Standard-Editor (und legt sie bei Bedarf zuerst an).
* **Konfiguration neu laden:** Liest `config.json` manuell neu ein und wendet Änderungen sofort an (zusätzlich zum automatischen `FileSystemWatcher`).
* **Konfiguration sichern (Backup):** Legt ein Zeitstempel-Backup der Konfiguration unter `%LocalAppData%\420-clan-rpc\backups` an und wendet das Retention-Limit (max. 15 Backups) an.
* **Konfiguration exportieren... / Konfiguration importieren...:** Exportiert die Konfiguration als JSON-Datei oder importiert eine bestehende JSON-Datei nach Bestätigung und vorherigem Sicherheits-Backup.
* **Protokolldatei öffnen (<Größe>):** Öffnet `app.log` (sofern vorhanden) und zeigt die aktuelle Protokollgröße direkt im Menü an.
* **Protokolldatei leeren:** Leert `app.log` und löscht ein vorhandenes `app.log.old` nach Sicherheitsabfrage.
* **Konfiguration zurücksetzen:** Legt zuvor ein Backup an und setzt `config.json` nach Rückfrage auf die Standardwerte zurück.
* **Statusübersicht kopieren:** Kopiert einen ausführlichen Statusbericht (inklusive Laufzeit, Backoff-Status, aktiver Status-Vorlage, Rollback-Backup, neuestem Konfig-Backup inklusive Retention-Zähler und letzter Meldung) in die Zwischenablage.
* **Nach Updates suchen / Update verfügbar (<Tag>) – Jetzt installieren:** Startet die Update-Prüfung oder installiert ein bereitstehendes Update.
* **Vorherige Version wiederherstellen (Rollback):** Stellt die gesicherte `420 Clan.exe.bak` nach Bestätigung wieder her und startet die Anwendung neu (sichtbar, wenn ein Backup vorhanden ist).
* **Beenden:** Schließt aktive Hinweise, löscht die Presence sauber, gibt Ressourcen frei und beendet das Programm.

## Speicherorte

* **Konfiguration:** `%LocalAppData%\420-clan-rpc\config.json`
* **Konfigurations-Backups:** `%LocalAppData%\420-clan-rpc\backups\config-backup-JJJJMMTT-HHmmss.json`
* **Diagnoseprotokoll:** `%LocalAppData%\420-clan-rpc\app.log` (Backup bei Rotation: `app.log.old`)
* **Update-Rollback-Backup:** `420 Clan.exe.bak` im Verzeichnis der ausführbaren Datei

## Fehlerbehebung

### Status bleibt auf „Getrennt“ (rotes Tray-Badge)
* **Discord-Desktop-App prüfen:** Stelle sicher, dass der offizielle Discord-Desktop-Client läuft und nicht nur Discord im Browser geöffnet ist.
* **Neuverbindung anstoßen:** Klicke im Tray-Menü auf **Presence aktualisieren**, um den Reconnect-Backoff zurückzusetzen und einen neuen Verbindungsversuch zu starten.
* **Protokoll prüfen:** Aktiviere **Diagnoseprotokoll (app.log)**, warte auf den nächsten Verbindungsversuch und öffne die Datei über **Protokolldatei öffnen** im Tray-Menü.

### GitHub-Rate-Limit aktiv oder Update schlägt fehl
* **Rate-Limit abwarten:** Bei zu vielen API-Anfragen pausiert die automatische Suche bis zum Reset-Zeitpunkt. Mit **Statusübersicht kopieren** kannst du den aktuellen Rate-Limit-Status (`GitHub-Rate-Limit-Reset`) einsehen.
* **Verbindung, Release und Pre-Release-Option prüfen:** Prüfe deine Internetverbindung, ob für Pre-Releases **Pre-Releases einschließen** aktiv ist und ob im Release unter `InfoBlock/420-discord-rpc` das Asset `420.Clan.exe` vorhanden ist.
* **Rollback nutzen:** Falls ein neuer Build unerwartet Probleme verursacht, nutze **Vorherige Version wiederherstellen (Rollback)** im Tray-Menü, um auf `420 Clan.exe.bak` zurückzuwechseln.

### Konfigurations- oder Protokollprobleme beheben
* **Backup anlegen, importieren oder zurücksetzen:** Nutze **Konfiguration sichern (Backup)**, **Konfiguration exportieren...** bzw. **Konfiguration importieren...** oder öffne `%LocalAppData%\420-clan-rpc\backups` über **Backup-Verzeichnis öffnen**. Mit **Konfiguration zurücksetzen** lässt sich `config.json` nach vorherigem Backup auf die Standardwerte zurücksetzen.
* **Log leeren:** Nutze **Protokolldatei leeren**, um `app.log` und `app.log.old` vor einem neuen Testlauf zu bereinigen.
