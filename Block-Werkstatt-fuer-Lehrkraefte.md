# Block-Werkstatt für Lehrkräfte

Diese Seite erklärt die Block-Werkstatt für den Unterricht: Bedienung, didaktische Konzepte und die komplette Block-Referenz. Technische Details stehen auf der Seite [[Block-Werkstatt-fuer-Entwickler]].

## Worum es geht

Die Block-Werkstatt ist ein editoriales Programmierlern-Environment im Stil klassischer Block-Plattformen: Schülerinnen und Schüler bauen Programme, indem sie farbige Blöcke aneinanderstecken. Die Blöcke steuern Figuren auf einer Bühne. Es gibt kein Installieren, kein Setup, kein CDN – die Werkstatt läuft als Teil von InfoCraft direkt im Browser.

Besonderheit gegenüber anderen Block-Editoren: Das fertige Block-Programm kann jederzeit als **objektorientierter Java- oder Python-Code** angezeigt, heruntergeladen oder direkt als neues Java-/Python-Projekt in die zugehörige Werkstatt übernommen werden. Damit ist die Block-Werkstatt eine Brücke vom visuellen Programmieren zum „richtigen“ Code im selben Tool.

## Der Bildschirm

* **Links**: Kategorie-Knöpfe. Jeder Knopf trägt die Farbe der Blöcke dahinter. Darunter erscheint die Block-Sammlung der gewählten Kategorie.
* **Mitte**: Die Skriptfläche. Hier liegen die Skripte der ausgewählten Figur. Neue Blöcke zieht man aus der Sammlung hierher, bestehende Blöcke verschiebt man frei oder steckt sie aneinander.
* **Rechts oben**: Die Bühne mit allen Figuren. Über der Bühne stehen die Knöpfe ▶ (Start), ⏹ (Stopp) und weitere Werkzeug-Knöpfe.
* **Unten links**: Figurenliste inklusive der Bühne selbst. Ein Klick wählt die Figur aus, deren Skripte man bearbeitet.

## Lernmodus und Expertenmodus

In der Werkstattleiste schaltet ein zweiteiliger Schalter zwischen den Stufen um; die aktive Seite ist farbig hervorgehoben. Die Wahl wird je Konto gespeichert und gilt damit auch am anderen Gerät, der Lernmodus ist der Standard:

* **🧠 Lernmodus** (Standard): Nur die Grundbausteine, ohne Variablen und Nachrichten. Jede Kategorie zeigt genau die Blöcke, die für die ersten eigenen Programme nötig sind.
* **🎓 Expertenmodus**: Zusätzlich Variablen, Nachrichten, die erweiterten Blöcke, der Knopf für die Java-/Python-Ansicht und die Konsole zum Steuern der Figuren per Textbefehl.

Die Begriffe sind bewusst wertschätzend gewählt: Niemand ist „Anfänger“, der Lernmodus ist der normale Modus, und der Expertenmodus ist ein Ziel, das man sich erarbeitet.

Didaktischer Vorschlag: Erstes Halbjahr im Lernmodus arbeiten, spätestens beim Thema „Objekte“ (siehe unten) gemeinsam in den Expertenmodus wechseln und die Code-Ansicht entdecken lassen.

## Das Koordinatensystem

Die Bühne ist 480 Punkte breit und 360 Punkte hoch. Der Ursprung (0, 0) liegt **oben links**, wie in der HTML-, Python- und Java-Werkstatt von InfoCraft:

* x wächst nach rechts (0 bis 480),
* y wächst nach unten (0 bis 360),
* die Bühnenmitte liegt bei x = 240, y = 180.

Richtungen werden in Grad angegeben: 0 Grad zeigt nach oben, 90 Grad nach rechts, 180 Grad nach unten, 270 Grad nach links. Ältere Programme werden beim Laden automatisch umgerechnet.

## Die Kategorien und ihre Blöcke

Legende: 🧠 = im Lernmodus sichtbar, 🎓 = nur im Expertenmodus. Eingabewerte in `Schrägdruck` sind Vorgaben, die man frei ändern kann.

### Ereignisse (orange)

Blöcke mit runder Kopf-Spitze starten Skripte.

