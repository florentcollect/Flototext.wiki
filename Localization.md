# Localization

Flototext supports multiple languages for both the user interface and speech recognition.

## Changing Language

### Via Tray Menu

1. Right-click on the Flototext tray icon
2. Select **Language** / **Langue**
3. Choose your language (Français, English, etc.)
4. The change is applied immediately

### What Changes

When you change the language:
- **UI**: All menu labels, notifications, and messages switch to the selected language
- **ASR**: Speech recognition is optimized for the selected language

## Built-in Languages

| Code | Language | ASR Language |
|------|----------|--------------|
| `fr` | Français | French |
| `en` | English | English |

## Adding a New Language

You can add support for any language that Qwen3-ASR supports.

### Step 1: Create the Translation File

Create a new file in `data/locales/` with your language code (e.g., `de.json` for German):

```json
{
  "language_name": "Deutsch",
  "asr_language": "German",
  "menu": {
    "status": "Status: {state}",
    "transcriptions": "Transkriptionen: {count}",
    "copy_last": "Letzte Transkription kopieren",
    "edit_dictionary": "Wörterbuch bearbeiten",
    "sounds": "Töne",
    "notifications": "Benachrichtigungen",
    "mute_recording": "Während Aufnahme stumm",
    "language": "Sprache",
    "quit": "Beenden"
  },
  "states": {
    "loading": "Laden...",
    "ready": "Bereit",
    "recording": "Aufnahme",
    "processing": "Verarbeitung",
    "error": "Fehler"
  },
  "tooltip": {
    "loading": "Modell wird geladen...",
    "ready": "Bereit (F2 drücken zum Aufnehmen)",
    "recording": "Aufnahme läuft...",
    "processing": "Verarbeitung...",
    "error": "Fehler - Protokoll prüfen"
  },
  "notifications": {
    "app_ready": "Anwendung bereit. F2 drücken zum Aufnehmen.",
    "model_loading": "Spracherkennungsmodell wird geladen...",
    "model_loaded": "Modell geladen. Bereit zur Transkription!",
    "recording_too_short": "Aufnahme zu kurz. Bitte länger sprechen.",
    "copied_to_clipboard": "In Zwischenablage kopiert",
    "no_transcription": "Keine Transkription verfügbar",
    "error_title": "Fehler",
    "words_count": "{count} Wörter"
  },
  "errors": {
    "model_not_loaded": "Modell nicht geladen",
    "gpu_oom": "GPU-Speicher voll. Kürzere Aufnahme versuchen.",
    "transcription_error": "Transkriptionsfehler: {error}",
    "cannot_open_dictionary": "Wörterbuch kann nicht geöffnet werden: {error}"
  }
}
```

### Step 2: Set the Correct ASR Language

The `asr_language` field must match one of the languages supported by Qwen3-ASR:

| ASR Language Value | Language |
|-------------------|----------|
| `English` | English |
| `French` | French |
| `German` | German |
| `Spanish` | Spanish |
| `Italian` | Italian |
| `Portuguese` | Portuguese |
| `Dutch` | Dutch |
| `Russian` | Russian |
| `Chinese` | Chinese (Mandarin) |
| `Japanese` | Japanese |
| `Korean` | Korean |
| `Arabic` | Arabic |
| `Hindi` | Hindi |
| `Turkish` | Turkish |
| `Polish` | Polish |
| `Vietnamese` | Vietnamese |
| `Thai` | Thai |
| `Indonesian` | Indonesian |
| ... | (52 languages total) |

### Step 3: Restart Flototext

The new language will appear automatically in the Language menu.

## Translation Keys Reference

### Menu Keys (`menu.*`)

| Key | Description | Variables |
|-----|-------------|-----------|
| `status` | Status line in menu | `{state}` |
| `transcriptions` | Transcription counter | `{count}` |
| `copy_last` | Copy last transcription button | - |
| `edit_dictionary` | Edit dictionary button | - |
| `sounds` | Sounds toggle | - |
| `notifications` | Notifications toggle | - |
| `mute_recording` | Mute during recording toggle | - |
| `language` | Language submenu label | - |
| `quit` | Quit button | - |

### State Keys (`states.*`)

| Key | Description |
|-----|-------------|
| `loading` | Model loading state |
| `ready` | Ready/idle state |
| `recording` | Recording in progress |
| `processing` | Processing transcription |
| `error` | Error state |

### Notification Keys (`notifications.*`)

| Key | Description | Variables |
|-----|-------------|-----------|
| `app_ready` | App startup message | - |
| `model_loading` | Model loading notification | - |
| `model_loaded` | Model loaded notification | - |
| `recording_too_short` | Recording too short warning | - |
| `copied_to_clipboard` | Clipboard copy confirmation | - |
| `no_transcription` | No transcription available | - |
| `error_title` | Error notification title | - |
| `words_count` | Word count display | `{count}` |

### Error Keys (`errors.*`)

| Key | Description | Variables |
|-----|-------------|-----------|
| `model_not_loaded` | Model not loaded error | - |
| `gpu_oom` | GPU out of memory error | - |
| `transcription_error` | Generic transcription error | `{error}` |
| `cannot_open_dictionary` | Dictionary open error | `{error}` |

## Contributing Translations

If you create a translation for a new language, consider contributing it back to the project:

1. Fork the repository
2. Add your `xx.json` file to `data/locales/`
3. Submit a pull request

Your contribution will help other users in your language community!
