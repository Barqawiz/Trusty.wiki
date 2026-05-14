How to run Trusty on a desktop or server Linux box (Ubuntu 22.04+ tested derivation; any Debian-family distro should work). Pi 5 is also Linux, so this page closely mirrors the Pi setup with a few small adjustments.

> [!NOTE]
> Tested on **Raspberry Pi OS Bookworm**, which is Debian-based and behaves the same as any modern Linux. **Ubuntu 22.04+** is the closest desktop equivalent and the recommended starting point. For other distros, swap the `apt` step for your package manager.

## What you need

**Required**

- A Linux box with at least **6 GB RAM** (Trusty-tuned Gemma Q4_K_S needs ~3.1 GB resident; the rest of the stack ~2.5 GB; see the memory budget below)
- 10 GB free disk
- USB or built-in microphone
- Speaker (USB, 3.5 mm, or HDMI)
- Internet for the one-time model download

**Optional**

- Roborock vacuum on the same LAN, for control through Home Assistant (see [Vacuum Setup](Vacuum-Setup))
- Hugging Face token only if you opt into the un-tuned Gemma A/B (`GEMMA_VARIANT=untuned`). The default download uses the public Trusty-tuned model and needs no token.

> Headless servers (no speakers / no mic) work too: skip the voice loop and drive Trusty over its HTTP `/chat` endpoint instead.

## 1. System packages

```bash
sudo apt update
sudo apt install -y \
  git cmake build-essential \
  python3-venv python3-pip python3-dev \
  ffmpeg portaudio19-dev espeak-ng \
  curl ca-certificates mpg123 libsndfile1 tmux
```

These are the same packages the Pi setup installs. They cover Python audio I/O (`portaudio19-dev`, `libsndfile1`), Kokoro TTS phonemizer (`espeak-ng`), and the C++ toolchain `llama.cpp` and `whisper.cpp` need to build.

## 2. Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"
sudo systemctl enable --now docker
```

Log out and back in so the `docker` group takes effect.

## 3. Clone Trusty

```bash
git clone https://github.com/Barqawiz/Trusty.git ~/trusty
cd ~/trusty
```

## 4. Build llama.cpp + whisper.cpp, install Python deps

The bundled script does all three. On a typical desktop CPU it takes 5–15 minutes. Despite its name, `setup_pi.sh` is a generic Linux setup script: it works on any Debian/Ubuntu host.

```bash
bash scripts/setup_pi.sh
```

> **About `llama.cpp`:** Trusty uses `llama.cpp` on every platform (Mac Metal, Pi, Linux). The setup script builds the **CPU** runtime, which is the right default and the one we test against. If you have an NVIDIA GPU and want to opt into CUDA acceleration, after `setup_pi.sh` finishes run:
>
> ```bash
> rm -rf external/llama.cpp/build
> ( cd external/llama.cpp && cmake -B build -DGGML_CUDA=ON && cmake --build build --config Release -j )
> ```
>
> The Python orchestrator and the rest of the pipeline are unaffected; only the `llama-server` binary changes.

## 5. Configure `.env`

```bash
cp .env.example .env
nano .env
```

Set at least these values. By default the script pulls the **Trusty-tuned Q4_K_S** Gemma (~3.1 GB, public, no token). To A/B against un-tuned Google Gemma, set `GEMMA_VARIANT=untuned` and `HF_TOKEN=hf_...` in `.env` before re-running the download script.

```env
TRUSTY_HOME=/home/<user>/trusty

GEMMA_VARIANT=tuned
GEMMA_QUANT=Q4_K_S
GEMMA_MODEL_PATH=${TRUSTY_HOME}/models/gemma/trusty-gemma-4-e2b-tuned-q4_k_s.gguf

STT_BACKEND=moonshine
MOONSHINE_MODEL=base

HF_HUB_OFFLINE=1
TRANSFORMERS_OFFLINE=1
HF_HUB_DISABLE_TELEMETRY=1

HA_URL=http://localhost:8123
HA_TOKEN=
```

Leave `HA_TOKEN` empty for now. Fill it in after step 8 if you are wiring up Home Assistant control of a vacuum.

## 6. Download model weights (about 4.1 GB with the tuned Q4_K_S)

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

## 7. Docker stack

```bash
docker compose up -d homeassistant music-assistant searxng
docker compose ps
```

`restart: unless-stopped` keeps the containers alive across reboots. On a desktop you can keep the stock `docker-compose.yml` (no `network_mode: host` needed unless you want LAN device auto-discovery, e.g. UPnP, to work, in which case follow the same edit the Pi page describes).

## 8. Connect a vacuum through Home Assistant (optional)

Skip this step if you only want the Q&A, weather, and web-search features.

Open `http://localhost:8123` in a browser, create the admin account, then follow [Vacuum Setup](Vacuum-Setup) for the Roborock pairing flow. After pairing:

