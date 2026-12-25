# PaperNav

PaperNav ist eine Windows-App für lokale Belegablagen. Mit visuellen Workflows lassen sich Dateien nach Ordner, Dateityp und Dateinamen filtern und beispielsweise aus Paperless-ngx für DATEV Belegtransfer bereitstellen. Den Versand an DATEV übernimmt Belegtransfer.

**[Aktuelle Version herunterladen](https://github.com/culfin/PaperNav/releases/latest)** · [Alle Versionen](https://github.com/culfin/PaperNav/releases)

## Installation

1. Unter **Assets** die Datei `PaperNav-…-x64.msi` herunterladen. Die automatisch erzeugten Quellcodearchive enthalten keine Anwendung.
2. Die SHA-256-Prüfsumme der MSI mit dem Wert in den Versionshinweisen vergleichen. Die MSI hat keine Authenticode-Signatur.
3. Das Installationspaket im gewünschten Windows-Benutzerkonto öffnen. Voraussetzungen sind Windows x64, .NET Framework 4.7.2 oder neuer und Microsoft Edge WebView2 Runtime.

## Automatische Updates einmalig einrichten

In PaperNav **Verwaltung → Automatische Updates** öffnen und diese Projektadresse eintragen.

```text
https://github.com/culfin/PaperNav
```

**Prüfen und aktivieren** wählen und die Aktivierung bestätigen. Mit **Jetzt prüfen** lässt sich der Status abrufen. Für den Download ist kein GitHub-Konto erforderlich.

Bei laufender Überwachung prüft PaperNav alle sechs Stunden auf Updates. Das Programm prüft die Signatur der Versionsdatei und die SHA-256-Prüfsumme des Installationspakets. Die Installation wartet, bis das Fenster geschlossen und die überwachten Warteschlangen frei sind. Vor dem Update sichert PaperNav Konfiguration und Journal lokal.

## Workflows sicher starten

- Eine neue Installation enthält keine betrieblichen Workflows. Zunächst mit Beispieldateien und getrennten Testordnern außerhalb der produktiven Ablagen testen.
- Pro Eingangsordner nur einen Verteildienst verwenden. Bei einem Upgrade das bestehende Dublettenjournal behalten.
- Die lokale Bereitstellung eines Belegs bestätigt keinen erfolgreichen Versand. Den Übertragungsstatus in DATEV Belegtransfer prüfen.

Dieses Repository dient der Verteilung von Installationspaketen. PaperNav ist ein unabhängiges Projekt.