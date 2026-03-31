# FRAME

A native macOS video editor built with Tauri + React + FFmpeg.

## Features

- **Timeline Editor** — Cut, trim, split clips
- **Color Grading** — LUTs, curves, HSL, scopes
- **Audio Studio** — DAW mixer, EQ, compressor
- **Motion Graphics** — Titles, lower thirds, kinetic text, overlays
- **AI Transcript** — Whisper-powered captions
- **Silence Removal** — Auto-detect & remove
- **Speed Ramp** — Smooth speed curves
- **Effects** — Transitions, filters, presets
- **Multi-Cam** — Up to 4 angles, audio sync
- **4K Proxy** — Auto-generate proxy files
- **Export** — 8 presets incl. ProRes & HEVC, chapter markers, trim

## Tech Stack

| Layer     | Tech                        |
|-----------|-----------------------------|
| UI        | React 18 + TypeScript       |
| Desktop   | Tauri 2 (Rust)              |
| Processing| Python + FFmpeg (sidecar)   |
| AI        | Whisper (local, offline)    |
| State     | Zustand                     |

## Getting Started

```bash
# Install dependencies
cd frame
npm install

# Start the Python sidecar (in a separate terminal)
cd sidecar
pip install -r requirements.txt
python main.py

# Run development server
npm run tauri dev
```

## Project Structure

```
frame/
├── src/                    # React frontend
│   ├── screens/            # 20+ screen components
│   ├── components/          # Reusable UI components
│   ├── store/              # Zustand state management
│   ├── lib/                # Utilities (sidecar, fileDialog)
│   └── styles/             # Design tokens
├── sidecar/               # Python processing
│   ├── main.py             # WebSocket server
│   ├── whisper_engine.py   # Transcription
│   ├── export_engine.py    # Video export
│   └── ...
└── src-tauri/             # Rust desktop app
```
# Frame
