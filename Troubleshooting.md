# Troubleshooting

## Console powers off mid-boot

Symptom: turn the console on with a stick plugged in, splash appears briefly, then console powers off completely.

Likely cause: m2engage crashed during init (broken USB content, missing file, bad PSB). The stock `gameapp` chain then calls `shutdown-detection` which `execl`s `/sbin/poweroff`.

**Recovery**: pull the USB stick out, power back on. The console boots into stock JP without the bind. Then plug into your computer, fix the library issue (likely: republish, or check `published/folders/jp/_root/title_prof.psb.m` is non-empty), eject, plug back in.

## "004 - PLEASE SHUTDOWN" stays on screen

Symptom: engine exited unexpectedly (crash, watchdog kill, etc.), error overlay appears, console doesn't auto-power-off.

This is **intended behaviour** in stock console design for error conditions: the user must manually flip the power switch to confirm the shutdown. Flip the switch and the console will power off.

If you see this overlay on routine unplug, that means our USB-gone heuristic didn't catch the race. File an issue with the persistent log content (`/rootfs_data/gameapp_session.log` on the console).

## Console doesn't power off when I flip the switch

Symptom: switch flipped to OFF, game frame freezes, but no shutdown image, no power-off.

Diagnosis steps:
1. SSH into the console while the freeze is happening (it may not be fully off — kernel might still be alive).
2. Check `/rootfs_data/gameapp_session.log` for what happened:
   - "m2engage exited rc=X" — what was the rc?
   - "skip shutdown-detection (...)" — what was the reason?
3. If shutdown-detection was called but didn't power off, the fallback `/sbin/poweroff` should have run. If it didn't, check the wrapper logic.

## USB stick goes read-only on the console

Symptom: dmesg shows `FAT-fs (sda1): Filesystem has been set read-only`.

Cause: corruption in the FAT32 cluster chains. macOS's FAT32 driver is notorious for this on files >1 MB.

**Recovery**: on your Mac, eject the stick, then:
```sh
diskutil unmount /Volumes/<NAME>
sudo fsck_msdos -y /dev/diskNs1
```
Or reformat the stick (`diskutil eraseDisk MS-DOS NAME MBRFormat /dev/diskN`) and re-copy the library. Mount with `-o sync` (which our scripts do) prevents this in most cases.

## Engine takes forever to start on hot-plug

Cause: USB sync mount + large file reads on slow stick. Typical first plug takes 5-15 seconds before the menu appears. Subsequent plugs are faster as the kernel page cache warms.

If startup exceeds 30 seconds, check if the watchdog is killing the engine: `dmesg | grep -i hangup` and `cat /tmp/.game.log | grep Killed`.

## Custom ROMs not loading

Symptom: black screen when launching a custom game from the menu.

1. Confirm the ROM filename in `library/<lineup>/GAMExx/game.json`'s `rom.rom` field matches an actual file in that game folder.
2. Confirm the ROM's architecture (`tg16` / `tg16cd` / `sgx`) matches what the file actually is. The publisher infers from filename heuristics + the editor's UI; mismatched archs cause black screen.
3. After editing in the editor, click Publish so `library/published/folders/<lineup>/_root/title_prof.psb.m` is regenerated with your changes.

## Engine boots but lineup looks stock (not custom)

Cause: the stick's `game/` overlay is stale. The installer-created `game/` reflects the state at install time; after publishing in the editor, you need to sync `library/published/` into `game/` (this sync step is part of the installer/build flow — not yet automated in the editor).

## SSH access lost

The mod doesn't touch SSH config. If SSH stops working, look at:
- USB-ethernet dongle disconnected/re-enumerated?
- Console actually powered off (vs frozen)?
- IP address changed (link-local 169.254.x.x range can drift)?

Try `arp -a | grep <last-known-mac-prefix>` on your computer to rediscover.
