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

Die Kategorie Variablen erscheint nur im Expertenmodus. Über „Neue Variable“ entstehen eigene Werte mit „setze auf“, „ändere um“ und einer Pille zum Abfragen.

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

## Unterrichtsideen

1. **Erstes Programm**: Figur, ▶-Block, gehe-wiederhole-Kombination, Pfeiltasten-Steuerung.
2. **Nachrichten** (Expertenmodus): Zwei Figuren, eine sendet `Nachricht 1`, die andere empfängt und antwortet (Vorbote von Ereignis-orientierter Programmierung).
3. **Von Blöcken zu Objekten**: Ein fertiges Block-Programm in der Code-Ansicht öffnen und die Klassen den Figuren zuordnen lassen. Dann in der Java- oder Python-Werkstatt weiterarbeiten.
4. **Konsole als Kleingruppen-Plenum**: Positionen abfragen (`info`), gezielt steuern, Ergebnisse vorhersagen lassen.

## Die Automaten-Werkstatt

Für das Thema „Formale Sprachen und endliche Automaten“ (Oberstufe) hat die Code-Werkstatt einen eigenen Projekttyp **Automaten**: Zustände zeichnen, benennen und verschieben, Übergänge mit Eingabezeichen beschriften, Start- und Endzustände markieren. Wörter lassen sich sofort, im Einzelschritt, als Animation und als ganze Liste prüfen; ein Knopf ergänzt alle fehlenden Übergänge in einen Trap-Zustand. Daneben stehen der Automat als 5-Tupel mit Übergangstabelle, eine Analyse (deterministisch? vollständig?) sowie der Export als PNG-Bild und als Datei bereit.

## Was noch fehlt (geplant)

Klone von Figuren, Listen, eigene Bausteine, wechselbare Bühnen-Hintergründe, Vollbild-Ansicht und Beispielsammlungen sind als Issues im Projekt erfasst und kommen in späteren Versionen.
