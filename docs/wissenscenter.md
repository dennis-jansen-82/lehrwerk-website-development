# Entwicklung des Lehrwerk-Wissenscenters

## Wie die Idee entstand

Die Idee für das Wissenscenter entstand nicht aus einem fertigen Konzept für einen neuen Websitebereich. Ausgangspunkt war die Frage, wie wir mit der Website mehr Menschen erreichen und im besten Fall auch neue Teilnehmende gewinnen können.

Klassische Werbung wollte ich dafür nicht machen. In einem längeren Gespräch und einer gemeinsamen Reflexion mit einer KI beschäftigte ich mich deshalb mit einer anderen Frage: Menschen besuchen unsere Website und können sehen, welche Umschulungen und Angebote wir haben. Aber warum sollten sie sich gerade für Lehrwerk entscheiden? Was machen wir besonders oder anders? Und wodurch entsteht Vertrauen?

Dabei wurde mir bewusst, dass wir als regionaler Bildungsträger einer von vielen Anbietern sind. Die Antwort sollte deshalb nicht darin bestehen, uns mit möglichst großen Werbeversprechen von anderen abzuheben. Stattdessen entstand der Gedanke, stärker auf Ehrlichkeit und Transparenz zu setzen. Wir wollten nicht nur zeigen, welche Angebote Lehrwerk hat, sondern auch, wie wir arbeiten, was uns wichtig ist und welche Menschen und Erfahrungen dahinterstehen. Aus diesen Überlegungen entwickelte sich schließlich die Idee für das Wissenscenter.

## Vom Gedanken zum Wissenscenter

Im Laufe der Gespräche mit der KI entstand die Idee, einen eigenen Wissenscenter-Bereich auf der Website einzurichten. Dort sollten Informationen, Erfahrungen und fachliche Beiträge einen Platz bekommen, die über die eigentlichen Kurs- und Angebotsseiten hinausgehen.

Gleichzeitig stellte sich die Frage, wie sich die Glaubwürdigkeit der Website stärken lässt. Dabei entstand ein einfacher Gedanke:

Artikel -> Mitarbeiter -> öffentliches Profil

Hinter den veröffentlichten Inhalten stehen echte Menschen, die mit ihrer Arbeit und ihren Erfahrungen verbunden werden können. Über strukturierte Daten wie Schema.org sollten diese Zusammenhänge auch für Suchmaschinen nachvollziehbar und zuordenbar werden. Die Idee war nicht, möglichst viele technische Verknüpfungen zu schaffen, sondern die Menschen hinter den Inhalten sichtbar zu machen. So entwickelten sich das Wissenscenter und die Personenverknüpfungen als miteinander verbundene Bestandteile der Website.

## Warum ein eigener Editor notwendig war

Bei der Planung des Wissenscenters war von Anfang an klar, dass eine Möglichkeit zur einfachen Artikelverwaltung benötigt wird. Für mich allein hätte auch eine einfache technische Lösung ausgereicht. Allerdings sollte das Wissenscenter nicht davon abhängig sein, dass ausschließlich ich Artikel erstellen und veröffentlichen kann.

Was passiert, wenn ein anderer Mitarbeiter einen Artikel schreiben möchte? Wie kann er das machen, ohne sich vorher mit HTML, Datenbanken oder der technischen Struktur der Website beschäftigen zu müssen?

Daraus entstand die Anforderung an einen eigenen Editor. Er sollte möglichst einfach und selbsterklärend bedienbar sein und keine umfangreiche Einweisung benötigen. Die technische Umsetzung sollte dabei im Hintergrund bleiben. Im Vordergrund steht die Möglichkeit, einen Artikel zu schreiben, zu bearbeiten und für die Veröffentlichung vorzubereiten. Der Editor wurde anschließend mit den Anforderungen des Wissenscenters schrittweise weiterentwickelt.

## Entwicklung des Editors

Der Wissenscenter-Editor wurde von Anfang an mit den grundlegenden Funktionen für die Erstellung und Veröffentlichung von Artikeln entwickelt. Dazu gehörten unter anderem:

- Titel und Artikelinhalt
- Autorenverwaltung
- Beitragsbilder
- Vorschaufunktion
- Veröffentlichung und Bearbeitung

Diese Funktionen wurden nicht erst nachträglich als einzelne Erweiterungen hinzugefügt. Im Laufe der Entwicklung wurden sie jedoch immer wieder angepasst und verbessert.

Dabei ging es nicht ausschließlich um neue technische Möglichkeiten. Von Anfang an war mir wichtig, dass das Wissenscenter sowohl für die Menschen, die Artikel erstellen, als auch für die Leser angenehm zu benutzen ist. Der Editor sollte verständlich und möglichst selbsterklärend sein. Gleichzeitig sollten veröffentlichte Artikel übersichtlich dargestellt werden und sich angenehm lesen lassen. Die späteren Überarbeitungen dienten deshalb auch dazu, bestehende Abläufe zu vereinfachen und die Bedienbarkeit weiter zu verbessern.

## Technische Umsetzung