| Block | Stufe | Wirkung |
| --- | --- | --- |
| Wenn ▶ angeklickt wird | 🧠 | Startet beim Klick auf den Start-Knopf |
| Wenn Taste `Leertaste` gedrückt wird | 🧠 | Startet bei Tastendruck (auch Buchstaben und Ziffern) |
| Wenn ich `Nachricht 1` erhalte | 🎓 | Startet, wenn jemand diese Nachricht sendet |
| Wenn ich angeklickt werde | 🧠 | Startet bei Klick auf die Figur auf der Bühne |
| Wenn ich als Klon gestartet werde | 🧠 | Startet das Skript in jedem neu erzeugten Klon |
| sende `Nachricht 1` | 🎓 | Startet alle Empfänger-Skripte dieser Nachricht |
| sende `Nachricht 1` und warte | 🎓 | Wie senden, wartet aber bis alle Empfänger fertig sind |

### Bewegung (blau)

| Block | Stufe | Wirkung |
| --- | --- | --- |
| gehe `10` Schritte | 🧠 | Bewegt in aktueller Richtung |
| drehe dich ↻ um `15` Grad / drehe dich ↺ um `15` Grad | 🧠 | Drehung im oder gegen den Uhrzeigersinn |
| gehe zu x: `240` y: `180` | 🧠 | Setzt die Position (Mitte als Vorgabe) |
| setze Richtung auf `90` Grad | 🧠 | 0 = oben, 90 = rechts |
| ändere x um `10` / setze x auf `0` | 🧠 | Waagerechte Position |
| ändere y um `10` / setze y auf `0` | 🧠 | Senkrechte Position |
| gleite in `1` Sekunden zu x: `0` y: `0` | 🧠 | Weiche, gleichmäßige Bewegung zum Ziel |
| pralle vom Rand ab | 🎓 | An der Wand umkehren |
| drehe dich zu `Roboter` | 🎓 | Auf eine andere Figur ausrichten |

### Aussehen (violett)

| Block | Stufe | Wirkung |
| --- | --- | --- |
| sage `Hallo!` für `2` Sekunden / sage `Hallo!` | 🧠 | Sprechblase |
| denke `Hmm...` / denke `Hmm...` für `2` Sekunden | 🧠 | Denkblase |
| zeige dich / verstecke dich | 🧠 | Sichtbarkeit |
| wechsle zu Kostüm `Roboter` / wechsle zum nächsten Kostüm | 🧠 | Roboter, Rakete, Fisch oder Ball |
| ändere Größe um `10` % / setze Größe auf `100` % | 🧠 | Skalierung |
| ändere Farbeffekt um `25` / setze Farbeffekt auf `0` / Farbeffekte aus | 🎓 | Farbton-Effekt |
| gehe zu vorderster Ebene / gehe `1` Ebenen nach hinten | 🎓 | Ebenen vor und zurück |

### Klang (rot)

| Block | Stufe | Wirkung |
| --- | --- | --- |
| spiele Ton `♪ C (tief)` für `1` Sekunden | 🧠 | Spielt einen Ton (C bis c) über die Browser-Klangerzeugung |
| starte Ton `♪ C (tief)` | 🧠 | Startet den Ton ohne Warten |
| stoppe alle Töne | 🧠 | Beendet alle laufenden Töne |
| setze Lautstärke auf `100` % | 🧠 | Lautstärke für Töne |
| Lautstärke (Pille) | 🧠 | Wert-Baustein für die aktuelle Lautstärke |

### Steuerung (grün)

| Block | Stufe | Wirkung |
| --- | --- | --- |
| warte `1` Sekunden | 🧠 | Pause |
| wiederhole `10` mal { } | 🧠 | Zählschleife mit Öffnung |
| wenn { } dann { } / wenn { } dann { } sonst { } | 🧠 | Verzweigung, Bedingung ist ein sechseckiger Baustein |
| wiederhole fortlaufend { } | 🧠 | Endlosschleife |
| warte bis { } | 🧠 | Wartet, bis die Bedingung wahr ist |
| wiederhole bis { } | 🧠 | Wiederholt, bis die Bedingung wahr ist |
| stoppe alles | 🧠 | Hält alle Skripte an |
| erzeuge Klon von `Figur` | 🧠 | Legt eine Kopie einer Figur auf die Bühne und startet deren Klon-Skript, maximal 300 Klone |
| lösche diesen Klon | 🧠 | Entfernt den Klon, beim Original passiert nichts |

