# Trusty Wiki

Welcome. This wiki is the operator's manual for Trusty. The privacy-first local voice assistant powered by Gemma.

## Wake phrase

**"Hey Trusty ..."**

## Default ports

| Service | URL |
|---|---|
| Trusty API + Eyes + Admin | `http://<host>:8090` |
| llama-server (Gemma 4 E2B) | `http://127.0.0.1:8080` |
| Home Assistant | `http://<host>:8123` |
| Music Assistant | `http://<host>:8095` |
| SearXNG | `http://<host>:8088` |

Replace `<host>` with `localhost` on Mac or `raspberrypi.local` on the Pi.

## Privacy quick reference

- Microphone audio never leaves the device.
- Every turn is logged to `data/privacy_ledger.jsonl`.
- Audio-upload endpoints in `app/main.py` return HTTP 403 by design.
