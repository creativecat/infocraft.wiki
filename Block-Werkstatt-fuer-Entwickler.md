# Block-Werkstatt für Entwickler

Diese Seite dokumentiert die technische Seite der Block-Werkstatt: Architektur, Programmformat, Runtime, Codegenerator, Tests und Release-Ablauf. Didaktik und Bedienung stehen auf der Seite [[Block-Werkstatt-fuer-Lehrkraefte]].

## Dateien im Überblick

| Datei | Rolle |
| --- | --- |
| `public/assets/js/block-editor.js` | Registry, Editor, Runtime (VM), Codegenerator. Alles in einer Datei, als headless-fähiges Modul und `window.IC_BLOCKS` exportiert |
| `templates/code_project.php` | Seiten-Gerüst der Block-Werkstatt: Werkzeugleiste, Bühne, Konsole, Formulare |
| `public/assets/css/style.css` | Optik der Werkstatt (Sektion „Block-Werkstatt“), 8-Pixel-Raster, Farb-Variablen `--c` je Kategorie |
| `src/Controllers/CodeController.php` | Serverseite: Anlegen von Block-Projekten, Speichern, Portierung |
| `public/assets/js/amt-tools.js` | Gemeinsamer Werkzeugkasten der Automaten-Werkstätten: Historie (Undo/Redo), Ansicht (Zoom, Einpassen, Schieben), PNG-Export, Abspiel-Timer, Übergangs-Tabelle (`IC_AMT_TOOLS`) |
| `public/assets/js/pda.js` | Kellerautomat-Engine und Editor (DOM-frei, gleiche Bauart wie `automaton.js`) |
| `public/assets/js/turing.js` | Turingmaschinen-Engine und Editor (DOM-frei) |
| `public/assets/js/logic.js` | Schaltwerk-Engine und Editor (DOM-frei) |
| `public/index.php` | Routen, u. a. `POST /werkstatt/code/blocks/port` |
| `tools/ui-tests.js` | UI- und VM-Tests (headless, Node) |
| `src/Support.php` | `ASSET_VERSION` (Cache-Busting für Assets) und `APP_VERSION` (semantische Version der Plattform) |

## Architektur

Die Werkstatt folgt einem Vier-Schichten-Modell in einer Datei:

1. **Registry** (`CATS`, `BLOCKS`): Kategorien mit Farbe, Blöcke mit Form (`kind`), Textbausteinen (`parts`), Eingaben (`inputs`) und Hilfe-Text. Die Form entscheidet, was wohin passt; die Kategorien sind reine Gliederung.
2. **Editor** (`attach(doc)`): Baut DOM auf, verwaltet das Programmmodell, Drag & Drop, Paletten, Auto-Speicherung.
3. **Runtime** (`newRuntime(prog, opts)`): Die VM. Sie kennt kein DOM (nur die Option `penCtx` für den Stift) und lässt sich headless in Tests betreiben.
4. **Codegenerator** (`programToJava(prog, title)`, `programToPython(prog, title)`): Übersetzt das Programm in objektorientierten Code, ebenfalls DOM-frei.

Der Editor instanziiert die Runtime beim Start-Knopf und trebt sie mit `requestAnimationFrame`: pro Bild ein `frame(now)`, danach `drawStage()`. Der Export am Dateiende stellt beides bereit:

```js
window.IC_BLOCKS = api;            // Browser
module.exports = api;              // Node-Tests
```

`api` enthält `CATS`, `BLOCKS`, `parseProgram`, `serializeProgram`, `newRuntime`, `programToJava`, `programToPython`, `newBlock`, `attach` und mehr.

## Das Programmformat

Gespeichert wird JSON, serialisiert über `serializeProgram`. Das Format kennt drei Versionen:

* **v1/v2** (historisch): Ursprung in der Bühnenmitte, y wächst nach oben.
* **v3** (aktuell): Ursprung oben links, x von 0 bis 480, y von 0 bis 360. Richtung in Grad, 0 = oben, 90 = rechts.

`parseProgram` rechnet v1/v2-Programme beim Laden automatisch um (x + 240, y zu 180 − y). Neue Programme haben immer `v: 3`. Ein Block hat `op` (Registry-Schlüssel), Werte in `in` und Öffnungen in `sub`:

```json
{ "op": "repeat", "in": { "count": "10" }, "sub": [ [ { "op": "move_steps", "in": { "steps": "10" } } ] ] }
```

## Runtime (VM)

`newRuntime` kompiliert jedes Skript in eine Instruktionen-Liste. Hüt-Blöcke (`flag`, `when_key`, `when_msg`, `when_clicked`) werden zu Einstiegs-Punkten. Ein laufendes Skript ist ein **Thread-Objekt** mit eigener Instruktionen-Position, Werte-Stapel und Zuständen für `glide`, `say`/`think` mit Dauer und broadcast- und-warte.

Wichtige Mechanik in `frame(now)`:

* Alle Threads laufen pro Bild ein Stück (kooperativ, kein Preemption).
* Ereignisse, die während eines Bildes ausgelöst werden (Nachricht, Klick), landen in einer Queue und werden in **Wellen** im selben Bild abgearbeitet: eine neue Welle startet die durch sie erzeugten Threads sofort mit, maximal 8 Wellen pro Bild.
* `bcastwait` hält den sendenden Thread so lange an, bis alle durch die Nachricht gestarteten Threads beendet sind (`msgThreads`).
* Blockierende Effekte (`warte`, `sage für`, `denke für`, `gleite`) geben `alive` zurück und zählen intern Zeit gegen `now`.

Die Runtime exponiert eine kleine API (`broadcast`, `setMouse`, `click`, …), die der Editor für Klicks auf die Bühne und die Konsole nutzt. Klicks treffen die oberste sichtbare Figur (Ebenenreihenfolge in `rt.order`), sonst die Bühne.

Klangerzeugung nutzt `AudioContext` mit Guard: Ohne Audio-Fähigkeit (Node-Tests) sind Ton-Blöcke reine Zustands-Änderungen ohne Fehler.

### Klone (#132)

`clone_create` legt eine Kopie einer Figur an (Kopie von Position, Richtung, Kostüm, Sichtbarkeit) und startet deren `when_clone`-Skripte. Jede Figur kennt `clones` und `_cloneOf`; die Obergrenze liegt bei 300 (`CLONE_LIMIT`), danach erzeugt `clone_create` still nichts mehr. `clone_delete` entfernt nur Klone (das Original ignoriert den Block). Klone sind normale Sprites in der Laufordnung, Klick-Tests treffen sie wie jede Figur.

### Listen und eigene Bausteine (#137, #138)

Listen sind Stringsammlungen pro Figur und Bühne (`sp.lists`, `prog.lists`), Grenze 30 (`LIMITS.lists`); die Blöcke sind `pro: true` und damit Experten-Sache. Eigene Bausteine: `proc_def` (Hut) definiert einen Namen, `proc_call` springt über `callproc` in die Skript-Definition, ein Rückkehr-Stapel (`retStack`, Grenze 64) macht Verschachtelung bis Tiefe 64 möglich und schützt vor Endlos-Rekursion; darüber stoppt der Aufruf mit Fehlerliste in `rt.errors`. Beides fließt in den Java-/Python-Generator ein (Methoden je Baustein).

### Bühnen-Hintergründe, Vorlagen, Vollbild (#139, #142, #143)

Hintergründe sind vier fest eingezeichnete Szenen (`BACKDROP_OPTIONS`: Papier, Sonnenaufgang, Meer, Wiese); `drawStage` malt sie als `blk-bg`-Canvas unter alle Figuren. Die Blöcke `backdrop_switch`/`backdrop_next` sind in der Kategorie Bühne (`stageOnly`) nur mit ausgewählter Bühne sichtbar. `TEMPLATES` enthält vier Beispielprogramme, die Vorlagen-Leiste (`blk-templates`) lädt sie per Klick als neue Skripte in den Editor. Der Vollbild-Knopf blendet den Editor aus und gibt der Bühne die volle Fläche (`blk-fullbox`).

## Editor und Drag & Drop

`attach(doc)` nimmt ein beliebiges Dokument-ähnliches Objekt – der Editor redet nie direkt mit `document`, sondern über die übergebenen Elemente (`blk-ide`, `blk-cats`, `blk-pal`, `blk-help`, `blk-script`, `blk-sprites`, `blk-flag`, `blk-stop`, `blk-var-add`, `blk-pen`, `blk-ctr`, `blocks-save-form`, `blocks-json` …). Genau deshalb funktionieren die Tests ohne Browser.

Drag & Drop seit Version 0.15:

