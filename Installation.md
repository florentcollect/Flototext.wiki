# Installation

## Prerequisites

Before installing Flototext, ensure you have:

- **Windows 10 or 11**
- **Python 3.10+** ([Download](https://www.python.org/downloads/))
- **NVIDIA GPU with CUDA support**
- **~4 GB available VRAM**

## Step-by-Step Installation

### 1. Clone the Repository

```bash
git clone https://github.com/florentcollect/Flototext.git
cd Flototext
```

### 2. Create Virtual Environment (Recommended)

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Install PyTorch with CUDA

```bash
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cu121
```

### 5. Configure Auto-Start (Windows Startup)

To have Flototext start automatically when Windows boots:

**Option A: Using install.bat (Recommended)**
1. Right-click **`install.bat`** → **Run as administrator**
2. This registers Flototext in Windows startup

**Option B: Manual method (if Option A doesn't work)**
1. Open PowerShell
2. Run this command:
```powershell
powershell -ExecutionPolicy Bypass -File "C:\path\to\Flototext\create_shortcut.ps1"
```
(Replace `C:\path\to\Flototext` with your actual Flototext folder path)

**Verify auto-start is configured:**
- Go to **Settings → Apps → Startup**
- Look for **start-flototext.bat** - it should be enabled

This will:
- Configure Flototext to start automatically with Windows
- Register the application in Windows Settings → Apps

## Verify Installation

1. Check the system tray (bottom-right corner)
2. Look for the Flototext icon (green circle when ready)
3. Hold F2 and speak to test

## Uninstallation

Two options:

1. **Windows Settings**: Settings → Apps → Flototext → Uninstall
2. **Manual**: Run `uninstall.bat` as administrator

## First Launch

On first launch, Flototext will:
1. Download the Qwen3-ASR-1.7B model (~3.4 GB)
2. Load the model into GPU memory
3. Display a green icon when ready

The model download happens only once and is cached for future use.
