<div align="center">

<img src="docs/images/banner.svg" alt="Machine Intelligence" width="100%">

# Machine Intelligence

## ***"Say what the circuit should do"***

**Speak or type a command and get Arduino firmware, a pin map and a wiring guide.**<br>
For ESP32 and Arduino Uno. Speech recognition and the language model both run on your own computer.

[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![python: 3.10+](https://img.shields.io/badge/python-3.10%2B-3776ab?logo=python&logoColor=white)
![speech: Whisper](https://img.shields.io/badge/speech-Whisper-412991)
![language model: Qwen2.5-Coder on Ollama](https://img.shields.io/badge/language%20model-Qwen2.5--Coder%20on%20Ollama-000000?logo=ollama&logoColor=white)
![build: PlatformIO](https://img.shields.io/badge/build-PlatformIO-f5822a?logo=platformio&logoColor=white)
![desktop: Electron and React](https://img.shields.io/badge/desktop-Electron%20and%20React-47848f?logo=electron&logoColor=white)

**[How it works](#how-it-works)** · **[Supported hardware](#supported-hardware)** · **[Run it yourself](#run-it-yourself)**

<table>
  <tr>
    <td align="center" width="25%"><h3>🎙️ Speak</h3><sub>“Blink an LED five times with a buzzer”</sub></td>
    <td align="center" width="25%"><h3>🧩 Resolve</h3><sub>Finds the parts and what each pin does</sub></td>
    <td align="center" width="25%"><h3>📍 Assign</h3><sub>Picks GPIO pins from the board profile</sub></td>
    <td align="center" width="25%"><h3>⚙️ Build</h3><sub>Writes the code, compiles it and uploads</sub></td>
  </tr>
</table>

> **The key idea:** the language model decides *what* should happen. In the voice pipeline, plain code decides the pins and
> writes the firmware from tested templates, so the wiring and the code always agree.

</div>

---

## Contents

[The problem](#the-problem) · [How it works](#how-it-works) · [Supported hardware](#supported-hardware) · [Run it yourself](#run-it-yourself) · [Repository map](#repository-map) · [What is and is not verified](#what-is-and-is-not-verified) · [Related](#related) · [What is next](#what-is-next) · [Tech stack](#tech-stack) · [Licence](#licence)

## The problem

> [!NOTE]
> Every small hardware idea starts with the same chores: look up the pinout, choose pins, write `setup()`, copy a sensor snippet, fix the build.
> The idea takes a sentence. The boilerplate takes an evening.

## How it works

```mermaid
flowchart LR
    V([Voice]) --> W[Whisper<br/>speech to text]
    W --> X[Find components<br/>and intent]
    X --> H[Resolve<br/>interfaces]
    H --> P[Assign<br/>GPIO pins]
    P --> L[Plan actions]
    L --> F[Build firmware<br/>from templates]
    F --> C[Check code]
    C --> D([Print wiring guide])
    D --> B([PlatformIO<br/>build + upload])
    X -.-> O[(Ollama<br/>qwen2.5-coder:7b)]
    H -.-> O
    L -.-> O
```

| Step | Who does it |
|---|---|
| Speech to text | Whisper `medium`, English. Unclear audio is rejected |
| Components, interfaces and actions | Language model, asked for strict JSON and then checked |
| Pin assignment | Plain code. Boot and flash pins are avoided; the MPU9250 always gets GPIO 21 and 22 |
| Firmware | Plain code, from a template for each component |
| Build and upload | PlatformIO |

### Two ways in

| | 🎙️ Voice pipeline (terminal) | 🖥️ Desktop app and API |
|---|---|---|
| **Start** | `python -m backend.orchestrator` | `python -m backend.main` + Electron |
| **Firmware written by** | Templates (deterministic) | The language model |
| **Wiring guide** | Printed in the terminal | Pin map on screen |
| **Extras** | None | Code editor, Supabase sign-in, build counter |

## Supported hardware

**Boards:** ESP32 DevKit and Arduino Uno pin profiles. The PlatformIO configuration builds for **ESP32** (`esp32dev`); add an environment to build for the Uno.

| Type | Components |
|---|---|
| **Output** | LED, RGB LED, buzzer, relay, servo, serial output |
| **Input** | Button, potentiometer |
| **Sensors** | Ultrasonic, IR, PIR motion, DHT11/DHT22, light (LDR), soil moisture, sound, MPU9250/MPU6500 |

You can use everyday names: *motion sensor*, *knob* and *light sensor* all work.

<details>
<summary><b>Add your own component</b></summary>

1. Create a class in `components/` that follows `components/base.py`, with `generate_setup()` and `generate_loop()`.
2. Register it, with any nicknames, in `backend/component_registry.py`.

For a new board, add a JSON pin profile to `backend/pin_profiles/`.

</details>

## Run it yourself

You need Python 3.10+, [Ollama](https://ollama.com), PlatformIO and ffmpeg (for Whisper). There is no requirements file yet, so install the packages by hand:

```bash
pip install requests openai-whisper sounddevice soundfile numpy fastapi uvicorn python-multipart platformio
ollama pull qwen2.5-coder:7b
ollama serve
```

**Voice pipeline**, from the repository root with the board plugged in:

```bash
python -m backend.orchestrator
```

> [!TIP]
> The microphone is fixed as `DEVICE_INDEX = 5` in `backend/speech_input.py`. List yours with `python -m sounddevice` and change it.

**Desktop app**

```bash
python -m backend.main            # API on http://127.0.0.1:8765
cd frontend && npm install && npm run dev
```

Set `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` and `VITE_CLOUD_API_URL` in `frontend/.env`.

<details>
<summary><b>API</b></summary>

| Endpoint | What it does |
|---|---|
| `GET /health` | Health check |
| `POST /transcribe` | WAV file to text |
| `POST /generate` | `{command, board}` to firmware and pin map |
| `POST /build` | Generates, saves and compiles |
| `POST /upload` | Uploads to the connected board |

</details>

## Repository map

| Path | What is in it |
|---|---|
| `backend/orchestrator.py` | The nine-step voice pipeline |
| `backend/main.py` | FastAPI service for the desktop app |
| `backend/` | Speech, language model, resolver, pins, firmware and build steps |
| `components/` | One template class per component |
| `frontend/` | Electron, React and TypeScript app with a Monaco editor |
| `prompts/` | Firmware system prompt |
| `audio/` | Recorded test commands |

## What is and is not verified

| Piece | Status |
|---|---|
| Voice pipeline | Tried by the author on hardware with a few commands (commit history, Feb 2026) |
| Automated tests | None yet |
| Planned actions | Five kinds: blink, detect distance, detect light, on/off and read motion. Other behaviour may be simplified |
| Desktop **Build** button | Sends an empty command and generates again, so it may not build the code on screen |
| Desktop app starting the backend | It runs `backend/main.py` directly, which cannot find the `backend` package. Start the API yourself as shown above |
| Build limits | The cloud quota check is written but switched off on `main` |
| OLED displays | Not in the component registry yet |

> [!CAUTION]
> Check the wiring guide before powering anything, especially relays and 5 V parts on a 3.3 V board.

## Related

[machine-intelligence-cloud-api](https://github.com/tsharan17/machine-intelligence-cloud-api) (private) handles accounts and build limits. The `app-build` branch holds later desktop packaging work.

## What is next

- [ ] OLED and graphical displays
- [ ] Live sensor plots
- [ ] More boards
- [ ] Web dashboard
- [ ] AI-assisted PCB schematics

## Tech stack

Python · Whisper · Ollama · Qwen2.5-Coder · FastAPI · PlatformIO · Electron · React · TypeScript · Tailwind CSS · Supabase

## Licence

[MIT](LICENSE).
