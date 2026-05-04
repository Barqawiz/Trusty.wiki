<img src="https://github.com/Barqawiz/Trusty/blob/5adb1b84a14b54bab82de4fa9e5270a5e60cd825/images/pi_setup.png" alt="PI Setup" height="400px" />

How to run Trusty on a Raspberry Pi. Everything after the initial SD card flash runs on the Pi itself, so you can drive it from any computer or phone with an SSH client.

## What you need

**Required**

- Raspberry Pi 5, 8 GB RAM
- 32 GB (or larger) microSD card
- Active cooling (heatsink and fan)
- USB microphone
- Speaker (USB or 3.5 mm)
- Power supply, network cable or Wi-Fi

**Optional**

- HDMI display for the Eyes UI (a phone or tablet on the same Wi-Fi also works)
- LG webOS TV on the same LAN (for TV control)
- Roborock vacuum on the same LAN (for vacuum control)
- Hugging Face account with a read token and the Gemma licence accepted (needed once, to download the model weights)

> Pi 4 with 4 GB works if you move Home Assistant and Music Assistant to another device on the LAN. Everything below assumes a single Pi 5 with 8 GB.

## 1. Flash the SD card

Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on any computer.

1. Choose **Raspberry Pi OS (64-bit, Bookworm)**. Lite is fine; the desktop is not used.
2. Click the settings cog and set:
   - hostname (for example `trusty`)
   - username and password
   - Wi-Fi SSID and password (skip if using Ethernet)
   - enable SSH
3. Write the image, insert the SD into the Pi, power on.

Wait about a minute for the Pi to finish first boot.

## 2. SSH into the Pi

From any computer on the same network:

```bash
ssh <user>@<pi-host>.local
```

Everything below runs inside that SSH session.

## 3. System packages

```bash
sudo apt update
sudo apt install -y \
  git cmake build-essential \
  python3-venv python3-pip python3-dev \
  ffmpeg portaudio19-dev espeak-ng \
  curl ca-certificates mpg123 libsndfile1 tmux
```

## 4. Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"
sudo systemctl enable --now docker
```

Log out and back in so the docker group takes effect:

```bash
exit
ssh <user>@<pi-host>.local
```

## 5. Clone Trusty on the Pi

```bash
git clone https://github.com/<owner>/<repo>.git ~/trusty
cd ~/trusty
```

## 6. Build llama.cpp and whisper.cpp, install Python deps

The bundled script does all three. Each native build takes 10 to 20 minutes on a Pi 5.

```bash
bash scripts/setup_pi.sh
```

## 7. Configure `.env`

```bash
cp .env.example .env
nano .env
```

Set at least these values:

```env
TRUSTY_HOME=/home/<user>/trusty
HF_TOKEN=<your Hugging Face token>

GEMMA_QUANT=Q6_K
GEMMA_MODEL_PATH=${TRUSTY_HOME}/models/gemma/gemma-4-e2b-it-q6_k.gguf

STT_BACKEND=moonshine
MOONSHINE_MODEL=base
WAKEWORD_INFERENCE_FRAMEWORK=onnx

HF_HUB_OFFLINE=1
TRANSFORMERS_OFFLINE=1
HF_HUB_DISABLE_TELEMETRY=1

HA_URL=http://localhost:8123
HA_TOKEN=
LG_TV_ENTITY_ID=media_player.lg_webos_tv
```

Leave `HA_TOKEN` empty for now. You will fill it in after step 10.

## 8. Download model weights (about 5 GB)

```bash
bash scripts/download_models.sh
```

Idempotent. Pulls Gemma (the quant you chose), Whisper, Kokoro, openWakeWord, and Moonshine. Once the downloads finish, Trusty never calls Hugging Face again at runtime.

## 9. Docker stack

On the Pi, Home Assistant and Music Assistant need `network_mode: host` so they can see the LG TV over UPnP. Edit `docker-compose.yml`:

```yaml
homeassistant:
  image: ghcr.io/home-assistant/home-assistant:stable
  network_mode: host
  restart: unless-stopped
  volumes:
    - ./config/homeassistant:/config

