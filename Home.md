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
| Präsentationen | Folien-Ansichten mit Moderationsmodus für den Unterricht |
| InfoBook | Interaktive, medienreiche Lernseiten; Bausteine für Java, SQL und eigene HTML-Eingabemasken auf einer Seite |
| Diagramme | Struktur-, Datenfluss- und Klassendiagramme im Browser |
| Wiki | Kuratierte Lernseiten innerhalb der Plattform |

## Versionierung und Dokumentation

* Das Projekt folgt [semantischer Versionierung](https://semver.org/lang/de/). Die App-Version steht im Footer jeder Seite, alle Änderungen stehen im `CHANGELOG.md` im Haupt-Repository.
* Jede Datei beginnt mit einem Kopf mit Autor, Lizenz und Version.
* Lizenz: **CC BY-NC-SA 4.0** (Namensnennung, nicht kommerziell, gleiche Bedingungen).

## Rechtliches

Impressum und Datenschutzerklärung sind in den Admin-Einstellungen hinterlegt. Die Betreiber-Art (Schule oder Privatperson) wird dort gewählt, die Texte passen sich automatisch an. Seit Version 0.18.0 stehen gut recherchierte Mustertexte als Vorgabe bereit (Pflichtangaben nach MStV, Rechtsgrundlagen und Betroffenenrechte der DSGVO, Beschwerderecht bei der Datenschutz-Aufsicht); eigene Angaben überschreiben die Musterfelder.

## Neu in 0.18.0

* Die Übersicht der Code-Werkstatt gliedert sich in drei Kästen oben (Neues Projekt, Neuer Ordner, Verteilen) und die Liste der Ordner und Projekte darunter in voller Breite.
* Beim Anlegen eines Projekts fragt InfoCraft nur noch eine Projektart ab (von Java-Programm bis Schaltwerk), statt doppelt nach Programmiersprache und Art.
* Jede Projektart zeigt ihr eigenes Symbol in der Liste, auch die Simulatoren.
* Kellerautomat und Turingmaschine haben jetzt dieselben Funktionen wie der endliche Automat: Rückgängig, Wiederherstellen, Zoom, Einpassen, Bild-Export und Abspielen, dazu die formale Beschreibung mit Übergangstabelle.
* Das InfoBook hat einen Baustein für eigene HTML-Seiten (z. B. Eingabemasken), der in einer abgeschotteten Vorschau läuft und sich mit Java- und SQL-Fenstern kombinieren lässt.
* Behoben: Die Zustandskreise des endlichen Automaten erschienen im Browser als schwarze Fläche (ungültige Farbwerte, siehe Entwickler-Seite).

## Zielgruppe

* **Lehrkräfte** starten mit der Seite [[Block-Werkstatt-fuer-Lehrkraefte]].
* **Mitentwickler** finden technische Hintergründe auf der Seite [[Block-Werkstatt-fuer-Entwickler]].
