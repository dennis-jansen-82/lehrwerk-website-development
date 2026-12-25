# Technische Architektur der Lehrwerk-Website

## Überblick

Die Website der Lehrwerk GmbH basiert auf PHP und verwendet
HTML, CSS und JavaScript für die öffentliche Darstellung
und die Benutzeroberflächen.

Die Datenhaltung erfolgt über MariaDB und JSON-Dateien.

Neben der öffentlichen Website existiert ein selbst
entwickelter Administrationsbereich, über den verschiedene
Inhalte und technische Funktionen verwaltet werden können.

Die Architektur ist nicht als fertiges Gesamtsystem
entstanden, sondern wurde im Laufe der Entwicklung
schrittweise erweitert.

## Projektstruktur

Die Website ist in mehrere funktionale Bereiche aufgeteilt.

Dabei wird zwischen öffentlich erreichbaren Webseiten,
Verwaltungsfunktionen und privaten Betriebsdaten unterschieden.

Die folgende Darstellung zeigt die grundlegende Organisation
der Anwendung. Interne Konfigurationsdateien und
betriebsrelevante Details sind bewusst nicht aufgeführt.

## Öffentliche Website

Der öffentliche Bereich stellt Informationen über
die Lehrwerk GmbH und ihre Bildungsangebote bereit.

Dazu gehören unter anderem:

- Startseite
- Kurs- und Umschulungsseiten
- Informationen zu Förderung und Bildungsabläufen
- Kontaktformular
- Teamseite
- FAQ
- Wissenscenter
- Informationen zum Certiport-Prüfungszentrum

Die einzelnen Bereiche verwenden gemeinsame
Gestaltungs- und Funktionsbestandteile.

## Administrationsbereich

Die Website verfügt über einen eigenen Administrationsbereich.

Dieser entstand zunächst aus dem Bedarf, bestimmte
Informationen ohne direkte Änderungen am Quellcode
verwalten zu können.

Im Laufe der Entwicklung kamen weitere Funktionen hinzu.

Dazu gehören:

- Verwaltung von Kursstartterminen
- News-Verwaltung
- Kontaktanfragen
- Wissenscenter und Artikelverwaltung
- Personen- und Autorenverwaltung
- Benutzer- und Rechteverwaltung
- Technisches Monitoring
- SEO- und Sichtbarkeitsauswertungen
- Entwicklungsprotokoll (Devlog)

Der Administrationsbereich verwendet eine
rechtebasierte Zugriffskontrolle.

Nicht jeder Benutzer erhält automatisch Zugriff
auf sämtliche Verwaltungsfunktionen.

## Datenhaltung

Für die Speicherung werden MariaDB und JSON verwendet.

Die Entscheidung für unterschiedliche Speicherformen
richtet sich nach den jeweiligen Anforderungen.

JSON wird unter anderem für kleinere Konfigurations-
und Betriebsdaten verwendet.

MariaDB übernimmt die Speicherung umfangreicherer
und relationaler Daten.

Die Datenhaltung wurde im Laufe der Entwicklung
mehrfach angepasst und verbessert.

Eine ausführlichere Beschreibung folgt in:

datenhaltung.md

## Wissenscenter

Das Wissenscenter ist ein eigenständig entwickelter
Redaktionsbereich innerhalb der Website.

Es ermöglicht die Erstellung, Bearbeitung und
Veröffentlichung von Artikeln.

Zu den Funktionen gehören:

- Artikelverwaltung
- Entwürfe und Vorschau
- Autoren- und Gastautorenverwaltung
- Beitragsbilder
- Interne Artikelverknüpfungen
- Automatische Empfehlungsbereiche
- Strukturierte Daten für Artikel und Autoren

Die Funktionen wurden schrittweise ergänzt und
später hinsichtlich ihrer Bedienbarkeit überarbeitet.

Eine ausführlichere Beschreibung folgt in:

wissenscenter.md

## Technische Weiterentwicklung

Ein wichtiger Bestandteil der Entwicklung ist die
Weiterverwendung vorhandener Strukturen.

Bestehende Funktionen werden nicht grundsätzlich
ersetzt, wenn neue Anforderungen entstehen.

Stattdessen wird zunächst geprüft, ob sich vorhandene
Lösungen anpassen oder erweitern lassen.

Im Laufe der Entwicklung wurden unter anderem:

- Gemeinsame Funktionen ausgelagert
- CSS-Dateien strukturiert
- Wiederverwendbare PHP-Komponenten geschaffen
- Schreibvorgänge für JSON-Dateien verbessert
- Sicherheitsfunktionen zentralisiert
- Verwaltungsoberflächen überarbeitet
- Bestehende Datenstrukturen weiterverwendet

