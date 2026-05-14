# Covo-Audio
# CoVo — Multilingual Voice Assistant

> **Pipeline:** Microphone → Qwen2-Audio-7B → Edge TTS → Speaker

Real-time conversational voice assistant supporting **English**, **বাংলা (Bangla)**, and **हिन्दी (Hindi)** — no ASR, no Whisper, no gTTS.

---

## How It Works

Speech is captured via browser microphone using Voice Activity Detection (VAD). The raw audio is passed directly to **Qwen2-Audio-7B-Instruct**, which understands speech and generates a response in the target language. The response is synthesised using **Microsoft Edge TTS** neural voices and played back immediately.

```
Mic (VAD) → ffmpeg decode → Qwen2-Audio-7B → Edge TTS → Autoplay
```

---

## Languages & Voices

| Language | TTS Voice |
|----------|-----------|
| English | en-US-JennyNeural |
| বাংলা | bn-BD-NabanitaNeural |
| हिन्दी | hi-IN-SwaraNeural |

---

## Quick Start

1. Open [Google Colab](https://colab.research.google.com) → **Runtime → Change runtime type → T4 GPU**
2. Upload `covo_v2_fixed.ipynb`
3. **Run all cells** top to bottom
4. Wait for `Model ready.` in Cell 5 (~15 GB download on first run)
5. Select a language, press **Start Listening**, and speak

---

## Requirements

All installed automatically by Cell 2:

```
transformers>=4.45.0  accelerate  pydub  edge-tts  nest_asyncio  ffmpeg
```

---

## Project Info

**Course:** CSE465 — Pattern Recognition  
**Institution:** North South University  
**Model:** [Qwen/Qwen2-Audio-7B-Instruct](https://huggingface.co/Qwen/Qwen2-Audio-7B-Instruct)