1. Generate a Long-Lived Access Token in HA → paste into `.env` as `HA_TOKEN`.
2. Find the vacuum entity id in *Developer Tools → States* → add to `.env`:

```env
VACUUM_ENTITY_ID=vacuum.<your_vacuum_entity>
```

## 9. Start Trusty

Three terminals (or three tmux panes). Same scripts as Mac and Pi:

```bash
# Terminal A
bash scripts/run_llama_server.sh

# Terminal B
bash scripts/run_trusty.sh

# Terminal C  (skip on headless boxes; use HTTP /chat instead)
bash scripts/run_voice.sh
```

Or, on Pi-style systemd hosts, install the units once:

```bash
sudo cp systemd/*.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now trusty-llama trusty-runner trusty-voice
```

## 10. Smoke test

From the Linux box or any device on the LAN:

```bash
curl -sX POST http://localhost:8090/chat \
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

> The default openWakeWord model ships as "Hey Jarvis"; out-of-the-box the wake phrase is "Hey Jarvis" (rebadged as "Hey Trusty" in the UI). To switch to a custom-trained "Hey Trusty" model, see [Wake Word](Wake-Word). The public `.env.example` defaults to `WAKEWORD_MODE=OFF`, which makes Trusty scan the STT transcript for the word "trusty" instead: easiest path for first-time users with no custom model.

## URLs

| Page | URL |
|---|---|
| Eyes | `http://localhost:8090/eyes/` |
| Admin | `http://localhost:8090/admin/` |
| Home Assistant | `http://localhost:8123` |
| Music Assistant | `http://localhost:8095` |
| SearXNG | `http://localhost:8088` |

## Differences vs the Mac path (the short list)

| Concern | Mac (tested reference) | Linux (this page) |
|---|---|---|
| OS deps | `brew install …` (or use the prebuilt DMG) | `bash scripts/setup_pi.sh` (apt + cmake + venv) |
| `llama.cpp` acceleration | Apple Metal, automatic | CPU by default, optional CUDA opt-in (see step 4) |
| Microphone permission | TCC dialog on first mic access | None needed; PulseAudio / PipeWire grants automatically |
| Distribution format | Signed `.dmg` from SourceForge | Source build (no prebuilt installer yet) |
| Everything else (Python, voice loop, HA, Music Assistant, SearXNG, planner prompt, models, scripts) | Same | Same |

Audio quality, routing accuracy, and turn latency on Linux desktop track the Mac numbers closely (Q6_K averages ~3–6 s per turn on a modern x86_64 CPU). On Pi 5, expect ~30–60 s per turn (see [Benchmarks](https://github.com/Barqawiz/Trusty/blob/main/BENCHMARKS.md)).

## Memory budget on a Linux desktop with 6 GB

| Component | Resident RAM |
|---|---|
| llama-server with Trusty-tuned Gemma Q4_K_S | 3.1 GB |
| Moonshine (or Whisper) | 0.1 to 0.5 GB |
| Kokoro TTS | 0.2 GB |
| FastAPI + tools | 0.3 GB |
| Docker stack (HA, MA, SearXNG) | 0.6 GB |
| **Total** | **around 5.6 GB** |

If you opt into the un-tuned baseline (`GEMMA_VARIANT=untuned` + `GEMMA_QUANT=Q6_K`), add ~1.3 GB.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `download_models.sh` fails with a 401 | `HF_TOKEN` is wrong, or the Gemma licence has not been accepted on Hugging Face. |
| Port 8090 already in use | `pkill -f uvicorn`, then re-run the runner. |
| `arecord -l` shows no capture devices | USB mic not detected. Re-plug, or pin the right card with `SOUNDDEVICE_INPUT=<index>` in `.env`. |
| No audio output | Check `pactl info` (PulseAudio) or `wpctl status` (PipeWire). On a fresh server install, no audio stack is running by default. |
| Whisper / Moonshine transcribes garbage | Wrong input device or low gain. Test with `arecord -d 3 /tmp/test.wav && aplay /tmp/test.wav`. |
| Paired vacuum missing in HA | Confirm HA can reach the device and the Roborock account email matched the verification code. |
| 500 on every `/chat` | Check `trusty-runner` logs. Usually `LLAMA_BASE_URL` is wrong or `llama-server` crashed. |
| First reply is slow on a low-power CPU | Cold prompt cache. Later replies on the same conversation are much faster. |
