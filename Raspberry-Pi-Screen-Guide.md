# Trusty 3.5 SPI LCD

Display: **Lcdwiki MHS-3.5inch RPi Display** (ILI9486 + XPT2046 touch).

Native panel: 320 × 480 portrait. SSH to the Pi as `trusty@trusty.local`.

## Two Eyes UIs

| URL | Layout | When |
|---|---|---|
| `/eyes/` | Eyes side-by-side, caption underneath ( `._.` ) | Mac browser, external HDMI / TV, anything ≥ landscape |
| `/eyes_pi/` | Eyes stacked top + bottom on the left, vertical caption rail on the right (landscape face rotated 90° left) | The Pi's 3.5" portrait LCD |

The Pi kiosk loads `/eyes_pi/`. Open `http://trusty.local:8090/eyes_pi/` from any browser to preview the LCD layout, or `http://trusty.local:8090/eyes/` for the default landscape look. Both connect to the same WebSocket, react to the same state.

---

## 1. Start everything from a cold boot

Three tmux sessions, one per process. The Eyes kiosk on the LCD auto-starts via systemd, so you don't launch chromium yourself.

```bash
ssh trusty@trusty.local

# (1) Model server — llama.cpp
tmux new -dAs llama  'cd ~/trusty && bash scripts/run_llama_server.sh'

# (2) Trusty FastAPI orchestrator (the runner) — serves /eyes/, /eyes_pi/, /admin/, /chat
tmux new -dAs trusty 'cd ~/trusty && bash scripts/run_trusty.sh'

# (3) Voice loop — wake word + STT + TTS
tmux new -dAs voice  'cd ~/trusty && bash scripts/run_voice.sh'
```

Re-attach to any session later with `tmux a -t <name>`. Detach without killing: `Ctrl-b`, then `d`. To check what's already running: `tmux ls`.

The Eyes kiosk on the LCD comes up automatically after the FastAPI server is reachable on `:8090`. If it doesn't, see step 2.

---

## 2. Make the browser visible on the LCD (the Eyes kiosk)

The kiosk is a systemd service. It launches chromium against `http://127.0.0.1:8090/eyes_pi/` (the portrait variant) as a Wayland client of the existing labwc session, so the browser fills the LCD.

```bash
sudo systemctl start trusty-eyes      # show it now
sudo systemctl restart trusty-eyes    # reload after editing UI files
sudo systemctl stop  trusty-eyes      # free the LCD (e.g. to use the desktop)
sudo systemctl status trusty-eyes     # see if it's running
journalctl -u trusty-eyes -f          # tail logs while it runs
```

It auto-starts at boot. The launcher is at `/home/trusty/start_eyes_lcd.sh`.

### Deploy UI changes from Mac and hard-refresh the kiosk

Use this any time you edit `ui/eyes_pi/` (or `ui/eyes/`) on Mac and want it on the LCD instantly:

```bash
# 1. rsync the folder up
sshpass -p 'ahmad@1010' rsync -av \
  /Users/ahmad/Work/Projects/Trusty/ui/eyes_pi/ \
  trusty@trusty.local:/home/trusty/trusty/ui/eyes_pi/

# 2. kill chromium, wipe its cache, restart the kiosk
sshpass -p 'ahmad@1010' ssh trusty@trusty.local '
  echo "ahmad@1010" | sudo -S systemctl stop trusty-eyes.service
  pkill -9 chromium 2>/dev/null
  rm -rf ~/.cache/chromium \
         ~/.config/chromium/Default/Cache \
         ~/.config/chromium/Default/"Code Cache" \
         ~/.config/chromium/Default/"Service Worker" \
         ~/.config/chromium/ShaderCache
  echo "ahmad@1010" | sudo -S systemctl start trusty-eyes.service
'
```

Without `sshpass` (if you've added your Mac's SSH key to the Pi), drop the `sshpass -p '…'` prefix and the `echo "…" | sudo -S` becomes a plain `sudo`.

---

## 3. Open the music app behind the Eyes

The `music` tool needs at least one Music Assistant browser tab acting as a player. Two ways:

### Easiest: open MA on your phone or Mac

```
http://trusty.local:8095
```

First time: *Settings → Players → Add player → Web player*. Then leave that tab open. The tab is the audio output. Works from any device on the LAN. Trusty's eyes keep showing on the LCD; music plays out of the device with the MA tab open.

### Pi-only: run a second chromium that holds the MA tab in the background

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
