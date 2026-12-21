# Architecture

Remi is two tray apps (browser control, dictation) over one local speech engine. Packages under `src/remi/`:

| Package | What it holds |
|---|---|
| `speech/` | Mic capture (16 kHz mono), Devanagari-to-Roman transliteration, SAPI/Kokoro TTS, VAD, wake word |
| `engine/` | whisper.cpp server/client, local LLM backends (Ollama, LM Studio, llama.cpp), intent resolver |
| `tools/` | Browser control over Chrome DevTools Protocol, the English/Hinglish command router, text delivery, history log |
| `agents/` | `BrowserVoiceAgent` (`Ctrl+Alt+B`) and `DictationAgent` (`Ctrl+Alt+Space`) |
| `core/` | Config (TOML), registries, event bus, SQLite memory, latency timer, scheduler |
| `cli/`, `server/`, `skills/`, `ui/` | Click CLI, local REST API, skill loading, tray/HUD overlay |

```mermaid
flowchart LR
    Mic[Microphone] --> Whisper[whisper.cpp server]
    Whisper --> Translit[Transliteration]
    Translit --> Agent{Browser or dictation agent}
    Agent --> Router[Command router] --> Browser[Chrome/Edge via CDP]
    Agent --> Delivery[Type into focused app]
    Router --> TTS[Spoken confirmation]
```

The whisper.cpp server loads the model once and stays warm (~0.3 s per transcription on CUDA); if it is unreachable, transcription falls back to one-shot `whisper-cli`. Commands that the grammar router does not match can go to a local LLM intent resolver, which returns a structured action (`open_url`, `search`, `speak`).
