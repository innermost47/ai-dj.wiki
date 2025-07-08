## Installation Options

OBSIDIAN-Neural offers three installation methods depending on your needs:

### 🎯 **Option 1: Beta Testing (Easiest)**
- **No setup required** - just download and use!
- Contact for free API key: `b03caa1n5@mozmail.com`
- Download VST3 from [Releases](https://github.com/innermost47/ai-dj/releases)
- **Limited slots available** (10 total)

### 🔧 **Option 2: Windows Installer (Recommended)**
**Prerequisites:**
1. Get [Stability AI access](https://huggingface.co/stabilityai/stable-audio-open-1.0) on Hugging Face
2. Wait for approval (usually minutes to hours)
3. Run installer as Administrator

**What gets installed automatically:**
- Python 3.10, Git, CMake, Visual Studio Build Tools
- CUDA Toolkit (if NVIDIA GPU detected)
- PyTorch with GPU support
- All dependencies (FastAPI, Stable Audio Tools, etc.)

**Installation Process:**
1. **System Detection** - analyzes hardware (CPU, RAM, GPU)
2. **Prerequisites Check** - installs missing components
3. **Source Download** - clones from GitHub
4. **AI Model Download** - downloads Gemma-3-4B (2.49 GB)
5. **VST Compilation** - builds VST3 plugin
6. **Desktop Shortcuts** - creates server launcher
7. **Performance Benchmark** - tests capabilities

### 📦 **Option 3: Local Models (Offline)**
**Benefits:** Completely offline, no server needed
**Requirements:** 16GB+ RAM, manual model setup
**Limitations:** Fixed 10s duration, no stems separation, timing issues

## First Launch Setup

### 1. **Launch Server Interface**
- Use "OBSIDIAN Server" desktop shortcut
- **First-time wizard** guides you through configuration
- Set up Hugging Face token and API keys

### 2. **Start the Server**
- Click start in the server GUI
- Choose authentication method:
  - **"Yes"** - API authentication (production/network)
  - **"No"** - Development bypass (localhost only)
- Copy the server URL (usually `http://localhost:8000`)

### 3. **Configure VST in DAW**
- Load OBSIDIAN-Neural.vst3 in your DAW
- Paste server URL from server interface
- Add API key if using authentication
- Choose "Server Mode" in plugin settings

### 4. **Test Generation**
- Type a prompt like "techno kick"
- Click Generate
- If successful, you'll see the waveform and can trigger with MIDI

## Quick Workflow Test

1. **Create a new track** in your DAW
2. **Load OBSIDIAN-Neural** on the track
3. **Type "drum loop"** in the prompt field
4. **Click Generate**
5. **Press C3 on your MIDI keyboard** to trigger the sample
6. **Success!** You're ready to jam with AI

