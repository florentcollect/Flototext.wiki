# Troubleshooting

## Common Issues

### Model Won't Load

**Symptoms**: Orange icon stays forever, or error messages about CUDA.

**Solutions**:

1. **Check CUDA installation**:
   ```bash
   python -c "import torch; print(torch.cuda.is_available())"
   ```
   Should print `True`.

2. **Check available VRAM**:
   ```bash
   python -c "import torch; print(torch.cuda.get_device_properties(0).total_memory / 1e9, 'GB')"
   ```
   Need at least 4 GB.

3. **Reinstall PyTorch with CUDA**:
   ```bash
   pip uninstall torch torchaudio
   pip install torch torchaudio --index-url https://download.pytorch.org/whl/cu121
   ```

### No Audio Recording

**Symptoms**: Recording starts but transcription is empty or "Audio too quiet".

**Solutions**:

1. **Check Windows microphone settings**:
   - Settings → System → Sound → Input
   - Ensure correct microphone is selected
   - Test with Voice Recorder app

2. **Check microphone permissions**:
   - Settings → Privacy → Microphone
   - Ensure apps can access microphone

3. **Increase microphone volume**:
   - Right-click speaker icon → Sound settings
   - Input → Device properties → Volume

### Text Doesn't Paste

**Symptoms**: Transcription completes but text doesn't appear.

**Solutions**:

1. **Ensure cursor is in a text field**:
   - Click in a text input area first
   - Cursor should be blinking

2. **Use clipboard manually**:
   - Right-click tray icon → "Copy last transcription"
   - Press Ctrl+V to paste

3. **Check for clipboard conflicts**:
   - Close clipboard managers temporarily
   - Try in Notepad to test

### Application Won't Start

**Symptoms**: Double-clicking start.bat does nothing.

**Solutions**:

1. **Check Python installation**:
   ```bash
   python --version
   ```

2. **Verify dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run manually to see errors**:
   ```bash
   python -m flototext.main
   ```

### High VRAM Usage

**Symptoms**: Other GPU applications crash or slow down.

**Solutions**:

1. **Close other GPU applications** while using Flototext

2. **Use float16 instead of bfloat16** in config:
   ```python
   dtype: str = "float16"
   ```

3. **Consider using smaller model** (when available)

## Getting Help

If issues persist:

1. Check [GitHub Issues](https://github.com/florentcollect/Flototext/issues)
2. Create a new issue with:
   - Windows version
   - GPU model
   - Python version
   - Error messages
