# Shutdown

The console's front power switch is a **two-position toggle** (not a momentary push-button). Each ON↔OFF transition generates a single `KEY_POWER` input event on `/dev/input/event3` (gpio-keys).

## What the engine does with the event

`m2engage` opens `/dev/input/event3` at startup (use `ls -la /proc/$(pidof m2engage)/fd/` to confirm). When the user flips the switch, the engine receives the `KEY_POWER` event and exits cleanly (rc=0 in stock mode).

## What `gameapp` does after the engine exits

The replaced `/etc/init.d/gameapp` wrapper:

1. Captures the engine's exit code + runtime.
2. Decides whether the exit was intentional (USB hot-plug) or user-initiated (power switch):
   - If `/tmp/.game.exit` is present → intentional kill, skip the shutdown chain.
   - If the engine was running in USB mode AND `/mnt/usb` is now gone → user yanked the stick, skip the shutdown chain.
   - Otherwise → user flipped the switch.
3. For a user-initiated shutdown: invokes `/usr/bin/shutdown-detection $rc`.

## What `shutdown-detection` does

(Reverse-engineered from the stock binary's disassembly.)

```
shutdown-detection(rc):
  SDL_Init                              # fail? log + return -1
  if state[SCANCODE_POWER] == 0:
      goto wait_loop                    # CLEAN path — no error overlay
  else:
      # rc dispatch — sets up an error overlay
      access /tmp/.usb_over_current → "007 PLEASE SHUTDOWN"
      access /tmp/.game_hangup     → "003 PLEASE SHUTDOWN"
      rc == 139 (SIGSEGV)          → "001 PLEASE SHUTDOWN"
      rc == 136 (SIGFPE)           → "002 PLEASE SHUTDOWN"
      rc == 99                     → "005 PLEASE SHUTDOWN"
      rc == 98                     → "006 PLEASE SHUTDOWN"
      else                         → "004 PLEASE SHUTDOWN"
      render <message overlay>
  wait_loop:
      while (no SDL event || state[POWER] != 0):
          SDL_WaitEventTimeout(100ms)
  load shutdown.png
  render image + "SHUTTING DOWN"
  SDL_Delay 100ms
  execl("/sbin/poweroff", ...)
```

## Two outcomes the user sees

- **Clean shutdown** (engine exited rc=0 from a KEY_POWER event): the sleeping PC Engine image (`/usr/game/shutdown.png`) appears for a moment, then the console powers off completely.
- **Error shutdown** (engine crashed or got watchdog-killed): a "00X - PLEASE SHUTDOWN" overlay appears and STAYS until you manually flip the switch one more time, which signals shutdown-detection to proceed with the actual poweroff.

## Why our gameapp also calls `/sbin/poweroff` itself

In testing, the `shutdown-detection`'s `execl("/sbin/poweroff")` empirically returns rc=0 instead of replacing its process (cause unclear — `/sbin/poweroff` is a valid busybox symlink). Our wrapper logs this and explicitly calls `/sbin/poweroff` as a fallback after `shutdown-detection` returns. With it, the console reliably powers off; without it, the chain stalls.

The fallback is harmless when `shutdown-detection`'s execl succeeds — our wrapper would already be replaced and never reach the fallback.
