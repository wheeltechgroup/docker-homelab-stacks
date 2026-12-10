# Voice Assistant (fully local)

Wake word, speech-to-text, and text-to-speech for Home Assistant's Assist pipeline, running entirely on your own hardware — no cloud assistant, no API keys. This stack is the *brain-side* companion to the [Home Assistant](../home-assistant/) stack in this repo; Home Assistant itself is not included here.

- **Images:** `rhasspy/wyoming-whisper`, `rhasspy/wyoming-piper`, `rhasspy/wyoming-openwakeword` (Wyoming protocol)
- **Web UI:** none — Home Assistant talks to these over Wyoming ports 10300 / 10200 / 10400
- **Upstream docs:** https://www.home-assistant.io/voice_control/

| Service | Job | Wyoming port |
| --- | --- | --- |
| Whisper | Speech-to-text | 10300 |
| Piper | Text-to-speech | 10200 |
| openWakeWord | Wake-word detection | 10400 |

## Quick start

```bash
cp .env.example .env
# Edit .env if you want a different model, voice, or wake word
docker compose up -d
```

First start downloads the Whisper model and the Piper voice, so give it a few minutes and check `docker compose logs` before judging it. That download is the one time this stack needs the internet; after that, the pipeline runs locally.

## Wire it into Home Assistant

1. Settings → Devices & services → Add integration → **Wyoming Protocol**, three times, with host `127.0.0.1` and ports `10300`, `10200`, and `10400`. (That works because the home-assistant stack uses host networking. If Home Assistant runs on a different machine, use this host's LAN address instead — and read the security note below first.)
2. Settings → Voice assistants → Add assistant:
   - Conversation agent: **Home Assistant** (the built-in, local one)
   - Speech-to-text: **faster-whisper**
   - Text-to-speech: **piper**
   - Wake word: the model you preloaded (default `ok_nabu`)
   - Set it as the preferred assistant.
3. Settings → Voice assistants → Expose: tick only the lights, switches, and scripts you actually want voice to touch, and give them plain aliases ("living room light").
4. Test with the Assist button in the Home Assistant app first. If that works, the pipeline works, and any problem after that is the satellite (microphone/speaker device), not this stack.

## What "fully local" does and doesn't cover

With the built-in Home Assistant conversation agent, wake word, transcription, intent handling, replies, timers, and device control all stay on your network. Nothing leaves.

Swap that agent for a cloud LLM (Claude, OpenAI, Google, …) and the replies get smarter and chattier — but the conversation now goes to that provider's cloud, even though the Echo/satellite and transcription stay local. That is a legitimate trade; just make it on purpose. The same applies to cloud speech-to-text or text-to-speech services.

What you give up with the built-in agent: free-form chat and general knowledge. It does intents — lights, switches, timers, announcements, scripts, "what's the temperature." A small local LLM can add chatty replies, but on a modest NAS CPU expect slow answers; if you want that, run the LLM on a desktop/GPU machine and point Home Assistant at it, rather than adding it to this stack.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | Models and voices live under `$APPDATA_PATH/voice-assistant/` |
| `BIND_ADDRESS` | `127.0.0.1` | Address the Wyoming ports bind to — see Security notes |
| `WHISPER_PORT` / `PIPER_PORT` / `OPENWAKEWORD_PORT` | `10300` / `10200` / `10400` | Host ports for the three Wyoming services |
| `WHISPER_MODEL` | `tiny-int8` | Speech-to-text model; `base-int8` hears better, costs more CPU |
| `WHISPER_LANGUAGE` | `en` | Speech-to-text language |
| `PIPER_VOICE` | `en_US-lessac-medium` | Text-to-speech voice, downloaded on first start |
| `WAKE_WORD` | `ok_nabu` | Wake-word model to preload (for example `hey_jarvis`) |

The rhasspy images do not use `PUID` / `PGID`, so those variables are deliberately absent — adding them does nothing.

**Sizing:** this runs on a small NAS or mini-PC CPU with the default `tiny-int8` model. Expect roughly 1–1.5 GB of RAM across the three services once models are loaded. If replies feel slow, the Whisper model is the knob: smaller is faster, larger hears better in noise.

## The satellite is a separate step

This stack has no microphone or speaker. You still need a voice satellite Home Assistant can hear through — for example a Home Assistant Voice Preview Edition, an ESPHome voice device, the Home Assistant app, or a converted smart speaker. Converting a commercial speaker (such as an older Amazon Echo, via community projects like echo-dot-assist) is model- and firmware-specific, usually means unlocking a bootloader, and can brick the device; the converted speaker also stops being its original cloud assistant. Check exact model support before buying hardware for that route.

## Security notes

- **Wyoming has no authentication.** Anyone who can reach these ports can feed audio to Whisper and get Piper to speak. That is why the ports bind to `127.0.0.1` by default.
- Only widen `BIND_ADDRESS` to a LAN address if Home Assistant runs on another machine, keep it on a trusted network or VLAN, and never port-forward these ports or expose them to the internet.
- Home Assistant can control locks, garage doors, and alarms. Only expose those entities to Assist if you understand the risk, and use a PIN where supported.

## Backup

Back up `$APPDATA_PATH/voice-assistant/` if you want to avoid re-downloading models and voices. Nothing irreplaceable lives there — deleting it just means a fresh download on next start.

## Updates

```bash
docker compose pull
docker compose up -d
```

The services carry Watchtower opt-in labels, so if you run the Watchtower template from this repo, they update automatically. Remove the labels to update by hand instead — worth considering if a Wyoming/Home Assistant version mismatch would leave your house without voice until you notice.
