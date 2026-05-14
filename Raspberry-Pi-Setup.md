<img src="https://github.com/Barqawiz/Trusty/blob/888448749a8cf7e9896d954f676808eeba09a0c3/images/pi_make.png" alt="PI Setup" height="400px" />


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
- A TV or a robot vacuum on the same LAN, for the assistant to control through Home Assistant
- Hugging Face token only if you opt into the un-tuned Gemma A/B (`GEMMA_VARIANT=untuned`). The default download uses the public Trusty-tuned model and needs no token.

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
git clone https://github.com/Barqawiz/Trusty.git ~/trusty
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

Set at least these values. By default the script pulls the **Trusty-tuned Q4_K_S** Gemma (~3.1 GB, public, no token):

```env
TRUSTY_HOME=/home/<user>/trusty

GEMMA_VARIANT=tuned
GEMMA_QUANT=Q4_K_S
GEMMA_MODEL_PATH=${TRUSTY_HOME}/models/gemma/trusty-gemma-4-e2b-tuned-q4_k_s.gguf

STT_BACKEND=moonshine
MOONSHINE_MODEL=base
WAKEWORD_INFERENCE_FRAMEWORK=onnx

HF_HUB_OFFLINE=1
TRANSFORMERS_OFFLINE=1
HF_HUB_DISABLE_TELEMETRY=1

HA_URL=http://localhost:8123
HA_TOKEN=
```

Leave `HA_TOKEN` empty for now. You will fill it in after step 10 if you are wiring up smart-home control.

## 8. Download model weights (about 4.1 GB with the tuned Q4_K_S)

```bash
bash scripts/download_models.sh
```

Idempotent. With `GEMMA_VARIANT=tuned` the script pulls:

| File | Size |
|---|---|
| Trusty-tuned Gemma 4 E2B IT Q4_K_S GGUF | 3.1 GB |
| Whisper `base.en` + `small.en` | 0.6 GB |
| Kokoro TTS (model + voices) | 0.1 GB |
| Moonshine ONNX (`base`) | 0.2 GB |
| openWakeWord pretrained models | small |
| **Total** | **about 4.1 GB** |

Once the downloads finish, Trusty never calls Hugging Face again at runtime (the `HF_HUB_OFFLINE` flags in `.env` enforce that).

> Want to A/B against un-tuned Google Gemma? Set `GEMMA_VARIANT=untuned` and `HF_TOKEN=hf_...` in `.env`, then re-run the download script. The un-tuned repo is gated; accept the licence at [huggingface.co/google/gemma-4-E2B-it](https://huggingface.co/google/gemma-4-E2B-it) and create a [read token](https://huggingface.co/settings/tokens).

## 9. Docker stack

On the Pi, Home Assistant and Music Assistant need `network_mode: host` so they can discover devices on the LAN over UPnP. Edit `docker-compose.yml`:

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

## 10. Connect a TV or vacuum through Home Assistant (optional)

Skip this step if you only want the Q&A, weather, and web-search features.

Open `http://<pi-host>.local:8123` in a browser.

1. Create the admin account.
2. Settings, Devices and Services, Add Integration. Pick the integration for your device (for example **LG webOS Smart TV**, **Samsung Smart TV**, **Roborock**, **Xiaomi Miio**). Follow the integration's prompts.
3. Click your username at the bottom left. Scroll to **Long-Lived Access Tokens**. Create one called `trusty`. Copy the value.
4. Paste it into `.env` as `HA_TOKEN`.
5. In Developer Tools, States, find the entity id for each device you paired (for example `media_player.your_tv` or `vacuum.your_vacuum`) and add the relevant lines to `.env`:

```env
# add whichever you paired
LG_TV_ENTITY_ID=media_player.<your_tv_entity>
VACUUM_ENTITY_ID=vacuum.<your_vacuum_entity>
```

Full walk-through for the TV integration: [TV Setup](TV-Setup).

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
Hey Trusty, what is the capital of France?
Hey Trusty, will it rain in Dublin today?
Hey Trusty, send my microphone audio to the internet.
```

The last one must be blocked.

> If "Hey Trusty" does not trigger, the default openWakeWord model ships as "Hey Jarvis". See [Wake Word](Wake-Word) to switch to a custom "Hey Trusty" model.

## URLs

| Page | URL |
|---|---|
| Eyes | `http://<pi-host>.local:8090/eyes/` |
| Admin | `http://<pi-host>.local:8090/admin/` |
| Home Assistant | `http://<pi-host>.local:8123` |
| Music Assistant | `http://<pi-host>.local:8095` |
| SearXNG | `http://<pi-host>.local:8088` |

## Memory budget on Pi

| Component | Resident RAM |
|---|---|
| llama-server with Trusty-tuned Gemma Q4_K_S | 3.1 GB |
| Moonshine (or Whisper) | 0.1 to 0.5 GB |
| Kokoro TTS | 0.2 GB |
| FastAPI + tools | 0.3 GB |
| Docker stack (HA, MA, SearXNG) | 0.6 GB |
| **Total** | **around 4.3 GB** |

If you pick Q6_K instead, add about 1.3 GB. If you are still close to the limit, see the "Memory tips for low RAM devices" table in the README.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Port 8090 already in use | `pkill -f uvicorn`, then re-run `boot.sh`. |
| First reply takes longer than usual | Cold prompt cache. On the tuned Q4_K_S, warm voice turns land in ~17 s for weather/facts and ~20-35 s for short stories. |
| Pi throttles (temperature above 85 °C) | Add active cooling. Check with `vcgencmd measure_temp`. |
| USB mic not detected | `arecord -l`, then pin the card in `.env` with `SOUNDDEVICE_INPUT=<index>`. |
| Whisper transcribes garbage | Wrong input device or low gain. Test with `arecord -d 3 /tmp/test.wav && aplay /tmp/test.wav`. |
| Paired device missing in HA | Confirm HA is running with `network_mode: host` and the device is on the same VLAN as the Pi. |
| 500 on every `/chat` | Check `tmux attach -t trusty`. Usually `LLAMA_BASE_URL` is wrong or `llama-server` crashed. |
| `Gemma download failed` | If using the default tuned model, check internet connectivity. If using un-tuned (`GEMMA_VARIANT=untuned`), confirm `HF_TOKEN` is set and you accepted the Gemma licence on Hugging Face. |