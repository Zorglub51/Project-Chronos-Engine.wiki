# Hot-plug

## Plugging the stick in while the console is running

1. Kernel detects the USB device.
2. `udev` fires the `add` event for `/dev/sda1`.
3. Rule `99-pce-usb.rules` matches → executes `/usr/bin/pce-usb-attach sda1`.
4. The script:
   - Mounts `/dev/sda1` at `/mnt/usb` (FAT32, `rw,sync` to survive mid-write unplug without FS corruption).
   - Bind-mounts `/mnt/usb/game/` over `/usr/game/`.
   - Seeds `save/data_008_0000.bin` + `meta_008_0000.bin` from NAND if zero-stubbed (first-plug-per-library only).
   - Sets `/tmp/.game.exit` so the wrapper recognises the imminent kill as intentional (no "PLEASE SHUTDOWN" overlay).
   - SIGKILLs the running m2engage.
   - Schedules `gameapp start` via `setsid` (detached from udev's worker session so udev's `RUN+=` returns immediately).
5. New `gameapp start` launches `m2engage` with the bound `/usr/game/` (now USB) — the hook auto-loads because `/usr/game/lib/m2hook_print.so` exists in the bind.

Visible result: brief black flash, then your custom lineup appears.

## Pulling the stick out while the console is running

1. Kernel detects USB disconnect.
2. `udev` fires the `remove` event.
3. Rule fires `/usr/bin/pce-usb-detach`.
4. The script:
   - Sets `/tmp/.game.exit`, kills m2engage + any shutdown-detection process.
   - Pops the bind from `/usr/game/` and any sub-binds (hook-installed per-file binds).
   - Re-mounts `/dev/by-name/app` ext4 on `/usr/game/` (necessary because cold-boot-with-USB causes `mount -a` to skip /usr/game).
   - Unmounts `/mnt/usb`.
   - Schedules `gameapp start` via `setsid`.
5. New `m2engage` launches on stock NAND, hook NOT loaded (no `m2hook_print.so` in stock `/usr/game/lib/`).

Visible result: brief black flash, then stock JP lineup.

## Race: USB unplugged while engine is mid-I/O

If m2engage is in the middle of reading a file when you yank the stick, it may exit with `rc=1` (I/O error) BEFORE the udev handler can set `/tmp/.game.exit`. The wrapper script has a secondary check: if the engine was running in USB mode (LD_PRELOAD was set) AND `/mnt/usb` is no longer mounted, treat the exit as a USB unplug — skip `shutdown-detection`, restart on stock. This is what prevents the "004 PLEASE SHUTDOWN" overlay from appearing on hot-unplug.

## Watchdog interaction

The stock console has a daemon (`game_hangup_detect.sh`) that SIGKILLs m2engage if `/tmp/.heartbeat` isn't refreshed for 5 seconds — guards against frozen engine. Our setup leaves it intact. Hot-plug transitions might briefly skip a heartbeat tick, but the engine recovers within the watchdog's 5s window.

## What can't be hot-plugged

The console's USB-ethernet dongle (used for SSH access during development) shares the USB controller with the storage stick. Unplugging one might briefly disturb the other; this is hardware, not software.
