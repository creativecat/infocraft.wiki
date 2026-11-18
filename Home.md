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
| Netzwerk-Werkstatt | Ein simuliertes Heimnetz mit Router, Geräten, Browser, Webserver und DNS: eigene Webseiten bauen, freischalten und über IP oder Domain aufrufen, Beispielseiten laden, Seiten mit der HTML-Werkstatt austauschen, Drucker per Kabel oder WLAN anbinden, für die Oberstufe OSI-Schichten anzeigen, Geräte frei verschieben, Router mit echten Ports; Geräte-Logs je Webserver (Zeit, Quell-IP, Pfad, Statuscode); Missionen lösen |
| Assembler | Kleine VM mit Register- und Speicheransicht für Maschinennähe |
| SQL-Werkstatt | Datenbank-Übungen mit geführten Aufgaben, Anwendungen wie ein Shop und erzählte SQL-Abenteuer mit Kapiteln |
| Quiz | Quiz-Baukasten mit Auswertung |
| Aufgaben & Katalog | Aufgaben verwalten, Klassen zuweisen, korrigieren, bewerten |
| InfoBook | Interaktive, medienreiche Lernseiten; Bausteine für Java, SQL und eigene HTML-Eingabemasken auf einer Seite; Präsentationsmodus mit schrittweisem Einblenden der Elemente |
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

## Neu in 0.23.0

* Im Bearbeitungsmodus einer InfoBook-Seite legt der Kontextbereich für jedes Element fest, in welchem Schritt es erscheint (gleiche Nummern erscheinen gemeinsam) und mit welcher Animation es einblendet: weich, von unten, von links oder als Zoom. Die Anzeige "Schritt X / Y" nennt den Fortschritt, und die Folie passt in den Bildschirm, statt zu übergroß zu scrollen.
* Das Ein-/Ausklapp-Icon der InfoBook-Navigation zeigt "«" und "»" statt des bisherigen Hamburger-Icons, das die Hauptnavigation daneben weiterhin nutzt.
* Der Hinweis "Freie Fläche" ist aus dem Editor entfernt.
* Zwei importierbare Beispiel-Buchpakete für Informatik 9 liegen im Repository unter docs/beispielpakete: "if-Anweisungen in Java" (11 Seiten) und "Vererbung in Java" (10 Seiten), beide mit Schritten und Animationen.

## Neu in 0.32.0 (Design-Überarbeitung, #241 und #242)

* **Helles, ruhiges Design (#241)**: Die ganze Oberfläche ist auf ein helles Farbschema umgestellt (hintergründiges Grauweiss, blaue Akzentfarbe, System-Schriftart). Sidebar und Topbar sind hell und halbtransparent mit weichem Weichzeichner-Effekt, Knöpfe sind als abgerundete Pillen gestaltet, runde Icon-Knöpfe und ein sanfter Fokus-Ring kommen dazu. Formularfelder, Tabellen (Zebra-Streifen und Hover), Karten und die Login-Seite folgen demselben Stil. Alles reine CSS-Überschreibungen, keine Templates zerstört.
* **Vektor-Icons statt Emoji (#242)**: Navigation, Startseiten-Karten, Login-Banner und Modul-Icons nutzen jetzt einheitliche Vektor-Icons aus der lizenzierten IcoMoon-Auswahl (40 Icons, eingebettet als SVG-Masken, Colorierung per currentColor). Die Icons skalieren sauber, folgen der Textfarbe und ersetzen die bisherigen Emoji (Hammer, Schloss, Häuschen und Co.). Modul-Icons werden zentral über `ic_module_icon()` in `src/Support.php` je Modul-Slug zugeordnet.
* **Tests**: 821 UI-Tests (5 neue zur Design-Runde), Version 0.32.0, ASSET_VERSION 87.

## Neu in 0.33.0 (Icon-Umbau komplett, Wiki-Modul entfernt)

* **Icons überall**: Die Vektor-Icons aus Runde 33 laufen jetzt durch die komplette Oberfläche, auch über alle Unterseiten (Werkstatt-Details, InfoBook-Leiste, Prüfungs- und Quiz-Seiten, Moderationsansicht). Emoji-Icons (Hammer, Play/Stop-Dreiecke, Hamburger, Disketten & Co.) sind flächendeckend ersetzt; die Icon-Auswahl ist auf 120 IcoMoon-Icons gewachsen.
* **Icon-Wechsel nach Rückmeldung**: HTML-Werkstatt nutzt jetzt `icon-embed2`, Diagramme `icon-design`, das Hauptmenü `icon-menu8`, Quizze `icon-trophy3`, Prüfungen `icon-clipboard2`.
* **Wiki-Modul entfernt**: Das separate Wiki-Modul ist raus; InfoBooks decken dieselben Anwendungsfälle ab (Schritt-für-Schritt-Seiten, Präsentieren, Verteilen an Klassen). Bestehende Wiki-Datenbankinhalte bleiben unangetastet.
* **Tests**: 826 UI-Tests (5 neue zur Icon-Runde), Version 0.33.0, ASSET_VERSION 88.

## Zielgruppe

* **Lehrkräfte** starten mit der Seite [[Block-Werkstatt-fuer-Lehrkraefte]].
* **Mitentwickler** finden technische Hintergründe auf der Seite [[Block-Werkstatt-fuer-Entwickler]].
