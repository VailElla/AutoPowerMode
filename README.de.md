<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <strong>Deutsch</strong> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# AutoPowerMode

Aktuelle Version: v1.3.3

AutoPowerMode ist eine Windows-exklusive Systemtray-Anwendung, die die Windows-Stromplanungen automatisch anpasst, je nachdem, ob der aktuelle Benutzer den Computer aktiv nutzt.

GitHub Releases stellt ein kleines, frameworkabhängiges Paket für Windows x64 bereit. Windows muss die .NET 8 Desktop Runtime installiert haben. Da die Anwendung nicht code-signiert ist, kann Windows eine Warnung „Unbekannter Hersteller“ anzeigen; fortfahren Sie nur, wenn Sie das Paket aus diesem Repository heruntergeladen haben.

Die Anwendung startet direkt im System-Tray. Nach dem konfigurierten Leerlauf-Schwellenwert wechselt sie zum Leerlauf-Energieplan, und sie kehrt zum Aktiv-Energieplan zurück, sobald die Tastatur- oder Mauseingabe wieder aufgenommen wird.

## Sprache

- Beim ersten Start wird vereinfachtes Chinesisch verwendet, wenn unter Windows eine chinesische Sprachvariante eingestellt ist (`zh-*`).
- Bei allen anderen Windows-Sprachen startet die App auf Englisch.
- Öffnen Sie **Einstellungen → Sprache**, um zu jeder Zeit **Systemsprache folgen**, **Englisch** oder **Simplified-Chinesisch** auszuwählen.
- Die ausgewählte Einstellung wird lokal in der Konfigurationsdatei des aktuellen Benutzers gespeichert.

## Merkmale

- Läuft im System-Tray, ohne beim Start ein Hauptfenster zu öffnen.
- Verwendet Windows `GetLastInputInfo`, um die Leerlaufzeit des Tastatur- und Mausbetriebs zu erkennen.
- Verwendet standardmäßig eine Leerlaufschwelle von 1.200 Sekunden. Aktive und Leerlaufplan-Prüfungen sind unabhängig konfigurierbar für 1–60 Sekunden; standardmäßig gelten 30 Sekunden, wenn aktiv oder noch nicht klassifiziert, und 1 Sekunde nach dem Eintritt in den Leerlaufplan, damit Rückgabe von Eingaben den aktiven Plan schnell wiederherstellen können.
- Bietet zwei unabhängige, opt-in-Leerlaufschutzmechanismen, die beide standardmäßig deaktiviert sind: die Leerlaufregel überspringen, während ein anderes Programm `ES_SYSTEM_REQUIRED`, `ES_DISPLAY_REQUIRED` oder `ES_AWAYMODE_REQUIRED` deklariert, und sie überspringen, während das Vorderfenster im Vollbildmodus ist.
- Ruft `powercfg /setactive` nur dann aus, wenn sich der Zielzustand ändert, prüft anschließend das GUID des aktiven Plans und meldet Erfolg.
- Gibt prägnante Benachrichtigungen für Start-Synchronisation, erfolgreiche Umschaltungen, fehlgeschlagene Umschaltungen und externe Änderungen des Stromplans.
- Erfordert zwei aufeinanderfolgende Leerlaufprüfungen, bevor auf den Leerlaufplan umgeschaltet wird; Nutzeraktivität setzt den aktiven Plan sofort wieder zurück.
- Unterstützt Pause/Beenden, manuelle Planumschaltung, externe Überrundenschutz, Diagnostik, Startregistrierung und Aktivierung in Einzelinstanz.
- Verwendet das Per-Monitor-V2-DPI-Layout von 100 % bis 250 %, einschließlich dynamischer Relayouts zwischen Displays, initialer Größenanpassung mit Inhaltsbewusstsein, einem gestapelten, schmalen-Fenster-Layout mit nur vertikaler Scrollung und einer immer sichtbaren unteren Aktionleiste.
- Speichert Konfigurationen und rotierende Protokolle lokal im AppData-Verzeichnis des aktuellen Benutzers.

## Privatsphäre

AutoPowerMode enthält keine Telemetrie, Analysen, WerbesDK, Remote-API-Client, Update-Beacon oder Hintergrund-Upload-Code. Es sendet keine Konfiguration, Details des Energieplans, Diagnosen, Protokolle, Benutzernamen, Dateipfade oder Geräteinformationen an dieses Projekt oder irgendeinen Dritten.

Alle normalen Vorgänge erfolgen lokal: Windows-Idle-Erkennung, Systemausführungszustandslesungen, Vergleiche mit Vordergrundfenstern und Monitoreingängen, `powercfg`, Registrierung des Startens des aktuellen Benutzers, Konfiguration, Diagnostik und Protokolle. Die einzige Funktion, die ein Netzwerkziel öffnen kann, ist die von dem Benutzer ausgelöste Schaltfläche **GitHub-Projektseite**, die Windows auffordert, dieses öffentliche Repository im Standardbrowser zu öffnen. Die Kopie der Diagnostik erfolgt ebenfalls durch den Benutzer und schreibt nur in die lokale Zwischenablage.

Logs sind durch Rotation begrenzt, und der AppData-Anwendungspfad sowie das ausführbare Verzeichnis werden sanitisiert. Release-Builds deaktivieren Debug-Symbole, und GitHub Actions-Builds erstellen Release-Archive aus Quellcode ohne lokale Build-Artefakte.

## Projektstruktur

```text
AutoPowerMode.sln               Visual Studio / dotnet solution
src/AutoPowerMode/              Application source
  Configuration/               Configuration model and persistence
  Localization/                System-language detection and UI strings
  Models/                       State and data models
  Policies/                     Switching and notification policies
  Services/                     Windows and local-system services
  UI/                           Tray, settings, and diagnostics UI
tests/AutoPowerMode.Tests/      Logic tests
tests/AutoPowerMode.WindowsUi.Tests/ Windows-only Settings UI smoke test
docs/reviews/                   Historical release reviews
archive/                        Git-ignored local build history
```

## Bauen und Testen

```bash
dotnet build AutoPowerMode.sln --configuration Release
dotnet run --project tests/AutoPowerMode.Tests/AutoPowerMode.Tests.csproj
# Windows only:
dotnet run --project tests/AutoPowerMode.WindowsUi.Tests/AutoPowerMode.WindowsUi.Tests.csproj
```

Die Logiktests umfassen Konfigurationsmigrations, unabhängig konfigurierbaren Dual-Rate-Monitoring, Leerlaufschutzmaßnahmen, Sprachenauswahl und -beibehaltung, Power-Plan-Analyse, Switch-Policies, Benachrichtigungen, DPI-Layout, Logrotation und Pfad-Sanitierung, Startup-Registrierung sowie Schutz vor externen Überroutings. Der nur für Windows gültige Smoke-Test öffnet das lokalisierte Einstellungsformular und testet sowohl breite als auch kompakte Layouts.

## Lizenz und Beitrag

AutoPowerMode ist Open-Source-Software, die unter der [MIT-Lizenz](LICENSE) veröffentlicht wird.
Beiträge, Fehlerberichte und fokussierte Pull Requests sind willkommen. Siehe
[CONTRIBUTING.md](CONTRIBUTING.md) für den Entwicklungs- und Validierungsworkflow.
Bei Sicherheitsanfälligkeiten folgen Sie [SECURITY.md](SECURITY.md) anstelle,
einen öffentlichen Issue zu öffnen.
