# Änderungsverlauf der Klavierschule

Jede Version liegt als Commit auf GitHub. Hier steht, was sich geändert hat und warum, also was Mika sich jeweils gewünscht hat.

## 30. November 2026 – Start
- Eigene Web-App zum Klavierlernen, ähnlich wie bekannte Lern-Apps, für das iPad zusammen mit dem E-Piano.
- Hosting als `index.html` über GitHub Pages.

## 1. Dezember – Eingabe
- Mikrofonerkennung empfindlicher und schneller, weil sie Töne zu langsam und zu selten erkannte.
- Verbindung per MIDI über USB-Kabel (USB-B-Druckerkabel ans E-Piano), das Mikrofon bleibt als Ersatz.

## 2. Dezember – Eigene Noten
- MusicXML-Import, mit Korrekturen für geteilte Stimmen und abgeschnittene Noten.
- Fehler behoben: Beim Mikrofon wurde ein Ton doppelt erkannt.

## 3. Dezember – Bedienung
- Zugangscode beim Öffnen (eine Zahlenfolge).
- Der Modus „Warten“ läuft flüssiger: Die App passt das Tempo an.
- Das Tempo geht jetzt bis 200 %.
- Prüfung, ob Töne lang genug gehalten werden. Sie ist abschaltbar und erst ab späteren Kapiteln an.

## 7. Dezember – Mehr Inhalt
- Mehr Lektionen pro Kapitel (19 neue).
- Aufwärm-Routine vor dem Üben.

## 8. Dezember – Gleichmäßiger Lauf
- „Im Takt“ lief mal schneller, mal langsamer. Jetzt sind die Abstände zeitproportional, und das Notenbild läuft gleichmäßig.

## 14. Dezember – Sanftere Übergänge
- Zwischenlektionen vor „Götterfunken mit Bass“, weil der Sprung zu beiden Händen zu groß war.
- Erklärseiten („Neu: kurz erklärt“) bei jedem neuen Thema, mit Notenbeispielen zum Anhören.

## 16.–17. Dezember – Notenbild
- Fingersatz abschaltbar.
- Notenbild durchblättern, wenn gerade nicht gespielt wird.
- Bei „Anhören“ kann das Stück still durchlaufen, ohne Bewertung.
- Fehler behoben: Die App blieb zweihändig hängen. Nach dem stillen Durchlauf fehlte der Ton. Akkorde wurden falsch erkannt.

## 17.–18. Dezember – Mehr Dateiformate
- Import von MuseScore-Dateien (.mscz, .mscx) und MIDI-Dateien.

## 18. Dezember – Plan und Aufbau
- Tagesplan: Aufwärmen, zwei Wiederholungen, dann die nächste neue Lektion. Er setzt bewusst etwas vor dem letzten Stand an, damit man nicht selbst entscheiden muss.
- Breiteres Notenfeld und einstellbare Notengröße, weil das Notenfeld zu klein war.
- Neues Kapitel „Höher und tiefer“: obere und untere Lagen, erst mit Notennamen, dann Quiz, dann Übung.
- Umbau des ganzen Kurses nach einer recherchierten idealen Reihenfolge, dazu eine Pedal-Lektion.

## 22. Dezember – Buch, Ausdruck, Timing
- Das Buch „Alfreds Klavierschule für Erwachsene 1“ (S. 8–104) eingescannt und ausgewertet. Zuerst entstand ein eigener Buchteil.
- Danach wurden Kurs und Buch zu einem Kurs zusammengeführt (14 Kapitel, 135 Lektionen). Die Reihenfolge folgt dem Kurs, die Stärken des Buchs sind eingebaut:
  - Intervalle bis zur Oktave, G7, Hauptdreiklänge, Blues
  - G- und F-Dur, Moll, Synkopen, Triolen
- Gemeinfreie Lieder sind mit eigener Begleitung drin. Buch-eigene und geschützte Stücke sind durch eigene Übungen ersetzt.
- Haltebögen, Triolen, Lautstärkezeichen, Staccato, Akzente und Fermaten im Notenbild.
- Erklärseiten neu gestaltet: Sie stehen neben der Liste statt darunter, als Karten mit größeren Bildern und Tipp-Kästen.
- „Anhören“ auf den Erklärseiten zuverlässiger, weil der Ton oft fehlte.
- Problem im Takt: Noten wurden erst gegen Ende erkannt. Ursache war ein zu hoher Latenzausgleich. Neu ist eine Timing-Messung (Kapitel 1), die den Ausgleich automatisch einstellt.
- Ab jetzt lädt Claude Änderungen direkt auf GitHub hoch.

## 25. Dezember – Kapitelverzeichnis
- Die Lektionsliste ist jetzt ein Verzeichnis: Jedes Kapitel lässt sich auf- und zuklappen, weil man sonst durch alle Lektionen scrollen musste.
- Markiert sind die zuletzt benutzte Lektion („Zuletzt“) und die am weitesten fortgeschrittene („Am weitesten“). Beide stehen auch als Sprungknöpfe über den Kapiteln.

