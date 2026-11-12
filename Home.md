# InfoCraft – die digitale Informatik-Werkstatt

InfoCraft ist eine offene Lernplattform für Informatik, die mit einfacher PHP-Infrastruktur auskommt und komplett ohne externe Dienste läuft. Schülerinnen und Schüler arbeiten in thematischen Werkstätten, Lehrkräfte verwalten Klassen, Aufgaben und Präsentationen.

## Inhalt

* [[Block-Werkstatt-fuer-Lehrkraefte]] – Didaktik, Bedienung und die komplette Block-Referenz der Block-Werkstatt
* [[Block-Werkstatt-fuer-Entwickler]] – Architektur, Programmformat, Testkonzept und CI der Block-Werkstatt

## Überblick über die Werkstätten

| Werkstatt | Kurzbeschreibung |
| --- | --- |
| Block-Werkstatt | Visuelles Programmieren mit Blöcken, Bühne, Figuren; Code-Ansicht und Portierung nach Java/Python |
| Automaten | Endliche Automaten zeichnen, Wörter prüfen, Übergangstabelle und Trap-Zustand |
| Kellerautomat | Automaten mit Kellerspeicher: Übergänge zeichnen, Wörter und Wortlisten prüfen, formale Beschreibung; dieselben Knöpfe wie der endliche Automat (Rückgängig, Bild, Zoom, Abspielen) |
| Turingmaschine | Band, Lese-/Schreibkopf und Regeln: Wörter im Einzelschritt oder am Stück prüfen, mehrere Wörter auf einmal, formale Beschreibung mit Determinismus-Warnung |
| Schaltwerk | Digitale Schaltungen: Schalter, Gatter, Flipflops und Takt verdrahten, live auswerten |
| HTML-Werkstatt | Webseiten schreiben und direkt im Browser betrachten |
| Python-Werkstatt | Python-Programme im Browser bearbeiten |
| Java-IDE | Java-Projekte mit Grafik-API, Konsole und Diagramm-Sicht |
| Assembler | Kleine VM mit Register- und Speicheransicht für Maschinennähe |
| SQL-Werkstatt | Datenbank-Übungen mit geführten Aufgaben, auch Anwendungen wie ein Shop |
| Quiz | Quiz-Baukasten mit Auswertung |
| Aufgaben & Katalog | Aufgaben verwalten, Klassen zuweisen, korrigieren, bewerten |
| InfoBook | Interaktive, medienreiche Lernseiten; Bausteine für Java, SQL und eigene HTML-Eingabemasken auf einer Seite; Präsentationsmodus mit einstellbarem Folienwechsel |
| Diagramme | Struktur-, Datenfluss- und Klassendiagramme im Browser |
| Wiki | Kuratierte Lernseiten innerhalb der Plattform |

## Versionierung und Dokumentation

