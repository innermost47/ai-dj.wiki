## Server vs Local Mode

### **Server Mode (Recommended)**
**Advantages:**
- High-quality generation
- Variable duration (up to 30 seconds)
- Stems separation available
- Better timing quantization
- Full feature set

**Requirements:**
- Internet connection
- Hugging Face token
- More system resources

### **Local Mode**
**Advantages:**
- Completely offline
- No server setup
- Instant startup

**Limitations:**
- Fixed 10-second duration
- No stems separation
- Higher RAM usage (16GB+)
- Timing/quantization issues
- Lower audio quality

## Server Configuration

### **Hugging Face Setup**
1. **Create account** at [huggingface.co](https://huggingface.co/)
2. **Request access** to [Stable Audio Open](https://huggingface.co/stabilityai/stable-audio-open-1.0)
3. **Generate token** in HF settings
4. **Enter token** in OBSIDIAN server interface

### **API Key Management**
**Creating API Keys:**
- **Unlimited** - no usage restrictions
- **Credit-based** - set specific limits (e.g., 50 requests)
- **Multiple keys** - different limits per key

**Security:**
- Keys stored in encrypted local database
- No transmission over network (localhost setup)
- Generate new keys anytime

### **Network Configuration**
**Localhost Setup:**
- Server: `http://localhost:8000`
- VST connects to same machine
- No external access

**Network Setup:**
- Change server binding in config
- Use API authentication
- Configure firewall/router as needed

## DAW Integration

### **Basic Setup**
1. **Load VST3** on audio track
2. **Configure server connection**
3. **Set up MIDI input** on same track
4. **Optional:** Enable individual outputs

### **Individual Outputs**
Enable in DAW to route each track separately:
- **Track 1** → DAW Channel 3-4
- **Track 2** → DAW Channel 5-6
- **etc.**

Allows per-track DAW effects and mixing.

### **MIDI Routing**
**Single Track Setup:**
- MIDI and audio on same DAW track
- Simple but limited mixing options

**Multi-Track Setup:**
- MIDI track sends to OBSIDIAN track
- Individual outputs to separate DAW tracks
- Full per-track processing

## Performance Optimization

### **System Requirements**
**For Server Mode:**
- **GPU:** NVIDIA with 8GB+ VRAM (recommended)
- **RAM:** 32GB+ for comfortable operation
- **CPU:** Modern multi-core processor
- **Storage:** SSD for faster model loading

**For Local Mode:**
- **RAM:** 16GB absolute minimum, 32GB+ recommended
- **CPU:** Strong single-core performance
- **Storage:** Models stored in `%APPDATA%\OBSIDIAN-Neural\`

### **Server Performance**
**Generation Speed Factors:**
- GPU memory available
- Prompt complexity
- Audio duration requested
- Other GPU processes

**Optimization Tips:**
- Close other GPU-intensive applications
- Use shorter durations when possible
- Batch generate multiple samples
- Monitor GPU memory usage