## 26. Dezember – Laut und leise
- Die App erfasst über MIDI, wie kräftig angeschlagen wird, und vergleicht es mit den Lautstärkezeichen (pp bis ff, cresc., dim.). Gewünscht, weil die Lautstärke im Kurs jetzt früh vorkommt.
- Kleiner Balken im Notenfeld mit Zielbereich, Rückmeldung wie „zu laut für p“ und eine Prozentzahl im Ergebnis. Für die Sterne zählt es nicht.
- Eigener Anschlag messbar: Einstellungen → „Laut und leise“ → „Anschlag messen“. Mit dem Mikrofon bewusst nicht.
- Kapitelverzeichnis: Beim Wechsel in ein anderes Kapitel klappt dieses automatisch auf, das vorige klappt zu.
- Fehler behoben: Wer ein zweihändiges Stück nur mit einer Hand spielte, bekam die Wertung für das ganze Stück. Jetzt zählt das Ergebnis nur für diese Hand, und die Sterne gibt es mit beiden Händen.

## 29. Dezember – Leiste und Kursübersicht
- Auf breiten Bildschirmen (iPad quer) ist die Liste links jetzt eine schmale Leiste. Sie zeigt nur die Nummern des aktuellen Kapitels und lässt mit ▲ und ▼ durch die Kapitel blättern. So bleibt beim Spielen mehr Platz, gewünscht war „beim Spielen nur noch die Lektionszahlen“.
- Fertige Lektionen sind gefüllt, mit drei Sternen rot, die aktuelle ist blau umrandet. Dazu gibt es einen Knopf „Heute“ für den nächsten Schritt im Tagesplan.
- Der Knopf ☰ oben öffnet die Kursübersicht über die ganze Fläche. Sie schließt mit „✕ Schließen“, mit Esc oder sobald man eine Lektion wählt.
- Am Abend überarbeitet, weil die Übersicht nicht gut funktionierte: Die Kapitel in Spalten verschoben sich beim Auf- und Zuklappen. Jetzt stehen links fest Tagesplan, Aufwärmen und alle Kapitel mit Fortschrittsbalken, rechts die Lektionen des gewählten Kapitels als Kacheln. Oben sind Sprungknöpfe zu „Zuletzt“ und „Am weitesten“.
- Auf schmalen Bildschirmen bleibt das Menü wie bisher zum Ausklappen.

## 30. Dezember – Tempo-Treppe und Notenlesen
- Neue Rubrik „Tempo-Treppe“ unter „Extra“, nach der Idee „Practice“ (knapp über dem Können) und „Performance“ (sitzt schon). Ein Stück wird Stufe für Stufe aufs Tempo gebracht: Warten → 40 % → 50 % … → 100 %. Eine Stufe gilt erst, wenn nichts verpasst ist und höchstens ein Fehlgriff passiert. Modus, Tempo und Hände legt die Treppe fest.
- Die Treppe schlägt Stücke vor: die nächsten drei Lektionen nach dem Fortschritt (Üben), schon gekonnte mit zwei oder mehr Sternen (Festigen), laufende Treppen und eigene Stücke. Oben im Notenfeld zeigt eine Stufenleiste den Stand.
- Neues Extra „Notenlesen“ mit fünf Notenquizzen außerhalb des Kurses, für zwischendurch: rechts vom mittleren C zwei Oktaven hoch, rechts bis ganz oben, links vom mittleren C zwei Oktaven tief, links bis ganz unten und beide Schlüssel gemischt.
- Ganz hohe und tiefe Töne stehen mit 8va bzw. 8vb im Notenbild, so wie in echten Noten.
- Die Extras zählen nicht als Kurslektionen und nicht für den Tagesplan.
- Fehler behoben: Wer aus der großen Übersicht eine Lektion öffnete, sah links den abgeschnittenen Inhalt der Übersicht statt der schmalen Leiste. Erst nach dem Neuladen war es richtig. Die Übersicht wird jetzt geschlossen, bevor die Liste neu gezeichnet wird.
- Fehler behoben: Im Wasserfall trafen die fallenden Balken nicht ihre Tasten, weil die Tastatur breiter war als das Notenfeld neben der Leiste. Die Balken richten sich jetzt nach der echten Lage der Tasten, und im Wasserfall steht die Tastatur genau unter dem Notenfeld, damit keine Taste unter der Leiste verschwindet.
- Fehler behoben: Am Schluss von „Crescendo und Diminuendo“ steht das mittlere C in beiden Händen gleichzeitig. Die App wollte dafür zwei Anschläge, obwohl es nur eine Taste ist. Jetzt zählt ein Anschlag für beide Noten, in „Warten“ und „Im Takt“, auch in importierten Stücken. Der Lektionstext erklärt es kurz.

## 31. Dezember – Nachbesserung
- Beim gemeinsamen C prüfte die App die Haltedauer nur bei einer Note, die andere galt sofort als perfekt. Jetzt teilen sich beide Noten eine Haltedauer: Sie richtet sich nach der längeren Note, beide bekommen dasselbe Ergebnis, und „zu kurz“ zählt nur einmal.
