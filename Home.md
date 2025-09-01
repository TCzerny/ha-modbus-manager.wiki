# Modbus Manager Wiki

Welcome to the comprehensive documentation for the **Home Assistant Modbus Manager** - a modular, template-based Modbus Manager with predefined device templates for popular energy devices.

## 🚀 What is Modbus Manager?

Modbus Manager is a powerful Home Assistant integration that provides **ready-to-use templates** for popular energy devices. Instead of manually configuring Modbus registers, you simply select a device template and configure the connection.

### Key Benefits

- **🎯 Predefined Templates**: No need to manually configure Modbus registers
- **📊 Aggregate Sensors**: Automatic aggregation across multiple devices
- **🔧 Easy Setup**: Simple configuration through Home Assistant UI
- **📈 Scalable**: Support for multiple devices with automatic grouping
- **🔄 Real-time**: Live monitoring and control of your energy devices

## 🔌 Supported Devices

### ✅ Currently Supported

#### Solar Inverters
- **[Sungrow SHx Series](Sungrow-SHx-Series)** - Complete solar inverter template
  - Battery management, MPPT tracking, grid interaction
  - Calculated sensors for efficiency and power balance
  - Full Modbus register mapping for SH5K, SH10K, SH15K, SH20K models

#### EV Chargers
- **[Compleo eBox Professional](Compleo-eBox-Professional)** - Complete EV charger template
  - 3-phase charging control
  - Current and power monitoring
  - Fallback current settings
  - Cable status and charging control

### 🔮 Future Support

#### SunSpec Standard (Planned)
- **SMA** - Sunny Boy, Tripower, Home Storage
- **Fronius** - GEN24, Tauro
- **Huawei** - Luna, FusionSolar
- **SolarEdge** - HD Wave, StorEdge

#### Other Manufacturers (Planned)
- **Kostal** - Piko, Plenticore
- **Growatt** - MIN, MAX series
- **Victron** - MultiPlus, Quattro

## 🏗️ How It Works

### 1. Device Templates
Each device template includes:
- **Raw Modbus sensors** - Direct register readings
- **Calculated sensors** - Derived values and calculations
- **Controls** - Device control interfaces
- **Binary sensors** - Status indicators
- **Aggregate integration** - Automatic grouping for multi-device setups

### 2. Device-Specific Grouping
All sensors are organized into device-specific groups:
- **PV_** prefix for solar devices (Sungrow)
- **EV_** prefix for EV chargers (Compleo)
- **BAT_** prefix for battery systems (future)
- **GRID_** prefix for grid devices (future)

### 3. Aggregate Sensors
Automatically combine data from multiple devices:
- **Total PV Battery Power** - Sum of all solar battery power
- **Total EV Charging Power** - Sum of all EV charging power
- **Average Efficiency** - Average efficiency across devices
- **Device Count** - Number of active devices

## 🚀 Quick Start

### Installation

1. **Clone Repository**:
   ```bash
   git clone https://github.com/TCzerny/ha-modbus-manager.git
   cd ha-modbus-manager
   ```

2. **Copy to Home Assistant**:
   ```bash
   cp -r custom_components/modbus_manager /path/to/homeassistant/config/custom_components/
   ```

3. **Restart Home Assistant**

4. **Add Integration**: Configuration → Integrations → Add "Modbus Manager"

### Adding Your First Device

1. **Open Home Assistant** → Configuration → Integrations
2. **Click "Add Integration"** → "Modbus Manager"
3. **Select your device template**:
   - **Sungrow SHx Inverter** for solar inverters
   - **Compleo eBox Professional** for EV chargers
4. **Configure connection**:
   - **Host**: Device IP address
   - **Port**: Modbus port (usually 502)
   - **Slave ID**: Modbus slave address
   - **Prefix**: Unique prefix for this device

### Adding Aggregate Hub

1. **Add another integration** → "Modbus Manager"
2. **Select "Modbus Manager Aggregates"**
3. **Choose aggregate sensors** to create
4. **Configure prefix** (e.g., "total" for overall aggregates)

## 📊 Example Setup

### Single Device Setup
```yaml
# One Sungrow inverter
Device: Sungrow SH10K
Prefix: sg1
Sensors: 50+ sensors including battery, solar, grid, load
Controls: Battery settings, grid limits, system modes
```

