# LG Soundbar Volume OSD

On a **rooted LG webOS TV**, show the real volume of an HDMI-ARC soundbar (number and bar) instead of the bare "+"/"–" arrows LG displays for external speakers.

**Works only up to webOS 10.x** (check `VERSION` in `/etc/os-release`). **webOS 11 is not supported:** LG rewrote the system UI in Flutter there, so the volume OSD is compiled code and can't be patched this way (see [#1](https://github.com/trk501/lg-soundbar-volume-osd/issues/1)).

## How it works

With a soundbar on HDMI-ARC/eARC, LG hides the volume number. Internally the TV only counts key presses, and that counter rarely matches the soundbar. The soundbar does report its actual volume back over HDMI-CEC ("Report Audio Status", opcode `0x7A`), but the TV ignores it.

The fix has two parts:

| File | Purpose |
|---|---|
| `cec-sync.py` | Receives volume reports directly from the HDMI-CEC bus (`/dev/cec0`). If the device is unavailable, it reads `/var/log/cecmessages` and periodically retries the device. It uses `luna-send … setVolume` to update the TV's ARC volume counter and handles quick volume taps (see [Tapping](#tapping)). |
| `60-volume-osd` | A webOS Homebrew `init.d` script that starts `cec-sync.py` and bind-mounts patched copies of the compositor's volume QML files. |

- The OSD shows the soundbar's reported volume as a number and bar. The up and down arrows animate as soon as the TV registers a volume press, while the number waits for the soundbar's report.
- When the TV wakes from standby, the OSD suppresses the brief pop-up from the automatic switch to the internal speakers while HDMI-ARC reconnects.
- Volume updates are skipped while the TV or soundbar is muted. The sync only updates an active ARC output that webOS does not already synchronize.
- **No system files are modified permanently.** The QML files are overlaid from `/tmp` with `mount --bind`. Without the init script, a reboot restores the originals.
- Safety nets:
  - If the expected code in the QML files has changed (e.g. after a firmware update), nothing is applied and a line is written to the log.
  - If the UI (`surface-manager`) fails to come back after patching, the originals are restored and the fix disables itself.
- The helper process (a `luna-send` subscription) dies together with `cec-sync.py`, so no stray processes pile up.

### Tapping

When you tap the volume key quickly, the TV often sends a new "key pressed" without a "key released" in between. Many soundbars treat that as a held key and jump several steps (e.g. 10 taps up, 12 steps down again).