### Wahrnehmung (türkis)

| Block | Stufe | Wirkung |
| --- | --- | --- |
| Taste `Leertaste` gedrückt? | 🧠 | Wahr/Falsch-Baustein |
| berühre ich den Rand? | 🧠 | Wahr/Falsch, für Abprall-Logik |
| x-Position / y-Position / Richtung (Pillen) | 🧠 | Werte der Figur abfragen |
| Stoppuhr (Pille) / setze Stoppuhr zurück | 🧠 | Zeit messen |
| Maus-x / Maus-y (Pillen) | 🧠 | Zeigerposition |
| Maus gedrückt? | 🎓 | Wahr/Falsch |
| berühre ich `Roboter`? | 🎓 | Kollision mit einer anderen Figur |
| Abstand zu `Roboter` (Pille) | 🎓 | Abstandsmessung |

### Operatoren (grün)

| Block | Stufe | Wirkung |
| --- | --- | --- |
| `+` `−` `×` `/` (Pillen) | 🧠 | Grundrechenarten |
| Zufallszahl von `1` bis `10` (Pille) | 🧠 | Zufall |
| `>` `<` `=` | 🧠 | Vergleiche |
| `und` / `oder` / `nicht` | 🧠 | Logische Verknüpfung |
| Rest von `7` durch `2` (Pille) | 🎓 | Modulo |
| runde `3.7` (Pille) | 🎓 | Runden |
| Wurzel von `16` / Betrag von `-5` (Pille) | 🎓 | Weitere Rechenfunktionen |
| verbinde `Apfel` und `Birne` (Pille) | 🎓 | Texte zusammenfügen |
| Buchstabe `1` von `Hallo` (Pille) | 🎓 | Einzelner Buchstabe |
| Länge von `Hallo` (Pille) | 🎓 | Textlänge |

### Variablen (pink, nur 🎓)

Die Kategorie Variablen erscheint nur im Expertenmodus. Über „Neue Variable“ entstehen eigene Werte mit „setze auf“, „ändere um“ und einer Pille zum Abfragen. Dazu kommen **Listen** (auch nur 🎓): „füge zu Liste hinzu“, „lösche n. aus Liste“, „ersetze n. durch“, „n. Eintrag von“ (Pille), „Länge von“ (Pille) und „enthält?“ (Baustein). Neue Listen legt der Listen-Knopf neben den Variablen an.

### Meine Blöcke (violett)

Eigene Bausteine ohne Parameter: „Definiere `Mein Baustein`“ startet ein Skript, der zugehörige Block mit dem Baustein-Namen ruft es auf. Der Baustein-Knopf in der Werkzeugleiste legt neue Bausteine an. So lassen sich wiederkehrende Abläufe benennen, ein Baustein darf weitere Bausteine aufrufen (bis Tiefe 64).

### Bühne (türkis, nur bei ausgewählter Bühne)

Wählt man in der Figurenliste die Bühne aus, gibt es eine eigene Kategorie: „wechsle zu Hintergrund“ (Papier, Sonnenaufgang, Meer, Wiese) und „nächster Hintergrund“. Der Hintergrund wird hinter die Figuren gezeichnet und bleibt beim Figurenwechsel stehen.

### Stift (oliv)

Linien auf die Bühne zeichnen: Stift ab (zeichnet ab jetzt der Bewegung entlang), Stift hoch (zeichnet nicht mehr), Stiftfarbe wählen (schwarz, rot, blau, grün), alle Spuren löschen.

## Die Code-Ansicht (Expertenmodus)

Der Knopf **Java / Python** über der Bühne öffnet einen Dialog mit dem aktuellen Block-Programm als echtem, objektorientiertem Code:

* **Java**: Eine Datei mit einer Basisklasse `Figur` und je Figur eine eigene Klasse (z. B. `class Roboter extends Figur`) mit den Skripten als Methoden. Skripte mit Start-Bedingung (▶-Block) werden in `main` als Threads gestartet.
* **Python**: Dasselbe Design mit Klassenvererbung (`class Roboter(Figur):`), `self`-Methoden und dem `threading`-Modul.

Die Skript-Zeilen erscheinen als Kommentare über den erzeugten Methoden, damit die Zuordnung Block zu Code sichtbar bleibt. Drei Knöpfe unten: **Kopieren** (in die Zwischenablage), **Datei laden** (als `.java` bzw. `.py`) und **Als neues Projekt übernehmen** (legt direkt ein Java- oder Python-Projekt in der zugehörigen Werkstatt an, mit dem Code als Startpunkt).

