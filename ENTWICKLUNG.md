# Klavierschule – Übergabe für die Weiterentwicklung

Diese Datei fasst zusammen, wie die App aufgebaut ist und wie an ihr gearbeitet wird. Sie ist für einen neuen Chat mit Claude gedacht, der hier weitermacht. Der Änderungsverlauf steht in `CHANGELOG.md`.

## Wo alles liegt

- **Repository:** `mikabischoff2/klavierschule` auf GitHub, Branch `main`.
- **Live:** https://mikabischoff2.github.io/klavierschule/ (GitHub Pages, aktualisiert sich ein bis zwei Minuten nach jedem Push).
- **Die ganze App ist eine Datei:** `index.html`. HTML, CSS, JavaScript und die Notenschrift (als Base64) stecken darin. Es gibt keinen Build-Schritt mehr.
- **Versionen:** Jede Änderung ist ein Commit auf GitHub. Ältere Stände findest du über die History von `index.html`.
- **Hochladen:** Claude hat über die Claude-GitHub-App Schreibzugriff und pusht direkt auf `main`. Danach prüft Claude, ob die Datei auf GitHub der neuen Fassung entspricht.
- Das Repo ist öffentlich. Zugangscode, Passwörter oder Ähnliches gehören nie in Commits oder Dokumente.

## Für wen und wofür

- Mika übt am iPad (Safari bzw. die App „MIDIWeb“) mit seinem E-Piano. Die Verbindung läuft per USB-Kabel über Web MIDI, das Mikrofon geht als Notlösung.
- Kurs plus Buch: Der Kurs ist mit „Alfreds Klavierschule für Erwachsene 1“ zusammengeführt. Die Reihenfolge folgt dem Kurs, Buchinhalte sind passend eingebaut. Lektionen mit Buchbezug zeigen „Buch S. …“.

## Arbeitsweise

- Antworten auf Deutsch, kurz und gut vorlesbar (Mika nutzt oft die Sprachfunktion). Am Ende nicht wiederholt nachfragen oder zur nächsten Aufgabe drängen.
- Wenn Mika um einen Plan bittet, erst den Plan zeigen und Dateien erst nach seinem Okay ändern.
- `index.html` mit Python ändern: Ausschnitte exakt ersetzen und vorher prüfen, dass jede Stelle genau einmal vorkommt. Die Datei nie aus dem Gedächtnis neu schreiben.
- Nach jeder Änderung:
  - den `<script>`-Inhalt herausziehen und `node --check` darauf laufen lassen,
  - Logik in Node testen (siehe Abschnitt „Prüfen“),
  - pushen und den Push prüfen.
- Automatische Browser-Tests mit Headless-Chrome wurden von der Sicherheitsprüfung blockiert. Nur auf Mikas ausdrücklichen Wunsch erneut versuchen. Optische Änderungen deshalb klar als „nicht im Browser angesehen“ kennzeichnen.

## Aufbau des Codes (wichtigste Stellen in index.html)

### Kapitel

`const CH=[…]` hat 14 Kapitel plus „Meine Stücke“ (Index `CHMY`, für importierte Stücke):

1. Erste Töne
2. Die linke Hand
3. Beide Hände zusammen
4. Neue Handlagen
5. Rhythmus: Achtel und Auftakt
6. Höher und tiefer
7. Schwarze Tasten: Vorzeichen
8. Tonleitern
9. Akkorde: C, F und G7
10. Akkorde in G und das Pedal
11. Hauptdreiklänge und Begleitung
12. Moll
13. Synkopen und Triolen
14. Dein erstes Klassikstück
15. Notenlesen (Extra, Index `CHNL`): Notenquizze mit `extra:1`, Nummern `N1` …, zählen nicht in `LBN`, im Tagesplan und bei „Am weitesten“

### Lektionen

`const L=[…]` enthält je ein Objekt pro Lektion, z. B. `{ch:4,id:'achtel',title:'…',hands:'R',bpm:80,text:'…',R:'…',L:'…'}`.

- **Felder:**
  - `time:[3,4]`, `key` (Anzahl Vorzeichen, z. B. 1, −1, 2), `pickup` (Auftakt in Schlägen)
  - `names:1` (Notennamen unter den Noten), `mark:[60]` (markierte Tasten), `hold:false` (keine Längenprüfung)
  - `bp` (Buchseite), `mode:'rhythm'` (startet im Modus „Im Takt“)
  - `quiz:{pool:[…],n:15}` (Notenquiz), `calib:1` (Timing-Messung)
- **IDs:** Jede Lektion hat eine feste `id`, denn die Sterne sind daran gespeichert. Die IDs `l1` bis `l19` stammen aus alter automatischer Nummerierung und sind jetzt fest eingetragen. Beim Umsortieren IDs nie ändern.
- **Notenlänge:** Die Prüfung ist standardmäßig ab der Lektion mit der ID `halten` an.

### Notensyntax

