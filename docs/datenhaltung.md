# Datenhaltung der Lehrwerk-Website

## Wie alles begann

Am Anfang wollte ich lediglich ein Datum zentral verwalten. Dafür reichte zunächst eine einfache Textdatei. Die Idee war, das Datum an einer Stelle ändern zu können, ohne dafür mehrere Webseiten bearbeiten zu müssen.

Dann stellte sich die Frage: Was ist, wenn mehr als ein Datum verwaltet werden soll? Aus der einfachen Textdatei wurde deshalb eine JSON-Datei, in der mehrere Informationen strukturiert gespeichert werden konnten. Später kamen weitere Anforderungen hinzu, beispielsweise die Verwaltung von News.

## Warum JSON geblieben ist

Mit der Weiterentwicklung der Website stellte sich eine weitere Frage: Was passiert, wenn die Website erreichbar ist, aber die Datenbank nicht?

Die Website sollte in diesem Fall nicht vollständig von einer funktionierenden Datenbankverbindung abhängig sein. Deshalb habe ich bestimmte Informationen bewusst weiterhin in JSON-Dateien gespeichert. Dazu gehören insbesondere Daten, die für grundlegende Funktionen und die Verwaltung der Website benötigt werden.

Die Verwendung von JSON ist damit nicht nur aus der ursprünglichen einfachen Datumsverwaltung entstanden, sondern wurde später auch zu einer bewussten Entscheidung für eine geringere Abhängigkeit von der Datenbank.

## MariaDB für umfangreichere Daten

Parallel dazu verwendet die Website MariaDB. Dort werden unter anderem folgende Informationen gespeichert:

- Kontaktanfragen
- Wissenscenter-Artikel
- Personen- und Autoreninformationen
- Weitere relationale Daten

Die Datenbank eignet sich für Informationen, bei denen strukturierte Beziehungen, Abfragen und eine umfangreichere Verwaltung benötigt werden. JSON und MariaDB erfüllen damit unterschiedliche Aufgaben innerhalb der Website.

## Benutzerverwaltung

Auch die Benutzerverwaltung hat sich im Laufe der Entwicklung verändert. Ursprünglich waren die Benutzerinformationen direkt in der Konfiguration hinterlegt. Mit der Einführung einer umfangreicheren Benutzer- und Rechteverwaltung wurde diese Lösung zunehmend unpraktisch.

Deshalb habe ich die Benutzerinformationen in eine eigene JSON-Datei ausgelagert. Benutzer und Berechtigungen können dadurch unabhängig von der allgemeinen Systemkonfiguration verwaltet werden.

Ein weiterer Gedanke war die Wartbarkeit: Sollte es einmal Probleme mit der Benutzerverwaltung geben, können die entsprechenden Daten notfalls direkt in der JSON-Datei angepasst werden, ohne dafür die eigentliche Konfiguration bearbeiten zu müssen. Die Trennung erleichtert damit sowohl die reguläre Verwaltung als auch mögliche Wartungsarbeiten.

## Weiterentwicklung der JSON-Verarbeitung

Mit zunehmender Nutzung der JSON-Dateien wurde auch deren zuverlässige Verarbeitung wichtiger. Deshalb wurden zentrale Funktionen für das Lesen und Schreiben der Dateien geschaffen und später weiter verbessert.

Ein wichtiger Schritt war die Einführung atomarer Schreibvorgänge. Dabei werden Änderungen zunächst in einer temporären Datei vorbereitet und anschließend übernommen. Das soll verhindern, dass bei einem unterbrochenen Schreibvorgang eine unvollständige JSON-Datei zurückbleibt.

## Fazit

Die heutige Datenhaltung ist nicht aus einem vollständigen Architekturplan entstanden. Sie entwickelte sich aus konkreten Anforderungen. Aus der Verwaltung eines einzelnen Datums wurde zunächst eine strukturierte JSON-Lösung. Später kamen News, Benutzerverwaltung und weitere Funktionen hinzu.

Die bewusste Trennung zwischen JSON und MariaDB entstand schließlich aus der Überlegung, dass wichtige Teile der Website auch bei einer nicht erreichbaren Datenbank nutzbar bleiben sollen. Für mich zeigt diese Entwicklung, dass eine technische Lösung nicht von Anfang an für alle späteren Anforderungen ausgelegt sein muss. Wichtig ist, dass sie sich bei Bedarf nachvollziehbar weiterentwickeln lässt.

## Weiterführende Kapitel

- Das Zusammenspiel von MariaDB und JSON im Gesamtsystem zeigt die [Technische Architektur](architektur.md).
- Details zu Passwort-Hashes, Zugriffsrechten und Datenintegrität stehen unter [Sicherheit und Datenschutz](sicherheit.md).