Damit lässt sich im Unterricht zeigen, was „Objekt“ bedeutet: Jede Figur ist ein Objekt mit eigenen Attributen (Position, Richtung, Kostüm) und eigenen Methoden (ihre Skripte).

## Die Konsole (Expertenmodus)

Unter der Bühne öffnet der Expertenmodus eine Konsole. Damit kann man Figuren per Textbefehl steuern, auch während ein Programm läuft:

| Befehl | Wirkung |
| --- | --- |
| `hilfe` | Zeigt alle Befehle |
| `info` | Listet alle Figuren mit Position und Richtung |
| `gehe 50` | Bewegt die ausgewählte Figur 50 Schritte |
| `drehe 90` | Dreht die ausgewählte Figur |
| `x 100` / `y 200` | Setzt die Position |
| `zeige` / `verstecke` | Sichtbarkeit umschalten |
| `sage Hallo!` | Sprechblase setzen |
| `kostuem 2` | Kostüm per Nummer wählen |
| `ton c4 2` | Ton c4 für 2 Sekunden |
| `sende nachricht1` | Löst Empfänger-Skripte aus |
| `stoppe` | Hält alle laufenden Skripte an |

Mit dem Figurennamen als Präfix steuert man gezielt: `robo.gehe 50` bewegt nur die Figur „robo“. Auch Namen mit Leerzeichen funktionieren (`Figur 1.gehe 50`). Die Konsole ist ein Sprachrohr für die Objekt-Idee: Man spricht ein bestimmtes Objekt an und es antwortet.

## Bedienhinweise fürs Ziehen

* Beim Ziehen bleibt der Block an seinem Platz sichtbar (leicht abgedunkelt) und zieht erst beim Loslassen um. So verliert man nichts mehr aus den Augen.
* Beim Einfügen in eine Öffnung (Schleifenkörper, Dann-Zweig) zeigt eine Linie die genaue Einfügestelle: eine waagerechte Linie zwischen zwei Blöcken, eine kleine Linie am oberen Rand für „ganz vorne“.
* Ein Block samt aller innen steckenden Blöcke zieht immer als ganzes.

## Die Automaten-Werkstatt

Für das Thema „Formale Sprachen und endliche Automaten“ (Oberstufe) hat die Code-Werkstatt einen eigenen Projekttyp **Automaten**: Zustände zeichnen, benennen und verschieben, Übergänge mit Eingabezeichen beschriften, Start- und Endzustände markieren. Wörter lassen sich sofort, im Einzelschritt, als Animation und als ganze Liste prüfen; ein Knopf ergänzt alle fehlenden Übergänge in einen Trap-Zustand. Daneben stehen der Automat als 5-Tupel mit Übergangstabelle, eine Analyse (deterministisch? vollständig?) sowie der Export als PNG-Bild und als Datei bereit.

Drei weitere Simulator-Werkstätten ergänzen die Reihe (jeweils mit Startprojekt, LehrplanPLUS Bayern):

* **Kellerautomat** (Informatik 11, kontextfreie Sprachen): Zustände und Übergänge zeichnen, zusätzlich wird der Keller mitgeschrieben. Wörter einzeln oder als Liste prüfen, Akzeptanz per Endzustand oder leerem Keller, dazu die formale Beschreibung. Startprojekt: aⁿbⁿ.
* **Turingmaschine** (Informatik 13, Grenzen der Berechenbarkeit): Regeln aus Zustand, gelesenem und geschriebenem Zeichen, Bewegung und Folgezustand. Wörter am Stück oder Schritt für Schritt prüfen, das Band bleibt sichtbar. Startprojekt: Binär-Inkrement (1011 wird zu 1100).
* **Schaltwerk** (Digitaltechnik): Schalter, Lampen, UND, ODER, NICHT, NAND, XOR, Takt und D-Flipflop platzieren und verdrahten. Das Netz wird live ausgewertet, der Takt-Knopf treibt Flipflops an. Startprojekt: Halbaddierer.

