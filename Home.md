# Modbus Manager Wiki

Welcome to the comprehensive documentation for the **Home Assistant Modbus Manager** - a modular, template-based Modbus Manager with predefined device templates for popular energy devices.

## Table of Contents

1. [What is Modbus Manager?](#what-is-modbus-manager)
2. [Predefined Templates](#predefined-templates)
   - [Template Structure](#template-structure)
   - [Device-Specific Grouping](#device-specific-grouping)
   - [Sungrow SHx Series Example](#sungrow-shx-series-example)
   - [Compleo eBox Professional Example](#compleo-ebox-professional-example)
3. [Aggregate Sensors](#aggregate-sensors)
   - [What are Aggregate Sensors?](#what-are-aggregate-sensors)
   - [How to Use Aggregate Sensors](#how-to-use-aggregate-sensors)
   - [Example Aggregate Setup](#example-aggregate-setup)
4. [Future Development](#future-development)
   - [SunSpec Standard Support](#sunspec-standard-support)
   - [Other Planned Standards](#other-planned-standards)
5. [Quick Start Guide](#quick-start-guide)
   - [Installation](#installation)
   - [Adding Your First Device](#adding-your-first-device)
   - [Adding Aggregate Hub](#adding-aggregate-hub)
6. [Documentation](#documentation)
7. [Use Cases](#use-cases)
8. [Known Limitations](#known-limitations)
9. [Support](#support)
10. [License](#license)

## What is Modbus Manager?

Modbus Manager is a powerful Home Assistant integration that provides **ready-to-use templates** for popular energy devices. Instead of manually configuring Modbus registers, you simply select a device template and configure the connection.

### Key Benefits

- **🎯 Predefined Templates**: No need to manually configure Modbus registers
- **📊 Aggregate Sensors**: Automatic aggregation across multiple devices
- **🔧 Easy Setup**: Simple configuration through Home Assistant UI
- **📈 Scalable**: Support for multiple devices with automatic grouping
- **🔄 Real-time**: Live monitoring and control of your energy devices

## Predefined Templates

Modbus Manager uses predefined templates to simplify device configuration. Each template contains all necessary Modbus register mappings, sensor definitions, and control interfaces for specific devices.

### Template Structure

Each device template includes:

- **📊 Raw Modbus Sensors**: Direct register readings from the device
- **🧮 Calculated Sensors**: Derived values and calculations (efficiency, power balance, etc.)
- **🎛️ Controls**: Device control interfaces (settings, modes, limits)
- **🔍 Binary Sensors**: Status indicators and alarms
- **📈 Aggregate Integration**: Automatic grouping for multi-device setups
- **🏷️ Device Grouping**: Organized sensor groups with consistent prefixes

### Device-Specific Grouping

All sensors are organized into device-specific groups:
- **PV_** prefix for solar devices (Sungrow)
- **EV_** prefix for EV chargers (Compleo)
- **BAT_** prefix for battery systems (future)
- **GRID_** prefix for grid devices (future)

### Sungrow SHx Series Example

The **[Sungrow SHx Series](Sungrow-SHx-Series)** template provides comprehensive support for Sungrow hybrid inverters:

- **Device Models**: SH5K, SH10K, SH15K, SH20K
- **Features**: Battery management, MPPT tracking, grid interaction, load management
- **Sensors**: 50+ sensors including battery SOC, solar generation, grid interaction
- **Controls**: Battery settings, grid limits, system modes
- **Groups**: PV_battery_power, PV_mppt_power, PV_grid_power, PV_load_power

### Compleo eBox Professional Example

The **[Compleo eBox Professional](Compleo-eBox-Professional)** template provides complete EV charger support:

- **Device Models**: Compleo eBox Professional, Innogy eBox
- **Features**: 3-phase charging control, current monitoring, fallback settings
- **Sensors**: Charging power, current per phase, efficiency calculations
- **Controls**: Current settings, fallback current, charging control
- **Groups**: EV_charging_power, EV_current, EV_efficiency

## Aggregate Sensors

Aggregate sensors allow you to combine values from multiple Modbus Manager devices and create higher-level statistics. This is particularly useful for solar installations with multiple inverters, battery storage systems, or other energy devices.

### What are Aggregate Sensors?

Aggregate sensors collect data from all sensors with the same `group` property and calculate:
- **Sum**: Addition of all values (total power, total current)
- **Average**: Arithmetic mean (average efficiency, average temperature)
- **Maximum**: Highest value (peak power, maximum temperature)
- **Minimum**: Lowest value (minimum voltage, minimum efficiency)
- **Count**: Number of devices/sensors (active device count)

### How to Use Aggregate Sensors

1. **Create Aggregate Hub**: Add "Modbus Manager Aggregates" integration
2. **Select Groups**: Choose which sensor groups to aggregate
3. **Configure Methods**: Select calculation methods (sum, average, max, min, count)
4. **Set Prefix**: Define unique prefix for aggregate sensors

### Example Aggregate Setup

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
  - Device Count: Number of active devices
```

For detailed information, see the **[Aggregate Sensors Documentation](Aggregate-Sensors)**.

## Future Development

### SunSpec Standard Support

The Modbus Manager is planned to support the **SunSpec standard**, which will enable support for a wide range of solar inverters and energy devices:

#### Planned SunSpec Devices
- **SMA** - Sunny Boy, Tripower, Home Storage
- **Fronius** - GEN24, Tauro
- **Huawei** - Luna, FusionSolar
- **SolarEdge** - HD Wave, StorEdge

#### Benefits of SunSpec
- **Standardized Interface**: Common register mapping across manufacturers
- **Wider Device Support**: Support for hundreds of devices
- **Future-Proof**: Industry standard for renewable energy devices
- **Simplified Development**: Reduced template development time

### Other Planned Standards

#### Additional Manufacturers
- **Kostal** - Piko, Plenticore series
- **Growatt** - MIN, MAX series
- **Victron** - MultiPlus, Quattro
- **Sofar** - Solar inverters and battery systems

#### Advanced Features
- **Custom Template Editor**: GUI for creating custom templates
- **Template Marketplace**: Community-shared templates
- **Advanced Analytics**: Historical data analysis and reporting
- **Cloud Integration**: Optional cloud-based monitoring and control

## Quick Start Guide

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

## Documentation

### Device Templates
- **[Sungrow SHx Series](Sungrow-SHx-Series)** - Solar inverter setup and configuration
- **[Compleo eBox Professional](Compleo-eBox-Professional)** - EV charger setup and configuration

### Features
- **[Aggregate Sensors](Aggregate-Sensors)** - Complete guide to aggregate sensors

### Related Documentation
- **[Home](Home)** - Main documentation and overview
- **[Sungrow SHx Series](Sungrow-SHx-Series)** - Solar inverter template
- **[Compleo eBox Professional](Compleo-eBox-Professional)** - EV charger template
- **[Aggregate Sensors](Aggregate-Sensors)** - Aggregate sensor configuration

## Use Cases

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

## Known Limitations

- **Device Support**: Currently limited to Sungrow and Compleo devices
- **Modbus Only**: Only supports Modbus TCP protocol
- **Template-based**: Requires predefined templates (no custom register configuration)
- **Home Assistant**: Requires Home Assistant 2023.8+

## Support

- **Issues**: [GitHub Issues](https://github.com/TCzerny/ha-modbus-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/TCzerny/ha-modbus-manager/discussions)
- **Repository**: [GitHub Repository](https://github.com/TCzerny/ha-modbus-manager)

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/TCzerny/ha-modbus-manager/blob/main/LICENSE) file for details.

---

**Last Updated**: January 2025  
**Version**: 2.1.0  
**Status**: Stable (Sungrow and Compleo templates implemented)  
**Maintainer**: [TCzerny](https://github.com/TCzerny)
