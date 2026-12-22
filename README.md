# Klavierschule

Eine Web-App zum Klavierlernen, die im Browser läuft. Gedacht ist sie fürs iPad zusammen mit einem E-Piano: Du spielst die Noten auf dem Bildschirm, und die App prüft Ton, Rhythmus und Notenlänge. Gebaut hat sie Claude, ausgedacht und getestet Mika.

**Zur App:** https://mikabischoff2.github.io/klavierschule/

## Was die App kann

- **Kurs mit 135 Lektionen in 14 Kapiteln:** von den ersten Tönen über beide Hände, Tonleitern, Akkorde und Pedal bis zu Moll, Synkopen und ersten Klassikstücken.
- **Kurze Erklärseiten** bei jedem neuen Thema, mit Notenbeispielen zum Anhören.
- **Drei Spielmodi:**
  - „Warten“: Die App wartet, bis du den richtigen Ton triffst.
  - „Im Takt“: Eine Laufmarke zieht durch die Noten, und die App bewertet dein Timing.
  - „Anhören“: Die App spielt vor.
- **Rückmeldung:** Sterne pro Lektion, Prüfung der Notenlänge und ein Tagesplan mit Aufwärmen, Wiederholungen und der nächsten neuen Lektion.
- **Notenbild:** Fingersatz, Notennamen, Lautstärkezeichen, Staccato, Haltebögen und Triolen. Fingersatz und Notennamen lassen sich abschalten.
- **Eigene Stücke importieren:** MusicXML, MuseScore (.mscz und .mscx) und MIDI.
- **Passt zum Buch** „Alfreds Klavierschule für Erwachsene 1“: Viele Lektionen zeigen die passende Buchseite an.

## So geht's los

1. Öffne die App im Browser, am besten auf dem iPad. Beim Start fragt sie nach einem Zugangscode. Den bekommst du von Mika.
2. Verbinde dein E-Piano per USB-Kabel. Auf dem iPad brauchst du dafür einen Browser mit Web-MIDI-Unterstützung, denn Safari selbst kann kein MIDI. Ohne Kabel hört die App über das Mikrofon zu, das ist aber weniger genau.
3. Mach in Kapitel 1 einmal die Timing-Messung. Danach rechnet die App die Verzögerung deines Aufbaus heraus.
4. Folge dem Tagesplan oder such dir links eine Lektion aus.

Ohne Klavier geht es auch: Die Tasten lassen sich auf dem Bildschirm antippen oder über die Computertastatur spielen.

## Gut zu wissen

- **Deine Daten bleiben auf deinem Gerät.** Fortschritt, Einstellungen und eigene Stücke speichert der Browser lokal. Es gibt kein Konto und keinen Server.
- **Die ganze App ist eine einzige Datei:** `index.html`. Es gibt keinen Build-Schritt und keine Abhängigkeiten.
- Wie die App aufgebaut ist, steht in [ENTWICKLUNG.md](ENTWICKLUNG.md). Was sich wann geändert hat, steht in [CHANGELOG.md](CHANGELOG.md).

## Inhalte und Rechte

- Die Lieder im Kurs sind gemeinfrei, also Volkslieder oder Stücke von Komponisten wie Beethoven, Bach und Joplin. Begleitungen und Übungen sind selbst geschrieben.
- Das Buch selbst ist nicht in der App enthalten. Die App verweist nur auf seine Seiten.
- Die Notenschrift ist ein Ausschnitt aus Noto Music und steht unter der SIL Open Font License 1.1.
