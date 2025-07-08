## Plugin Interface Overview

### **Generation Section**
- **Prompt Input** - describe what you want ("acid bassline", "ambient pad")
- **Generate Button** - creates AI audio from your prompt
- **Auto-Load Toggle** - automatically loads generated samples
- **Load Sample Button** - manually load generated audio

### **8-Track Sampler**
Each track includes:
- **Waveform Display** - visual representation of loaded audio
- **Play/Stop Controls** - trigger playback
- **MIDI Note Assignment** - C3 to B3 (notes 60-67)
- **Volume/Pan/Pitch Controls** - per-track mixing
- **Mute/Solo Buttons** - track isolation
- **Individual Outputs** - route to separate DAW channels

### **Global Controls**
- **Master Volume/Pan** - overall output control
- **EQ Section** - 3-band equalizer
- **Status Indicator** - shows generation/connection status
- **MIDI Indicator** - displays triggered notes and BPM

### **Stems Separation**
When using server mode, each generated sample can be separated into:
- **Drums** - percussion elements
- **Bass** - low-frequency content  
- **Vocals** - vocal elements
- **Other** - remaining content
- **Guitar/Piano** - (with 6-stem model)

## Core Workflow

### **1. Prompt Writing**
**Effective prompts:**
- "dark techno kick" ✅
- "acid bassline 303 style" ✅  
- "ambient pad evolving" ✅
- "jazz drum break" ✅

**Less effective:**
- "make me a song" ❌
- "something cool" ❌

### **2. Generation Process**
1. **Type your prompt**
2. **Click Generate** - AI processes request
3. **Wait for completion** - status shows progress
4. **Auto-load** (if enabled) or **manually load**
5. **Trigger with MIDI** or play button

### **3. Live Performance**
- **MIDI Notes C3-B3** trigger tracks 1-8
- **Layer multiple tracks** for complex arrangements
- **Use stems** to isolate elements
- **Adjust pitch/timing** for musical fitting

### **4. Track Management**
- **Add Track** - creates new sampler slot
- **Delete Track** - removes selected track
- **Track Selection** - click to select for editing
- **MIDI Learn** - right-click controls for MIDI mapping

## MIDI Integration

### **Sample Triggering**
- **C3 (60)** - Track 1
- **C#3 (61)** - Track 2
- **D3 (62)** - Track 3
- **...continuing chromatically...**
- **B3 (67)** - Track 8

### **MIDI Learn**
**Available for MIDI mapping:**
- Play/Stop controls
- Volume, Pan, Pitch controls
- Mute/Solo buttons
- Generation trigger

**How to MIDI Learn:**
1. **Right-click** any mappable control
2. **Select "Enable MIDI Learn"**
3. **Move/press** your MIDI controller
4. **Control is now mapped**

### **Play Button Behavior**
- **First click** - arms sample to start on next MIDI trigger
- **Second click** - arms sample to stop on next MIDI trigger
- **Stop button** - immediate stop on next MIDI trigger