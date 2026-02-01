# Configuration

## Configuration File

All settings are in `flototext/config.py`.

## Available Settings

### Hotkey Settings

```python
@dataclass
class HotkeyConfig:
    trigger_key: str = "f2"  # Change to any key
```

**Available keys**: f1-f12, ctrl, alt, shift, space, etc.

### Audio Settings

```python
@dataclass
class AudioConfig:
    sample_rate: int = 16000      # Audio sample rate
    channels: int = 1              # Mono audio
    min_duration: float = 0.5      # Minimum recording (seconds)
    max_duration: float = 300.0    # Maximum recording (5 minutes)
```

### Model Settings

```python
@dataclass
class ModelConfig:
    model_name: str = "Qwen/Qwen3-ASR-1.7B"
    device: str = "cuda:0"         # GPU device
    dtype: str = "bfloat16"        # Model precision
    max_new_tokens: int = 512      # Max transcription length
```

### UI Settings

```python
@dataclass
class UIConfig:
    app_name: str = "Flototext"
    language: str = "fr"              # UI and ASR language (fr, en, etc.)
    show_notifications: bool = True   # Windows notifications
    play_sounds: bool = False         # Audio feedback
    mute_during_recording: bool = True # Mute system audio while recording
```

## Changing the Language

The language can be changed in two ways:

### Via Tray Menu (Recommended)

Right-click on the tray icon → **Language** → Select your language

### Via Configuration

1. Open `flototext/config.py`
2. Find `language: str = "fr"`
3. Change to your language code (e.g., `"en"` for English)
4. Restart Flototext

See [[Localization]] for adding new languages.

## Changing the Hotkey

To use a different key (e.g., F3):

1. Open `flototext/config.py`
2. Find `trigger_key: str = "f2"`
3. Change to `trigger_key: str = "f3"`
4. Restart Flototext

## Using a Different GPU

If you have multiple GPUs:

```python
device: str = "cuda:1"  # Use second GPU
```

## Reducing VRAM Usage

For GPUs with less VRAM, try:

```python
dtype: str = "float16"  # Instead of bfloat16
```

## Database Location

Transcriptions are stored in:
```
data/transcriptions.db
```

Transcriptions are automatically deleted after 7 days.
