## Installation Issues

### **"Must run as Administrator"**
**Problem:** Installer fails or VST3 not found
**Solution:** Right-click installer → "Run as administrator"

### **"Hugging Face access denied"**
**Problem:** Cannot download models
**Solution:** 
1. Check approval status for Stable Audio Open
2. Verify token is correct
3. Wait for approval (can take hours)

### **"VST3 not detected in DAW"**
**Problem:** Plugin not showing in DAW
**Solutions:**
1. Check VST3 scan paths in DAW
2. Manually copy to `C:\Program Files\Common Files\VST3\`
3. Rebuild VST with installer
4. Restart DAW after installation

### **"CUDA not detected"**
**Problem:** No GPU acceleration
**Solution:**
1. Update NVIDIA drivers
2. Reinstall CUDA toolkit
3. Check GPU compatibility
4. Fall back to CPU generation (slower)

## Runtime Issues

### **"Server connection failed"**
**Problem:** VST can't connect to server
**Solutions:**
1. Check server is running (green status)
2. Verify URL matches (copy from server GUI)
3. Check firewall/antivirus blocking
4. Try `http://127.0.0.1:8000` instead of localhost

### **"Generation timeout"**
**Problem:** AI generation takes too long/fails
**Solutions:**
1. Try shorter prompts
2. Reduce audio duration
3. Check GPU memory available
4. Restart server
5. Try different model settings

### **"Out of memory" errors**
**Problem:** System runs out of RAM/VRAM
**Solutions:**
1. Close other applications
2. Reduce model precision
3. Use server mode instead of local
4. Add more RAM/upgrade GPU

### **"Audio crackling/dropouts"**
**Problem:** Audio playback issues
**Solutions:**
1. Increase DAW buffer size
2. Reduce system load
3. Check individual outputs setup
4. Update audio drivers

## MIDI Issues

### **"MIDI notes not triggering"**
**Problem:** Samples don't play with MIDI
**Solutions:**
1. Check MIDI input enabled on DAW track
2. Verify note range C3-B3 (60-67)
3. Ensure samples are loaded
4. Check track selection/routing

### **"MIDI Learn not working"**
**Problem:** Controllers won't map to parameters
**Solutions:**
1. Use notes 0-59 or 68-127 (not 60-67)
2. Right-click control first
3. Send clear MIDI signal
4. Check MIDI input active

### **"Timing issues with samples"**
**Problem:** Samples not in sync
**Solutions:**
1. Check DAW sync settings
2. Use server mode for better timing
3. Manually adjust sample start points
4. Consider manual quantization

## Audio Quality Issues

### **"Samples sound distorted"**
**Problem:** Generated audio has artifacts
**Solutions:**
1. Lower generation volume
2. Check for clipping in signal chain
3. Try different prompts
4. Use server mode for higher quality

### **"Samples too short/long"**
**Problem:** Duration doesn't fit musical context
**Solutions:**
1. Adjust duration in server settings
2. Use loop mode for extension
3. Edit samples in DAW
4. Try more specific prompts

## Performance Issues

### **"Plugin uses too much CPU"**
**Problem:** High CPU usage during playback
**Solutions:**
1. Increase DAW buffer size
2. Disable unused tracks
3. Use individual outputs efficiently
4. Optimize system background processes

### **"Slow generation times"**
**Problem:** AI takes too long to generate
**Solutions:**
1. Check GPU utilization
2. Ensure CUDA working properly
3. Close other GPU applications
4. Consider upgrading hardware