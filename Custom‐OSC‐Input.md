@@ -0,0 +1,198 @@
# Custom OSC Input Device Setup

The M1 Orientation Manager supports receiving orientation data via OSC (Open Sound Control) messages, allowing integration with custom tracking systems or other software that can output orientation data.

## Overview

Custom OSC Input allows you to send orientation data from any external source that supports OSC messaging. This is useful for:
- Integration with existing tracking systems
- Custom hardware implementations
- Software-based tracking solutions
- Testing and development purposes

## Connection Type
- **Protocol**: OSC (Open Sound Control)
- **Transport**: UDP Network
- **Default Port**: Configurable (typically 8000-9000 range)

## Setup Instructions

### 1. Network Configuration

Ensure your OSC sender and M1 Orientation Manager are on the same network or have network connectivity.

**Default Settings:**
- **IP Address**: `127.0.0.1` (localhost) or your machine's IP
- **Port**: `8000` (configurable)
- **Protocol**: UDP

### 2. OSC Message Format

The M1 Orientation Manager expects OSC messages in the following formats:

#### Euler Angles (Recommended)
```
/orientation/yaw <float>    # Yaw in degrees (-180 to 180)
/orientation/pitch <float>  # Pitch in degrees (-90 to 90)  
/orientation/roll <float>   # Roll in degrees (-180 to 180)
```

#### Quaternion (Alternative)
```
/orientation/quat <float> <float> <float> <float>  # w, x, y, z
```

### 3. Configuration in M1 Orientation Manager

1. **Launch M1 Orientation Manager**
2. **Select OSC Input Device** from the device list
3. **Configure Network Settings**:
   - Set the listening port (default: 8000)
   - Verify IP address binding
4. **Start Tracking** to begin receiving OSC messages

### 4. Testing Your Setup

You can test OSC input using various tools:

#### Using TouchOSC or similar OSC apps:
- Set destination IP to your computer's IP
- Set port to match M1 Orientation Manager
- Send test messages to `/orientation/yaw`, `/orientation/pitch`, `/orientation/roll`

#### Using command line tools (macOS/Linux):
```bash
# Install oscsend (part of liblo-tools)
brew install liblo  # macOS
sudo apt-get install liblo-tools  # Ubuntu

# Send test orientation data
oscsend localhost 8000 /orientation/yaw f 45.0
oscsend localhost 8000 /orientation/pitch f 10.0
oscsend localhost 8000 /orientation/roll f -5.0
```

#### Using Python with python-osc:
```python
from pythonosc import udp_client

client = udp_client.SimpleUDPClient("127.0.0.1", 8000)

# Send orientation data
client.send_message("/orientation/yaw", 45.0)
client.send_message("/orientation/pitch", 10.0)
client.send_message("/orientation/roll", -5.0)
```

## Advanced Configuration

### Custom OSC Addresses

You can configure custom OSC addresses by modifying the device settings:

```json
{
  "osc_addresses": {
    "yaw": "/custom/yaw",
    "pitch": "/custom/pitch", 
    "roll": "/custom/roll",
    "quaternion": "/custom/quat"
  }
}
```

### Data Rate and Filtering

- **Recommended Rate**: 30-60 Hz for smooth tracking
- **Maximum Rate**: 120 Hz
- **Filtering**: Built-in smoothing available for noisy data

### Coordinate System

The M1 Orientation Manager uses the following coordinate system:
- **Yaw**: Rotation around Y-axis (left/right)
- **Pitch**: Rotation around X-axis (up/down)
- **Roll**: Rotation around Z-axis (tilt)
- **Units**: Degrees for Euler angles, normalized for quaternions

## Troubleshooting

### Common Issues

**No Data Received:**
- Check network connectivity
- Verify port numbers match
- Check firewall settings
- Ensure OSC messages are being sent to correct IP/port

**Jittery or Noisy Data:**
- Enable built-in filtering
- Reduce sending rate from source
- Check for network packet loss

**Incorrect Orientation:**
- Verify coordinate system mapping
- Check angle units (degrees vs radians)
- Ensure proper axis mapping

### Debug Tools

1. **Network Monitoring**: Use Wireshark to monitor OSC traffic
2. **OSC Monitor Apps**: Use tools like OSCScope to verify message format
3. **M1 Debug Mode**: Enable debug logging in M1 Orientation Manager

## Integration Examples

### Max/MSP
```
[udpsend 127.0.0.1 8000]
|
[prepend /orientation/yaw]
|
[45.0(  # Send yaw value
```

### Unity3D
```csharp
using UnityEngine;
using OscJack;

public class OSCOrientationSender : MonoBehaviour 
{
    OscClient client;
    
    void Start() 
    {
        client = new OscClient("127.0.0.1", 8000);
    }
    
    void Update() 
    {
        Vector3 euler = transform.eulerAngles;
        client.Send("/orientation/yaw", euler.y);
        client.Send("/orientation/pitch", euler.x);
        client.Send("/orientation/roll", euler.z);
    }
}
```

### Pure Data
```
[pack f f f]
|
[prepend /orientation]
|
[netsend -u -b 127.0.0.1 8000]
```

## Performance Notes

- OSC input has minimal latency (typically <5ms on local network)
- Network jitter can affect smoothness - use wired connections when possible
- Consider implementing client-side prediction for real-time applications

## Related Documentation

- [M1 Orientation Manager Main Documentation](Home)
- [OSC Client Tool Setup](https://github.com/Mach1Studios/m1-orientationmanager/tree/main/osc_client)
- [Hardware Abstraction Layer](https://github.com/Mach1Studios/m1-orientationmanager/blob/main/Source/HardwareAbstract.h)
No newline at end of file
