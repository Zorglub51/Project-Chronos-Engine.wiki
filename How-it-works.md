# How it works

The PC Engine Mini runs a stock OS where the game-selection UI is a single binary at `/usr/game/m2engage` plus a tree of data (`/usr/game/system/`, `/usr/game/040/`). The mod intercepts the engine's view of `/usr/game/` so that when a USB stick is plugged in, the engine sees the contents of the stick's `/game/` directory instead — without touching the NAND.

## The bind-mount trick

```
Normal boot (no USB):
    /usr/game/  →  /dev/by-name/app (ext4, stock NAND)
    engine reads stock files
                                            
With USB plugged in:
    /usr/game/  ←─ bind ──  /mnt/usb/game/
    engine reads USB files (the stock NAND files are still there, just shadowed)
```

It's a single `mount --bind /mnt/usb/game /usr/game` call. The engine doesn't know the difference. When the bind drops (unplug), `/usr/game/` reverts to NAND content immediately.

## When does the bind happen?

Three triggers:

1. **Boot** — `/bin/mount-usb-drives` runs from `inittab` (`::sysinit:`) before `rcS`. Polls for `/dev/sd*[1-9]` for up to 10 seconds with a splash image displayed, mounts FAT32 sync if found, applies the bind. If no USB after 10s → stock boot.

2. **Hot-plug** — `udev` rule `99-pce-usb.rules` fires `/usr/bin/pce-usb-attach` when a USB partition appears. Same bind, then kills the running engine + relaunches it.

3. **Hot-unplug** — same udev rule fires `/usr/bin/pce-usb-detach` when the partition vanishes. Drops the bind, remounts ext4 on `/usr/game/` (mount-a skipped it at boot since the bind was already there), restarts the engine on stock.

## The hook

When USB is bound, `/usr/game/lib/` contains `m2hook_print.so` (the cross-compiled C hook). The replacement `/etc/init.d/gameapp` checks for that file and conditionally sets `LD_PRELOAD` before exec'ing `./m2engage`. So:

- **Stock mode** (no bind): `/usr/game/lib/` is empty, no preload, engine runs vanilla.
- **USB mode** (bind active): hook loaded.

The hook lets us add features that aren't in stock m2engage — Squirrel-level hooks for custom lineup navigation, per-pack SRAM splicing, and the lineup-toggle UX.

## Save data persistence

`data_008_0000.bin` (BACKUP_FLAGS + SRAM) is on the bound USB tree, so saves and settings persist per-library on the stick across plug/unplug cycles. On the very first plug, `pce-usb-attach` seeds the file from NAND so the engine has a valid baseline state.

## What's NOT modified on the console

The mod adds:
- `/bin/mount-usb-drives` (boot-time USB poll + bind)
- `/usr/bin/pce-usb-{lib.sh, attach, detach}` (hot-plug helpers)
- `/etc/udev/rules.d/99-pce-usb.rules` (hot-plug trigger)
- One line in `/etc/inittab`
- `/etc/init.d/gameapp` (replacement; the stock version is preserved as `gameapp.orig` by the installer)

The mod does NOT modify:
- `/usr/game/*` (stays pristine NAND)
- Any kernel files, drivers, or services
- Any user data (the console doesn't have any pre-install)

Pulling the USB stick returns the console to behaving identically to factory. Removing the 5 listed items above (and the inittab line) returns it to factory at the file-system level as well.
