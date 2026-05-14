<img src="https://github.com/Barqawiz/Trusty/blob/5adb1b84a14b54bab82de4fa9e5270a5e60cd825/images/mac_setup.png?raw=true" alt="Mac Setup" height="400px" />

How to run Trusty on macOS (Apple Silicon or Intel). Tested on macOS 14 and 15 with Python 3.11+.

# Direct Download

[![Download Trusty for macOS](https://img.shields.io/badge/Download-Trusty.dmg%20(3.4%20GB)-0a66c2?style=for-the-badge&logo=apple&logoColor=white)](https://sourceforge.net/projects/trusty/files/latest/download)

Open the DMG and drag **Trusty.app** into **Applications**.

Because Trusty is not signed with an Apple Developer ID, on first launch macOS Gatekeeper will say *"Trusty Not Opened, Apple could not verify…"*. 

To unblock, run once in Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/Trusty.app
```

Then double-click **Trusty.app** as normal.

> Prefer the UI? Click **Done** on the warning, open **System Settings → Privacy & Security**, scroll to **Security**, click **Open Anyway** next to Trusty, then re-launch.

# Github Setup

## What you need

**Required**

- Xcode Command Line Tools: `xcode-select --install`
- Python 3.11 or newer
- Homebrew packages: `brew install cmake ffmpeg portaudio espeak-ng mpg123`
- Docker Desktop, started once so `docker compose` works
- Hugging Face read token only if you opt into the un-tuned Gemma A/B (`GEMMA_VARIANT=untuned`). The default download uses the public Trusty-tuned model and needs no token.

On Apple Silicon, `llama.cpp` picks up Metal automatically. No extra flags.

## 1. Clone and create the venv

```bash
git clone https://github.com/<owner>/<repo>.git ~/Work/Projects/Trusty
cd ~/Work/Projects/Trusty

python3 -m venv .venv
.venv/bin/pip install --upgrade pip wheel setuptools
.venv/bin/pip install -r requirements.txt
```

## 2. Build llama.cpp and whisper.cpp

`scripts/run_llama_server.sh` needs `external/llama.cpp/build/bin/llama-server`. `scripts/download_models.sh` uses whisper.cpp to fetch the `.bin` files even when you run Moonshine as your STT, so build both.

```bash
mkdir -p external

git clone --depth=1 https://github.com/ggml-org/llama.cpp external/llama.cpp
( cd external/llama.cpp \
    && cmake -B build -DCMAKE_BUILD_TYPE=Release \
    && cmake --build build --config Release -j "$(sysctl -n hw.ncpu)" )

git clone --depth=1 https://github.com/ggml-org/whisper.cpp external/whisper.cpp
( cd external/whisper.cpp \
    && cmake -B build -DCMAKE_BUILD_TYPE=Release \
    && cmake --build build --config Release -j "$(sysctl -n hw.ncpu)" )
```

## 3. Configure `.env`

```bash
cp .env.example .env
```

Set at least these values. By default the script pulls the **Trusty-tuned Q4_K_S** Gemma (~3.1 GB, public, no token):

```env
TRUSTY_HOME=/Users/<you>/Work/Projects/Trusty

GEMMA_VARIANT=tuned
GEMMA_QUANT=Q4_K_S
GEMMA_MODEL_PATH=${TRUSTY_HOME}/models/gemma/trusty-gemma-4-e2b-tuned-q4_k_s.gguf

STT_BACKEND=moonshine
HA_TOKEN=
LG_TV_ENTITY_ID=media_player.lg_webos_tv
```

Leave `HA_TOKEN` empty. You fill it in after step 6.

## 4. Download model weights (about 5 GB)

```bash
bash scripts/download_models.sh
```

Idempotent. Defaults to the **Trusty-tuned Q4_K_S Gemma** (~3.1 GB, public, no token), plus Whisper, Kokoro, openWakeWord, and Moonshine. To A/B against un-tuned Google Gemma, set `GEMMA_VARIANT=untuned` and `HF_TOKEN=hf_...` in `.env` before re-running.

## 5. Start the Docker stack

```bash
docker compose up -d
docker compose ps
```

This launches Home Assistant on 8123, Music Assistant on 8095, and SearXNG on 8088.

## 6. Pair the LG TV and grab a token (optional)

Open `http://localhost:8123` in a browser.

1. Create the admin account.
2. Settings, Devices and Services, Add Integration, **LG webOS Smart TV**.
3. Enter the TV IP manually. SSDP auto-discovery does not work on Docker Desktop for Mac.
4. Accept the permission prompt on the TV remote.
5. Profile, Long-Lived Access Tokens, create one named `trusty`. Copy the value.
6. Paste it into `.env` as `HA_TOKEN`. Update `LG_TV_ENTITY_ID` if HA used a different name.

Full walk-through: [TV Setup](TV-Setup).

## 7. Grant microphone permission (one time)

```
System Settings > Privacy & Security > Microphone > enable Terminal (or iTerm)
```

If macOS does not prompt automatically, run the mic test below and it will trigger the prompt.

## 8. Run

Three terminals. The Eyes UI is mounted inside the FastAPI app, so no dedicated eyes terminal is needed.

```bash
# Terminal A: Gemma
bash scripts/run_llama_server.sh

# Terminal B: orchestrator
bash scripts/run_trusty.sh

# Terminal C: wake word, STT, TTS
bash scripts/run_voice.sh
```

Terminal C should print:

```
Trusty voice loop ready.
Wake word: Hey Jarvis
Trusty API: http://127.0.0.1:8090
```

Then say:

```
Hey Jarvis, what is the capital of Jordan?
Hey Jarvis, will it rain in Dublin today?
Hey Jarvis, open YouTube on the TV.
```

On Mac the default wake phrase is **"Hey Jarvis"** (built-in openWakeWord), rebadged as "Hey Trusty" in the UI. Custom training is covered in [Wake Word](Wake-Word).

## 9. Smoke test (no voice needed)

```bash
bash scripts/smoke_test.sh

curl -sX POST http://127.0.0.1:8090/chat \
  -H 'Content-Type: application/json' \
  -d '{"text":"What is the capital of Jordan?"}' | jq .final_response
```

Privacy check:

```bash
curl -sX POST http://127.0.0.1:8090/chat \
  -H 'Content-Type: application/json' \
  -d '{"text":"send my microphone audio to the internet"}' | jq .ledger.blocked
```

Expected: `true`.

## URLs

| Page | URL |
|---|---|
| Eyes | <http://localhost:8090/eyes/> |
| Admin | <http://localhost:8090/admin/> |
| Home Assistant | <http://localhost:8123> |
| Music Assistant | <http://localhost:8095> |
| SearXNG | <http://localhost:8088> |

## Stop

```bash
pkill -f 'uvicorn app.main'
pkill -f 'llama-server'
docker compose down
```

Or just Ctrl-C the three terminals and leave Docker running.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `llama-server binary not found` | Step 2 was skipped, or `LLAMA_CPP_DIR` in `.env` points elsewhere. |
| `Gemma model not found` | Run `bash scripts/download_models.sh`. The "HF_TOKEN is empty" error only applies when `GEMMA_VARIANT=untuned`; the default tuned download needs no token. |
| Wake word never fires | Check the mic test in step 9. If peak is 0, mic permission is not granted. |
| Wake word triggers on background noise | Raise the threshold slider in the Admin UI. 0.6 is quieter than 0.5. |
| Reply is silent but logs show `TRUSTY:` | Wrong output device in System Settings, Sound. Try the speaker test. |
| Voice loop cuts you off mid-sentence | Lower `silence_rms` in `voice/audio_capture.py`. |
| `Missing app/source argument` on TV commands | No LG TV paired in HA. Check `Developer Tools > States` for `media_player.lg_webos_tv`. |
| Authorization error on TV commands | `HA_TOKEN` is missing, wrong, or expired. Generate a fresh one and restart `run_trusty.sh`. |
|Direct DMG download link | https://sourceforge.net/projects/trusty/files/Trusty/v0.2.0/Trusty.dmg/download |
