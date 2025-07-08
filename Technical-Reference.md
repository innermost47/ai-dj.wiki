## System Specifications

### **Supported Platforms**
- **Windows:** 10/11 (64-bit) - Primary support
- **Linux:** Ubuntu 18.04+ (experimental)
- **macOS:** 10.15+ (experimental)

### **Plugin Formats**
- **VST3** - Primary format
- **Future:** AU, CLAP support planned

### **DAW Compatibility**
**Tested DAWs:**
- Ableton Live
- FL Studio  
- Reaper
- Studio One
- Cubase/Nuendo
- Logic Pro (macOS)

### **Hardware Requirements**

**Minimum (Local Mode):**
- RAM: 16GB DDR4
- CPU: Intel i5-8400 / AMD Ryzen 5 2600
- Storage: 10GB free space
- GPU: Integrated graphics (limited performance)

**Recommended (Server Mode):**
- RAM: 32GB+ DDR4
- CPU: Intel i7-10700K / AMD Ryzen 7 3700X
- GPU: NVIDIA RTX 3070 / RTX 4060 (8GB+ VRAM)
- Storage: 50GB+ SSD space

**Professional (Multiple Instances):**
- RAM: 64GB+ DDR4/DDR5
- CPU: Intel i9-12900K / AMD Ryzen 9 5900X
- GPU: NVIDIA RTX 4080 / RTX 4090 (16GB+ VRAM)
- Storage: 100GB+ NVMe SSD

## Audio Specifications

### **Generation Parameters**
- **Sample Rate:** 44.1kHz
- **Bit Depth:** 16-bit (internal 32-bit float processing)
- **Duration:** 10-30 seconds (server mode), 10s fixed (local mode)
- **Channels:** Stereo
- **Format:** WAV (uncompressed)

### **Latency Specifications**
- **Plugin Latency:** <10ms (playback)
- **Generation Time:** 2-30 seconds (depends on hardware/duration)
- **Network Latency:** <100ms (local server)
- **Total Response Time:** 2-30 seconds (generation dependent)

### **Stems Separation**
**Available Stems:**
- **4-stem model:** drums, bass, vocals, other
- **6-stem model:** drums, bass, vocals, other, guitar, piano

**Separation Quality:**
- **Technology:** DEMUCS neural separation
- **Accuracy:** 85-95% depending on source material
- **Processing Time:** 2-5 seconds additional

Perfect ! Je vois que tu as une API plus sophistiquée que ce que j'avais documenté. Je vais mettre à jour la section **Technical Reference** avec les vrais paramètres de l'API.

## API Reference

### **Server Endpoints**
**Base URL:** `http://localhost:8000/api/v1`

#### **POST /generate**
Generate an AI audio loop with advanced parameters.

**Request Body:**
```json
{
    "prompt": "dark techno kick",
    "bpm": 126.0,
    "key": "C minor",
    "measures": 4,
    "preferred_stems": ["drums", "bass"],
    "generation_duration": 6.0,
    "sample_rate": 48000.0
}
```

**Parameters:**
- **`prompt`** (string, required) - Text description of desired audio
- **`bpm`** (float, required) - Tempo in beats per minute
- **`key`** (string, optional) - Musical key (e.g., "C minor", "A major")
- **`measures`** (integer, optional, default: 4) - Number of musical measures
- **`preferred_stems`** (array, optional) - Stems to extract: `["drums", "bass", "vocals", "other", "guitar", "piano"]`
- **`generation_duration`** (float, optional, default: 6.0) - Audio length in seconds (6.0-30.0)
- **`sample_rate`** (float, optional, default: 48000.0) - Audio sample rate in Hz

**Response Headers:**
```
X-Duration: 6.4
X-BPM: 126.0
X-Key: C minor
X-Stems-Used: drums,bass
X-Credits-Remaining: unlimited
X-Key-Expires: 2025-12-31
```

**Response:** WAV audio data (binary)

#### **POST /verify_key**
Verify API key validity.

**Headers:** `X-API-Key: your-api-key`

**Response:**
```json
{
    "status": "valid",
    "message": "API Key valid"
}
```

