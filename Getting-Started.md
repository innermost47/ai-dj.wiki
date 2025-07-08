## Installation Options

OBSIDIAN-Neural offers three installation methods depending on your needs:

### 🎯 **Option 1: Beta Testing (Easiest)**
- **No setup required** - just download and use!
- Contact for free API key: `b03caa1n5@mozmail.com`
- Download VST3 from [[Releases](https://github.com/innermost47/ai-dj/releases)](https://github.com/innermost47/ai-dj/releases)
- **Limited slots available** (10 total)

### 🔧 **Option 2: Build from Source (Recommended)**

**Prerequisites:**
1. **Python 3.10+** installed from [[python.org](https://python.org/)](https://python.org)
2. Get [[Stability AI access](https://huggingface.co/stabilityai/stable-audio-open-1.0)](https://huggingface.co/stabilityai/stable-audio-open-1.0) on Hugging Face
3. Wait for approval (usually minutes to hours)

**Installation Steps:**

**🪟 Windows:**
```bash
# Download the Python installer from releases
python OBSIDIAN-Neural-Installer.py

# Alternative: Clone and build
git clone https://github.com/innermost47/ai-dj.git
cd ai-dj
python installer.py
```

**🍎 macOS:**
```bash
# Download from releases
# OBSIDIAN-Neural-Installer-macOS.dmg (recommended)
# OR OBSIDIAN-Neural-Installer-macOS.pkg (system-wide)

# Alternative: Use the executable
chmod +x OBSIDIAN-Neural-Installer-macOS
./OBSIDIAN-Neural-Installer-macOS
```

**🐧 Linux:**
```bash
# Download from releases
chmod +x OBSIDIAN-Neural-Installer-Linux
./OBSIDIAN-Neural-Installer-Linux

# Alternative: Build from source
git clone https://github.com/innermost47/ai-dj.git
cd ai-dj
python installer.py
```

**What gets installed automatically:**
- Virtual environment with all Python dependencies
- PyTorch with GPU support (CUDA/ROCm/MPS auto-detected)
- AI models (Gemma-3-4B, 2.49 GB)
- VST3 compilation (optional)
- Desktop shortcuts for server interface

**Installation Locations:**

**🪟 Windows:**
- **Main project**: `C:\ProgramData\OBSIDIAN-Neural\` (Admin) or `%USERPROFILE%\OBSIDIAN-Neural\` (User)
- **VST3 plugin**: `C:\Program Files\Common Files\VST3\` (Admin) or `%APPDATA%\VST3\` (User)
- **Configuration**: `%USERPROFILE%\.obsidian_neural\config.db`
- **Desktop shortcut**: `%USERPROFILE%\Desktop\OBSIDIAN-Neural Server.lnk`

**🍎 macOS:**
- **Main project**: `/Applications/OBSIDIAN-Neural/` or `~/OBSIDIAN-Neural/`
- **VST3 plugin**: `/Library/Audio/Plug-Ins/VST3/` or `~/Library/Audio/Plug-Ins/VST3/`
- **Configuration**: `~/Library/Application Support/OBSIDIAN-Neural/config.db`

**🐧 Linux:**
- **Main project**: `/opt/OBSIDIAN-Neural/` or `~/OBSIDIAN-Neural/`
- **VST3 plugin**: `~/.vst3/` or `/usr/lib/vst3/`
- **Configuration**: `~/.config/obsidian-neural/config.db`

**Installation Process:**
1. **System Detection** - analyzes hardware (CPU, RAM, GPU)
2. **Virtual Environment** - creates isolated Python environment
3. **Dependencies** - installs PyTorch, FastAPI, Stable Audio Tools, etc.
4. **Source Download** - clones from GitHub (if needed)
5. **AI Model Download** - downloads Gemma-3-4B (2.49 GB)
6. **VST Setup** - builds or downloads VST3 plugin
7. **Desktop Shortcuts** - creates GUI launcher
8. **Performance Benchmark** - tests capabilities (optional)

### 📦 **Option 3: Local Models (Offline)**
**Benefits:** Completely offline, no server needed
**Requirements:** 16GB+ RAM, manual model setup
**Limitations:** Fixed 10s duration, no stems separation, timing issues

---

## First Launch Setup

### 1. **Launch Server Interface**
- **Windows**: Use "OBSIDIAN-Neural Server" desktop shortcut
- **macOS/Linux**: Use desktop shortcut or run executable from bin/
- **Alternative**: Navigate to installation folder and run `python server_interface.py`
- **First-time wizard** guides you through configuration

### 2. **Configure Settings**
- **Hugging Face Token**: Enter your approved token (with built-in verification)
- **API Keys**: Generate keys with credit limits or unlimited access
- **Model Path**: Usually auto-configured
- **Server Settings**: Host/port configuration

### 3. **Start the Server**
- Click "🎵 Start Server" in the GUI interface
- Choose authentication method:
  - **"Yes"** - Use API authentication (for production/network access)
  - **"No"** - Development bypass (for localhost/testing)
- **Server URL** will be displayed (usually `http://localhost:8000`)
- Copy-paste the URL for VST configuration

### 4. **Configure VST in DAW**
- Download VST3 from [[Releases](https://github.com/innermost47/ai-dj/releases)](https://github.com/innermost47/ai-dj/releases) if not built
- Load OBSIDIAN-Neural.vst3 in your DAW
- Paste server URL from server interface
- Add API key if using authentication
- Choose "Server Mode" in plugin settings

### 5. **Test Generation**
- Type a prompt like "techno kick"
- Click Generate
- If successful, you'll see the waveform and can trigger with MIDI

---

## Quick Workflow Test

1. **Create a new track** in your DAW
2. **Load OBSIDIAN-Neural** on the track  
3. **Type "drum loop"** in the prompt field
4. **Click Generate**
5. **Press C3 on your MIDI keyboard** to trigger the sample
6. **Success!** You're ready to jam with AI

---

## Uninstallation

### 🪟 **Windows Complete Removal:**

**🔧 Easy Method - Use installer:**
```bash
# Re-run the installer with uninstall option (if available)
python OBSIDIAN-Neural-Installer.py --uninstall
```

**🗑️ Manual Method:**
1. **Delete main project**:
   - `C:\ProgramData\OBSIDIAN-Neural\` (Admin install)
   - OR `%USERPROFILE%\OBSIDIAN-Neural\` (User install)

2. **Remove VST3 plugin**:
   - `C:\Program Files\Common Files\VST3\OBSIDIAN-Neural.vst3` (Admin)
   - OR `%APPDATA%\VST3\OBSIDIAN-Neural.vst3` (User)

3. **Delete configuration**:
   - `%USERPROFILE%\.obsidian_neural\` (entire folder)

4. **Remove desktop shortcut**:
   - `%USERPROFILE%\Desktop\OBSIDIAN-Neural Server.lnk`

5. **Optional - Remove Python** (if installed only for OBSIDIAN):
   - Windows Settings → Apps → Python 3.x → Uninstall

### 🍎 **macOS Complete Removal:**

1. **Delete main project**:
   - `/Applications/OBSIDIAN-Neural/` or `~/OBSIDIAN-Neural/`

2. **Remove VST3 plugin**:
   - `/Library/Audio/Plug-Ins/VST3/OBSIDIAN-Neural.vst3`
   - `~/Library/Audio/Plug-Ins/VST3/OBSIDIAN-Neural.vst3`

3. **Delete configuration**:
   - `~/Library/Application Support/OBSIDIAN-Neural/`

4. **Remove desktop shortcut**:
   - `~/Desktop/OBSIDIAN-Neural Server.command`

### 🐧 **Linux Complete Removal:**

1. **Delete main project**:
   - `sudo rm -rf /opt/OBSIDIAN-Neural/` or `rm -rf ~/OBSIDIAN-Neural/`

2. **Remove VST3 plugin**:
   - `rm -rf ~/.vst3/OBSIDIAN-Neural.vst3`
   - `sudo rm -rf /usr/lib/vst3/OBSIDIAN-Neural.vst3`

3. **Delete configuration**:
   - `rm -rf ~/.config/obsidian-neural/`

4. **Remove desktop shortcut**:
   - `rm ~/Desktop/obsidian-neural-server.desktop`

### 🧹 **Deep Clean (All Platforms):**

**Remove AI models** (saves ~3GB):
- **Windows**: `%USERPROFILE%\.cache\huggingface\hub\`
- **macOS/Linux**: `~/.cache/huggingface/hub/`

**Remove Python packages** (if no longer needed):
```bash
pip uninstall torch torchvision torchaudio stable-audio-tools
pip uninstall fastapi uvicorn llama-cpp-python
# + all other OBSIDIAN-Neural related packages
```

---

## Troubleshooting

**Windows Users:**
- **Python not found?** Install Python 3.10+ from python.org first
- **Installation fails?** Try running Command Prompt as Administrator
- **GUI doesn't start?** Check that the desktop shortcut points to the right installation folder
- **Can't find project?** Look in `C:\ProgramData\OBSIDIAN-Neural\` (Admin) or `%USERPROFILE%\OBSIDIAN-Neural\` (User)

**All Platforms:**
- **No Hugging Face access?** You must be approved for Stable Audio Open first
- **Server won't start?** Check the logs tab in the server interface
- **VST not working?** Verify server is running and URL is correct
- **Generation fails?** Verify Hugging Face token is valid and has model access

**Build from Source Benefits:**
- Complete control over installation
- No antivirus false positives
- Easy updates with `git pull`
- Transparent process - you see exactly what's installed
- Easy uninstallation - just delete the folder

---

## 🎛️ **VST3 Downloads**

Pre-compiled VST3 plugins available for all platforms:

- **Windows**: `OBSIDIAN-Neural-Windows-VST3.zip`
- **macOS**: `OBSIDIAN-Neural-macOS-VST3.zip`  
- **Linux**: `OBSIDIAN-Neural-Linux-VST3.tar.gz`

**VST3 Installation locations:**
- **Windows**: `C:\Program Files\Common Files\VST3\` (system) or `%APPDATA%\VST3\` (user)
- **macOS**: `~/Library/Audio/Plug-Ins/VST3/` (user) or `/Library/Audio/Plug-Ins/VST3/` (system)
- **Linux**: `~/.vst3/` (user) or `/usr/lib/vst3/` (system)