Seit Version 0.18.0 nutzen Kellerautomat und Turingmaschine dieselben Knöpfe wie der endliche Automat: Rückgängig und Wiederherstellen, Vergrößern, Verkleinern, Einpassen, Bild-Export und Abspielen. Beide zeigen ihre formale Beschreibung als Tupel mit Übergangstabelle; die Turingmaschine prüft zusätzlich mehrere Wörter auf einmal und warnt, wenn die Regeln nicht deterministisch sind. Die gemeinsamen Funktionen sind einmal umgesetzt und werden von allen Werkstätten benutzt.

## Neue Funktionen der Block-Werkstatt (0.17.0)

* **Klone**: Figuren vervielfältigen, jeder Klon läuft sein eigenes Skript („Wenn ich als Klon gestartet werde“), Obergrenze 300 Klone.
* **Listen** (Expertenmodus): Werte sammeln, abfragen und ändern, Grundlage für Wetten, Highscores und Statistiken.
* **Eigene Bausteine**: Wiederkehrende Abläufe benennen und aufrufen.
* **Bühnen-Hintergründe**: Vier Szenen (Papier, Sonnenaufgang, Meer, Wiese) für kleine Geschichten.
* **Vorlagen**: Fertige Beispielprogramme (Roboter-Dialog, Zeichner, Verfolger) per Klick in den Editor laden.
* **Vollbild**: Die Bühne als große Präsentationsfläche, ein Klick blendet den Editor aus.

Impressum und Datenschutzerklärung verwalten Lehrkräfte in den Admin-Einstellungen; die Betreiber-Art (Schule oder Privatperson) passt die Texte automatisch an. Seit Version 0.18.0 steht eine gut recherchierte Mustervorlage als Vorgabetext bereit: Pflichtangaben nach § 18 Abs. 2 MStV je Betreiber-Art, Katalog der verarbeiteten Daten, Rechtsgrundlagen nach Art. 6 DSGVO, Hinweise zur Speicherdauer, Betroffenenrechte nach Art. 15 bis 21 DSGVO und das Beschwerderecht bei der Datenschutz-Aufsicht (BayLDA). Das Formular zeigt die Muster bereits vorbefüllt; eigene Angaben überschreiben jeweils nur das passende Feld.

## Neu in Runde 18 (0.18.0)

* **Übersicht**: Drei Kästen oben (Neues Projekt, Neuer Ordner, Verteilen), darunter die Liste der Ordner und Projekte in voller Breite. Beim Anlegen fragt InfoCraft nur noch eine **Projektart** ab (Java-Programm, Python-Programm, Assembler, HTML-Seite, Blöcke, Automat, Kellerautomat, Turingmaschine, Schaltwerk); die doppelte Abfrage aus Programmiersprache und Art entfällt.
* **Projektsymbole**: Jede Projektart zeigt ihr eigenes Symbol, auch die Simulatoren (Automat, Kellerautomat, Turingmaschine, Schaltwerk) statt des Python-Symbols.
* **InfoBook-HTML-Baustein**: Neben dem Java- und dem SQL-Fenster gibt es einen dritten Baustein für eigene HTML-Seiten, zum Beispiel Eingabemasken. Der Quelltext läuft in einer abgeschotteten Vorschau (Skripte und Formulare erlaubt, kein Zugriff auf die Plattform). Damit lässt sich eine Projektarbeit-Seite bauen: Eingabemaske (HTML), Verarbeitung (Java) und Datenausgabe (SQL) auf einer Seite.
* **Kellerautomat und Turingmaschine**: Funktionsparität mit dem endlichen Automaten (siehe Abschnitt Automaten-Werkstatt).
* **Behoben**: Im endlichen Automaten erschienen die Zustandskreise im Browser als schwarze Fläche; die Farbwerte der Werkstatt sind jetzt zentral im Stylesheet definiert.

## Neu in Runde 19 (0.19.0)

* **Code-Werkstatt**: „Projekt verteilen“ sitzt jetzt als aufklappbarer Knopf oben rechts; neue Ordner legt man direkt bei der Ordnerliste an, wahlweise auf der Hauptebene oder als Unterordner.
* **Präsentationsmodus im InfoBook**: Jedes InfoBook lässt sich als Folien-Show abspielen, mit einstellbarem Folienwechsel (5, 10, 15 oder 30 Sekunden), Fortschrittsbalken und Tastatursteuerung. Das frühere eigene Modul Präsentationen ist entfallen.
* **Nutzerverwaltung**: Lehrkräfte sehen nur noch die Konten ihrer eigenen Klassen; der CSV-Import und die Startkarten „Jahrgangsstufe 10“ und „Systemstatus“ sind der Administration vorbehalten.
* **Admin-Einstellungen**: Der Demo-Modus lässt sich dort ein- und ausschalten, eine Ankündigung wird allen auf der Startseite angezeigt.

