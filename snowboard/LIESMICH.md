# Snowboard Abfahrt

Doppelklick auf `Snowboard-Abfahrt.html` startet das Spiel im Browser. Es braucht weder Installation noch Internet.

## Steuerung

| Taste | Am Boden | In der Luft |
|---|---|---|
| ← → (oder A D) | lenken | drehen: 180, 360, 720, 1080 |
| ↑ (oder W) | Tempo | Frontflip |
| ↓ (oder S) | bremsen | Backflip |
| Leertaste | halten lädt, loslassen springt | |
| Y, X, C (oder J, K, L) | | Nose, Tail, Indy Grab |

P Pause, R Neustart, M Ton, N Musik.

Im Tunnel links oder rechts gedrückt halten. Mit genug Tempo fährt man über die Decke, die Anzeige oben zeigt das nötige Tempo.

## Punkte

- Mehrere Tricks im selben Sprung geben einen Kombi-Bonus, saubere Landungen 20 % extra.
- Jeder gelandete Trick erhöht die Serie bis Faktor 3, ein Sturz setzt sie zurück.
- Kristalle, knappes Vorbeifahren und Schneemänner geben Zusatzpunkte.

## Anpassen

Der Code liegt in `Quellcode/`. Länge, Gefälle, Hindernisdichte und Reihenfolge der Abschnitte pro Level stehen oben in `strecke.js`, die Medaillengrenzen oben in `spiel.js`. Danach `Quellcode/bauen.sh` ausführen, das erzeugt die Spieldatei neu. `simulation.js` fährt alle Level automatisch durch und zeigt Zeit, Punkte und Stürze.
