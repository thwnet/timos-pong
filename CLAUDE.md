# CLAUDE.md – Timos Pong

**Jede Sitzung (lokal auf dem Mac oder in der Cloud) trägt neues, dauerhaftes Wissen hier in CLAUDE.md nach**, im selben Commit oder PR wie die Arbeit. Lokale Claude-Code-Sitzungen sehen kein Projektgedächtnis, nur diese Datei.

Antworten auf Deutsch, Schweizer Schreibung (ss statt ß). Gearbeitet wird gegen `main`, Änderungen über einen PR gegen `main`. Bei einer PR-Nummer immer den Branch dazuschreiben. Alle eigenen Repos stehen auf dem Mac in `~/dev/REPOS.md`.

## Zweck

Kleines Pong-Spiel im Browser mit Levels und Meme-Einblendungen (Nov. 2025, für Timo). Auf dem Mac nicht geklont.

## Aufbau

- `index.html`: Seite, Canvas `#game`, Overlays für Erfolg und Misserfolg.
- `game.js`: das ganze Spiel, Einstellungen oben als Konstanten (Schläger, Ball, Farben, Tempo). Kommentare auf Deutsch.
- `style.css`: Aussehen.

## Starten

Kein Build. `index.html` im Browser öffnen oder `python3 -m http.server`.