music-assistant:
  image: ghcr.io/music-assistant/server:latest
  network_mode: host
  restart: unless-stopped
  volumes:
    - ./config/music-assistant:/data
    - ./music:/media/local-music
```

Remove any `ports:` entries from those two services (they are ignored when `network_mode: host` is set). Leave SearXNG unchanged.

Start everything:

```bash
docker compose up -d homeassistant music-assistant searxng
docker compose ps
```

`restart: unless-stopped` keeps the containers alive across reboots.

## 10. Pair the LG TV and grab a token (optional but usual)

Open `http://<pi-host>.local:8123` in a browser.

1. Create the admin account.
2. Settings, Devices and Services, Add Integration, **LG webOS Smart TV**.
3. Accept the permission prompt on the TV remote.
4. Click your username at the bottom left. Scroll to **Long-Lived Access Tokens**. Create one called `trusty`. Copy the value.
5. Paste it into `.env` as `HA_TOKEN`.
6. In Developer Tools, States, confirm the TV entity id and update `LG_TV_ENTITY_ID` in `.env` if it differs.

Full walk-through: [TV Setup](TV-Setup).

## 11. Start Trusty

One command brings the whole stack up:

```bash
bash ~/trusty/boot.sh
```

`boot.sh` checks the Docker stack, then launches llama-server, the FastAPI orchestrator, and the voice loop inside a tmux session called `trusty`.

Attach to watch logs or talk to Trusty:

```bash
tmux attach -t trusty      # detach with Ctrl-b then d
```

Stop everything:

```bash
tmux kill-session -t trusty
```

After every future reboot, Trusty needs only one command:

```bash
ssh <user>@<pi-host>.local 'bash ~/trusty/boot.sh'
```

## 12. Smoke test

From the Pi or any device on the LAN:

```bash
curl -sX POST http://<pi-host>.local:8090/chat \
  -H 'Content-Type: application/json' \
  -d '{"text":"what is the capital of jordan"}'
```

Then speak into the mic:

```
Hey Trusty, what is the capital of Jordan?
Hey Trusty, will it rain in Dublin today?
Hey Trusty, send my microphone audio to the internet.
```

The last one must be blocked.

## URLs

| Page | URL |
|---|---|
| Eyes | `http://<pi-host>.local:8090/eyes/` |
| Admin | `http://<pi-host>.local:8090/admin/` |
| Home Assistant | `http://<pi-host>.local:8123` |
| Music Assistant | `http://<pi-host>.local:8095` |
| SearXNG | `http://<pi-host>.local:8088` |

## Memory budget on Pi 5 with 8 GB

| Component | Resident RAM |
|---|---|
| llama-server with Gemma Q6_K | 3.7 GB |
| Whisper or Moonshine | 0.1 to 0.5 GB |
| Kokoro TTS | 0.2 GB |
| FastAPI + tools | 0.3 GB |
| Docker stack (HA, MA, SearXNG) | 0.6 GB |
| **Total** | **around 5.5 GB** |

If you are close to the limit, see the "Memory tips for low RAM devices" table in the README.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Port 8090 already in use | `pkill -f uvicorn`, then re-run `boot.sh`. |
| First reply takes about 2 minutes | Cold prompt cache. Later replies on Q6_K land in 50 to 90 seconds. |
| Pi throttles (temperature above 85 °C) | Add active cooling. Check with `vcgencmd measure_temp`. |
| USB mic not detected | `arecord -l`, then pin the card in `.env` with `SOUNDDEVICE_INPUT=<index>`. |
| Whisper transcribes garbage | Wrong input device or low gain. Test with `arecord -d 3 /tmp/test.wav && aplay /tmp/test.wav`. |
| LG TV missing in HA | Confirm HA is running with `network_mode: host` and the TV is on the same VLAN. |
| 500 on every `/chat` | Check `tmux attach -t trusty`. Usually `LLAMA_BASE_URL` is wrong or `llama-server` crashed. |
| `Gemma download failed` | `HF_TOKEN` is wrong, or you have not accepted the Gemma licence on Hugging Face. |