## Neu in Runde 20 (0.20.0)

* **InfoBook-Navigation**: Die linke Seitenleiste zeigt nur noch die Seiten des gewählten Abschnitts; das Eingabefeld für eine neue Seite steht einmal am Ende der Liste. Der gewählte Abschnitt ist hervorgehoben, weitere Abschnitte und „Neuer Abschnitt“ (aufklappbar) bleiben erreichbar.

## Neu in Runde 21 (0.21.0)

* **InfoBook**: Buchansicht und Seitenansicht sehen jetzt gleich aus; eine Breadcrumb (Buch › Abschnitt › Seite) zeigt den Standort, und der Buch-Link öffnet direkt die zuletzt besuchte Seite. Die Verwaltung (Buchpaket importieren, Abschnitt löschen) sitzt in der Abschnittsansicht im Hauptbereich.

## Neu in Runde 22 (0.22.0)

* **InfoBook-Navigation**: Abschnitte lassen sich auf- und zuklappen, der Zustand wird je Abschnitt gemerkt. "Neue Seite" steht genau einmal, egal wie viele Abschnitte offen sind.
* **Buchpaket-Import**: sitzt an fester Stelle unten in der Navigation; leere Abschnitte zeigen dieselbe Karten-Ansicht mit einer Platzhalter-Karte.
* **Präsentationsmodus**: Die Elemente einer Folie erscheinen einzeln per Klick oder Leertaste (Pfeiltaste rechts weiter, Pfeiltaste links zurück), ein automatischer Wechsel ist entfallen.
* **Vorschau**: öffnet im gleichen Fenster statt in einem neuen.
* **Klassenkarte**: Der Klassen-Baustein im Diagramm-Editor zeigt einen echten UML-Kasten mit Attributen und Methoden, auch im Lesemodus einer InfoBook-Seite.

## Neu in Runde 23 (0.23.0)

* **Präsentation mit Regie**: Im Bearbeitungsmodus einer InfoBook-Seite bekommt jedes Element eine Schrittnummer und eine Einblend-Animation (weich, von unten, von links, Zoom). Gleiche Nummern erscheinen gemeinsam; Klick, Leertaste oder Pfeiltaste rechts blenden den nächsten Schritt ein, Pfeiltaste links blendet ihn wieder aus. Die Anzeige "Schritt X / Y" zeigt den Fortschritt, und die Folie passt in den Bildschirm.
* **Beispiel-Buchpakete**: Zwei fertige Pakete für Informatik 9 ("if-Anweisungen in Java", 11 Seiten, und "Vererbung in Java", 10 Seiten) liegen im Repository unter docs/beispielpakete und lassen sich über den Buchpaket-Import in jedem InfoBook anlegen; beide nutzen die neuen Schritte und Animationen und passen zu den Website-Präsentationen.
* **Kleinigkeiten**: Das Ausklapp-Icon der InfoBook-Navigation zeigt "«" und "»" statt des Hamburger-Icons; der Hinweis "Freie Fläche" im Editor ist entfallen.

## Neu in Runde 27 (0.27.0)

* **Deine InfoBooks für Schülerinnen und Schüler**: Der Knopf oben führt in die Übersicht mit dem Klassen-InfoBook und den eigenen Büchern. Eigene Bücher werden vollständig von den Schülerinnen und Schülern verwaltet: Seiten anlegen und bearbeiten, Abschnitte anlegen, umbenennen, teilen und löschen, Vorlagen für den eigenen Bereich. Verteilen an Klassen und Schulteilungen bleiben der Lehrkraft vorbehalten.
* **Ruhigere Navigation**: Heißt ein Abschnitt genauso wie sein Bereich (etwa "Lernbereich"), steht der Bereich nicht mehr doppelt: Die Navigation zeigt dann nur ein Icon vor dem Titel.
* **Abschnitte teilen**: In der Verwaltungsleiste einer Abschnittsansicht lassen sich Abschnitte umbenennen und teilen; beim Teilen wandern die Häkchen-Seiten in den neuen Abschnitt. Eignet sich, um lange Abschnitte zu untergliedern, etwa "Meine Ideen" in Themen.