### Multi-Device Setup
```yaml
# Multiple devices with aggregates
Devices:
  - Sungrow SH10K (prefix: sg1)
  - Sungrow SH15K (prefix: sg2)
  - Compleo eBox (prefix: ebox1)

Aggregates:
  - Total PV Battery Power: sg1 + sg2 battery power
  - Total PV Solar Power: sg1 + sg2 solar power
  - Total EV Charging Power: ebox1 charging power
  - Average Efficiency: (sg1 + sg2 + ebox1) / 3
```

## 📚 Documentation

### Device Templates
- **[Sungrow SHx Series](Sungrow-SHx-Series)** - Solar inverter setup and configuration
- **[Compleo eBox Professional](Compleo-eBox-Professional)** - EV charger setup and configuration

### Features
- **[Aggregate Sensors](Aggregate-Sensors)** - Complete guide to aggregate sensors
- **[Language Policy](Language-Policy)** - English documentation standards

## 🎯 Use Cases

### Home Solar System
- **Monitor** solar generation, battery status, grid interaction
- **Control** battery charging, export limits, system modes
- **Automate** based on solar production, battery levels, grid prices

### EV Charging
- **Monitor** charging power, current, efficiency
- **Control** charging current, fallback settings
- **Automate** charging based on solar production, time-of-use rates

### Energy Management
- **Aggregate** data from multiple devices
- **Optimize** energy flows between solar, battery, grid, loads
- **Monitor** overall system efficiency and performance

## 🔧 Advanced Features

### Template System
- **Modular design** - easy to add new devices
- **Inheritance** - templates can extend base templates
- **Validation** - automatic validation of template structure
- **Versioning** - template versioning for compatibility

### Aggregate System
- **Device-specific grouping** - PV_, EV_, BAT_ prefixes
- **Multiple methods** - sum, average, max, min, count
- **Real-time updates** - automatic recalculation on sensor changes
- **Self-referencing prevention** - aggregates exclude themselves

### Configuration Management
- **Options Flow** - reconfigure devices after setup
- **Template selection** - choose from available templates
- **Prefix management** - unique prefixes for each device
- **Validation** - connection and template validation

## 🚧 Known Limitations

- **Device Support**: Currently limited to Sungrow and Compleo devices
- **Modbus Only**: Only supports Modbus TCP protocol
- **Template-based**: Requires predefined templates (no custom register configuration)
- **Home Assistant**: Requires Home Assistant 2023.8+

## 🔍 Troubleshooting

### Common Issues

#### Installation Problems
- **Integration not found**: Ensure files are in correct directory
- **Import errors**: Check Python dependencies
- **Restart required**: Always restart Home Assistant after installation

#### Connection Issues
- **Cannot connect**: Verify IP address, port, and slave ID
- **Sensors unknown**: Check network connectivity and Modbus settings
- **Slow updates**: Adjust scan intervals and reduce debug logging

#### Aggregate Issues
- **Double counting**: Verify group assignments and self-referencing prevention
- **Missing data**: Check if source sensors are available
- **Wrong values**: Verify group prefixes and sensor availability

### Debug Logging

Enable debug logging for troubleshooting:

```yaml
# configuration.yaml
logger:
  default: info
  logs:
    custom_components.modbus_manager: debug
```

## 🤝 Contributing

### Adding New Device Templates

1. **Fork** the repository
2. **Create device template** in `device_templates/`
3. **Add documentation** in this wiki
4. **Test with real device**
5. **Create Pull Request**

### Template Guidelines

- Use device-specific group prefixes (`PV_`, `EV_`, `BAT_`, etc.)
- Include all relevant sensors and controls
- Add calculated sensors for derived values
- Document register mapping
- Test with real hardware

### Development

- **Python 3.9+** required
- **Home Assistant 2023.8+** target
- **YAML linting** enabled
- **English documentation** required

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/TCzerny/ha-modbus-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/TCzerny/ha-modbus-manager/discussions)
- **Repository**: [GitHub Repository](https://github.com/TCzerny/ha-modbus-manager)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/TCzerny/ha-modbus-manager/blob/main/LICENSE) file for details.

---

**Last Updated**: January 2025  
**Version**: 2.1.0  
**Status**: Stable (Sungrow and Compleo templates implemented)  
**Maintainer**: [TCzerny](https://github.com/TCzerny)