* `startDrag` entfernt den Block **nicht** aus dem Modell. Der gezogene Block bekommt nur das `_drag`-Flag und die CSS-Klasse `blk-dragging` (leicht abgedunkelt, ohne Maus-Ereignisse). So flackert beim Ziehen nichts und alle Blöcke bleiben sichtbar.
* Erst beim Loslassen (`removeDragged`) verlässt der Block seine alte Stelle, danach `applyDrop` setzt ihn neu. Ein Zirkelschutz verhindert das Ablegen in den eigenen Unterbaum.
* `computeDrop` entscheidet anhand der Zeiger-Position: obere Hälfte eines Blocks heißt „davor einfügen“, untere Hälfte „danach“; über eine Öffnung (sub) zeigt `showDropHint` eine pulsierende 6-Pixel-Linie die genaue Einfügestelle – auch „ganz vorne im Körper“ ist sichtbar.

## Lernmodus und Expertenmodus

In der Werkstattleiste sitzt ein segmentierter Schalter (`switchMode`): Lernmodus links, Expertenmodus rechts, die aktive Seite farbig hervorgehoben. Standard ist der Lernmodus. Die Wahl wird je Konto gespeichert: `POST /einstellungen/werkstattmodus` schreibt den Schlüssel `blk_mode` in die persönlichen Einstellungen (`user_prefs`, CSRF-geprüft); der Browser-Speicher (`localStorage`, Schlüssel `blk.expert`) dient als Fallback. Das Template übergibt den gespeicherten Modus beim Laden (`data-blk-mode` an der Werkstatt-Wurzel).

Drei Filter wirken zusammen: das `pro: true`-Flag am Block, die Stufen-Markierung der Kategorie (`catAllowed`: Variablen und die Nachrichten-Blöcke nur im Expertenmodus) sowie `renderPalette`/`applyMode`, die im Lernmodus Palette, Kategorie-Knöpfe, Code-Knopf, Konsole und das Anlegen von Variablen ausblenden. Blöcke, die ein Skript nutzt, verschwinden nicht: Das Filter betrifft nur die Palette.

Die Kategorie-Knöpfe tragen die Kategorie-Farbe direkt (`style.background = cat.color`), die Blöcke greifen über die CSS-Variable `--c` auf dieselbe Farbe zurück.

## Die Konsole

`consoleRun(cmd)` parst Textbefehle (siehe Lehrer-Seite für die Liste). Besonderheit: Der Befehl ist das Wort mit dem Punkt, der Figurename darf Leerzeichen enthalten – `Figur 1.gehe 50` findet die Figur „Figur 1“ und führt `gehe 50` aus. Ohne Namen-Präfix trifft der Befehl die ausgewählte Figur. Die Konsole nutzt dieselbe Runtime-Instanz wie ein laufendes Programm. Das Protokoll ist auf 200 Zeilen gedeckelt: Überzählige Zeilen werden vorne entfernt, damit das Element in langen Sitzungen nicht unbegrenzt wächst.

## Laufzeit-Optimierungen

Drei Hebel halten die Werkstatt auch in langen Sitzungen flüssig:

* **Ziehen ohne Reflow**: Der Geist-Block beim Ziehen folgt dem Zeiger per `transform: translate(...)` statt über `left`/`top`. CSS-Layout-Eigenschaften lösen pro Mausbewegung einen Bildaufbau (Reflow) aus, `transform` wird dagegen vom Compositor erledigt; ergänzend setzt die Geist-Klasse `will-change: transform`.
* **Blasenbreiten-Cache**: `drawStage` misst die Textbreite einer Sprechblase (`measureText`, teuer) nur noch, wenn sich der Blasentext geändert hat. Der Cache hängt als `_bubW`/`_bubTxt` am Figur-Objekt; Felder mit führendem Unterstrich werden beim Speichern herausgefiltert.
* **Protokoll-Deckel**: Die Konsole entfernt Zeilen über 200 hinaus sofort beim Anhängen.

## Die Automaten-Werkstatt

Für endliche Automaten gibt es den Projekttyp „amt“ in der Code-Werkstatt (Vorlage: der mitgelieferte Automaten-Simulator). Die Datei `public/assets/js/automaton.js` folgt dem Muster der Block-Werkstatt: Die Engine (Zustände, Übergänge, Wort-Simulation mit Zustandsmengen für nichtdeterministische Automaten, Analyse von Determinismus und Vollständigkeit, Trap-Ergänzung `applyTrap`, Export) kennt kein DOM und exportiert sich als Modul; `attach(doc)` baut den Editor an ein Dokument-ähnliches Objekt. Gespeichert wird JSON über die Projektinfrastruktur, der Zugriff folgt den Regeln der Code-Werkstatt. 18 Tests (T114 bis T114r) decken Engine und Editor ab, der Marker `AMT_OK` verdrahtet das in der CI.

Drei weitere Simulator-Werkstätten folgen derselben Bauart (Engine DOM-frei, `attach(doc)`, JSON-Speicherung über die Projektinfrastruktur, Startprojekt je Sprache in `CodeController.php`):

* **Kellerautomat** (`pda.js`, Projekttyp „pda“): Breitensuche über Konfigurationen (Zustand × Kellerinhalt), Akzeptanz wahlweise per Endzustand oder leerem Keller, ε-Übergänge, Wortlisten-Prüfung und formale Beschreibung. Tests T117 bis T117p.
* **Turingmaschine** (`turing.js`, Projekttyp „turing“): deterministische Maschine, Regeln (Zustand, gelesen, schreibe, Bewegung, Folgezustand), Einzelschritt-Knopf, Band-Anzeige mit Kopfposition. Achtung: Das rohe Beispielobjekt braucht ein `blank`-Feld, `tmRun` fällt auf `'_'` zurück. Tests T118 bis T118k.
* **Schaltwerk** (`logic.js`, Projekttyp „logic“): Bausteine Schalter, Lampe, UND, ODER, NICHT, NAND, XOR, Takt, D-Flipflop; `evalCircuit` löst das Netz iterativ bis zum Fixpunkt, `tickCircuit`/`runCircuit` treiben getaktete Bausteine (D-FF übernimmt je Takt, kein Latch). Tests T119 bis T119p.

## Der Codegenerator

`programToJava` und `programToPython` erzeugen aus dem Programmmodell vollständige, lauffähige Klassen-Dateien:

* Eine Basisklasse `Figur` mit den gemeinsamen Attributen (`x`, `y`, Richtung, Sichtbarkeit) und Platzhalter-Methoden für alle benutzten Hilfsblöcke (etwa `void sage_fuer(Object p1, Object p2) { }` bzw. `def sage_fuer(self, p1, p2): pass`).
* Je Figur eine eigene Klasse (`class Roboter extends Figur` / `class Roboter(Figur):`) mit einem Methodenrumpf pro Skript. Der Skript-Text der Blöcke steht als Kommentar über der Methode.
* Ein `main` (Java) bzw. Modul-Ende (Python) erzeugt Instanzen und startet die ▶-Skripte als Threads.

Methodennamen entstehen aus den deutschen Blocktexten über die `LANG_CALLS`-Tabelle; unbekannte Reporter werden als Parameter-Stubs übergeben. Namen werden pro Klasse disambiguiert (Suffix `_2` bei Kollision), Python-Keywords und Java-Keywords sind als Figurennamen ausgeschlossen (Ersatz-Suffix `_figur`).

Die Buttons im Dialog: **Kopieren** (Clipboard-API), **Datei laden** (Blob-Download als `.java`/`.py`), **Als neues Projekt übernehmen** (POST an `/werkstatt/code/blocks/port`; der `CodeController::portBlocks` legt mit CSRF-Prüfung ein neues Java- oder Python-Projekt an und leitet auf dessen Seite weiter).

## Versionierung und Dateiköpfe

* `APP_VERSION` in `src/Support.php` folgt SemVer und steht im Footer (`templates/layout.php`). Änderungen werden in `CHANGELOG.md` (Keep-a-Changelog-Stil) festgehalten.
* `ASSET_VERSION` wird bei jeder Änderung an Assets erhöht und hängt als Query-Parameter an CSS/JS-URLs (`?v=71.…`), damit Browser-Caches nach einem Update sicher umspringen.
* Jede Projektdatei beginnt mit einem Standard-Kopf: Projektname, Datei-Beschreibung, `@author Matthias Glienke, letima development`, `@license CC BY-NC-SA 4.0`, `@version`. Bei Dateien mit Shebang steht der Kopf nach Zeile 1.

## Tests

Drei headless-Suiten laufen in Node:

```bash
node tools/ui-tests.js        # Editor, VM, Konsole, Generator, Automaten, PDA, TM, Schaltwerk, InfoBook-HTML und Präsentationsmodus, Werkzeugkasten (766 Tests)
node tools/java-vm-tests.js  # Java-VM der Code-Werkstatt (123 Tests)
node tools/asm-vm-tests.js   # Assembler-VM (47 Tests)
node .tools/phpcheck.js <datei>   # PHP-Syntax
```

Die UI-Tests nutzen ein `FakeDoc`/`FakeEl`-Modell ohne echtes DOM. Wichtige Regeln, die aus Fehlern gelernt wurden:

* Ein zweites `attach` auf ein bereits genutztes FakeDoc muss vorher `doc._handlers = {}` setzen, sonst feuern alte Listener parallel mit.
* `FakeEl` kennt kein echtes `id`-Attribut: `setAttribute('id', …)` legt es nicht an, Suche über `getAttribute('id')`.
* `textContent` aggregiert bei FakeEl keine Kind-Knoten; für Log-Texte gibt es einen Helper, der die Kinder einsammelt.
* Nach `rt.click()` oder Zustands-Änderungen braucht ein Test immer einen `rt.frame()`-Aufruf, bevor Werte geprüft werden.

## Continuous Integration

GitHub Actions führt die Suiten und die Syntax-Checks aus (Workflow: `.github/workflows/ci.yml`, identische Kopie als `ci.yml` im Wurzelverzeichnis, beide Dateien müssen bytengleich sein). Zusätzlich prüft der Workflow **Marker**: Grep-Ausdrücke, die sicherstellen, dass jede implementierte Funktion in Quellcode UND Tests vorhanden bleibt (z. B. `BLK_COORD_OK`, `BLK_OOP_OK`, `BLK_SWITCH_OK`, `BLK_LEARN_OK`, `BLK_COLOR_OK`, `BLK_CONSOLE_OK`, `LEGAL_OK`, `AMT_OK` die Runde-17-Gruppe `BLK_CLONE_OK`, `BLK_LIST_OK`, `BLK_PROC_OK`, `BLK_BACKDROP_OK`, `BLK_TPL_OK`, `BLK_FULL_OK`, `LEGAL_KIND_OK`, `PDA_OK`, `TM_OK`, `LC_OK`, `IBK_OPENBLK_OK` sowie die Runde-18-Gruppe `C_KIND_OK`, `OV_BOX_OK`, `LEGAL_DEF_OK`, `AMT_TOOLS_OK`, `PDA_PAR_OK`, `TM_PAR_OK`, `IBK_HTML_OK`, `AMT_PAL_OK` und die Runde-19-Gruppe `OVDIST_OK`, `FOLDNEW_OK`, `FOLDSUBCSS_OK`, `IBKSLIDE_OK`, `IBKANIMCSS_OK`, `PMERGE_OK`, `IBKALSPDEL_OK`, `DEMOTGL_OK`, `ADMIMP_OK`, `TEACHUSR_OK`, `ANNC_OK`, `IMPRESS_OK`, `HOMEADM_OK`, `USERCSVC_OK` mit den Laufzeit-Markern `OV_DISTRT_OK`, `FOLD_LOCALRT_OK`, `IBK_ANIM_OK`, `ADMSET_UI_OK`, `HOME10_OK`, `HOME_NOROADMAP_OK`, `HOME_NOKAHOOT_OK`, `HOME10_TG_OK`, `HOME_TG_SYS_OK`, `ANNC_TG_OK`, `TUSR_OWN_OK`, `TUSR_OTHER_OK`, `TIMP_DENY_OK`, `HOME_ST_OK` sowie die Runde-20-Gruppe `IBK_NAVFOCUS_OK`, `IBK_NAVSECACT_OK`, `IBK_NAVSECCOLL_OK`, `IBK_NAVSTU_OK` mit den Laufzeit-Markern `IBK_NAVFOCUSRO_OK`, `IBK_NAVONE_OK` sowie die Runde-21-Gruppe `IBK_NAVSHARE_OK`, `IBK_NAVCRUMB_OK`, `IBK_NAVLASTPHP_OK`, `IBK_NAVSECV_OK` mit den Laufzeit-Markern `IBK_NAVCRUMBRO_OK`, `IBK_NAVSECVRO_OK`, `IBK_NAVLASTRO_OK` sowie die Runde-22-Gruppe `IBK_NAVSECFOLD_OK`, `IBK_NAVIMP_OK`, `IBK_SECEMPTY_OK`, `IBK_PREVWIN_OK`, `IBK_CLSBOX_OK`, `IBK_PRESSTEP_OK` mit den Laufzeit-Markern `IBK_NAVSECRO_OK`, `IBK_NAVIMPRO_OK`, `IBK_PRESSTEPRO_OK` sowie die Runde-23-Gruppe `IBK_STEPPHP_OK`, `IBK_STEPRENDER_OK`, `IBK_STEPJS_OK`, `IBK_STEPANIM_OK`, `IBK_FOLDICON_OK`, `IBK_NOFLAECHE_OK`, `IBK_PKG_OK` mit dem Laufzeit-Marker `IBK_STEPRESRO_OK` sowie die Runde-24-Gruppe `SQLADVTPL_OK`, `SQLADVCTRL_OK`, `SQLADVMETA_OK`, `SQLADVMIG_OK`, `SQLADVSEED_OK`, `SQLADVCSS_OK`, `SQLADVTEST_OK` mit den Laufzeit-Markern `SQLADVHUBRO_OK`, `SQLADVSTORYRO_OK`; dazu der aktualisierte Vorlagen-Zähler `SQLTPL8_OK` statt des alten `SQLTPL5_OK` sowie die Runde-25-Gruppe `R25CARET_OK`, `R25COLS_OK`, `R25VARS_OK`, `R25ANL_OK`, `R25PATH_OK`, `R25PATHCSS_OK`, `R25SCENE_OK`, `R25TEST_OK` mit den Laufzeit-Markern `R25PATHRO_OK`, `R25TRYRO_OK`, `R25VDB_OK` sowie die Runde-26-Gruppe `R26WRAP_OK`, `R26METRIC_OK`, `R26JUMP_OK`, `R26BTN_OK`, `R26DIST_OK`, `R26ROUTES_OK`, `R26PANEL_OK`, `R26LINKS_OK`, `R26HINT_OK`, `R26TEST_OK` sowie die Runde-27-Gruppe `R27BTN_OK`, `R27STUBK_OK`, `R27SECT_OK`, `R27NAV_OK`, `R27DUP_OK`, `R27MGMT_OK`, `R27MODEL_OK`, `R27SHARE_OK`, `R27TEST_OK` mit den Laufzeit-Markern `IBK_EM_OVER_OK`, `IBK_EM_NEWBOOK_OK`, `IBK_EM_SEC_OK`; der Verteilen-Marker `IBK_DIST_OK` prüft seit der Auslagerung des Panels das neue Partial samt Include). Der Wert von `ASSET_VERSION` ist ebenfalls als Marker verdrahtet: Eine neue Version muss in `Support.php` und im Workflow zusammen geändert werden (aktuell 83).

Reihenfolge bei einem Feature: implementieren, Tests grün, `ASSET_VERSION` hochzählen, Marker in beiden Workflow-Dateien an allen Stellen ergänzen (Grep-Zeile, FAILED-Kette, beide DIAG-Zeilen), Paar-Kopie synchronisieren, pushen, CI grün abwarten.

## Einen eigenen Block anlegen

Beispiel: ein Block „springe“ in der Kategorie Bewegung.

1. **Registry-Eintrag** in `BLOCKS`:

```js
jump: { cat: 'motion', kind: 'stack', inputs: { h: { type: 'slot', def: '20' } },
  parts: ['springe ', { in: 'h' }, ' hoch'],
  help: 'Lässt die Figur kurz hoch- und wieder runterspringen.' },
```

Mit `pro: true` wäre er nur im Expertenmodus sichtbar. Ein `c`-Block bekommt `{ sub: 0 }` in `parts`, ein Wert-Baustein ist `kind: 'rep'` oder `kind: 'bool'`.

2. **VM-Instruktion**: In `newRuntime` beim Kompilieren einen Fall für `op === 'jump'` ergänzen, der `sp.y` ändert und zurückkehrt.

3. **Codegenerator**: Eintrag in `LANG_CALLS` (Java- und Python-Name, Parameterzahl), damit die Code-Ansicht den Block übersetzt.

4. **Tests**: Mindestens ein VM-Test (Zustand nach `frame`) und ein Editor-Test (Palette zeigt den Block) in `tools/ui-tests.js`, Testnamen mit `T`-Nummer und Issue-Nummer.

5. **Release**: `ASSET_VERSION` hochzählen, Marker in beiden Workflow-Dateien ergänzen, `CHANGELOG.md` erweitern.

## Offene Punkte