Token sind durch Leerzeichen getrennt, `|` markiert einen Taktstrich.

- **Ton:** `C4q@1` heißt Tonhöhe, Wert, Finger. Werte: `w` (Ganze), `h` (Halbe), `q` (Viertel), `e` (Achtel), `s` (Sechzehntel).
- **Akkord:** `C4+E4+G4h@135`
- **Pause:** `Rq`
- **Punktiert:** `q.`
- **Vorzeichen:** `F#4`, `Bb4`
- **Triole:** `E4e3`
- **Zeichen am Notenwert:** `*` für Staccato, `>` für Akzent, `^` für Fermate, `~` für einen Haltebogen zur nächsten gleichen Note, zum Beispiel `C5h~ C5e`.
- **Lautstärke:** Eigene Token vor einer Note: `p`, `pp`, `mp`, `mf`, `f`, `ff`, `cresc`, `dim`.
- Parser: `parseVoice`, Aufbau des Stücks: `buildSong`.

### Erklärseiten

`const INFO=[…]`, z. B. `{before:'Titel'}` oder `{beforeId:'id', id, title, text, page:[{h,p,fig,tip}]}`. Sie werden vor der genannten Lektion eingefügt.

Mögliche Bilder (`fig`):
- `{score:{R,L,time,key,pickup,names,noTime,bpm,click},cap}` – Notenbeispiel mit „Anhören“
- `{kb:{from,to,names,mark}}` – Klaviatur
- `{hands:1}` – Fingernummern

Gezeichnet werden sie mit `renderInfo`, `figHTML` und `miniScore`. Das Layout sind Karten mit Nummer, kleine Bilder stehen neben dem Text.

### Notenbild

- `buildX`: Abstände. Im Modus „Warten“ wie gestochene Noten, „Im Takt“ und „Anhören“ zeitproportional.
- `layout` und `scoreItems`: das Notenbild.
- `evSvg`: einzelne Noten, Fingersatz, Namen, Artikulation und Lautstärke.
- Daneben gibt es eine Wasserfall-Ansicht (Canvas `#fall`).

### Bedienung

- **Modi:** Warten (adaptives Tempo), Im Takt (Laufmarke mit Bewertung) und Anhören (mit „Vorspielen“ oder stillem Durchlauf).
- **Bewertung im Takt:**
  - Fenster: ±0,3 s, „Perfekt“ bei ±0,1 s.
  - Bezug ist die Laufmarke, nicht der Ton. Abgezogen werden nur der Latenzausgleich `set.lat` und beim Mikrofon 80 ms.
- **Timing-Messung:** Lektion `timing` mit `calib:1`. Die App nimmt den Median der Abweichungen und setzt ihn als `set.lat`. Messen kann man auch über Einstellungen → „Automatisch messen“.
- **Tagesplan:** `ensurePlan` stellt zusammen: Aufwärmen, zwei Wiederholungen vor der ersten ungeschafften Lektion, dann diese als „Neu“. Aufwärmübungen stehen in `WX`.
- **Eine Hand allein:** Wird ein zweihändiges Stück mit nur einer Hand gespielt (`oneHand`), landet das Ergebnis in `P.hand[id]` (`handResult`). Sterne, Tagesplan und „Am weitesten“ ändern sich nur, wenn beide Hände gespielt werden.
- **Laut und leise:** nur über MIDI (Velocity), zählt nicht für die Sterne.
  - `dynPlan` gibt jeder Note ihre Stufe `n.lv`, `dynHit` merkt sich den Anschlag `n.vel`, `dynMeter` zeichnet den Balken, `dynResult` wertet aus.
  - Hat eine Hand keine eigenen Zeichen, gelten die festen Stufen der anderen Hand, aber kein cresc/dim.
  - `set.dynC` sind die gemessenen Werte `{p,mf,f}`, `set.dyn` ist der Schalter. Zeichen gibt es bisher nur in `b-claire`, `b-harm` und `b-crescendo`.