### **VST Plugin API Integration**

The VST plugin creates requests using the `LoopRequest` structure:

```cpp
struct LoopRequest {
    juce::String prompt;
    float generationDuration;    // 6.0-30.0 seconds
    float bpm;                   // Tempo
    juce::String key;           // Musical key
    std::vector<juce::String> preferredStems;
};
```

**Example API call from plugin:**
```cpp
DjIaClient::LoopRequest request;
request.prompt = "acid bassline";
request.bpm = 128.0f;
request.key = "C minor";
request.generationDuration = 8.0f;
request.preferredStems = {"bass", "other"};

auto response = client.generateLoop(request, 48000.0, 30000);
```

### **Advanced Parameters**

#### **Musical Key Support**
**Supported formats:**
- Major keys: `"C major"`, `"F# major"`, `"Bb major"`
- Minor keys: `"A minor"`, `"C# minor"`, `"Eb minor"`
- **Auto-detection:** Leave empty for AI to choose appropriate key

#### **Stems Separation**
**Available stems depend on model:**
- **4-stem model:** `["drums", "bass", "vocals", "other"]`
- **6-stem model:** `["drums", "bass", "vocals", "other", "guitar", "piano"]`

**Stems behavior:**
- Multiple stems are combined into final output
- Empty array = no stems separation (faster generation)
- Stems are processed after initial generation (adds 2-5 seconds)

#### **Generation Duration**
**Server mode:** 6.0-30.0 seconds (configurable)
**Local mode:** Fixed 10.0 seconds

**Performance impact:**
- Longer duration = longer generation time
- Memory usage scales with duration
- Recommended: 6-12 seconds for live performance

#### **Sample Rate**
**Supported rates:** 44100, 48000, 96000 Hz
**Recommended:** 48000 Hz (best quality/performance balance)
**Note:** Higher sample rates increase memory usage and generation time

### **Error Responses**

All errors return HTTP status codes with JSON:

```json
{
    "error_code": "CREDITS_EXHAUSTED",
    "message": "No generation credits remaining. You have used 50/50 generations.",
    "status_code": 403
}
```

**Common error codes:**
- `INVALID_PROMPT` (400) - Prompt too short or empty
- `CREDITS_EXHAUSTED` (403) - API key credits used up
- `API_KEY_EXPIRED` (403) - API key past expiration date
- `GPU_UNAVAILABLE` (503) - Server resources unavailable
- `SERVER_ERROR` (500) - Internal generation error

### **Rate Limiting & Credits**

**API Key Types:**
- **Unlimited:** No usage restrictions
- **Credit-based:** Specific generation limits (e.g., 50 requests)

**Credit consumption:** 1 credit per generation request

**Monitoring usage:**
- Check `X-Credits-Remaining` header in responses
- Use `/verify_key` endpoint for current status

## File Formats and Locations

### **Configuration Files**
**Windows:**
- Config DB: `%USERPROFILE%\.obsidian_neural\config.db`
- Models: `%USERPROFILE%\.huggingface\hub\`
- Local Models: `%APPDATA%\OBSIDIAN-Neural\stable-audio\`

**Linux:**
- Config: `~/.obsidian_neural/config.db`
- Models: `~/.cache/huggingface/hub/`

**macOS:**
- Config: `~/Library/Application Support/OBSIDIAN-Neural/`
- Models: `~/.cache/huggingface/hub/`

### **Session Files**
**Format:** JSON with embedded audio data
**Location:** User-specified
**Contents:**
- Track configurations
- Generated audio samples
- MIDI mappings
- Effect settings

## Known Limitations

### **Current Limitations**
- **Windows primary:** Linux/macOS experimental
- **English prompts only:** Other languages may work but not optimized
- **Internet required:** For server mode and model downloads
- **GPU memory:** Large VRAM requirements for best performance
- **Model licensing:** Requires Hugging Face approval

### **Technical Constraints**
- **Maximum tracks:** 8 
- **MIDI range:** C3-B3 reserved for samples
- **Audio format:** WAV only
- **Mono prompts:** No stereo-specific generation
- **Real-time:** Not real-time generation (2-30s delay)