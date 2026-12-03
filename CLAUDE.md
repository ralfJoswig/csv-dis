# CLAUDE.md — csv-dis

> Projektspezifische Regeln, abgeleitet aus `AGENTS.md`. Gemeinsame Regeln (Umgebung, Struktur, Qualität,
> Sicherheit, Git, Sitzungsprotokoll, Entscheidungen) stehen in `PySpace/CLAUDE.md` und werden automatisch
> mitgeladen. Bei Widersprüchen gilt diese Datei.

## Gegenstand

`csv-dis` ist ein lokales Windows-Programm, das **eine** CSV-Datei als Tabelle anzeigt. Es kann Zeilen filtern und
sortieren, Spalten ausblenden und spaltenübergreifend suchen. Die Datei wird nie verändert. Geöffnet wird per Dialog
oder Drag & Drop, nur lokale Dateien, eine Datei pro Fenster.

- Nicht-Ziele: Bearbeiten, Export, Server/Datenbank, mehrere Dateien gleichzeitig, Gruppieren/Rechnen/Diagramme.
- Stack: Python ≥ 3.12 (lokal 3.13), PyQt6, Polars 2.x, Tests mit pytest. Eigenständiger Code; nichts aus `md-dis`
  übernehmen.
- Der Loader liest alle Spalten als String (`infer_schema_length=0`), damit der Originaltext erhalten bleibt.
  Spaltentypen dienen nur Sortierung und Filter, nicht der Anzeige.
- Auslieferung als gepackte Anwendung `dist\csv-dis\csv-dis.exe` (PyInstaller, `tools/build_exe.py`); nur so zeigt
  die Windows-Taskleiste das eigene Icon. Lizenz: GPLv3, Texte in `LICENSE` und `THIRD-PARTY-NOTICES.md`.

## Referenzen

- Paket: `csv_dis` (unter `src/`), Aufruf `.venv\Scripts\python -m csv_dis`, Einstiegspunkt `csv_dis.app:main`
- Remote: https://github.com/ralfJoswig/csv-dis (Branch `main`, Git-Repo seit 2026-11-05)
- Zielbild und Abnahme: `docs/v2-spec.md` (aktueller, abgenommener Increment); v1-Grundlage: `docs/v1-spec.md`.
- Begriffe: `CONTEXT.md`. Datenmodell: `docs/adr/0001-polars-datenmodell.md`; Suchsemantik:
  `docs/adr/0002-suche-markiert-statt-zu-filtern.md`.
- Stand und Backlog: `STATUS.md`, `CHANGELOG.md`, `TODO.md`; ausführliche Übergabe: `HANDOFF.md`.

## Befehle

Alle Befehle aus dem Projektverzeichnis mit der lokalen `.venv`:

- Abhängigkeiten: `.venv\Scripts\python -m pip install -e ".[dev]"`
- Start: `.venv\Scripts\python -m csv_dis`, mit Datei: `.venv\Scripts\python -m csv_dis "C:\pfad\datei.csv"`
- Alle Tests: `.venv\Scripts\python -m pytest`
- Ein Test: `.venv\Scripts\python -m pytest tests\test_csv_loader.py::test_load_bom_semicolon`
- Große Testdatei: `.venv\Scripts\python tools\make_large_csv.py`
- Paket bauen: `.venv\Scripts\python tools\build_exe.py` → `dist\csv-dis\csv-dis.exe`
- Icon neu erzeugen: `.venv\Scripts\python tools\make_icon.py`

GUI-Tests laufen ohne Fenster über `QT_QPA_PLATFORM=offscreen` (gesetzt in `tests/conftest.py`).

## Verifikation

- Vor dem Abschluss `.venv\Scripts\python -m ruff check .`, `.venv\Scripts\python -m ruff format --check .` und
  `.venv\Scripts\python -m pytest` ausführen.
- Ein Increment gilt erst als fertig, wenn der in `docs/v2-spec.md` beschriebene Abnahmetest tatsächlich gelaufen ist.
- Bei Änderungen an Icon, Startablauf oder Abhängigkeiten zusätzlich `tools\build_exe.py` laufen lassen und die
  `.exe` starten; `pytest` baut nicht selbst.
- Beim Laden immer beide echten Beispieldateien prüfen (Pfade in `docs/v1-spec.md`); sie decken BOM, Semikolon,
  Komma und Anführungszeichen ab.

## Sitzungsprotokoll

Ergänzend zu `PySpace/CLAUDE.md`:

- `HANDOFF.md` ist die ausführliche Übergabe an die nächste Sitzung und wird bei jedem abgeschlossenen Increment
  mitgezogen.
- Nur verifizierte Aussagen eintragen. Nichts als funktionierend beschreiben, was nicht gestartet oder getestet wurde.
- `STATUS.md`, `CHANGELOG.md`, `TODO.md` und `HANDOFF.md` müssen zueinander, zur Spezifikation und zum Code passen.
  Widersprüche sind ein Fehler.
- Nach einem abgeschlossenen Increment den Status auf den nächsten Schritt umstellen, nicht mehrere Stände sammeln.

## Abweichungen von den gemeinsamen Konventionen

- Remote auf GitHub statt GitLab.
- Entscheidungen liegen als ADRs in `docs/adr/NNNN-<slug>.md`, nicht in `docs/decisions/D-nnnn_<slug>.md`.
- Dokumente in `docs/` sind nach Version benannt (`v1-spec.md`, `v2-spec.md`), nicht nach Thema präfixiert.
- Zusätzliche Root-Dateien: `AGENTS.md`, `CONTEXT.md`, `HANDOFF.md`, `LICENSE`, `THIRD-PARTY-NOTICES.md`, `tools/`.
