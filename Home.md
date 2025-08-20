@@ -0,0 +1,61 @@
# M1 Orientation Manager - Supported IMU Devices

Welcome to the M1 Orientation Manager Wiki! This documentation provides comprehensive setup and configuration instructions for all supported IMU devices.

## Overview

The M1 Orientation Manager is an external orientation device manager and utility designed to aggregate different head tracking methods. It supports various IMU devices through different connection types including Serial, BLE, OSC, and Camera interfaces.

## Supported Devices

| Device | Connection Type | Status | Wiki Page |
|--------|----------------|---------|-----------|
| [Custom Input OSC](Custom-OSC-Input) | OSC | ✅ Stable | [Setup Guide](Custom-OSC-Input) |
| [Supperware IMU](Supperware-IMU) | MIDI/USB | ✅ Stable | [Setup Guide](Supperware-IMU) |
| [MetaWear/mBientLab IMUs](MetaWear-IMU) | BLE | ✅ Stable | [Setup Guide](MetaWear-IMU) |
| [Waves Nx Tracker IMU](Waves-Nx-Tracker) | BLE | ✅ Stable | [Setup Guide](Waves-Nx-Tracker) |
| [M1 IMU](M1-IMU) | Serial/USB | ✅ Stable | [Setup Guide](M1-IMU) |
| [WitMotion IMUs](WitMotion-IMU) | Serial/USB | 🚧 Work in Progress | [Setup Guide](WitMotion-IMU) |

## Quick Start

1. **Build the Application**: Follow the [build instructions](https://github.com/Mach1Studios/m1-orientationmanager#setup) in the main README
2. **Choose Your Device**: Select your IMU device from the supported list above
3. **Follow Device Setup**: Click on the setup guide for your specific device
4. **Test Connection**: Use the OSC client tool to verify your device is working

## Hardware Requirements

### Supported Platforms
- **macOS**: 10.15+ (Catalina and later)
- **Windows**: Windows 10/11
- **Linux**: Ubuntu 18.04+ (limited support)

### Connection Types
- **BLE (Bluetooth Low Energy)**: For MetaWear and Waves Nx devices
- **Serial/USB**: For M1 IMU and WitMotion devices  
- **MIDI/USB**: For Supperware devices
- **OSC (Network)**: For custom OSC input devices

## Architecture

The M1 Orientation Manager uses a modular architecture:

- **Hardware Abstraction Layer**: Common interface for all device types
- **Device Implementations**: Specific drivers for each supported device
- **Data Transmission Types**: Serial, BLE, OSC, Camera interfaces
- **OSC Client Tool**: Example application for testing and integration

## Getting Help

- **Issues**: Report bugs or request new device support on [GitHub Issues](https://github.com/Mach1Studios/m1-orientationmanager/issues)
- **Documentation**: Additional technical details in the [Source](https://github.com/Mach1Studios/m1-orientationmanager/tree/main/Source) directory
- **OSC Tool**: See the [OSC Client documentation](https://github.com/Mach1Studios/m1-orientationmanager/tree/main/osc_client) for integration examples

## Contributing

We welcome contributions for new device support! Please feel free to open an issue with device details if you'd like support for a specific IMU device not currently listed.

---

*This documentation is for the M1 Orientation Manager project by [Mach1](https://www.mach1.tech/)*
No newline at end of file
