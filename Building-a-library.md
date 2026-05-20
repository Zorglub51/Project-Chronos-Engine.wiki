# Building a library

The editor app is where you assemble your custom game lineup.

## Open / initialise the library

When you launch the editor, it self-locates relative to the running `.app` (or `.exe`). If the parent folder of the editor contains a `library/` directory, the editor opens it. If not, it prompts you to initialise an empty library from the `BACKUP/` directory created by the installer.

Typical layout on your USB stick:
```
PCE_USB/
├── PCE Game Editor.app           ← (the .app, or .exe on Windows)
├── BACKUP/                       ← stock NAND backup (installer-created)
│   └── game/
└── library/                       ← editor-managed
    ├── jp/                       ← Japanese lineup
    ├── us/                       ← US/EU lineup
    ├── templates/                ← PSB templates (read-only)
    └── published/                ← build output (the editor writes here)
```

## Add a game

1. Pick a lineup (JP or US tab).
2. Click the **+** button to add a slot. A `GAMExx/` directory is created under `library/<lineup>/`.
3. Fill in display name, English name, ROM file (browse to a `.pce` / `.PCE` / `.pcd` / `.bin`), cover image, etc.
4. The editor copies the ROM into the game's folder and records the filename in `game.json`.

## Reorder

Each game has five sort fields (default order, alphabetical, release date, genre, player count). Drag-and-drop in the list reorders the default ordering; other sorts are auto-derived from the game's metadata.

## Publish

When you click **Publish** the editor:
1. Generates `library/published/folders/<lineup>/_root/title_prof.psb.m`, `title_mode_top.psb.m`, and lineup motion sheets.
2. Copies (and MZS-compresses) each ROM into `library/published/roms/`.
3. Synthesises a fresh `library/published/save/data_008_0000.bin` + `meta_008_0000.bin` if no user state exists yet (existing non-zero files are preserved across republishes so settings don't get wiped).

The console-side install step assembles a final `/game/` overlay tree on the USB stick from `BACKUP/game/` + `mod-assets/` + `library/published/` — that's what the console bind-mounts.

## Folder grouping

You can group games into folders. Inside a lineup, click **New Folder** → name it → drag games into it. The console renders these as on-disc collections (e.g. a SuperGrafx folder, or a homebrew folder), with their own cover and a back-card to leave.
