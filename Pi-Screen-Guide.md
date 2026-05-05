# Trusty 3.5" SPI LCD

Display: **Lcdwiki MHS-3.5inch RPi Display** (ILI9486 + XPT2046 touch).
Native panel: 320 × 480 portrait. SSH to the Pi as `trusty@trusty.local`.

---

## 1. Start the runner (the FastAPI orchestrator)

```bash
ssh trusty@trusty.local
tmux new -As trusty 'cd ~/trusty && bash scripts/run_trusty.sh'
# Detach and leave running:  Ctrl-b, then d
```

Listens on `:8090`. Serves `/eyes/`, `/admin/`, `/chat`. Re-attach later with `tmux a -t trusty`. Same pattern for the model server (`run_llama_server.sh`, session `llama`) and the voice loop (`run_voice.sh`, session `voice`) — open one tmux session each.

---

## 2. Make the browser visible on the LCD (the Eyes kiosk)

The kiosk is a systemd service. It launches chromium against `http://127.0.0.1:8090/eyes/` as a Wayland client of the existing labwc session, so the browser fills the LCD.

```bash
sudo systemctl start trusty-eyes      # show it now
sudo systemctl restart trusty-eyes    # reload after editing UI files
sudo systemctl stop  trusty-eyes      # free the LCD (e.g. to use the desktop)
sudo systemctl status trusty-eyes     # see if it's running
journalctl -u trusty-eyes -f          # tail logs while it runs
```

It auto-starts at boot. The launcher is at `/home/trusty/start_eyes_lcd.sh`.

---

## 3. Open the music app behind the Eyes

The `music` tool needs at least one Music Assistant browser tab acting as a player. Two ways:

### Easiest — open MA on your phone or Mac

```
http://trusty.local:8095
```

First time: *Settings → Players → Add player → Web player*. Then leave that tab open. The tab is the audio output. Works from any device on the LAN. Trusty's eyes keep showing on the LCD; music plays out of the device with the MA tab open.

### Pi-only — run a second chromium that holds the MA tab in the background

If you want everything on the Pi without involving another device, launch a second chromium against MA. Use a different `--user-data-dir` so it doesn't fight the kiosk for state:

```bash
mkdir -p /tmp/chromium-ma
DISPLAY=:0 WAYLAND_DISPLAY=wayland-0 XDG_RUNTIME_DIR=/run/user/1000 \
  /usr/bin/chromium \
    --ozone-platform=wayland \
    --user-data-dir=/tmp/chromium-ma \
    --no-first-run --noerrdialogs \
    --autoplay-policy=no-user-gesture-required \
    --app="http://trusty.local:8095" \
  >/tmp/chromium-ma.log 2>&1 &
```

Run that once after boot (tmux it if you want it to outlive the SSH session). The MA window will pop up over the Eyes; click somewhere on it once to register it as a player, then `sudo systemctl restart trusty-eyes` to bring the Eyes back on top. The MA chromium keeps running in the background and acts as the player.

To kill it later: `pkill -f /tmp/chromium-ma`.

---

## 4. Touch (calibration matrix)

Touch (XPT2046) is bound by the kernel and reaches libinput as `/dev/input/event5`. Orientation is corrected via `/etc/udev/rules.d/99-mhs35-touch.rules`. If taps land in the wrong place, edit that file and pick a different matrix:

| Rotation needed | Matrix value |
|---|---|
| identity (no rotation) | `1 0 0 0 1 0` |
| 90° clockwise | `0 -1 1 1 0 0` |
| 180° | `-1 0 1 0 -1 1` |
| 270° clockwise | `0 1 0 -1 0 1` |

Apply changes:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=input
sudo reboot                     # libinput re-reads only when labwc starts
```

---

## 5. Sanity checks

```bash
# Display + touch driver bound (after boot):
dmesg | grep -E 'ili9486|ads7846'

# What the compositor sees:
WAYLAND_DISPLAY=wayland-0 XDG_RUNTIME_DIR=/run/user/1000 wlr-randr

# Temp + fan (Pi 5 active cooler — JST header, NOT GPIO 18):
vcgencmd measure_temp
cat /sys/class/thermal/cooling_device0/cur_state    # 0 = off, 4 = max
echo 4 | sudo tee /sys/class/thermal/cooling_device0/cur_state   # force-spin to test
echo 0 | sudo tee /sys/class/thermal/cooling_device0/cur_state
```

---

## 6. Boot config for reference

`/boot/firmware/config.txt` ends with:

```
[all]
dtparam=spi=on
dtoverlay=mhs35
```

The custom overlay binary is `/boot/firmware/overlays/mhs35.dtbo`, sources kept at `~/mhs35.dts` on the Pi.

To remove the LCD entirely:
```bash
sudo sed -i '/^# --- 3.5" SPI LCD/,/^dtoverlay=mhs35$/d' /boot/firmware/config.txt
sudo reboot
```

Do **NOT** run the goodtft `LCD-show` script on Pi 5 / Trixie — it ships an overlay built for older kernels and writes legacy `hdmi_*` params that the Pi 5 KMS pipeline ignores.