Das Wissenscenter ist Bestandteil der bestehenden PHP-Website und verwendet MariaDB zur Speicherung der Artikel und zugehörigen Informationen. Die öffentliche Darstellung und die Verwaltung sind voneinander getrennt.

Artikel werden über den Administrationsbereich erstellt und bearbeitet. Die öffentliche Website übernimmt anschließend die Darstellung der veröffentlichten Inhalte. Dabei werden gemeinsame Funktionen verwendet, um wiederkehrende Aufgaben zentral zu verarbeiten.

## Artikelverwaltung

Die Artikelverwaltung unterstützt verschiedene Schritte des redaktionellen Arbeitsablaufs. Dazu gehören:

- Artikel erstellen und bearbeiten
- Titel, Beschreibung und Inhalt pflegen
- Autoren zuordnen
- Beitragsbilder verwalten
- Entwürfe speichern
- Vorschau vor der Veröffentlichung
- Artikel veröffentlichen
- Verwandte Artikel auswählen

Die Artikelinhalte werden intern als HTML gespeichert. Diese Entscheidung wurde auch bei späteren Überarbeitungen des Editors beibehalten. Im Dezember 2026 wurde die Bedienoberfläche noch einmal überarbeitet. Dabei wurden unter anderem eine HTML-Hilfsleiste, eine Artikelsuche und eine einfachere Auswahl verwandter Artikel ergänzt. Die vorhandene Datenbankstruktur und die bestehenden Artikel blieben dabei kompatibel.

## Autoren und Gastautoren

Das Wissenscenter unterscheidet zwischen festen Autoren und Gastautoren. Feste Autoren können über die Personenverwaltung gepflegt und mit ihren öffentlichen Profilen verbunden werden. Gastautoren werden artikelbezogen geführt. Dadurch können auch Menschen Beiträge veröffentlichen, die nicht dauerhaft zur Lehrwerk GmbH gehören.

Ein wichtiger Bestandteil ist die historische Zuordnung der Beiträge. Veröffentlichte Artikel sollen ihre ursprüngliche Urheberschaft behalten, auch wenn sich später die Rolle oder Zugehörigkeit einer Person ändert. Dafür werden bestimmte Autoreninformationen zusätzlich beim jeweiligen Artikel gespeichert.

## Personenverknüpfung und Schema.org

Ein ursprünglicher Gedanke bei der Entwicklung des Wissenscenters war:

Artikel -> Mitarbeiter -> öffentliches Profil

Die Inhalte sollten nicht anonym für sich stehen, sondern mit den Menschen verbunden werden können, die dahinterstehen. Dafür wurden die Artikelverwaltung, die Personenverwaltung und die Teamseite miteinander verknüpft.

Zusätzlich verwendet die Website strukturierte Daten nach Schema.org. Damit können Informationen über Artikel, Autoren und das Unternehmen auch maschinenlesbar miteinander verbunden werden. Die Verknüpfung erfolgt unter anderem über eindeutige Personenkennungen. So kann ein Artikel sowohl sichtbar auf das Profil seines Autors verweisen als auch strukturierte Informationen zur Person enthalten.

## Interne Artikelverknüpfungen

Neben der Verbindung zwischen Artikeln und Personen sollten auch die Inhalte untereinander sinnvoll verknüpft werden können. Dafür wurde eine Empfehlungsfunktion entwickelt. Im Editor können passende Artikel ausgewählt werden, die anschließend als weiterführende Inhalte angezeigt werden.

Die technische Umsetzung dieser Funktion wurde im Laufe der Entwicklung mehrfach überarbeitet. Ziel war es, die Auswahl für die Autoren einfacher zu gestalten und die Verknüpfungen nicht jedes Mal manuell im Artikeltext erstellen zu müssen.

## Weiterentwicklung statt Neuentwicklung

Bei späteren Überarbeitungen stand nicht immer die Erweiterung des Funktionsumfangs im Mittelpunkt. Ein Beispiel ist die Überarbeitung des Editors im Dezember 2026. Die vorhandene Datenbankstruktur und das HTML-Speicherformat wurden beibehalten. Statt ein neues Redaktionssystem einzuführen, wurden die bestehenden Arbeitsabläufe verständlicher gestaltet.

Technische Details wie IDs und Slugs rückten in der Benutzeroberfläche stärker in den Hintergrund. Für die Autoren sollten die Inhalte und ihre Bearbeitung im Mittelpunkt stehen. Die Weiterentwicklung orientierte sich damit weiterhin an der ursprünglichen Anforderung: Ein Werkzeug, das auch andere Mitarbeitende ohne umfangreiche Einweisung nutzen können.

## Weiterführende Kapitel

- Wie die Artikel- und Personendaten in MariaDB organisiert sind, erläutert das Kapitel [Datenhaltung](datenhaltung.md).
- Die Einbindung des Wissenscenters in das Gesamtsystem beschreibt die [Technische Architektur](architektur.md).
- Hintergründe zur Zusammenarbeit mit KI und zu strukturierten Daten stehen in den [Persönlichen Erfahrungen](erfahrungen.md).
