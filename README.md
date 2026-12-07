# YouTube Video Factory — Automated Video Production Pipeline

A complete open-source pipeline for automated YouTube video production: from script generation to final mixed video. Designed for local execution on Apple Silicon (M-series) with cloud fallback options.

## Overview

This project orchestrates the entire video production workflow — script writing, image generation, music synthesis, voice-over, editing, and final mixing — through a single CLI command or web interface.

```
python -m app.cli producir <proyecto>
```

## Architecture

```
youtube/
├── backend/          # FastAPI server (127.0.0.1:8420)
│   ├── app/          # Core API: projects, jobs, scripts, batches
│   └── services/     # Business logic: script writer, music producer, TTS
├── frontend/         # React web interface (projects, jobs, scripts, channels)
├── scripts/          # Movement library, sequencing, music, editing, mixing
├── catalogos/        # Model catalogs (Higgsfield, time estimates)
├── channels/         # Channel profiles (narrado, musica larga)
├── styles/           # Art direction profiles
├── lotes/            # Batch production YAML definitions
├── docs/             # Full documentation (API, benchmarks, architecture)
└── tests/            # 250+ tests (no network dependencies)
```

## Features

- **Script generation**: LLM-powered script writing with channel-specific profiles
- **Image pipeline**: Local (ComfyUI/Wan/LTX) or cloud (Higgsfield, Gemini, Envato) image sources with retry chains
- **Music synthesis**: Deterministic playlist generation, normalization (EBU R128), crossfade mixing
- **Voice-over**: TTS integration with validation and overlap detection
- **Batch production**: YAML-defined video lists, resumable jobs, failure annotation
- **Web interface**: React frontend for channel management, project tracking, and batch monitoring
- **309 tests**: All tests run without network, ComfyUI, or credentials

## Performance (measured on M1 Max 64GB)

- 40.7 seconds of 1080p60 video in ~8 minutes of machine time
- ~10 videos enqueued overnight cost the same machine hours as one
- Music generation: ~35 seconds for 10 minutes of synthetic audio
- Voice synthesis: validated output with overlap warnings

## Requirements

- Python 3.11+ (FastAPI, SQLite, ffmpeg 8.0+)
- Node.js (React frontend)
- Apple Silicon M-series (for local video generation)
- Optional: ComfyUI, Higgsfield SDK, Gemini API, Envato MCP

## Installation

```bash
# Backend
scripts/setup_backend.sh

# TTS (separate venv)
scripts/setup_tts.sh

# Frontend
cd frontend && npm install

# Run
python -m app.cli ui
```

## License

MIT License — see LICENSE for details.

## Contributing

Contributions welcome. Please read docs/10-interfaz-api.md for the API contract before submitting changes.