`cec-sync.py` therefore watches the remote (`/dev/input`, read-only, keys still reach the TV) and the CEC bus (`/dev/cec0` in monitor mode, so the TV's CEC service still gets every message). If the TV sends "key pressed" and the volume key is already released, it sends "key released" (`05 45`) itself so the soundbar can treat taps as separate presses. While you hold the key, it does nothing and the soundbar repeats on its own as before.

If `/dev/cec0` is unavailable, tap handling pauses and periodically retries. Volume sync falls back to the CEC log. Tap handling needs a readable remote. To disable tap handling on a running TV, create this file.

```sh
ssh root@<TV-IP> 'touch /home/root/volume-osd/no-tap'
```

## Tested with

**Works:**

- LG OLED65B29LA (B2), webOS TV 10.3.2 according to `/etc/os-release`, rooted with the webOS Homebrew Channel, Polk Command Bar on HDMI-ARC, Python 3.10 on the TV

Reported by users:

- LG C3, webOS 10.3.1, Denon AVR-S930H (the AVR reports 2 too high, use an [offset](#volume-offset) of -2)
- LG C2, webOS 10.3.1, Argon Audio SA2 stereo amplifier
- Sonos Arc (TV model not reported)
- webOS 9.2.2 (TV model and soundbar not reported): works, but the OSD stops at 60 while the soundbar goes up to 100. Cause still under investigation

**Does not work:**

- LG C4, webOS TV 11.2.0: the UI is Flutter-based and has no QML files to patch ([#1](https://github.com/trk501/lg-soundbar-volume-osd/issues/1))

Other TVs and soundbars on webOS 10.x or older may work if the soundbar sends "Report Audio Status" over CEC and the TV's volume QML files have the same structure. Reports of other working or non-working setups are welcome as issues.

## Requirements

- A rooted LG TV with the [webOS Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel) and root SSH access
- webOS up to 10.x (check `VERSION` in `/etc/os-release`; webOS 11 is not supported, see above)
- `python3` on the TV (check with `python3 --version`)
- Soundbar connected via HDMI-ARC/eARC, with SIMPLINK (HDMI-CEC) enabled on the TV

## Check compatibility first

Before installing, check that your soundbar reports its volume. Run this on the TV and press volume up/down on the remote:

```sh
tail -f /var/log/cecmessages | grep 507A
```

A line containing `RX507A` followed by two hex digits confirms the soundbar reported its volume (for example, `RX507A1E` means volume 30). An empty log is inconclusive because the direct CEC monitor can receive reports independently of the TV log.

## Installation

From your computer (replace `<TV-IP>` with your TV's IP address):

```sh
ssh root@<TV-IP> 'mkdir -p /home/root/volume-osd'
scp cec-sync.py root@<TV-IP>:/home/root/volume-osd/
scp 60-volume-osd root@<TV-IP>:/var/lib/webosbrew/init.d/
ssh root@<TV-IP> 'chmod +x /home/root/volume-osd/cec-sync.py /var/lib/webosbrew/init.d/60-volume-osd'
```

Then reboot the TV, or run the script once by hand:

```sh
ssh root@<TV-IP> '/var/lib/webosbrew/init.d/60-volume-osd'
```

On the first run the UI reloads once, so the screen goes black for a moment.

If you are updating an existing installation, copy both files over the old versions and reboot the TV to load them.

The log is at `/home/root/volume-osd/log.txt`. A line ending in `aktiv` means everything was applied. A line saying `Original hat sich geändert – nichts eingesetzt` means your firmware's QML files differ and nothing was patched. `QML-Dateien nicht gefunden` means the files don't exist at all on your firmware (e.g. webOS 11), so it is not supported yet. (Log messages and code comments are in German.)

> **Note:** If you download the files on Windows, make sure they keep Unix line endings (LF). Otherwise the scripts will not run on the TV.

## Volume offset

Some devices report a volume over CEC that is off from what they show themselves (e.g. a Denon AVR-S930H reports 2 too high). To correct the displayed value, put an offset into a file on the TV:

```sh
ssh root@<TV-IP> 'echo -2 > /home/root/volume-osd/offset'
```

The change takes effect with the next volume key press, no restart needed. Only the displayed value is shifted (and kept between 0 and 100), the real volume of your soundbar or AVR is not changed. To remove the offset, delete the file.

## Disable / uninstall

Disable temporarily (takes effect on the next reboot):

```sh
ssh root@<TV-IP> 'touch /home/root/volume-osd/disable'
```

Remove completely:

```sh
ssh root@<TV-IP> 'rm /var/lib/webosbrew/init.d/60-volume-osd; rm -r /home/root/volume-osd; reboot'
```

## Known limitations

- The OSD cannot be faster than the soundbar. CEC is slow: a key press takes about 0.1 s on the bus, and the Polk Command Bar answers about 0.1 s later.
- During rapid presses, several reports can arrive together. The OSD may skip intermediate numbers as it catches up to the latest report. In log fallback mode, the TV may delay writing reports, so the display can take longer to catch up.
- The TV sends at most about 4 volume presses per second. If you tap faster, it drops some, and the soundbar goes fewer steps than you pressed.
- Soundbars only accept "one step up/down" over CEC. Setting an absolute volume needs CEC 2.0 ("Set Audio Volume Level"), which the Polk Command Bar (CEC 1.4) rejects.
- The QML patch works by text replacement, so it may switch itself off after a firmware update. That is intentional: no number is better than a broken UI.

## Disclaimer

Use at your own risk. This project is not affiliated with LG Electronics or Polk Audio. Rooting and modifying your TV may void your warranty.

## License

MIT, see [LICENSE](LICENSE).