Ziel ist eine nachvollziehbare und wartbare
Weiterentwicklung der vorhandenen Website.

## Entwicklungsumgebung

Für die Entwicklung und Prüfung steht eine lokale
XAMPP-Umgebung zur Verfügung.

Änderungen können dort zunächst umgesetzt und
getestet werden, bevor sie auf das produktive
System übertragen werden.

Die lokale Umgebung verwendet eine eigene
Datenbank auf Grundlage eines Backups.

Die Trennung zwischen Entwicklungs- und Livesystem
ermöglicht es, Änderungen zunächst unabhängig
vom laufenden Betrieb zu überprüfen.

## Dokumentation

Technische Änderungen und Entwicklungsschritte
werden im internen Devlog festgehalten.

Die Devlog-Funktion wurde im Juni 2026 ergänzt.

Die Entwicklung der Website begann bereits
im Februar 2026.

Das Devlog dokumentiert deshalb nicht die gesamte
Entstehungsgeschichte, sondern die Entwicklung
seit Einführung dieser Funktion.

### Öffentlicher Bereich

Der öffentliche Bereich enthält die eigentlichen Webseiten
sowie gemeinsam genutzte Funktionen und Ressourcen.

Wichtige Bestandteile sind:

- Öffentliche Informations- und Angebotsseiten
- Kursseiten und Umschulungsinformationen
- Wissenscenter und Artikeldarstellung
- Kontaktformular
- Gemeinsame PHP-Funktionen
- CSS und Bildressourcen

### Verwaltung

Der Administrationsbereich ist vom öffentlichen
Inhaltsbereich getrennt.

Er enthält Werkzeuge zur Pflege und Verwaltung
der Website.

Dazu gehören unter anderem:

- Kursstarttermine
- News und Kontaktanfragen
- Wissenscenter-Artikel
- Personen- und Autorenverwaltung
- Benutzer- und Rechteverwaltung
- Monitoring und technische Auswertungen

Gemeinsame Verwaltungsfunktionen sind in
separaten PHP-Dateien zusammengefasst.

### Backend-Funktionen

Bestimmte Funktionen werden unabhängig von
der eigentlichen Seitendarstellung verarbeitet.

Dazu gehören beispielsweise:

- Verarbeitung von Kontaktanfragen
- Formularvalidierung
- Spam- und Missbrauchsschutz
- Versand von Benachrichtigungen

Diese Funktionen sind logisch von den
öffentlichen Seiten getrennt.

### Private Daten und Konfiguration

Die Trennung zwischen öffentlichem Webroot und
privatem Speicherbereich war bereits vorhanden,
als ich die Entwicklung der Website übernommen habe.

Auch mein Vorgänger hatte Konfigurationsdateien
außerhalb des öffentlich erreichbaren Bereichs
abgelegt.

Diese bestehende Struktur habe ich übernommen
und für die weitere Entwicklung genutzt.

Im Laufe der Zeit wurden dort zusätzliche
Konfigurationsdateien, Betriebsdaten und
Protokolle untergebracht.

Dazu gehören beispielsweise:

- Zugangsdaten und Konfigurationen
- Benutzer- und Berechtigungsinformationen
- Kursstarttermine
- News
- Technische Zwischenspeicher
- Entwicklungsprotokolle
- System- und Fehlerprotokolle

Die Trennung zwischen öffentlichen und privaten
Daten ist damit keine von mir neu eingeführte
Architektur, sondern eine vorhandene Grundlage,
die ich weiterverwendet und ausgebaut habe.

## Systemarchitektur

```mermaid
flowchart TB
    subgraph Client["Benutzeroberflächen"]
        Visitor["Öffentliche Website"]
        AdminUI["Geschützte Verwaltung"]
    end

    subgraph Application["PHP-Anwendung"]
        Pages["Öffentliche PHP-Seiten<br/>und gemeinsame Funktionen"]
        Wiki["Wissenscenter<br/>und Artikeldarstellung"]
        Admin["Administrationsfunktionen"]
        Interfaces["Schnittstellen<br/>und strukturierte Daten"]
    end

    subgraph Storage["Private Datenhaltung"]
        DB[("MariaDB<br/>Artikel, Personen, Kontaktanfragen")]
        JSON["JSON-Dateien<br/>Starttermine, News, Benutzer"]
    end

    Visitor --> Pages
    Visitor --> Wiki
    AdminUI --> Admin

    Pages --> DB
    Pages --> JSON
    Wiki <--> DB
    Admin <--> DB
    Admin <--> JSON

    Pages --> Interfaces
    Wiki --> Interfaces
```

Das Diagramm zeigt die grundlegenden logischen Zusammenhänge
der Website. Es stellt weder die vollständige Verzeichnisstruktur
noch sämtliche technischen Schnittstellen dar.