- **Leiste und Kursübersicht (ab 861 px Breite):** Die linke Spalte ist 72 px breit. `renderCourse` zeichnet dort mit `railHTML` nur die Nummern eines Kapitels: `S.rch` ist das angezeigte Kapitel, `null` bedeutet das der aktuellen Lektion. Die Klasse `.app.full` legt die volle Übersicht (`overviewHTML`) fest über die Fläche unter der Kopfleiste (`position:fixed`, Oberkante `--appTop`, gesetzt mit `setAppTop`). Links in `.ovside` stehen Plan, Aufwärmen und die Kapitel (`data-ovc`), rechts in `.ovmain` die Lektionen des Kapitels `S.ovc` als Kacheln. Beim Öffnen wird das Kapitel der aktuellen Lektion gewählt. `openLesson`, Esc und ein Breitenwechsel schließen sie. Unter 861 px gibt es weiter das ausklappbare Menü mit der vollen Liste.
- **Wasserfall:** `drawFall` rechnet die Tastenlage aus `#keys.getBoundingClientRect()` relativ zur Leinwand, nicht aus der Leinwandbreite. Die Klasse `.app.fallApp` (gesetzt in `syncControls`) stellt auf breiten Bildschirmen Filzstreifen und Tastatur in Spalte 2, also unter das Notenfeld.
- **Tempo-Treppe:** Stufen in `LAD` (Warten, dann im Takt 40–100 %).
  - `P.lad[id].k` ist die nächste offene Stufe, `S.lad` die laufende Treppe. `openLadder(id)` setzt Modus, Tempo und Hände, `ladAfter(pass)` wertet am Ende von `finish` aus.
  - Bestanden heißt: nichts verpasst, höchstens ein Fehlgriff. Ohne Zählung bleibt es, wenn nur eine Hand gespielt wurde.
  - `ladGroups` liefert die Vorschläge, `ladPage` die Seite in der Übersicht (`S.ovc='lad'`), `ladBarRender` die Stufenleiste im Kopf.
- **Notenquiz-Optionen:** `quiz.clef:'L'` zwingt den Bassschlüssel, `quiz.grand:1` zeigt beide Systeme. Über C7 bzw. unter C2 zeichnet `quizNext` die Note eine Oktave versetzt mit `8va`/`8vb` (`ev.ott`).
- **Kapitelverzeichnis:** `renderCourse` zeichnet die Kapitel zum Auf- und Zuklappen.
  - Wechselt `openLesson` in ein anderes Kapitel (auch beim Start), klappt dieses auf und alle anderen zu (`S.och`).
  - `P.open` sind die aufgeklappten Kapitel, `P.last` ist die ID der zuletzt geöffneten oder gespielten Lektion.
  - Was die App beim Start selbst öffnet, zählt erst als „Zuletzt“, wenn darin gespielt wird (`booted`, `markLast`).
  - „Am weitesten“ ist die hinterste Kurslektion mit mindestens einem Stern (`farIdx`).
- **Audio:**
  - `ensureAudio` und `audioReady` starten den Ton, inklusive iOS-Absicherung, dabei wird `navigator.audioSession.type` auf `'playback'` gesetzt.
  - Der Klavierklang (`voice`) ist eine additive Synthese, `click` ist das Metronom.
- **Import:**
  - MusicXML/MXL (`parseMusicXML`), MuseScore 3/4 (`parseMSCX`) und MIDI (`parseMIDI`), jeweils über `finishPiece` und `songFromPiece`.
  - Importierte Stücke landen unter „Meine Stücke“.
- **Speicher:** `localStorage`.
  - Fortschritt `P`: Sterne, Bestwerte, Tage, Übungszeit, Plan.
  - Einstellungen `set`.
  - Eigene Stücke `MY`.
- **Zugangscode:** Beim Start fragt die App einen Zahlencode ab, im Code steht nur sein Hash. Den Code selbst nie ins Repo schreiben.

## Buchinhalte und Urheberrecht

- Gemeinfreie Melodien (Volkslieder, Beethoven, Joplin usw.) dürfen mit derselben Melodie rein, die Begleitung aber immer selbst schreiben.
- Stücke, die das Buch selbst geschrieben hat, und geschützte Songs (z. B. „Over the Rainbow“) nicht übernehmen, sondern durch eigene Übungen zum gleichen Thema ersetzen.
- Keine Liedtexte, keine Buchtexte abschreiben.

## Prüfen

Die bisherigen Tests waren Node-Skripte. So geht's:

- Aus `index.html` den Teil von `function pitch(s){` bis `/* ---------- MusicXML` und von `const L=[` bis `const LB=` herausschneiden, mit `module.exports` versehen und laden.
- Dann für alle Lektionen prüfen:
  - Taktsummen pro Hand (Auftakt beachten)
  - gleiche Taktanzahl rechts und links
  - Anzahl der Fingerzahlen pro Akkord
  - Haltebögen mit Ziel
  - eindeutige IDs und Titel
  - Erklärseiten an ihrem Platz
  - wo jeder Ton zum ersten Mal vorkommt
- Den Tagesplan prüft man, indem man `ensurePlan` mit einem Test-`P` aufruft.

## Offene Punkte und Ideen

- Prüfung auf zu lange gehaltene Noten (bewusst verschoben).
- Repo privat machen, wenn GitHub Pro über das Student Developer Pack da ist. Pages läuft dann weiter.
- Die Leiste mit den Lektionsnummern und die Kursübersicht über die ganze Fläche (29. Dezember) sind noch nicht im Browser angesehen.
- Das Kapitelverzeichnis und der Balken für „Laut und leise“ sind noch nicht im Browser angesehen. Die Lautstärke ist nur mit simulierten MIDI-Daten getestet.
- Die neuen Erklärseiten und die Zeichen (Dynamik, Staccato usw.) sind noch nicht im Browser angesehen. Mika gibt Rückmeldung.
