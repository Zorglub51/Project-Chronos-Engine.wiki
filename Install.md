# Install

> **Status**: the automated installer tool is not yet built. Manual install steps below.

## Prerequisites

- A PC Engine Mini console with SSH access (root, no password). If your console doesn't have SSH yet, that's a separate one-time step (typically via the existing community "hakchi" mod path).
- A FAT32-formatted USB stick (at least 1 GB).
- The console's IP address (typically `169.254.13.37` via USB-ethernet dongle, or your local LAN address).

## Manual install procedure

1. **Backup the console's stock NAND** to the USB stick. Insert the stick into your computer, then SSH into the console and:
   ```sh
   mkdir -p /mnt/usb/BACKUP/game
   # (Note: the script that does this automatically lives at /bin/mount-usb-drives AFTER install. Pre-install, mount manually:)
   mount -t vfat /dev/sda1 /mnt/usb
   cp -a /usr/game/* /mnt/usb/BACKUP/game/
   cp /etc/init.d/gameapp /mnt/usb/BACKUP/gameapp.orig
   umount /mnt/usb
   ```

2. **Copy the `console-mod/` files** from this repo onto the console:
   ```sh
   # On your computer:
   scp console-mod/mount-usb-drives    root@CONSOLE:/bin/
   scp console-mod/gameapp              root@CONSOLE:/etc/init.d/
   scp console-mod/pce-usb-lib.sh       root@CONSOLE:/usr/bin/
   scp console-mod/pce-usb-attach       root@CONSOLE:/usr/bin/
   scp console-mod/pce-usb-detach       root@CONSOLE:/usr/bin/
   scp console-mod/99-pce-usb.rules     root@CONSOLE:/etc/udev/rules.d/
   ```

3. **Set executable bits + reload udev:**
   ```sh
   ssh root@CONSOLE
   chmod 0755 /bin/mount-usb-drives /etc/init.d/gameapp \
              /usr/bin/pce-usb-{lib.sh,attach,detach}
   udevadm control --reload-rules
   ```

4. **Edit `/etc/inittab`** to add the sysinit line (if not already present from a previous mod). The line should be:
   ```
   ::sysinit:/bin/mount-usb-drives
   ```
   Placed before the `::sysinit:/etc/init.d/rcS` line.

5. **Reboot.** First boot without a stick will behave exactly like stock. Insert a stick with a published library and reboot again to see your custom lineup.

## Uninstall

1. Restore the stock `gameapp`:
   ```sh
   ssh root@CONSOLE
   mount -t vfat /dev/sda1 /mnt/usb  # if your BACKUP is on a stick
   cp /mnt/usb/BACKUP/gameapp.orig /etc/init.d/gameapp
   chmod 0755 /etc/init.d/gameapp
   ```

2. Remove our additions:
   ```sh
   rm /bin/mount-usb-drives
   rm /usr/bin/pce-usb-{lib.sh,attach,detach}
   rm /etc/udev/rules.d/99-pce-usb.rules
   ```

3. Remove the `::sysinit:/bin/mount-usb-drives` line from `/etc/inittab`.

4. Reboot. Console is back to factory at the file-system level.

## What you cannot uninstall

The mod doesn't touch `/usr/game/` so the NAND stays in stock factory condition the entire time. Removing the items above brings everything else back to factory too — no traces left.
