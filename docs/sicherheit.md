# Sicherheit und Datenschutz der Lehrwerk-Website

## Grundgedanke

Die Website der Lehrwerk GmbH wurde schrittweise weiterentwickelt. Mit zusätzlichen Funktionen entstanden auch neue Anforderungen an Sicherheit und Datenschutz.

Dabei ging es nicht darum, von Anfang an ein vollständiges Sicherheitskonzept für alle späteren Funktionen zu entwickeln. Stattdessen wurden bestehende Schutzmaßnahmen übernommen, überprüft und bei Bedarf erweitert. Ein wichtiger Grundsatz war dabei, sensible Informationen nicht unnötig öffentlich zugänglich zu machen und Verwaltungsfunktionen vor unberechtigtem Zugriff zu schützen.

## Die ersten Sicherheitsarbeiten

Bei der Übernahme der Website erhielt ich von meinem Vorgänger eine Textdatei mit Hinweisen zur weiteren Entwicklung. Diese Hinweise bildeten zunächst die Grundlage meiner ersten Änderungen. Darin wurden unter anderem folgende Punkte genannt:

- Passwörter erneuern und die Speicherung verbessern
- Kontaktformular und E-Mail-Versand überprüfen
- Das System allgemein härten
- Technische Grundlagen der Website ergänzen

Ich begann damit, diese Hinweise aufzugreifen und die vorhandene Website entsprechend weiterzuentwickeln. Mit der Zeit kamen weitere Anforderungen, eigene Überlegungen und neue Funktionen hinzu.

Aus der anfänglichen Arbeit anhand der Übergabenotizen entwickelte sich nach und nach meine eigene Arbeitsweise. Einen genauen Zeitpunkt, an dem dieser Übergang stattfand, kann ich nicht benennen. Die Entwicklung verlief schrittweise und orientierte sich zunehmend an den tatsächlichen Anforderungen der Website.

## Trennung von öffentlichen und privaten Daten

Die Trennung zwischen öffentlichem Webroot und privatem Speicherbereich war bereits in der übernommenen Website vorhanden. Mein Vorgänger hatte Konfigurationsdateien außerhalb des öffentlich erreichbaren Bereichs abgelegt.

Diese Struktur habe ich übernommen und weiterverwendet. Im Laufe der Entwicklung wurden dort weitere Konfigurations- und Betriebsdaten untergebracht. Dazu gehören unter anderem:

- Zugangsdaten und Konfigurationen
- Benutzer- und Berechtigungsinformationen
- Technische Zwischenspeicher
- Protokolle und Entwicklungsdaten

## Benutzer und Zugriffsrechte

In der übernommenen Website wurden Passwörter ursprünglich noch im Klartext gespeichert. Mein Vorgänger hatte mir eine Textdatei mit Hinweisen und Empfehlungen zur Weiterentwicklung hinterlassen. Darin wurde unter anderem empfohlen, die Passwortspeicherung auf ein sichereres Verfahren umzustellen. Diese Empfehlung habe ich bei der Weiterentwicklung aufgegriffen.

Die Speicherung wurde auf Passwort-Hashes umgestellt, sodass die Passwörter nicht mehr im Klartext hinterlegt werden müssen. Mit dem Ausbau des Administrationsbereichs wurde später auch die Benutzer- und Rechteverwaltung erweitert. Benutzer erhalten unterschiedliche Berechtigungen, abhängig von ihren Aufgaben.

Die Benutzerinformationen wurden außerdem aus der allgemeinen Konfiguration in eine eigene Datenhaltung ausgelagert. Dadurch lassen sich Benutzer und Berechtigungen unabhängig von der allgemeinen Systemkonfiguration verwalten.

## Schutz von Verwaltungsformularen

Für Verwaltungsfunktionen wurde ein zentraler Schutz gegen Cross-Site Request Forgery (CSRF) eingeführt. Dieser soll verhindern, dass angemeldete Benutzer unbemerkt zu unerwünschten Aktionen innerhalb der Verwaltung veranlasst werden.

Die entsprechenden Schutzfunktionen wurden zentral bereitgestellt und in die betroffenen Verwaltungsformulare eingebunden. Der Login wird dabei separat behandelt. Die Einführung des zentralen CSRF-Schutzes erfolgte im Rahmen der allgemeinen Weiterentwicklung des Administrationsbereichs. Ausgangspunkt war eine Überprüfung der bestehenden Absicherung. Es gab dafür keinen konkreten Sicherheitsvorfall.

## Kontaktformular und Missbrauchsschutz

Das Kontaktformular basiert auf einer bereits vorhandenen Lösung, die im Laufe der Entwicklung weiter angepasst wurde. Zum Schutz vor unerwünschten oder automatisierten Anfragen wurden zusätzliche Maßnahmen integriert. Dazu gehören unter anderem:

- Formularvalidierung
- Spam-Erkennung
- Begrenzung wiederholter Anfragen
- Protokollierung technischer Ereignisse

Die Schutzmaßnahmen wurden im Laufe der Weiterentwicklung angepasst.

## Zugangsdaten und externe Dienste

Die Website verwendet verschiedene externe Dienste und technische Schnittstellen. Dafür benötigte Zugangsdaten und Konfigurationen werden getrennt von den öffentlich erreichbaren Webseiten verwaltet.

Im Dezember 2026 wurde die Verwaltung dieser Informationen weiter vereinheitlicht. Zugangsdaten wurden in einer zentralen Umgebungskonfiguration zusammengeführt. Ziel war es, die Wartbarkeit zu verbessern und Zugangsdaten nicht über verschiedene Programmdateien verteilen zu müssen.

## Datenintegrität

Neben dem Schutz vor unberechtigtem Zugriff spielt auch die zuverlässige Speicherung von Informationen eine Rolle. Für JSON-Dateien wurden deshalb zentrale Schreibfunktionen eingeführt und später verbessert.

Ein wichtiger Schritt war die Einführung atomarer Schreibvorgänge. Diese sollen das Risiko unvollständiger Dateien bei unterbrochenen Schreibvorgängen reduzieren.

## Entwicklung und Prüfung

Für Änderungen an der Website steht eine lokale Entwicklungsumgebung zur Verfügung. Neue Funktionen und Anpassungen können dort zunächst umgesetzt und überprüft werden. Erst anschließend werden sie in das produktive System übernommen.

Zu den dokumentierten Prüfungen gehören unter anderem:

- PHP-Syntaxprüfungen
- Funktionstests
- Prüfung von Benutzerrechten
- Formular- und Uploadtests
- Kontrolle strukturierter Daten
- Prüfung der öffentlichen Darstellung

Die durchgeführten Änderungen und Tests werden im internen Entwicklungsprotokoll festgehalten.

## Einordnung

Die beschriebenen Maßnahmen sind Teil der laufenden Weiterentwicklung der Website. Sie stellen keine vollständige Sicherheitsprüfung oder Zertifizierung des Systems dar. Die Dokumentation beschreibt ausgewählte technische Entscheidungen und Erfahrungen, ohne vertrauliche Konfigurationen oder interne Zugangsdaten offenzulegen.

## Weiterführende Kapitel

- Wie die Website übernommen wurde, beschreibt das Kapitel [Entstehung](entstehung.md).
- Details zur ausgelagerten Benutzerverwaltung und zu atomaren Schreibvorgängen stehen unter [Datenhaltung](datenhaltung.md).
- Die Abgrenzung zwischen öffentlichem Webroot und privatem Speicherbereich zeigt die [Technische Architektur](architektur.md).
