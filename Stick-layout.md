# Stick layout

What a fully-set-up USB stick looks like:

```
/Volumes/CHRONOS/                  ← FAT32 root
├── PCE Game Editor.app/           ← editor (Mac); .exe on Windows
├── BACKUP/                        ← installer-created stock NAND backup
│   ├── game/                      ← stock /usr/game/ contents
│   │   ├── m2engage  libopus.so.0
│   │   ├── shutdown.png  version
│   │   ├── system/
│   │   └── 040/
│   └── gameapp.orig               ← stock /etc/init.d/gameapp
├── library/                       ← editor-managed authoring tree
│   ├── jp/                        ← Japanese lineup (per-game source folders)
│   │   ├── GAME00/
│   │   │   ├── game.json
│   │   │   ├── cover.png
│   │   │   └── <rom>.pce / .pcd / .bin
│   │   ├── GAME01/  ...
│   │   └── gamelist.json          ← order + sort indices
│   ├── us/                        ← TG16 lineup (same structure)
│   ├── templates/                 ← read-only PSB templates
│   └── published/                 ← editor build output
│       ├── folders/{jp,us}/_root/
│       │   ├── title_mode_top.psb.m
│       │   ├── title_prof.psb.m
│       │   ├── title_jp_titleselect_jp.psb.m
│       │   └── saves/sram.bin
│       ├── roms/*.pce.m            ← MZS-compressed ROMs
│       └── save/
│           ├── data_008_0000.bin   ← BACKUP_FLAGS + SRAM
│           └── meta_008_0000.bin   ← integrity record
└── game/                          ← ←— what the console binds
    ├── m2engage  libopus.so.0     ← from BACKUP (stock binaries)
    ├── shutdown.png  version
    ├── system/                    ← stock + patched .nut.m scripts
    │   ├── script/
    │   │   ├── const.nut.m         (patched)
    │   │   ├── mode_demo.nut.m     (patched)
    │   │   ├── mode_title_select.nut.m  (patched)
    │   │   ├── utils.nut.m         (patched)
    │   │   └── *.nut.m             (rest stock)
    │   └── roms/*.pce.m            ← published custom ROMs
    ├── 040/
    │   ├── config/
    │   │   ├── title_mode_top.psb.m  ← published custom lineup
    │   │   ├── title_prof.psb.m
    │   │   └── *                    (rest stock)
    │   ├── motion/
    │   │   ├── title_jp_titleselect_jp.psb.m  ← published
    │   │   ├── title_jp_titleselect_us.psb.m
    │   │   └── *                    (rest stock)
    │   └── script/                  (stock)
    ├── lib/
    │   └── m2hook_print.so          ← engine hook (cross-compiled armhf)
    └── save/
        ├── data_008_0000.bin        ← published seed; seeded from NAND on first plug
        └── meta_008_0000.bin
```

## Who writes what

- **Installer (one time)**: `BACKUP/`, plus the layout of `game/` derived from `BACKUP/game/` + `mod-assets/` from this repo.
- **Editor (every publish)**: `library/published/*`. Then a sync step copies the published lineup PSBs + ROMs into `game/`.
- **Engine at runtime**: `game/save/data_008_0000.bin` + `meta_008_0000.bin` (user settings, SRAM).

## What the console binds

Only `/mnt/usb/game/` → `/usr/game/`. The other top-level directories on the stick (`BACKUP/`, `library/`, the editor `.app`) are invisible to the console — they live at the stick's root, the console only looks inside `game/`.

## Stick size

~120 MB for a full setup (m2engage ~4 MB, libopus ~250 KB, hook .so ~80 KB, stock 040/+system/ ~70 MB, custom ROMs ~50 MB depending on titles, library/ author tree adds another ~50 MB).
