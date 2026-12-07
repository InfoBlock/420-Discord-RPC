# 420 Clan Rich Presence

[![GitHub Release](https://img.shields.io/github/v/release/InfoBlock/420-discord-rpc?display_name=tag&sort=semver)](https://github.com/InfoBlock/420-discord-rpc/releases/latest)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?logo=windows&logoColor=white)](#installation)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Ein leichtgewichtiges Windows-System-Tray-Tool auf Basis von **.NET 10 (Windows Forms)** und `DiscordRPC`, um die Discord Rich Presence für den **420 Clan** dauerhaft, stabil und komfortabel im Hintergrund zu verwalten.

## Funktionen

* **Discord Rich Presence:** Zeigt die Clan-Präsenz mit `Details`, `State`, Clan-Asset (`420_clan`), Versionshinweis im `LargeImageText` sowie optionalem **Discord-Beitreten-Button** (`420 Clan beitreten`) an.
* **Dynamisches Tray-Icon-Badge:** Zeichnet einen farbigen Statusindikator direkt unten rechts auf das System-Tray-Icon (`Verbunden` = Grün, `Getrennt` = Rot, `Deaktiviert` = Grau, `Aktualisierung läuft...` = Blau).
* **Zeitstempel-Modi:** Wechselbar zwischen der Zeit seit Server-Gründung (24. August 2026, 18:58 Uhr MESZ) und der aktuellen Sitzungsdauer.
* **Smart-RPC-Reconnect-Backoff:** Bei Verbindungsabbrüchen oder Fehlern wird automatisch mit gestaffelten Intervallen (`15s`, `30s`, `60s`, `120s`) neu verbunden, während im verbundenen Zustand regelmäßig (`30s`) aktualisiert wird.
* **Single-Instance-Schutz:** Verhindert über einen Named Mutex das versehentliche mehrfache Starten der Anwendung.
* **Automatische & manuelle Updates:** Prüft beim Start und stündlich auf neue GitHub-Releases (`InfoBlock/420-discord-rpc`). Bei deaktivierten Auto-Updates erscheint ein direkter Hinweis im Menü (`Update verfügbar (<Tag>) – Jetzt installieren`), um das Update bei Bedarf gezielt anzustoßen.
* **Pre-Releases & Rollback-Backup:** Berücksichtigt optional Vorabversionen über **Pre-Releases einschließen**, legt vor Updates eine Sicherung `420 Clan.exe.bak` im Programmverzeichnis an und erlaubt das Wiederherstellen über **Vorherige Version wiederherstellen (Rollback)**.
* **Rate-Limit-Schutz:** Erkennt GitHub-API-Rate-Limits (`429` bzw. `403` mit `X-RateLimit-Remaining: 0` / `Retry-After`) und pausiert weitere Anfragen bis zum Reset-Zeitpunkt.
* **Konfiguration & Live-Reload:** Speichert Einstellungen in `%LocalAppData%\420-clan-rpc\config.json`, überwacht Änderungen automatisch per `FileSystemWatcher` (mit Entprellung) und bietet **Konfiguration neu laden**, direkten Zugriff auf Ordner und `config.json`, Kopieren einer Statusübersicht in die Zwischenablage sowie Zurücksetzen der Konfiguration auf Standardwerte.
* **Diagnoseprotokoll (`app.log`):** Optionales Logging mit automatischer Rotation ab **1 MB** nach `app.log.old`, direktem **Protokolldatei öffnen** inklusive Größenanzeige im Menü sowie **Protokolldatei leeren** (inklusive Backup).

## Tray-Menü im Überblick

* **Version / Status:** Zeigt die aktuelle Programmversion sowie den Verbindungsstatus (`Verbunden`, `Getrennt`, `Deaktiviert`, `Aktualisierung läuft...`).
* **Programmiert von InfoBlock / 420 Clan Discord öffnen / Release-Notes öffnen:** Öffnet das GitHub-Profil, den Discord-Invite oder die GitHub-Release-Seite zur aktuellen Version im Standardbrowser.
* **Rich Presence aktivieren / deaktivieren:** Schaltet die Discord-Präsenz ein oder aus und speichert den Zustand in `config.json`.
* **Presence aktualisieren:** Erzwingt einen frischen Verbindungsaufbau bzw. eine Aktualisierung des Status.
* **Discord-Beitreten-Button:** Aktiviert oder deaktiviert den Einladungs-Button in der Rich Presence.
* **Sitzungsdauer anzeigen:** Schaltet zwischen Sitzungsdauer und Server-Alter um.
* **Automatische Updates:** Steuert, ob neue Releases automatisch heruntergeladen und installiert werden.
* **Pre-Releases einschließen:** Bezieht GitHub-Pre-Releases bei der Update-Suche mit ein.
* **Diagnoseprotokoll (app.log):** Aktiviert oder deaktiviert das Schreiben von Diagnoseeinträgen.
* **Mit Windows starten:** Richtet den Autostart über `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` ein oder entfernt ihn.
* **Konfigurationsordner öffnen:** Öffnet `%LocalAppData%\420-clan-rpc` im Windows-Explorer.
* **Konfigurationsdatei öffnen:** Öffnet `%LocalAppData%\420-clan-rpc\config.json` direkt im Standard-Editor (und legt sie bei Bedarf zuerst an).
* **Konfiguration neu laden:** Liest `config.json` manuell neu ein und wendet Änderungen sofort an (zusätzlich zum automatischen `FileSystemWatcher`).
* **Protokolldatei öffnen (<Größe>):** Öffnet `app.log` (sofern vorhanden) und zeigt die aktuelle Protokollgröße direkt im Menü an.
* **Protokolldatei leeren:** Leert `app.log` und löscht ein vorhandenes `app.log.old` nach Sicherheitsabfrage.
* **Konfiguration zurücksetzen:** Setzt `config.json` nach Rückfrage auf die Standardwerte zurück.
* **Statusübersicht kopieren:** Kopiert einen kompakten System- und Statusbericht in die Zwischenablage.
* **Nach Updates suchen / Update verfügbar (<Tag>) – Jetzt installieren:** Startet die Update-Prüfung oder installiert ein bereitstehendes Update.
* **Vorherige Version wiederherstellen (Rollback):** Stellt die gesicherte `420 Clan.exe.bak` nach Bestätigung wieder her und startet die Anwendung neu (sichtbar, wenn ein Backup vorhanden ist).
* **Beenden:** Löscht die Presence sauber, gibt Ressourcen frei und beendet das Programm.

## Speicherorte

* **Konfiguration:** `%LocalAppData%\420-clan-rpc\config.json`
* **Diagnoseprotokoll:** `%LocalAppData%\420-clan-rpc\app.log` (Backup bei Rotation: `app.log.old`)
* **Update-Rollback-Backup:** `420 Clan.exe.bak` im Verzeichnis der ausführbaren Datei

## Fehlerbehebung

### Status bleibt auf „Getrennt“
* **Discord-Desktop-App prüfen:** Stelle sicher, dass der offizielle Discord-Desktop-Client läuft und nicht nur Discord im Browser geöffnet ist.
* **Neuverbindung anstoßen:** Klicke im Tray-Menü auf **Presence aktualisieren**, um den Reconnect-Backoff zurückzusetzen und einen neuen Verbindungsversuch zu starten.
* **Protokoll prüfen:** Aktiviere **Diagnoseprotokoll (app.log)**, warte auf den nächsten Verbindungsversuch und öffne die Datei über **Protokolldatei öffnen** im Tray-Menü.

### GitHub-Rate-Limit aktiv oder Update schlägt fehl
* **Rate-Limit abwarten:** Bei zu vielen API-Anfragen pausiert die automatische Suche bis zum Reset-Zeitpunkt. Mit **Statusübersicht kopieren** kannst du den aktuellen Rate-Limit-Status (`GitHub-Rate-Limit-Reset`) einsehen.
* **Verbindung und Release prüfen:** Prüfe deine Internetverbindung und stelle sicher, dass im aktuellen GitHub-Release unter `InfoBlock/420-discord-rpc` das Asset `420.Clan.exe` vorhanden ist.

### Konfigurations- oder Protokollprobleme beheben
* **Einstellungen zurücksetzen:** Nutze **Konfiguration zurücksetzen** im Tray-Menü, um `%LocalAppData%\420-clan-rpc\config.json` nach Rückfrage auf die Standardwerte zurückzusetzen.
* **Log leeren:** Nutze **Protokolldatei leeren**, um `app.log` und `app.log.old` vor einem neuen Testlauf zu bereinigen.