## Neu in Runde 28 (0.28.0)

* **Prüfungsmodus in vier Phasen**: Vorbereitung, Durchführung, Korrektur und Herausgabe. Arbeiten an A/B-Gruppen austeilen (auch nachträglich übernehmen), Gruppen einzeln oder zusammen starten, Live-Sperre ohne eigenes Neuladen der Schülerseite. In der Korrekturphase lassen sich eingereichte Arbeiten direkt bearbeiten und mit BE-Summen bewerten, die Herausgabe zeigt einen farbigen Zeilen-Diff.
* **Ankündigungen mit Zeitraum**: Ankündigungen können optional mit einem Anzeige-Zeitraum von/bis gepflegt werden.

## Neu in Runde 29 (0.29.0)

* **Netzwerk-Werkstatt für die 7. Jahrgangsstufe**: Die Klasse baut gemeinsam ein simuliertes Heimnetz: Router mit Ports, Computer, Smartphone, Drucker, Webserver, DNS-Server und Access Point erhalten automatisch lokale IPs (192.168.0.x). Am Webserver bauen Schülerinnen und Schüler eigene Webseiten (Vorlage "Schulzeitung"), schalten sie frei und rufen sie im simulierten Browser über IP oder Domain auf; die Fehlerfälle (kein DNS, unbekannte Domain, kein Webserver, 404) machen sichtbar, was beim Aufruf einer Seite passiert. WLAN-Name und Passwort werden am Router eingerichtet, das Smartphone tritt über die WLAN-Einstellungen bei, Access Points erweitern das Netz. Acht Missionen führen spielerisch durch die Werkstatt. Die Lehrkraft kann das Klassennetz als JSON exportieren, importieren und zurücksetzen; Router-Log und Webserver-Logs je Gerät (Zeit, Quell-IP, Pfad, Statuscode) machen Anfragen sichtbar. Passt zu LehrplanPLUS 7: Struktur und Funktionsweise des Internets, Adressierung (IP, DNS), WWW als Dienst.

## Neu in Runde 30 (0.30.0)

* **Vier Beispielseiten für den Webserver**: Neue Webserver starten leer und zeigen im Browser den 404, genau wie im echten Web. Ein Klick lädt eine fertige Seite (Schulzeitung, Sportclub, Wetterdienst oder Kochblog) mit eigener Domain, die danach frei bearbeitbar ist.
* **Brücke zur HTML-Werkstatt**: Jede Webserver-Seite lässt sich per Knopf in die HTML-Werkstatt übernehmen und dort mit eigenem HTML und CSS weiterbauen. Umgekehrt übernimmt der Webserver eigene HTML-Projekte aus der HTML-Werkstatt ins Klassennetz. So lassen sich Netzwerk-Themen und Web-Authoring verzahnen.
* **Drucker per Kabel oder WLAN**: Der Drucker lässt sich klassisch per Kabel anschließen oder drahtlos ins WLAN einbinden, jederzeit umstöpseln. Der Browser kann eine aufgerufene Seite an den Drucker schicken, der Druck erscheint im Router-Log.
* **Stufen-Umschalter für die Oberstufe**: Lehrkräfte schalten die Werkstatt zwischen Unter- und Oberstufe um. In der Oberstufe zeigt der Browser nach jedem Aufruf alle sieben Schichten des OSI-Modells mit den konkreten Werten des eigenen Netzes (Anwendung mit HTTP/DNS, Transport mit TCP-Port, Vermittlung mit IP, Übertragung mit Kabel oder WLAN), geeignet für Informatik der Oberstufe.

Falls die Werkstatt nach dem Update leer erschien: die Updates a46ae77 und 0f05e31 (17.11.2026) beheben das; nach `git pull` und hartem Neuladen baut sich die Bühne auch bei alten Netzständen auf.

## Neu in Runde 31 (0.31.0)

