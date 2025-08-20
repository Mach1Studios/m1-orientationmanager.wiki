@@ -0,0 +1,348 @@
# MetaWear/mBientLab IMU Device Setup

MetaWear devices by mBientLab are compact, wireless IMU sensors that connect via Bluetooth Low Energy (BLE). They offer excellent battery life  for head tracking applications.

## Device Information

- **Manufacturer**: [mBientLab](https://mbientlab.com/)
- **Connection Type**: Bluetooth Low Energy (BLE)
- **Battery Life**: 2-12 weeks (depending on usage)
- **Range**: Up to 10 meters (33 feet)

## Supported Models

| Model | Features | Best For |
|-------|----------|----------|
| MetaMotion R/RL | 9-axis IMU, Environmental sensors | General head tracking |
| MetaMotion C | 9-axis IMU, Coin cell battery | Lightweight applications |
| MetaMotion S | 9-axis IMU, Rechargeable battery | Extended use sessions |

## Setup Instructions

### Device Preparation

1. **Battery Installation** (if required):
   - Ensure secure connection
   - LED should briefly flash to indicate power

2. **Charging** (rechargeable models):
   - Connect USB cable to charge
   - Red LED indicates charging, green indicates full charge
   - Initial charge recommended before first use

### Pairing Process

#### Enable Pairing Mode
1. **Power On**: Press and hold the button for 3 seconds
2. **Pairing Mode**: LED will blink blue rapidly
3. **Timeout**: Device will exit pairing mode after 30 seconds if not connected

### M1 Orientation Manager Configuration

  **Launch M1 Orientation Manager**
  
  **Device Discovery**:
   - Click "Refresh Devices" to scan for BLE devices
   - MetaWear devices will appear with their MAC address
   - Device names typically show as "MetaWear" followed by identifier

  **Connection**:
   - Select your MetaWear device from the list
   - Click "Connect" to establish BLE connection
   - Status LED on device will show solid blue when connected

### Calibration and Setup

#### Initial Calibration

  **Zero Position**:
   - Position your head in the desired center orientation
   - Click "Recenter" to set reference point
   - This can be repeated anytime during use

## Usage Tips

### Best Practices

1. **Mounting**:
   - Use provided adhesive mounts or clips
   - Ensure secure attachment to prevent movement
   - Orient device consistently for repeatable results

2. **Battery Management**:
   - Monitor battery level in M1 Orientation Manager
   - Replace/charge when battery drops below 20%
   - Remove battery for long-term storage

3. **Range Optimization**:
   - Keep within 5 meters for best performance
   - Avoid obstacles between device and computer
   - Minimize interference from other 2.4GHz devices

4. **Calibration**:
   - Recalibrate magnetometer when changing locations
   - Perform figure-8 calibration away from metal objects
   - Recenter position as needed during sessions

## Support Resources

- **Manufacturer**: [mBientLab Support](https://mbientlab.com/support/)
- **Documentation**: [MetaWear Documentation](https://mbientlab.com/docs/)
- **SDK**: [MetaWear SDK](https://github.com/mbientlab/MetaWear-SDK-Cpp)
- **M1 Support**: [GitHub Issues](https://github.com/Mach1Studios/m1-orientationmanager/issues)

## Related Documentation

- [M1 Orientation Manager Home](Home)
- [BLE Hardware Implementation](https://github.com/Mach1Studios/m1-orientationmanager/blob/main/Source/HardwareBLE.h)
- [MetaWear Interface Code](https://github.com/Mach1Studios/m1-orientationmanager/blob/main/Source/Devices/MetaWearInterface.h)
