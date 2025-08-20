@@ -0,0 +1,242 @@
# Supperware IMU Device Setup

The Supperware IMU is a professional-grade head tracking device that connects via MIDI over USB. It provides high-precision orientation data for spatial audio applications.

## Overview

The Supperware IMU is designed specifically for spatial audio applications and offers:
- High-precision 9-axis IMU sensor
- Low-latency MIDI communication
- Built-in compass calibration
- Professional build quality
- USB connectivity

## Device Information

- **Manufacturer**: [Supperware](https://supperware.co.uk/)
- **Connection Type**: MIDI over USB
- **Supported Platforms**: macOS, Windows, Linux
- **Latency**: <5ms typical
- **Update Rate**: Up to 100Hz

## Hardware Requirements

### System Requirements
- **USB Port**: USB 2.0 or higher
- **Operating System**: 
  - macOS 10.15+ (Catalina and later)
  - Windows 10/11
  - Linux (Ubuntu 18.04+)

### Included Components
- Supperware IMU device
- USB cable
- Mounting accessories (varies by model)
- Quick start guide

## Setup Instructions

### 1. Physical Connection

1. **Connect the Device**:
   - Connect the Supperware IMU to your computer using the provided USB cable
   - The device should be recognized as a MIDI device by your operating system

2. **Device Placement**:
   - Mount the device securely to your headphones or head-mounted display
   - Ensure the device orientation matches the intended coordinate system
   - Avoid placing near strong magnetic fields

### 2. Driver Installation

#### macOS
- No additional drivers required
- The device appears as a MIDI device in Audio MIDI Setup
- Verify in **Applications > Utilities > Audio MIDI Setup**

#### Windows
- Install the latest MIDI drivers if not automatically detected
- Check **Device Manager > Sound, video and game controllers**
- The device should appear as "Supperware IMU" or similar

#### Linux
- Ensure ALSA MIDI support is installed:
  ```bash
  sudo apt-get install alsa-utils
  ```
- Verify device detection:
  ```bash
  aconnect -l
  ```

### 3. M1 Orientation Manager Configuration

1. **Launch M1 Orientation Manager**
2. **Device Selection**:
   - The Supperware IMU should appear in the device list
   - Select "Supperware IMU" from available devices
3. **Connection**:
   - Click "Connect" to establish communication
   - The device LED should indicate successful connection

### 4. Calibration

#### Initial Setup Calibration
1. **Compass Calibration**:
   - Click "Calibrate Compass" in the M1 Orientation Manager
   - Slowly rotate the device in all directions for 30 seconds
   - This establishes magnetic north reference

2. **Zero Position**:
   - Position your head in the desired "center" orientation
   - Click "Zero Position" to set the reference point
   - This can be repeated anytime during use

#### Chirality Setting
- **Right Ear Chirality**: Default setting for most users
- **Left Ear Chirality**: Use if device is mounted on left side
- Configure in device settings based on your mounting preference

## Configuration Options

### MIDI Settings
- **MIDI Channel**: Typically channel 1 (configurable)
- **Data Format**: Quaternion or Euler angles
- **Update Rate**: 30-100Hz (adjustable)

### Coordinate System
The Supperware IMU uses the following coordinate system:
- **Yaw**: Rotation around vertical axis (left/right)
- **Pitch**: Rotation around lateral axis (up/down)  
- **Roll**: Rotation around longitudinal axis (tilt)

### Advanced Settings
```json
{
  "supperware": {
    "midi_channel": 1,
    "update_rate": 60,
    "chirality": "right",
    "compass_calibration": true,
    "smoothing_factor": 0.1
  }
}
```

## Usage Tips

### Best Practices
1. **Mounting**: Ensure secure, rigid mounting to avoid vibration
2. **Calibration**: Recalibrate compass if you change locations significantly
3. **Zero Position**: Set zero position while seated in your normal listening position
4. **Environment**: Avoid strong magnetic fields (speakers, monitors)

### Performance Optimization
- **Update Rate**: Use 60Hz for most applications, 100Hz for critical timing
- **Smoothing**: Enable light smoothing for noisy environments
- **Latency**: Minimize USB hub usage for lowest latency

## Troubleshooting

### Common Issues

**Device Not Detected:**
- Check USB cable connection
- Try different USB port
- Restart M1 Orientation Manager
- Check MIDI device list in system settings

**Erratic Orientation Data:**
- Perform compass calibration
- Check for magnetic interference
- Ensure secure mounting
- Verify USB connection stability

**High Latency:**
- Use direct USB connection (avoid hubs)
- Close unnecessary MIDI applications
- Check system audio buffer settings
- Reduce update rate if needed

**Drift Over Time:**
- Recalibrate compass periodically
- Check mounting stability
- Avoid temperature extremes
- Reset zero position as needed

### Debug Information

Enable debug mode in M1 Orientation Manager to see:
- MIDI message traffic
- Connection status
- Calibration state
- Performance metrics

### LED Status Indicators

| LED Pattern | Status | Action |
|-------------|--------|---------|
| Solid Green | Connected & Tracking | Normal operation |
| Blinking Green | Connecting | Wait for solid green |
| Red | Error/Disconnected | Check connection |
| Blue | Calibration Mode | Follow calibration procedure |

## Integration Examples

### DAW Integration
Most DAWs can receive MIDI data directly from the Supperware IMU:

#### Reaper
1. Add new MIDI track
2. Set input to "Supperware IMU"
3. Record or monitor MIDI CC data
4. Map to spatial audio parameters

#### Pro Tools
1. Create Instrument track
2. Set MIDI input to Supperware device
3. Use MIDI Learn for parameter mapping

### Custom Applications
The device sends standard MIDI CC messages that can be mapped to any parameter:
- **CC 1**: Yaw rotation
- **CC 2**: Pitch rotation  
- **CC 3**: Roll rotation

## Maintenance

### Regular Maintenance
- **Clean Contacts**: Periodically clean USB connector
- **Firmware Updates**: Check Supperware website for updates
- **Calibration**: Recalibrate monthly or when moving locations

### Storage
- Store in protective case when not in use
- Avoid extreme temperatures
- Keep away from strong magnets

## Technical Specifications

| Specification | Value |
|---------------|-------|
| Sensor Type | 9-axis IMU (3-axis gyro, 3-axis accel, 3-axis mag) |
| Resolution | 16-bit |
| Update Rate | 1-100 Hz |
| Latency | <5ms |
| Power | USB bus powered |
| Dimensions | Varies by model |
| Weight | ~50g typical |
| Operating Temp | 0°C to 50°C |

## Support Resources

- **Manufacturer Support**: [Supperware Support](https://supperware.co.uk/support)
- **Documentation**: Device manual and technical specifications
- **Community**: Spatial audio forums and user groups
- **M1 Support**: [GitHub Issues](https://github.com/Mach1Studios/m1-orientationmanager/issues)

## Related Documentation

- [M1 Orientation Manager Home](Home)
- [Hardware Abstraction Layer](https://github.com/Mach1Studios/m1-orientationmanager/blob/main/Source/HardwareAbstract.h)
- [Supperware Interface Implementation](https://github.com/Mach1Studios/m1-orientationmanager/blob/main/Source/Devices/SupperwareInterface.h)
No newline at end of file
