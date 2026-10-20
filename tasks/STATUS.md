# Status rlt-simulation

Stand 13.09.2026, erhoben aus Code und `~/projekte/tasks/INVENTUR.md`.

## Aktueller Stand

Letzter Commit `5dd37d6`, 09.09.2026, Branch `main`, Arbeitsbaum sauber.
35.402 Zeilen Python in 177 Dateien, 77 Testdateien mit `conftest.py` — nach
`automation-lohmener-str39` die zweitgrösste Testsuite im Haus. Kein Linter.
Factory `create_app()` (`app.py:80`), sieben Blueprints, `core/config.py` und
`core/database.py` wie im Hausstandard, WAL und `foreign_keys=ON`,
`retry_on_lock` (`core/database.py:193`).
Läuft als `rlt-simulation.service` auf `127.0.0.1:20006`.

## Offene Punkte

1. Hartkodierter `SECRET_KEY`-Fallback in `core/config.py:21`, git-getrackt.
2. Logging ist eingerichtet (`app.py:30-37`, `RotatingFileHandler`), im
   Anwendungscode stehen aber 14 `print` gegen drei Logger-Aufrufe
   (`routes/wetter.py:66,169`, `core/database.py:315`).
3. Ausgeliefert wird über den Flask-Entwicklungsserver (`app.py:108`), nicht
   über `waitress`.
4. Keine Authentifizierung. Für ein reines Rechenwerkzeug im Tailnet vertretbar,
   sobald Ergebnisse gespeichert und geteilt werden aber zu prüfen.
5. Die Palette dieses Projekts (`static/css/grundlage.css`) ist eine von drei
   eigenständigen Kopien derselben Material-Farben. Sie ist zur Hausfarbe
   erhoben worden; eine gemeinsame Token-Datei entsteht in einer späteren Phase.

## Nächster Schritt

Punkt 1, ein Einzeiler ohne Abhängigkeiten. Danach Punkt 2, weil die
Logging-Infrastruktur bereits steht und nur benutzt werden muss.

## Nachtrag 2026-09-13: geänderte Betriebsregeln

Der Neustart produktiver Dienste und `git push` sind seit dem 2026-09-13 erlaubt.
Die Projektdatei `CLAUDE.md` nannte den Neustart zuvor als verboten; diese
Angabe ist entfernt. Inhaltlich am Projekt selbst wurde dabei nichts geändert.

## Nachtrag 2026-10-20: Umzug in Rubus (Teil B)

- `rubus.toml` angelegt: Dienst `rlt-simulation` (`app.py`, 127.0.0.1:20006,
  Health-Check auf `/`), `[daten] verzeichnisse = ["db", "logs"]`, Anzeige
  `dashboard` mit `durchreichen = true` und den vier Seiten der Navigation,
  nur `[umgebungen.prod]` auf `homeserver`. Python 3.12 wie die alte venv.
- `core/config.py`: mit `RUBUS_DATEN` liegen Datenbank und Protokoll unter
  `$RUBUS_DATEN/db/rlt.db` und `$RUBUS_DATEN/logs/rlt.log`, sonst wie bisher
  neben dem Code. Port-Vorgabe 20006 statt 5055, `RLT_*` bleiben vorrangig.
- `requirements.txt` exakt gepinnt (Laufzeit), pytest samt Abhängigkeiten in
  `requirements-dev.txt`.
- Schnelle Tests: 1046 bestanden, 17 übersprungen, 12 (slow) abgewählt.
- Offen: Teil A (Daten kopieren, einrichten, umschalten) beim Betreiber; kein
  `/health`-Endpunkt (Health-Check prüft `/`); kein Standard-Backup
  (`backup.py`) und kein Zeitplan dafür; `tasks/offene_punkte.md` fehlt.