Die Features aus Runde 17 sind umgesetzt: Klone (#132), Listen (#137), eigene Bausteine (#138), Bühnen-Hintergründe (#139), Beispielprogramm-Vorlagen (#142), Vollbild (#143), die InfoBook-Arbeiten (#94 bis #96) und die Simulator-Werkstätten (#164 bis #166). Runde 18 ist ebenfalls abgeschlossen: Projekt-Icons und Übersichts-Kästen (#168, #169), das Projektart-Feld (#170), die Mustervorlage für Impressum und Datenschutz (#171), die Funktionsparität der Automaten-Werkstätten mit dem gemeinsamen Werkzeugkasten `amt-tools.js` (#172), der InfoBook-HTML-Baustein (#173) und der Farbwert-Fix der Automaten-Werkstatt (#174). Runde 19: Verteilen-Knopf oben rechts und Ordner-Panel (#175, #176), der Präsentationsmodus im InfoBook (#177), CSV-Import nur für Admins (#178), Nutzerverwaltung auf eigene Klassen (#179), Demo-Modus-Schalter und Ankündigungen (#180), die Impressum-Überarbeitung (#181), die Startseiten-Bereiche nur für Admins (#182) und der Nutzer-CSV-Export (#183). Runde 20: die konsolidierte InfoBook-Navigation mit Abschnittsfokus und einem Eingabefeld für neue Seiten (#184). Runde 21: die vereinheitlichte InfoBook-Buch- und Seitenansicht mit Breadcrumb, Direktstart auf der zuletzt besuchten Seite und Icon-Knopf für die Navigation (#185). Runde 22: aufklappbare Abschnitte mit gemerktem Zustand, Buchpaket-Import unten in der Navigation, Platzhalter-Karte für leere Abschnitte, Klick-Einblendung im Präsentationsmodus, Vorschau im gleichen Fenster und die UML-Klassenkarte (#186 bis #190). Runde 23: die Einblend-Reihenfolge der Elemente im Präsentationsmodus mit Schritten und Animationen im Editor, das neue Ausklapp-Icon der InfoBook-Navigation, der entfernte Hinweis "Freie Fläche" und die Beispiel-Buchpakete für Informatik 9 aus den Website-Präsentationen (#191 bis #194). Runde 24: der Abenteuer-Bereich der SQL-Werkstatt mit Quest-Übersicht und Kapitel-Ansicht sowie die drei Abenteuer Raumstation Alpha, Museum und Festival (#195, #196). Runde 25: der deckungsgleiche Cursor im SQL-Highlighting, echte Tipps mit erhaltenen Fehlversuchen und gezielter Rückmeldung sowie das Weg-Layout der Abenteuer-Kapitel mit Bild je Kapitel (#197 bis #199). Runde 26: der endgültig deckungsgleiche Cursor der SQL-Eingabe mit Sprung-Links nach oben, der reparierte Schüler-Knopf der InfoBooks, das Verteilen von Seiten mit wählbarem Ziel-Abschnitt sowie von ganzen Abschnitten und Büchern, der ehrliche Lese-Hinweis mit auf gemeinschaftlich lesbare Seiten gefilterten Links und der Sichtbarkeits-Hinweis für Lehrkräfte (#200 bis #204). Runde 27: die Übersicht "Deine InfoBooks" mit eigenen, vollständig von Schülerinnen und Schülern verwalteten InfoBooks, der Knopf dorthin, der Wegfall der doppelten Lernbereich-Überschrift sowie Umbenennen und Teilen von Abschnitten (#205 bis #207). Runde 28: der Prüfungsmodus mit vier Phasen (Vorbereitung, Durchführung, Korrektur, Herausgabe), A/B-Gruppen an Schülerkonten mit Übernahme, Start je Gruppe, Live-Sperre per Polling, Korrektur mit BE-Summen und Herausgabe mit Zeilen-Diff sowie Ankündigungen mit Anzeige-Zeitraum (#208 bis #212). Runde 29: die Netzwerk-Werkstatt mit Topologie, Browser, Webserver, DNS, WLAN, Klassen-Netz und Missionen (#220 bis #226) sowie die Wiederherstellung der CI-Marker-Auswertung (#228). Offen bleibt #227 als Ausblick (Provider, Messenger und Phishing). Neue Ideen und Fehler werden als Issues im Projekt erfasst. Neue Ideen und Fehler werden als Issues im Projekt erfasst.

## Runde 18: Technische Notizen

* **Projektart (`kind`)**: `createProject` in der `CodeController.php` nimmt einen `kind`-Parameter und leitet Typ und Sprache ab (html wird zu type html, alles andere zu type code). Der alte Weg über `language` bleibt für Abwärtskompatibilität und die CI-Smoke-Prüfung erhalten (Marker `BLK_NEW_OK`).
* **Icons und Art-Texte**: `ic_proj_icon()` und `ic_proj_kind()` in `src/Support.php` zentralisieren Symbol und Anzeigename je Projektart; die Übersicht (`templates/code_overview.php`) baut die Zeilen über die Hilfsfunktion `ic_proj_row()`.
* **Rechtliches**: `ic_legal_defaults()` hält die Mustertexte (MStV, DSGVO), `ic_legal_field()` mischt eigene Angabe und Muster. HomeController und AdminController rufen beide auf.
* **InfoBook-HTML**: `window.IC_HTML_RENDER(box, src)` baut den Sandbox-iframe (`allow-scripts allow-forms`, bewusst ohne `allow-same-origin`); der Lesemodus-Boot füllt `.icv-html-frame`-Boxen aus dem versteckten `.icv-html-src`.
* **Farbwert-Fix (#174)**: Die Werkstatt las ihre Palette aus CSS-Variablen (`--paper` und weitere). Die Fallback-Suche lief mit dem Variablennamen (`--hl-line`) auf Objektschlüssel ohne Bindestriche (`hlLine`) und ergab `undefined`; SVG füllt bei ungültigem `fill` automatisch schwarz. Fix: Schlüsselumsetzung Bindestrich zu CamelCase und die Farbwerte stehen jetzt zentral in `:root` von `style.css`. Regressionstests simulieren den Browser mit eigenem `getComputedStyle` (T122-Serie). Merksatz: Node-Tests haben kein `getComputedStyle`, Browser-Verzweigungen brauchen deshalb eigene Tests.
* **Werkzeugkasten**: `amt-tools.js` exportiert `makeHistory` (commit-after-change mit Baseline-Commit), `makeView` (viewBox auf dem svg-Element), `exportPng` (Blob/Image-Guards), `makePlayer` (erster Schritt synchron, dann Interval) und `deltaTable`.

## Runde 19: Technische Notizen

* **Präsentationsmodus**: Das Modul `praesentationen` ist aus der Modulliste entfernt; statt der Route `als-praesentation` gibt es die Seite `ibook_present.php` (Vorlage `templates/ibook_present.php`) mit Folien-Toolbar. Die Logik sitzt als Modul `IC_PRESENT` am Ende von `app.js`: `parseInterval`, `progressPct`, `nextIndex`, `intervalMs` und `attach(doc)`; der Autoplay-Tick läuft mit 250 ms, der Fortschrittsbalken füllt `#slide-progress-fill`. Tastatur: Pfeiltasten, Leertaste, Bild abwärts und P für Pause. Die Folien erscheinen nacheinander über CSS-Animationen mit `nth-child`-Verzögerungen (mit `prefers-reduced-motion`-Fallback). Inline-JS gibt es nicht, die Buch-ID steht in `data-ibook`.
* **Modul-Zusammenführung in der CI**: Beim Entfernen eines Features wird der zugehörige Marker umgeschrieben statt gelöscht: `IBK_AUTH_OK` prüft jetzt den Berechtigungs-Grep auf `ibook_page.php` UND invertiert das alte Formularfragment in `ibook_book.php`; der komplette `IBK_ALSP`-Flow (Zeilen, FAILED-Kette, beide DIAG-Einträge) ist weg. Merksatz: Ein DIAG-Anker der Form `/$LETZTER_OK/dbg:` verschluckt das letzte Marker-Wörtchen, die Gruppe davor muss vollständig genannt werden.
* **Demo-Modus**: `ic_demo_mode()` in `Support.php` (SiteSetting-Override, Fallback `Config app.demo_mode`). Der CI-Flow schaltet den Demo-Modus für einen Prüf-Schritt aus und danach WIEDER AN, weil spätere Login-/Demo-Flows ihn brauchen.
* **Rechte-Filter**: `AdminController::users()` filtert Nicht-Admins auf `SchoolClass::forTeacher` plus das eigene Konto; `importForm`/`import` sind auf `isAdmin` geprüft. Die Startseite blendet die unteren Panels (Jahrgangsstufe 10, Systemstatus) nur für Admins ein.
* **Tests**: Die T123-Serie (12 neue Tests) prüft den Präsentationsmodus headless: Vor dem `require` von `app.js` muss `global.window = {}` gesetzt sein, und der Autoplay-Test braucht 39 Ticks à 250 ms für 98 Prozent Fortschritt, erst der 40. Tick wechselt die Folie.

## Runde 20: Technische Notizen

* **Seitennavigation**: Der private Helfer `navSectionsFor(book, user)` in der `InfoBookController.php` fasst die Abschnitts- und Seitenlisten für `show()`, `page()` und `present()` zusammen (genau drei Aufrufstellen, prüft der Marker `IBK_NAVSTU_OK`). Nicht-Schüler sehen alle Abschnitte, Schülerinnen und Schüler nur den eigenen Bereich und freigegebene Abschnitte; vorher fehlte der Filter in `page()`, sodass fremde „Mein Bereich“-Einträge in der Navigation auftauchten.
* **Vorlage**: `templates/ibook_page.php` rendert die Seiten des aktiven Abschnitts in `div.ibook-pagenav-pages` mit genau einem „Neue Seite“-Formular. Der Zählgrep `IBK_NAVONE_OK` braucht ein schließendes Anführungszeichen (`ibook-navnew"`), weil `ibook-navnewsec-details` den Teilstring `ibook-navnew` enthält. Der aktive Abschnitt ist ein `span` mit `aria-current`, „Neuer Abschnitt“ sitzt in einem aufklappbaren `details`-Element.
* **Tests**: Die T124-Serie (7 neue Tests, insgesamt 666 UI-Tests) prüft Vorlage und Controller headless über Datei-Lesungen.

## Runde 21: Technische Notizen

* **Navigations-Partial**: `templates/ibook_nav.php` rendert die Seitennavigation einmal und wird von `ibook_page.php` und `ibook_book.php` eingebunden (Marker `IBK_NAVSHARE_OK`); neun CI-Marker sind von der Seitenvorlage auf das Partial umgezogen.
* **Standort und Direktstart**: `show()` baut die Navigation jetzt ebenfalls über `navSectionsFor()`. Ohne Abschnittsparameter leitet der Buch-Link auf die zuletzt besuchte Seite weiter (Cookie `ic_ibook_last` je Buch, 180 Tage, Helfer `lastVisitedPage`, Marker `IBK_NAVLASTPHP_OK`); der Laufzeitmarker `IBK_NAVLASTRO_OK` prüft die Weiterleitungs-URL nach einem Seitenbesuch.
* **Abschnittsansicht**: `ibook_book.php` rendert die Seiten als Karten; der Buchpaket-Import leitet auf den ersten erstellten Abschnitt (`first_section_id` aus den Import-Statistiken des Modells).
* **Icon-Knopf**: Der Knopf `ibook-navtoggle` zeichnet sein Zeichen per CSS (`::after`), das Skript schaltet nur eine Klasse. Die T125-Serie (7 neue Tests, insgesamt 673 UI-Tests) prüft Partial, Breadcrumb, Cookie und Abschnittsansicht.

## Runde 22: Technische Notizen

* **Aufklappbare Abschnitte (#186)**: `templates/ibook_nav.php` rendert jeden Abschnitt als `details.ibook-pagenav-secdetails`; der aktive Abschnitt ist offen. `app.js` merkt den Zustand je Abschnitt im Browser-Speicher (Schlüssel `ic-ibook-navsec`). Das Formular "Neue Seite" (`ibook-navnew`) erscheint genau einmal, nur im offenen aktiven Abschnitt.
* **Import an fester Stelle (#187)**: Der Buchpaket-Import sitzt als aufklappbares `details`-Element unten in der Navigation (nur Verwaltung). Ein leerer Abschnitt zeigt eine Platzhalter-Karte (`ibook-page-card-empty`) im selben Karten-Grid wie gefüllte Abschnitte.
* **Präsentation per Klick (#188)**: Das Modul `IC_PRESENT` blendet die Elemente einer Folie einzeln ein (Klick, Leertaste, Pfeil rechts); Pfeil links blendet rückwärts aus. Die Klassen `slide-step-hidden`/`slide-step-in` steuern die Animation, die Toolbar zeigt den Schritt über `slide-stepinfo`. Der Autoplay-Timer (Intervall, Fortschrittsbalken) ist entfernt; die CI-Marker `IBKSLIDE_OK`, `IBKANIMCSS_OK` und `IBK_ANIM_OK` prüfen jetzt die Klick-Einblendung.
* **Vorschau im gleichen Fenster (#189)**: Der Vorschau-Verweis in `ibook_page.php` hat kein `target`-Attribut mehr; im Lesemodus gibt es zusätzlich einen "Bearbeiten"-Knopf. Der Marker `IBK_PREVWIN_OK` sichert das negativ per Grep.
* **UML-Klassenkarte (#190)**: `clsCardDetail` in `app.js` baut aus dem Diagramm-Code einen UML-Kasten (Kopf, Attribute, Methoden); denselben Baustein nutzen Editor und Lesemodus (`wireReadCards`). CSS-Klassen `icv-clsbox*`.
* **Tests**: Die T123-Serie (14 Tests) prüft die Klick-Einblendung headless, die neue T126-Serie (12 Tests) deckt die Runde-22-Änderungen ab, insgesamt 687 UI-Tests. Merksatz: Laufzeitmarker in der CI dürfen erst nach dem Abruf der geprüften Datei laufen (`IBK_PRESSTEPRO_OK` hinter dem Präsentations-Fetch).

## Runde 23: Technische Notizen

* **Einblend-Schritte (#191)**: `cleanCanvasItems` in `src/Models/InfoBook.php` bereinigt je Element `step` (0 bis 99) und `anim` (Whitelist `fade`/`up`/`left`/`zoom`). `InfoBookController.php` rendert `data-step`/`data-anim` an allen Element-Typen; im Präsentationskontext begrenzt die Fläche ihre Breite auf `calc(66vh * Verhältnis)`, damit die Folie in den Bildschirm passt. Das Modul `IC_PRESENT` in `app.js` gruppiert die Elemente nach Schrittnummer, gleiche Nummern erscheinen gemeinsam, ohne Nummern fällt die Folie auf Block-Ebene zurück. Der Editor setzt Schritt und Animation im Kontextbereich (`icv-ctx-step`), ein Badge (`icv-stepbadge`) zeigt die Nummer am ausgewählten Element.
* **Ausklapp-Icon (#192)**: `.ibook-navtoggle::after` zeigt "«" (aufgeklappt) und "»" (zugeklappt); der Marker `IBK_FOLDICON_OK` prüft "«" vorhanden und das Hamburger-Zeichen entfernt.
* **Freie Fläche (#193)**: Die Überschrift ist aus `templates/ibook_page.php` entfernt; der Marker `IBK_NOFLAECHE_OK` sichert das per invertiertem Grep.
* **Beispiel-Buchpakete (#194)**: `docs/beispielpakete/if-anweisungen-java.json` (11 Seiten) und `vererbung-java.json` (10 Seiten) im Import-Format, mit Schritten und Animationen je Element; dazu eine README mit Import-Anleitung. Der Marker `IBK_PKG_OK` prüft Format und Felder.
* **Tests**: Die T127-Serie (14 Tests) deckt Gruppierung, Editor-Kontextbereich, Icon, entfernten Hinweis und Pakete ab, insgesamt 701 UI-Tests. Merksatz: Grep-Muster mit eckigen Klammern brauchen `grep -F` oder Escapes (die `IBK_STEPPHP_OK`-Falle: `item['step']` als Regex liest die Klammern als Zeichenklasse und findet nichts). Der Laufzeit-Marker `IBK_STEPRESRO_OK` läuft erst nach dem Abruf der Präsentationsseite.
## Runde 24: Technische Notizen

* **Abenteuer-Bereich (#195)**: Route `werkstatt/sql/abenteuer` (`SqlWorkshopController::adventures`) rendert `templates/sql_adventures.php`: Karten je Abenteuer-Vorlage (`is_adventure`) mit Szenenbild, Teaser und Fortschrittsbalken, nicht zugeteilte Abenteuer bleiben gesperrt. Die Arbeitsfläche (`templates/sql_adventure.php`) zeigt Hero-Bild, Intro, Kapitel-Liste mit Badges (gelöst, aktuell, verschlossen), die SQL-Konsole und einen aufklappbaren Werkzeugkasten (Tabellen, ER-Diagramm); das Finale-Banner erscheint, wenn alle Kapitel gelöst sind. Die Meta-Daten (Emoji, Teaser, Intro, Finale, Szenenbild) liegen in `src/SqlAdventure.php`, je Abenteuer ein handgebautes Inline-SVG ohne externe Dateien.
* **Drei Abenteuer (#196)**: `raumstation`, `museum` und `festival`, je 10 Missionen in `Migrator::missionsFor` mit eigenen Seed-Dateien unter `sql/templates` (je 4 Tabellen). Wichtig für den Lösungsvergleich: lesende Missionen kommen VOR ändernde Missionen, und alle 30 Musterlösungen sind gegen eine frische Seed-Datenbank verifiziert. Der Migrator legt die Vorlagen idempotent je Slug an und vergibt Demo-Grants an die 9R mit Schreibrechten.
* **CI-Lehre**: Neue Vorlagen brechen alte Zähler-Marker. `SQLTPL5_OK` zählt `sql_templates` und erwartete noch 5, nach den drei Abenteuern sind es 8; der Marker heißt jetzt `SQLTPL8_OK`. Die Laufzeit-Marker `SQLADVHUBRO_OK` und `SQLADVSTORYRO_OK` laufen erst nach dem Abruf der Abenteuer-Übersicht bzw. der Abenteuer-Seite.
* **Tests**: Die T128-Serie (16 Tests) deckt Route, Templates, Meta, Migrator, Seeds, Styles und die Abwesenheit der Vorbild-Namen im Quelltext ab, insgesamt 717 UI-Tests. `LENA_SQL` bleibt bewusst 0: Lena ist in der 6. Klasse und darf die SQL-Werkstatt ohne Zuweisung nicht sehen.

## Runde 25: Technische Notizen

* **Cursor deckungsgleich (#197)**: Das Highlight-Overlay im `hlwrap`-Modul übernimmt beim Anlegen die berechneten Schrift-Eigenschaften der Textarea (Familie, Größe, Stärke, Stil, Zeilenhöhe, Laufweite, Variante, Feature-Settings, Tab-Breite) per `getComputedStyle`; die beiden SQL-Regeln für die Schriftgröße sind zu einer gemeinsamen Regel für Feld und Overlay zusammengefasst, damit die Metriken nicht wieder auseinanderlaufen.
* **Tipps und Fehlversuche (#198)**: `Migrator::missionsFor` liefert je Mission einen Aufgabentext und Tipp-Varianten als JSON in den neuen Spalten `task` und `hint_variants` (`ensureMissionTextColumns` legt die Spalten an, der Content-Refresh `refreshSeedMissionTexts` aktualisiert Bestandsinstallationen ohne Anfassen der Lösungen, ein Whitelist-Guard verhindert den Fallthrough für unbekannte Slugs). `SqlWorkshop::attemptFeedback` vergleicht die Eingabe mit der Musterlösung (Tabelle, Aktion statt Abfrage, Scope, Wert, JOIN, Gruppierung, HAVING, Sortierung, LIMIT, Unterabfrage, Spalten- und Zeilenzahl) und wählt die passende Variante; der Controller bewahrt die Eingabe in der Session, das Formular bleibt gefüllt.
* **Weg-Layout und Kapitelbilder (#199)**: `templates/sql_adventure.php` zeigt die Kapitel als `.adv-path`-Raster mit `.adv-station`-Karten (Punkt, gestrichelte Linie, Versatz, mobil einspaltig). `SqlAdventure::chapterScene` liefert je Kapitel ein handgebautes Inline-SVG im Stil der Szenenbilder, 42 Kapitelbilder als Nowdoc in der PHP-Datei, verschlossene Kapitel zeigen ihr Bild gedimmt. Jede Mission trennt Erzählung (warum gesucht wird) und Aufgabe (eigener Kasten).
* **Tests**: Die T129-Serie (14 Tests) deckt Overlay-Metrik, gemeinsame Schriftregel, Tipp-Spalten, Feedback-Analyse, Weg-Layout, Kapitelbilder und die Abwesenheit der Vorbild-Namen ab, insgesamt 731 UI-Tests.

## Runde 26: Technische Notizen

* **Cursor endgültig deckungsgleich (#200)**: Ursache des Rest-Versatzes war der weiche Umbruch der SQL-Textarea, während das Highlight-Overlay nicht umbrach; je länger der Text, desto größer der Auseinanderlauf. Alle vier SQL-Eingabefelder bekommen `wrap="off"`, das Overlay die Regel `white-space: pre; overflow-wrap: normal`, und die per `getComputedStyle` kopierten Schrift-Metriken wurden um Kerning, Ligaturen, Breiten- und Rendering-Eigenschaften erweitert. Sprung-Links oben führen zu `#aufgaben` beziehungsweise zur Abenteuer-Übersicht.
* **InfoBook-Verteilen (#201, #202)**: `resolveDistributeTarget` im Controller löst das Ziel auf: bestehender Abschnitt der Zielklasse, automatisch erster passender Abschnitt im Bereich oder neuer Abschnitt mit Titel. `distributeSection` verteilt alle Seiten eines Abschnitts, `distributeBook` legt je Quellabschnitt aus Lernbereich und Zusammenarbeit einen neuen Zielabschnitt mit Quelltitel an; Meine-Bereich-Abschnitte bleiben außen vor. Das Formular steckt im gemeinsamen Partial `templates/ibook_distribute_panel.php`, der alte Inline-Kasten ist ersetzt (der Marker `IBK_DIST_OK` prüft jetzt Partial plus Include).
* **Ehrliche Hinweise und Link-Filter (#203)**: `InfoBook::savePage` bekommt ein `sharedContext`-Flag und verwirft im Zusammenarbeit-Bereich Links auf private Abschnitte; `copyPage` entfernt beim Buchübergang alle Seiten-Links, da Link-Ziele buchintern sind. Der Lese-Hinweis unterscheidet Vorschau, Zusammenarbeit und Lernbereich, `linkPagesShared` filtert die Link-Auswahl im Editor und die Präsentationsfolien.
* **Sichtbarkeit (#204)**: Die Prüfung bestätigt, dass die Abschnittsansicht ausschließlich Abschnitte des eigenen Buchs zeigt und der Schüler-Filter an die eigenen Abschnitte gebunden bleibt; ein Hinweis im Abschnittspanel erklärt der Lehrkraft, wer was sieht.
* **Tests**: Die T130-Serie (19 Tests) deckt Umbruch, Metrik, Sprünge, Knöpfe, Verteilen-Auflösung, Routen, Panel, Link-Filter, Hinweise, Versions-Anker und die Abwesenheit langer Gedankenstriche ab, insgesamt 750 UI-Tests.

## Runde 27: Technische Notizen

* **Schüler-InfoBooks (#205)**: `index` im `InfoBookController` rendert für Schülerinnen und Schüler die Übersicht aus `personalBooks` plus dem per `ensureClassBook` erzeugten Klassenbuch; `create` erlaubt das Anlegen eigener Bücher, `canRead` und `canManage` geben Volldrechte am eigenen Buch (`classId === null` und `ownerId` gleich). Teilen und Verteilen bleiben Lehrkräften vorbehalten, ebenso der Bereichs-Wechsel in fremden Büchern. Der Knopf oben heißt "← Deine InfoBooks".
* **Doppelte Überschrift (#206)**: Die Navigation zeigte den Bereich als Zeile und den gleich benannten Abschnitt als Titel. Jetzt entscheidet `$navShowArea` (beziehungsweise `$secTitleIsArea` in der Abschnittsansicht): Nur wenn Abschnitt und Bereich unterschiedlich heißen, erscheint der Bereichsname als Zeile, sonst nur ein Icon-Präfix vor dem Titel.
* **Abschnittsverwaltung (#207)**: `renameSection` und `splitSection` im Controller mit den Model-Methoden `renameSection`, `createSectionAfter` und `movePagesToSection`; die Routen heißen `umbenennen` und `teilen`, die UI sitzt als Details-Formulare in der Verwaltungsleiste der Abschnittsansicht (Löschen bestand bereits).
* **CI-Lessons**: Grep-Muster mit Shell-Variablen brauchen einfache Anführungszeichen und `grep -F`, sonst expandiert die Shell oder die Bash-Regex frisst Zeichenklassen wie `[$navAreaKey]`. Bedingte Überschriften als Grep-Ziel vermeiden: Die Runtime prüft jetzt konkrete sichtbare Elemente der Übersicht statt einer Überschrift, die nur bei nicht leerer Liste erscheint.
* **Tests**: Die T131-Serie (16 Tests) deckt Übersicht, eigene Bücher, Bereichs-Logik, Umbenennen/Teilen, Rollen-Verteilung und Versions-Anker ab, insgesamt 766 UI-Tests.
## Runde 28: Technische Notizen

* **Prüfungsmodus (#209 bis #212)**: Vier Phasen im `Exam`-Modell (`vorbereitung`, `durchfuehrung`, `korrektur`, `herausgabe`); `lockForUser` ist arbeitsbasiert und sperrt in Durchführung und Korrektur. `start(array)` nimmt Gruppen-IDs per `groups[]` auf, Nachstart einzelner Gruppen in der Durchführung bleibt möglich; `end()` friert die Projektinhalte ein, `saveSubmittedContent` sichert Abgaben, `diffHtml` baut einen LCS-Zeilen-Diff mit `ins`/`del`-Spans. A/B-Gruppen sitzen auf `users.exam_group` (Übernahme per `adoptGroups`), der Live-Schalter ist `examGroupToggle`; Schüler pollen per `GET /pruefungen/lock-status` alle 15 Sekunden (Route vor `{id}` registrieren).
* **Ankündigungen (#208)**: Anzeige-Zeitraum von/bis in den Admin-Einstellungen; der Smoke-Test stellt den Ursprungstext nach dem Zeitraum-Test wieder her (globale Settings immer zurückgeben, sonst killt ein Test alle späteren Prüfungen desselben Settings).
* **CI-Chirurgie**: r28-Gruppe (Ankündigungen) und ex28-Gruppe (29 Prüfungs-Marker) in beiden DIAG-Zeilen und der FAILED-Kette; zweiter kompletter Prüfungs-Flow (LENA/JONAS, Gruppe B zuerst, Nachstart A, Lock-Status-JSON, Korrektur-Sperre, Code-Edit, Diff).
* **Tests**: T132a bis T132j, insgesamt 776 UI-Tests bei ASSET_VERSION 84.

## Runde 29: Technische Notizen

* **Netzwerk-Werkstatt (#220 bis #226)**: Tabelle `net_networks` speichert je Klasse (oder Person) ein JSON-Netz; `src/Models/Network.php` deckt alles ab: Geräte-Limits (12), IP-Vergabe ab 192.168.0.2, Aktionen (`addDevice`, `setWlan`, `joinWlan`, `setAp`, `savePage`, `publishPage`, `saveDns`, `browse`, `clearLogs`, `reset`, `import`), automatische DNS-Einträge beim Freischalten von Webseiten mit Domain (nur wenn ein DNS-Server existiert) und Router-Log (Deckel 40). Der `NetworkController` stellt `index`/`stand`/`aktion`/`export` bereit, die Lehrkraft wählt per `?klasse=` das Klassennetz; Aktionen laufen als einzelne POSTs mit CSRF, der Stand wird alle 5 Sekunden gepollt.
* **Frontend**: `public/assets/js/network.js` in der bekannten Bauart: DOM-freie Engine (`resolve` mit den Fehlerfällen `nodns`, `dns`, `nohost`, `404`; `dnsLookup`, `wlanSsids`, `missionsState`) plus `attach()` mit SVG-Topologie (grüne/offene Leitungen), Router-Fenster (WLAN, Logs), Browser mit URL-Leiste und gesandboxetem iframe, Webserver-Fenster (Seitenliste, Editor, Freischalten, Vorlage Schulzeitung), DNS-Tabelle und Access-Point-Config.
* **CI-Marker-Auswertung wiederhergestellt (#228)**: Die ci.yml endete mitten im A/B-Flow; die rund 300 gesetzten `*_OK`-Marker wurden nie geprüft. Jetzt schließt eine generische Auswertung den Smoke-Step: Sie läuft über alle Variablen, die auf `_OK` enden, prüft sie gegen ihren Sollwert (Standard 1, dokumentierte Ausnahmen `LENA_SQL` und `SQLNEST_BAD` erwarten 0, verifiziert gegen die intakte Vorgängerversion) und setzt je Abweichung eine `::error::`-Annotation plus eine DIAG-Gesamtzeile als Notice, mit FAILED-Exit. Neue Marker werden damit automatisch geprüft, eine FAILED-Kette muss nicht mehr gepflegt werden.
* **Tests**: T133a bis T133p (16 Tests), insgesamt 792 UI-Tests bei ASSET_VERSION 85; Version 0.29.0.


## Runde 30: Technische Notizen

* **Beispielseiten (#229)**: `Network::EXAMPLES` hält vier fertige Seiten (zeitung, sport, wetter, kochen) mit eigener Domain; die Aktion `loadExample` legt sie auf den Webserver, zunächst nicht freigeschaltet, damit die 404-Lektion erhalten bleibt. Das Webserver-Fenster rendert vier Beispiel-Knöpfe (`.net-example`).
* **Brücke zur HTML-Werkstatt (#230)**: Die Aktionen `toHtml` und `fromHtml` laufen im `NetworkController`, weil sie echte Projekt-Datensätze brauchen: `toHtml` legt per `Project::create` ein HTML-Projekt an und liefert die Editor-URL (mit `JSON_UNESCAPED_SLASHES`, sonst maskiert json_encode die Slashes und die CI-Greps brechen); `fromHtml` prüft den Besitzer über die camelCase-Eigenschaft `ownerId` (nicht `owner_id`) und übernimmt Titel und Inhalt als neue Webseite. Der Stand liefert `htmlProjects` (maximal 20 eigene HTML-Projekte) mit.
* **Drucker per Kabel oder WLAN (#231)**: `WLAN_TYPES` um `printer` erweitert, `setCable` erlaubt nur Druckern das Kabel-Trennen/Anschließen, `joinWlan` nimmt Drucker auf. Die Online-Semantik steckt in `online(d)`: Smartphone nur per WLAN, alles andere per Kabel oder WLAN. `printPage` prüft, ob der Drucker online ist, und schreibt den Druck ins Router-Log.
* **Stufen-Umschalter (#232)**: Das Netz trägt ein `level` (1 oder 2), `setLevel` darf nur die Lehrkraft; das Template zeigt die Stufen-Karte nur für Lehrkräfte. `layerTrace` im Frontend rendert in Stufe 2 nach jedem Browser-Aufruf alle sieben OSI-Schichten mit den konkreten Werten (HTTP/DNS, TCP-Port, IP, Kabel/WLAN).
* **CI-Chirurgie**: Statische Marker `NET_EX_OK`, `NET_BRIDGE_OK`, `NET_CABLE_OK`, `NET_LEVEL_OK`, `NET_TEST30_OK` hinter der NET-Gruppe; Laufzeit-Marker `NET_EXRO_OK`, `NET_TOHTML_OK`, `NET_FROMHTML_OK`, `NET_LEVELRO_OK`, `NET_LEVEL1RO_OK`, `NET_PRRO_OK`, `NET_PRINTRO_OK` im Netzwerk-Flow vor dem Reset. Die generische Marker-Auswertung prüft die neuen Marker automatisch.
* **Tests**: T134-Serie (10 Tests, zweites Fake-DOM mit Drucker, HTML-Projekten und Stufen-Knöpfen), insgesamt 802 UI-Tests bei ASSET_VERSION 86; Version 0.30.0.
**Nachtrag #233 (17.11.2026)**: Wer die Werkstatt beim ersten Aufruf komplett leer vorfand (graue Bühne, keine Missionen), hatte einen historischen oder kaputten Netzstand in `net_networks` (Listen als Objekte). `Network::forUser()` und `forClass()` liefern jetzt jeden Stand durch `normalize()`, das Frontend entschärft über `saneNet()` alle gelieferten Stände (auch aus stand-Polling und aktion-Antworten). Regressionstests T134k/T134l, Commit a46ae77, CI grün, 804 UI-Tests.

**Nachtrag #234 (17.11.2026, die eigentliche Ursache)**: Die Werkstatt konnte seit 0.29 in keinem echten Browser rendern, denn nirgendwo wurde `attach(document)` aufgerufen: network.js setzte nur `window.IC_NET`, app.js hat keine IC_NET-Referenz. CI testete attach() ausschließlich per Fake-DOM (manueller Aufruf) und serverseitiges JSON, nie den echten Seitenstart. Fix: network.js startet sich am Dateiende selbst (`attach(window.document)`, nur im Browser), Regressionstest T134m und statischer CI-Marker NET_BOOT_OK. Commits 33e51377 + 0f05e31, CI grün, 805 UI-Tests. Lektion: UI-Module, die nur ein eigenes Script brauchen, müssen von diesem Script selbst booten.

## Runde 31: Technische Notizen (#235 bis #239)

* **Hero-Entfernung (#235)**: Alle neun Werkstatt-Übersichten verlieren ihre `hero`-Sektion. `render()` liest einen neuen `hint`-Schlüssel aus `$data` (analog `title`, also nach `extract(EXTR_SKIP)` in `src/Support.php`), das Layout gibt ihn als `title`-Attribut an der `topbar-title`-Überschrift aus. Jeder Werkstatt-Controller übergibt `hint` rollenspezifisch (Quiz und Prüfungen unterscheiden Lehrkraft und Klasse, SQL ebenfalls). Der Abenteuer-Knopf der SQL-Werkstatt ist aus dem Hero in den Seiteninhalt gewandert.
* **Drag & Drop (#236)**: `moveDevice` im Modell sichert die Position (Koordinaten auf die 900x560-Bühne begrenzt, `normalize()` übernimmt nur gültige `pos`-Paare). Das Frontend hängt an jedes Geräte-`g` pointerdown/move/up/cancel: Beim Ziehen wandern Gruppe (`transform: translate`) und Linien-Endpunkt live mit, beim Loslassen folgt `act('moveDevice')`. Ohne Koordinaten (Fake-DOM, Test) zieht nichts, der Klick öffnet weiterhin das Modal; ein `moved`-Flag unterdrückt den Klick nach echtem Ziehen.
* **Ruhiges Polling (#237)**: Zwei Fixes. (1) `poll()` vergleicht den gelieferten Stand als JSON mit `lastStand` (auch von `act()` aktualisiert) und ruft `render()` nur bei Änderung, mit `render({modal:false})`: offene Modale werden beim Poll nie neu gebaut. (2) `openModal` sammelt bei Refresh vor dem Neuaufbau alle Eingabewerte (`collectInputs` per children-Walk) und stellt sie danach wieder her (`applyInputs`). Damit überstehen WLAN-/AP-Eingaben die Rebuilds nach Aktionen, und das 5-Sekunden-Polling löscht keine Texteingaben mehr.
* **Router-Ports (#238)**: `drawStage` zeichnet acht Port-Kästen an der Router-Unterkante (`.net-port`, belegte grün mit `.net-port-on`), jede Leitung startet am eigenen Port statt im Zentrum. Schrift: `.net-dev-text` 16px, `.net-sub` 13px, `.net-router-text` 17px; Gerätekarten 148x84; `cursor: grab/grabbing`.
* **Rückweg aus dem HTML-Editor (#239)**: `toHtml` liefert die Editor-URL mit `?netz=1`, `HtmlController::edit` gibt `fromNet` ans Template (Knopf `Zur Netzwerk-Werkstatt`), das Formular nimmt `netz` als verstecktes Feld mit, `save` redirectet bei aktivem Kennzeichen zur Netzwerk-Werkstatt.
* **CI-Chirurgie**: Statische Marker `HERO_OK`, `NET_DRAG_OK`, `NET_POLL_OK`, `NET_PORTS_OK`, `NET_BACK_OK`, `NET_TEST31_OK`; `BLK_HEAD_OK` auf 0.31.0. T130r (Versionstest) auf die neue Versionsnummer angepasst, wie in jeder Runde.
* **Tests**: T135-Serie (11 Tests, davon 2 behavioral mit drittem Fake-DOM für Position/Ports und Modal-Erhalt), insgesamt 816 UI-Tests bei 123 Java- und 47 ASM-Tests, ASSET_VERSION 86; Version 0.31.0. Commits 196d871 (27 Dateien per Git-Data-API) und 532aa06 (Workflow per GitHub-App), CI-Run 44111158731 grün.

## Runde 32: Technische Notizen (#218, Geräte-Logs)

* **Modell (`src/Models/Network.php`)**: `MAX_DEVICE_LOGS = 20` begrenzt das Anfrage-Log je Gerät. `addDevice` schreibt zusätzlich eine Router-Log-Zeile "IP-Vergabe (DHCP): NAME erhält IP". Der `browse`-Case nimmt neue Parameter `server`, `ip`, `code` (200/404) und `path` entgegen: Der Router-Log bekommt den Statuscode angehängt ("... ruft URL auf (HTTP 200/404)"), und der Ziel-Webserver (nur `type === 'webserver'`) erhält einen strukturierten Eintrag `{t, ip, path, code}` in `devices[i]['log']` (Normalisierung in `normalize()` analog zu anderen Feldern, `array_slice(-MAX)`). `clearLogs` (Lehrkraft) leert zusätzlich alle Geräte-Logs; `reset` räumt ohnehin alles weg.
* **Frontend (`public/assets/js/network.js`)**: Der Browser sendet beim erfolgreichen Abruf `act('browse', {who, url, server: res.server.id, ip: d.ip, code: 200, path: '/'})`, bei 404 zusätzlich einen zweiten Aufruf mit `code: 404`. `serverLogSection(d)` rendert im Webserver-Fenster das aufklappbare Panel "Webserver-Log (Anfragen an NAME)" mit Zeilen "Zeit · von IP · Pfad · HTTP Code"; 404-Zeilen bekommen zusätzlich `net-error`. Das ältere gefilterte "Zugriffs-Logs"-Panel bleibt.
* **CI**: Neue statische Marker `NET_PCD_OK` (addDevice pc "CI PC" inkl. DHCP-Log-Zeile) und `NET_DLOG_OK` (browse mit `server n1`, geprüft auf "HTTP 200" und `"code":200`); beide ci.yml-Exemplare (Root und .github/workflows) bytengleich. Kein Versionssprung (Nachtrag zu 0.31.0), T130r/BLK_HEAD_OK unverändert. Commit 7e07d8cf, CI-Run 44179192496 grün.


## Runde 33: Technische Notizen (#241 Design, #242 Icons)

* **Design-Sektion (`public/assets/css/style.css`)**: Überschreibender Anhang ans Ende des Stylesheets, löscht keine alten Regeln. Design-Tokens als CSS-Variablen: helle Hintergründe (#f5f5f7), Akzentblau (#0071e3), Textfarben (#1d1d1f / #6e6e73), weiche Rahmen (rgba(0,0,0,.09)), Radius 12px. System-Schrift-Stack (-apple-system und Folge-Schriften). Sidebar und Topbar hell und transluzent mit backdrop-filter: blur(18px); Buttons als Pillen (border-radius: 980px), runde icon-btn, Fokus-Ring als box-shadow-Ring, hellgraue Inputs mit Fokus-Blau, Zebra-Tabellen mit Hover, helle Login-Seite mit radialen Farbverläufen statt dunkler Optik, .card-icon in Akzentblau. Die QA-Pipeline hatte exakt diese Wichtung (helles Schema, blaue Akzente, 12px-Radien, Vektor-Icons, System-Schrift) empfohlen.
* **Icon-System (#242)**: 40 Icons aus der lizenzierten IcoMoon-Auswahl, eingebettet als SVG-Masken (mask-image mit base64-Data-URIs, Färbung über currentColor). Klassen: `.icn` als Basis plus `.ic-<name>`. Kein Icon-Font nötig, damit entfallen Webfont-Ladezeit und CORS-Überlegungen; die Klassennamen bleiben stabil, falls später per icomoon.io/app ein Subset-Font exportiert wird. Generator-Skript und Auswahl liegen ausserhalb des Repos.
* **Zentrale Modul-Icons**: Neue Funktion `ic_module_icon(string $slug)` in `src/Support.php` mappt Modul-Slugs auf Icon-Klassen (html=ic-palette, sql=ic-database, netzwerk=ic-earth, code=ic-terminal, diagramme=ic-share2, quiz=ic-clipboard, pruefung=ic-trophy, wiki=ic-notebook, infobuecher=ic-book, tasks=ic-pencil2). layout.php (Navigation, Topbar, Banner) und home.php (Karten-Icons) nutzen sie.
* **CI**: Neue statische Marker `DESIGN_OK`, `ICONCSS_OK`, `ICONNAV_OK`, `ICONHOME_OK`, `ICONMAP_OK`, `ICONTEST_OK`; `BLK_HEAD_OK` auf 0.32.0, `ASSETV_OK` auf 87. Beide ci.yml-Exemplare (Root und .github/workflows) bytengleich.
* **Tests**: T136a bis T136e (5 Tests für Tokens, Icon-Klassen, Login-Optik, Modul-Icon-Map und Icon-Einbindung), T130r und T135k auf 0.32.0/87 angehoben; insgesamt 821 UI-Tests bei 123 Java- und 47 ASM-Tests. Commits 7fbf586 (Style/Layout/Home/Support/CHANGELOG), a5a76d2 (ui-tests.js), 700b98d (beide ci.yml), CI-Run 44256892107.
* **Bewusst offen**: Emoji-Icons in Detail-Templates der Werkstätten (z. B. InfoBook-Leiste) sind unverändert und in einer Folgerunde zu prüfen.


## Runde 34: Technische Notizen (kompletter Icon-Umbau, Wiki raus)

* **Icon-Flächendeckung**: Emoji-Icons sind aus allen Templates und aus app.js entfernt (Play/Stop/Dreiecke per grep-Prüfreihe EMOJIFREE_OK gesperrt). Play/Stop-Knöpfe (exam_manage, praesentation_moderator, code_project, sql_overview, InfoBook-Einbettungen) nutzen ic-play/ic-stop; icv-code-run und icv-db-run in app.js erzeugen Icon-Spans per icnHtml(). Die Icon-Map in `src/Support.php` wurde nach Vorgabe umgestellt: html=ic-embed2, diagramme=ic-design, quiz=ic-trophy3, pruefung=ic-clipboard2; das Hauptmenü in layout.php nutzt ic-menu8. Insgesamt 120 Icons als SVG-Masken (currentColor), Klassen stabile `.ic-<name>`.
* **Wiki-Modul entfernt**: WikiController, WikiPage-Modell, die drei wiki-Templates, die Wiki-Routen und der Modul-Eintrag sind gelöscht; Migrator ohne Wiki-Seeding. PresentationController nutzt ic_render_markdown aus Support.php (weiterhin vorhanden). Bestehende Wiki-Tabellen in Installationen werden nicht angefasst.
* **CI**: Neue Marker ICONSWAP_OK, NOWIKI_OK, EMOJIFREE_OK, ICONR34_OK; ICONNAV auf menu8, ICONMAP auf embed2 angehoben, ASSETV_OK auf 88, BLK_HEAD_OK auf 0.33.0.
* **Tests**: T137a bis T137e (5 neue), mehrere bestehende Tests auf Icon-Klassen umgestellt (T119p, T130f, T134g/i, T136c/e, T136b prueft masks >= 120); 826 UI-Tests, 123 Java-VM, 47 ASM. Version 0.33.0, ASSET_VERSION 88.
* **Bewusst verblieben**: Pfeil-Zeichen in Tooltips/Prosa, Option-Emojis in Auswahlboxen sowie Bühnen-/Konsolentexte in block-editor.js und network.js sind bewusst unverändert und optional in einer Folgerunde.