* Das Projekt folgt [semantischer Versionierung](https://semver.org/lang/de/). Die App-Version steht im Footer jeder Seite, alle Änderungen stehen im `CHANGELOG.md` im Haupt-Repository.
* Jede Datei beginnt mit einem Kopf mit Autor, Lizenz und Version.
* Lizenz: **CC BY-NC-SA 4.0** (Namensnennung, nicht kommerziell, gleiche Bedingungen).

## Rechtliches

Impressum und Datenschutzerklärung sind in den Admin-Einstellungen hinterlegt. Die Betreiber-Art (Schule oder Privatperson) wird dort gewählt, die Texte passen sich automatisch an. Seit Version 0.18.0 stehen gut recherchierte Mustertexte als Vorgabe bereit (Pflichtangaben nach MStV, Rechtsgrundlagen und Betroffenenrechte der DSGVO, Beschwerderecht bei der Datenschutz-Aufsicht); eigene Angaben überschreiben die Musterfelder.

## Neu in 0.18.0

* Die Übersicht der Code-Werkstatt gliedert ihre Aktionen in Kästen und zeigt die Liste der Ordner und Projekte darunter in voller Breite.
* Beim Anlegen eines Projekts fragt InfoCraft nur noch eine Projektart ab (von Java-Programm bis Schaltwerk), statt doppelt nach Programmiersprache und Art.
* Jede Projektart zeigt ihr eigenes Symbol in der Liste, auch die Simulatoren.
* Kellerautomat und Turingmaschine haben jetzt dieselben Funktionen wie der endliche Automat: Rückgängig, Wiederherstellen, Zoom, Einpassen, Bild-Export und Abspielen, dazu die formale Beschreibung mit Übergangstabelle.
* Das InfoBook hat einen Baustein für eigene HTML-Seiten (z. B. Eingabemasken), der in einer abgeschotteten Vorschau läuft und sich mit Java- und SQL-Fenstern kombinieren lässt.
* Behoben: Die Zustandskreise des endlichen Automaten erschienen im Browser als schwarze Fläche (ungültige Farbwerte, siehe Entwickler-Seite).

## Neu in 0.19.0

* Die Code-Werkstatt hat den Knopf **Projekt verteilen** als aufklappbaren Knopf oben rechts; neue Ordner legt man direkt bei der Ordnerliste an, auch auf der Hauptebene, Unterordner gibt es weiterhin am jeweiligen Ordner.
* Der **Präsentationsmodus** ist jetzt Teil des InfoBook: Folienwechsel von 5, 10, 15 oder 30 Sekunden, Fortschrittsbalken und Tastatursteuerung. Das eigene Modul Präsentationen ist entfallen, bestehende Decks bleiben über ihre Direktlinks erreichbar.
* Der **Demo-Modus** lässt sich in den Admin-Einstellungen ein- und ausschalten; dort gibt es zusätzlich eine **Ankündigung**, die allen auf der Startseite angezeigt wird.
* Rechte sind geschärft: Der CSV-Import und die Bereiche „Jahrgangsstufe 10“ und „Systemstatus“ auf der Startseite sehen nur Admins, Lehrkräfte sehen in der Nutzerverwaltung nur ihre eigenen Klassen.
* Das Impressum zeigt die Anbieterangaben als strukturierte Tabelle (Angaben gemäß § 5 DDG).

## Neu in 0.20.0

* Die linke InfoBook-Navigation zeigt nur noch die Seiten des aktuell gewählten Abschnitts; das Eingabefeld für eine neue Seite steht genau einmal am Ende der Liste.
* Der aktive Abschnitt ist als Beschriftung hervorgehoben, die übrigen Abschnitte bleiben als Verweise erreichbar; „Neuer Abschnitt“ ist aufklappbar.
* Eigene Bereiche anderer Konten sind für Schülerinnen und Schüler nicht mehr in der Navigation sichtbar.

## Neu in 0.21.0

* Die Buchansicht und die Seitenansicht eines InfoBooks sehen jetzt gleich aus: beide nutzen dieselbe Kopfzeile und dieselbe Seitennavigation.
* Eine Breadcrumb (Buch › Abschnitt › Seite) zeigt jederzeit, wo man sich im InfoBook befindet; der Abschnittseintrag öffnet die Abschnittsansicht mit Karten für alle Seiten.
* Der Buch-Link startet direkt auf der zuletzt besuchten Seite, ohne Verlauf auf der ersten Seite des Buchs.
* Der Ein-/Ausklapp-Knopf der Navigation ist ein dezenter Icon-Knopf im Stil der Kopfzeile.

## Neu in 0.22.0

* Die Abschnitte in der InfoBook-Navigation sind aufklappbar; InfoCraft merkt sich den Zustand je Abschnitt im Browser.
* Das Eingabefeld "Neue Seite" steht genau einmal, egal wie viele Abschnitte geöffnet sind; der Buchpaket-Import sitzt an fester Stelle unten in der Navigation.
* Leere Abschnitte zeigen dasselbe Karten-Design wie gefüllte, mit einer Platzhalter-Karte.
* Der Präsentationsmodus blendet die Elemente einer Seite einzeln per Klick ein (Leertaste oder Pfeiltaste rechts), statt automatisch weiterzuschalten; Pfeiltaste links blendet rückwärts aus.
* Die Vorschau einer InfoBook-Seite öffnet im gleichen Fenster.
* Die Klassenkarte im Diagramm-Baustein des InfoBook zeigt einen echten UML-Kasten mit Attributen und Methoden, im Editor und im Lesemodus.

## Zielgruppe

* **Lehrkräfte** starten mit der Seite [[Block-Werkstatt-fuer-Lehrkraefte]].
* **Mitentwickler** finden technische Hintergründe auf der Seite [[Block-Werkstatt-fuer-Entwickler]].