* **Mehr Platz auf allen Werkstatt-Seiten**: Die großen Titelbilder mit Beschreibung sind weg, der Seitentitel steht ohnehin oben in der Leiste. Die Kurzbeschreibung jeder Werkstatt erscheint als Tooltip, wenn man mit der Maus über dem Titel verweilt, der Inhalt rückt dafür spürbar nach oben.
* **Netzwerk: Geräte frei verschieben**: Geräte per Drag & Drop an eine beliebige Stelle der Bühne ziehen, die Position bleibt gespeichert, auch am nächsten Schultag.
* **Netzwerk: keine Unterbrechungen mehr**: Das Klassennetz wird weiter live aktualisiert, aber die Oberfläche baut sich nur noch auf, wenn wirklich etwas passiert ist. Eingaben im Browser oder im Access-Point-Fenster bleiben erhalten, Speichern funktioniert zuverlässig.
* **Netzwerk: Router mit echten Ports**: Der Router zeigt acht Anschlüsse, belegte Ports leuchten grün, jede Leitung endet an ihrem eigenen Port. Gut erkennbar auch am Projektor: Die Geräte-Schrift ist deutlich größer.
* **Netzwerk: Rückweg aus dem HTML-Editor**: Nach der Übernahme einer Webserver-Seite in die HTML-Werkstatt gibt es dort einen direkten Knopf zurück zur Netzwerk-Werkstatt; nach dem Speichern landet man sofort wieder im Netz.


## Neu in Runde 33 (0.32.0)

* Die Oberfläche ist heller und ruhiger gestaltet: weiche Hintergründe, blaue Akzentfarbe, runde Pillen-Knöpfe und halbtransparente Sidebar. Die Bedienelemente wirken damit deutlich moderner und einheitlicher.
* Alle Emoji-Icons in Navigation und auf den Startseiten-Karten sind durch sauber skalierende Vektor-Icons ersetzt. Sie folgen der Textfarbe und bleiben auch bei großer Schrift scharf.

## Unterrichtsideen zu den Netzwerk-Logs

* **Was steht im Log?**: Nach einem Browser-Aufruf die Webserver-Log-Zeile gemeinsam lesen: Uhrzeit, Quell-IP, Pfad, HTTP-Status. Passt zu LehrplanPLUS 7: Struktur und Funktionsweise des Internets, Anfrage-Antwort-Prinzip des WWW.
* **Fehlerdetektive**: Eine freigeschaltete Seite sperren, dann die Seite erneut aufrufen: Der 404-Eintrag landet rot im Log. Schülerinnen und Schüler erklären, warum der Server "nicht gefunden" antwortet, obwohl die Leitung steht.
* **DHCP beobachten**: Ein neues Gerät anschließen und im Router-Log die IP-Vergabe verfolgen: Woher kommt die 192.168.0.x? Warum bekommt jedes Gerät eine eigene Nummer?

## Neu in Runde 34 (0.33.0)

* Die einheitlichen Vektor-Icons sind jetzt auf allen Unterseiten zu sehen, inklusive InfoBook-Leiste, Werkstatt-Details, Quiz- und Prüfungsseiten. HTML-Werkstatt, Diagramme, Quizze und Prüfungen haben die gewünschten neuen Icons (embed2, design, trophy3, clipboard2), das Hauptmenü nutzt icon-menu8.
* Das Wiki-Modul ist entfernt: für kurze Anleitungen und Schritt-für-Schritt-Materialien sind InfoBooks das Mittel der Wahl (Buch anlegen, Seiten mit Schritten bauen, an die Klasse verteilen). Alte Wiki-Inhalte in der Datenbank werden nicht gelöscht.

## Unterrichtsideen

1. **Erstes Programm**: Figur, ▶-Block, gehe-wiederhole-Kombination, Pfeiltasten-Steuerung.
2. **Nachrichten** (Expertenmodus): Zwei Figuren, eine sendet `Nachricht 1`, die andere empfängt und antwortet (Vorbote von Ereignis-orientierter Programmierung).
3. **Von Blöcken zu Objekten**: Ein fertiges Block-Programm in der Code-Ansicht öffnen und die Klassen den Figuren zuordnen lassen. Dann in der Java- oder Python-Werkstatt weiterarbeiten.
4. **Konsole als Kleingruppen-Plenum**: Positionen abfragen (`info`), gezielt steuern, Ergebnisse vorhersagen lassen.
5. **Klone als Schwarm**: Eine Figur erzeugt am Rand laufend Klone, jeder Klon fällt und löscht sich am Boden.
