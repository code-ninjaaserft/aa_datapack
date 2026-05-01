# BastiRun - All Advancements Co-op (Datapack)

Minecraft Java Datapack fuer 1.26.x (generiert mit `26.1.2`), das:

- alle Ziele in fester Zufallsreihenfolge vorgibt
- immer genau ein aktives Ziel nutzt
- das aktive Ziel als Toast anzeigt
- nach Abschluss automatisch auf das naechste Ziel wechselt
- globale Synchronisierung inkl. Offline-Nachzug macht

## Struktur

- `data/bastirun/function/` - Kernlogik (`load`, `tick`, `join`, `next`, `sync`)
- `data/bastirun/function/generated/` - automatisch erzeugte Dispatcher/Init-Daten
- `data/bastirun/function/goals/` - pro Ziel (`check_*`, `start_*`, `grant_*`, `toast_player_*`)
- `data/bastirun/advancement/toast/` - pro Ziel ein Toast-Advancement
- `tools/generate_datapack.py` - Generator fuer Reihenfolge + Dateien

## Installation

1. Dieses Verzeichnis als Datapack in den World-`datapacks`-Ordner legen.
2. Im Spiel `/reload` ausfuehren.
3. Das Datapack initialisiert sich bei erstem Load selbst.

## Regenerieren (neue Zufallsreihenfolge)

Im Projektordner:

```powershell
python tools/generate_datapack.py --root .
```

Optional reproduzierbar:

```powershell
python tools/generate_datapack.py --root . --version 26.1.2 --seed 287404645
```

`generated_summary.json` enthaelt Version, Seed und Anzahl.

## Laufzeit-Logik (Kurz)

- `tick`:
  - Join-Detection via `minecraft.custom:minecraft.leave_game`
  - Offline-Nachzug via `brsync < #index`
  - Zielpruefung des aktuellen Index
  - HUD-Actionbar 1x pro Sekunde: `[erledigt / gesamt] Naechstes Ziel: <title>`
- Zielabschluss:
  - aktuelles Advancement global vergeben
  - `#index` erhoehen
  - naechstes Ziel + Toast setzen
- Join:
  - Spieler auf aktuellen globalen Fortschritt syncen
  - aktuellen Zieltoast fuer den Joiner erneut anzeigen

## Nuetzliche Admin-Befehle

- Fortschritt pruefen: `/data get storage bastirun:data`
- Alle online Spieler manuell nachziehen: `/function bastirun:sync_all`
- Naechstes Ziel erzwingen: `/function bastirun:next`
- HUD manuell anzeigen (nur fuer dich): `/function bastirun:show_hud_player`
