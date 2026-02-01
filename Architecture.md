# Architecture

## Overview

Flototext is built with a modular architecture separating concerns into distinct components.

```
┌─────────────────────────────────────────────────────────┐
│                     main.py                              │
│                  (Orchestrator)                          │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │ Hotkey   │  │  Audio   │  │Transcriber│ │  Text   │ │
│  │ Manager  │→ │ Recorder │→ │ (Qwen3)  │→ │Inserter │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
│       │                            │                     │
│       │                            ↓                     │
│       │                     ┌──────────┐                │
│       │                     │ Database │                │
│       │                     │ (SQLite) │                │
│       │                     └──────────┘                │
│       ↓                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │ Tray App │  │  Sounds  │  │  Notifs  │              │
│  │ (pystray)│  │(winsound)│  │(win10toast)│             │
│  └──────────┘  └──────────┘  └──────────┘              │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

## Components

### Core Module (`flototext/core/`)

| File | Purpose | Library |
|------|---------|---------|
| `hotkey_manager.py` | Global F2 key detection | pynput |
| `audio_recorder.py` | Microphone capture | sounddevice |
| `transcriber.py` | Speech-to-text AI | qwen-asr |
| `text_inserter.py` | Clipboard + paste | pyperclip, pyautogui |
| `text_corrector.py` | Custom word corrections | - |

### Storage Module (`flototext/storage/`)

| File | Purpose |
|------|---------|
| `database.py` | SQLite operations, 7-day retention |
| `models.py` | Transcription data model |

### UI Module (`flototext/ui/`)

| File | Purpose | Library |
|------|---------|---------|
| `tray_app.py` | System tray icon | pystray, Pillow |
| `sounds.py` | Audio feedback | winsound |
| `notifications.py` | Toast notifications | win10toast |

## Data Flow

1. **F2 Pressed** → HotkeyManager detects key press
2. **Recording** → AudioRecorder captures 16kHz mono audio
3. **F2 Released** → AudioRecorder returns numpy array
4. **Transcription** → Transcriber processes with Qwen3-ASR
5. **Correction** → TextCorrector applies custom word replacements
6. **Storage** → Database saves transcription
7. **Output** → TextInserter copies to clipboard + Ctrl+V

## Database Schema

```sql
CREATE TABLE transcriptions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    text TEXT NOT NULL,
    language VARCHAR(50) DEFAULT 'French',
    duration_seconds REAL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    word_count INTEGER
);
```

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.10+ |
| ASR Model | Qwen3-ASR-1.7B |
| Deep Learning | PyTorch + CUDA |
| Audio | sounddevice (PortAudio) |
| GUI | pystray (system tray) |
| Database | SQLite3 |
| Hotkeys | pynput |
| Clipboard | pyperclip + pyautogui |

## Memory Usage

| Component | RAM | VRAM |
|-----------|-----|------|
| Python runtime | ~100 MB | - |
| Qwen3-ASR model | ~500 MB | ~3.4 GB |
| Audio buffer | ~10 MB | - |
| **Total** | ~600 MB | ~3.4 GB |
