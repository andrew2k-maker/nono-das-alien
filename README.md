# Nono das Alien

Silben-Lernspiel für Kinder (ca. 7 Jahre, Leseanfänger). Nono ist mit seiner Rakete abgestürzt und muss sie Level für Level reparieren, um nach Hause zu fliegen.

**Spielen:** https://andrew2k-maker.github.io/nono-das-alien/

## Aufbau
- Alles in einer Datei: `index.html` (HTML/CSS/JS, keine externen Assets)
- Alle Sprache ist als Tonclips direkt in der Datei eingebettet (kein Internet, keine Handy-Sprachausgabe nötig)
- 8 Level als Raketen-Teile: Werkzeugkasten, Antenne, Flügel, Treibstoff, Steuerung, Sternenkarte, Kristall-Batterie, Startknopf
- Level 5–8: Gegner mit steigender Energie (Roboter 4, Alien 6, UFO-Pirat 8, Roboter-König 10), 30-Sekunden-Timer, Laser-Kampf
- Fortschritt wird im Browser gespeichert (localStorage)

## Regeln für KIs, die hier arbeiten
- Nur `index.html` ändern, keine neue Datei-Struktur erfinden
- Alles auf Deutsch, kurze Sätze („Der Hund.“), Wort und Bild müssen eindeutig passen
- Neue Wörter/Sätze brauchen passende Tonclips in `AUDIO_CLIPS` (Schlüssel = Text kleingeschrieben), sonst bleibt es stumm
- Silben-Clips mit deutscher Lautschrift erzeugen (Me = „Meh“, nicht englisch „Mi“)
- Geschichte stimmig halten: Nono repariert seine Rakete, kein Drache
- Vor dem Pushen aktuellen Stand ziehen (andere KIs arbeiten auch hier), nur gezielt patchen, JS-Syntax prüfen
