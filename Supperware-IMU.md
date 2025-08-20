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
- **Latency**: <5ms typical
- **Update Rate**: Up to 100Hz

## Setup Instructions

### Physical Connection

1. **Connect the Device**:
   - Connect the Supperware IMU to your computer using the provided USB cable
   - The device should be recognized as a MIDI device by your operating system

2. **Device Placement**:
   - Mount the device securely to your headphones or head-mounted display
   - Ensure the device orientation matches the intended coordinate system
   - Avoid placing near strong magnetic fields

### Driver Installation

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

### Calibration

  **Zero Position**:
   - Position your head in the desired "center" orientation
   - Click "Zero Position" to set the reference point
   - This can be repeated anytime during use

#### Chirality Setting
What side of your head is the USB charge port of the Supperware device mounted.
- **Right Ear Chirality**: Default setting for most users
- **Left Ear Chirality**: Use if device is mounted on left side
- Configure in device settings based on your mounting preference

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
- Perform compass calibration with supperware provided software
- Check for magnetic interference
- Ensure secure mounting
- Verify USB connection stability

**High Latency:**
- Use direct USB connection (avoid hubs)

**Drift Over Time:**
- Recalibrate compass periodically
- Check mounting stability
- Avoid temperature extremes
- Reset zero position as needed

## Support Resources

- **Manufacturer Support**: [Supperware Support](https://supperware.co.uk/support)
- **M1 Support**: [GitHub Issues](https://github.com/Mach1Studios/m1-orientationmanager/issues)
