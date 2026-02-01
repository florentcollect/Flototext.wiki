# Usage

## Basic Usage

### Recording and Transcribing

1. **Position your cursor** where you want the text to appear
2. **Press and hold F2** to start recording
3. **Speak** clearly into your microphone
4. **Release F2** to stop recording and transcribe

The transcribed text will automatically be pasted at your cursor position.

## System Tray Icon

The tray icon (bottom-right corner) shows the current state:

| Color | State | Description |
|-------|-------|-------------|
| 🟠 Orange | Loading | Model is loading into GPU |
| 🟢 Green | Ready | Ready to record |
| 🔴 Red | Recording | Currently recording audio |
| 🟡 Yellow | Processing | Transcribing audio |
| ⚪ Gray | Error | An error occurred |

## Tray Menu Options

Right-click the tray icon to access:

- **Copy last transcription**: Copy your last transcription to clipboard (useful if you were in the wrong window)
- **Edit dictionary**: Open the custom words dictionary for corrections
- **Sounds**: Toggle audio feedback on/off
- **Notifications**: Toggle Windows notifications on/off
- **Mute during recording**: Toggle auto-mute of system audio while recording
- **Quit**: Close Flototext

## Auto-Mute Feature

When enabled (default), system audio is automatically muted while recording. This prevents:
- Notification sounds from interfering with your voice
- Music or video playback from being transcribed
- Other background sounds from affecting quality

Audio is automatically restored when you release F2.

## Custom Dictionary

If certain words are frequently misrecognized (technical terms, names, etc.), you can create custom corrections.

### Setting Up

1. Right-click tray icon → **Edit dictionary**
2. Add corrections in JSON format:

```json
{
  "corrections": {
    "clode": "Claude",
    "anthropique": "Anthropic",
    "pie torche": "PyTorch"
  }
}
```

3. Save the file - corrections are applied immediately

### How It Works

- **Keys**: What the ASR outputs (case-insensitive)
- **Values**: The correct spelling you want
- Corrections preserve capitalization when possible

## Supported Languages

Flototext supports **52 languages** including:

- English
- French
- German
- Spanish
- Chinese (Mandarin)
- Japanese
- Korean
- Arabic
- Portuguese
- Italian
- Russian
- And many more...

The model automatically detects the spoken language.

## Tips for Best Results

1. **Speak clearly** at a normal pace
2. **Use a good microphone** - built-in laptop mics work but external mics are better
3. **Minimize background noise**
4. **Wait for the green icon** before recording
5. **Keep recordings under 5 minutes** for best performance

## Keyboard Shortcut

| Key | Action |
|-----|--------|
| F2 (hold) | Start recording |
| F2 (release) | Stop and transcribe |

The hotkey can be changed in the configuration file.
