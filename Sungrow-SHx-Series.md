# Sungrow SHx Series Template

## Table of Contents

1. [Overview](#overview)
2. [Device Information](#device-information)
3. [🚀 New in Version 0.5.0](#-new-in-version-050)
4. [🔧 Template Features](#-template-features)
5. [⚙️ Dynamic Configuration](#-dynamic-configuration)
6. [🌍 Internationalization](#-internationalization)
7. [🔢 Float Data Types](#-float-data-types)
8. [🔧 Services & Diagnostics](#-services--diagnostics)
9. [📋 Register Mapping](#-register-mapping)
10. [🏗️ Setup Instructions](#-setup-instructions)
11. [📊 Usage Examples](#-usage-examples)
12. [🔧 Advanced Configuration](#-advanced-configuration)
13. [⚠️ Important Notes](#-important-notes)
14. [🔍 Troubleshooting](#-troubleshooting)
15. [📞 Support](#-support)

## Overview

The Sungrow SHx Series template provides comprehensive support for Sungrow SHx hybrid inverters. This **production-ready** template includes all sensors, controls, calculated values, and advanced features needed for monitoring and controlling solar energy systems.

## Device Information

- **Manufacturer**: Sungrow
- **Model**: SHx Series (SH5K, SH10K, SH15K, SH20K)
- **Type**: Solar Hybrid Inverter
- **Protocol**: Modbus TCP
- **Features**: Battery management, MPPT tracking, grid interaction, load management
- **Status**: Production Ready

## 🚀 New in Version 0.5.0

### ⚙️ Enhanced Dynamic Configuration
- **Automatic sensor filtering** based on device parameters
- **Phase filtering** (1/3 phases) with intelligent detection
- **MPPT filtering** (1-3 trackers) with automatic exclusion
- **Battery filtering** with comprehensive keyword detection
- **Firmware version compatibility** with sensor replacements
- **Connection type filtering** (LAN/WINET register availability)

### 🌍 Internationalization
- **German and English translations** for all ConfigFlow fields
- **Dynamic field descriptions** loaded from JSON translation files
- **Asynchronous translation loading** to avoid blocking event loop
- **Improved user experience** with localized interface

### 🔢 Float Data Type Support
- **IEEE 754 32-bit** (float32) floating-point conversion
- **IEEE 754 64-bit** (float64) floating-point conversion
- **Automatic count=2 assignment** for float32 data types
- **Byte order handling** for different endianness

### 🔧 Services & Diagnostics
- **Register optimization** service for performance improvement
- **Performance monitoring** with success rates and operation tracking
- **Comprehensive diagnostics panel** via Home Assistant UI
- **Real-time monitoring** and optimization statistics

## 🔧 Template Features

### 📊 Sensors

#### Device Information
- **Device Serial Number**: Device identification
- **Firmware Version**: Current firmware with compatibility checks
- **Device Status**: Operating status with detailed state information

#### Battery Management
- **Battery Level**: State of charge (SOC) with float precision
- **Battery Power**: Charging/discharging power with float32 support
- **Battery Temperature**: Battery temperature monitoring
- **Battery Voltage**: Battery voltage with IEEE 754 conversion
- **Battery Current**: Battery current with automatic scaling

#### Solar Generation
- **MPPT1/2 Power**: Individual MPPT tracker power (dynamic count)
- **Total MPPT Power**: Combined solar generation
- **Total DC Power**: Total DC power output
- **MPPT Voltage**: Individual MPPT voltages
- **MPPT Current**: Individual MPPT currents

#### Grid Interaction
- **Grid Import Power**: Power consumed from grid (float32)
- **Grid Export Power**: Power fed into grid (float32)
- **Net Grid Power**: Net grid interaction
- **Grid Frequency**: Grid frequency monitoring
- **Grid Voltage**: Phase voltages (1/3 phase support)

#### Load Management
- **Load Power**: Total load consumption
- **Phase Power**: Power per phase (dynamic phase support)
- **Load Current**: Current per phase
- **Load Voltage**: Voltage per phase

### 🎛️ Controls

#### Battery Settings
- **Max SOC**: Maximum state of charge (float32)
- **Min SOC**: Minimum state of charge (float32)
- **Reserved SOC**: Reserved SOC for backup
- **Max Charge Power**: Maximum charging power
- **Max Discharge Power**: Maximum discharging power

#### Grid Settings
- **Export Power Limit**: Maximum export power (float32)
- **Export Power Limit Mode**: Export limit mode
- **Grid Connection Mode**: Grid connection settings

#### System Settings
- **EMS Mode**: Energy management mode
- **Load Adjustment Mode**: Load adjustment settings
- **System Mode**: Overall system operation mode

## ⚙️ Dynamic Configuration

### Automatic Sensor Filtering

The Sungrow SHx template automatically filters sensors based on device configuration:

#### Phase Configuration
```yaml
# 1 Phase Configuration
phases: 1
# Excludes: Phase 2/3 power, voltage, current sensors
# Includes: Single phase sensors only

# 3 Phase Configuration  
phases: 3
# Includes: All phase-related sensors
# Full 3-phase monitoring and control
```

#### MPPT Configuration
```yaml
# Single MPPT Configuration
mppt_count: 1
# Excludes: MPPT2 sensors
# Includes: MPPT1 sensors only

# Dual MPPT Configuration
mppt_count: 2
# Includes: MPPT1 and MPPT2 sensors
# Excludes: MPPT3 sensors

# Triple MPPT Configuration
mppt_count: 3
# Includes: All MPPT sensors
# Full MPPT monitoring
```

#### Battery Configuration
```yaml
# Battery Enabled
battery_enabled: true
# Includes: All battery sensors and controls
# Battery management features active

# Battery Disabled
battery_enabled: false
# Excludes: Battery sensors and controls
# Grid-tied operation only
```

#### Connection Type Configuration
```yaml
# LAN Connection
connection_type: "LAN"
# Includes: LAN-specific registers
# Standard Modbus TCP communication

# WINET Connection
connection_type: "WINET"
# Includes: WINET-specific registers
# Wireless network communication
```

### Configuration Example
```yaml
# Complete Sungrow SHx Dynamic Configuration
prefix: "sungrow_inverter"
phases: 3                    # 1 or 3 phases
mppt_count: 2                # 1-3 MPPT trackers
battery_enabled: true        # Battery support
firmware_version: "SAPPHIRE-H_03011.95.01"
connection_type: "LAN"       # LAN or WINET
```

## 🌍 Internationalization

### Supported Languages
- **English** (default)
- **German** (Deutsch)

### Dynamic Field Descriptions
The template provides localized field descriptions for all configuration options:

#### English Configuration
```yaml
config:
  step:
    device_config:
      data:
        phases: "Number of phases (1 or 3)"
        mppt_count: "Number of MPPT trackers"
        battery_enabled: "Battery support enabled"
        firmware_version: "Firmware version"
        connection_type: "Connection type"
```

#### German Configuration
```yaml
config:
  step:
    device_config:
      data:
        phases: "Anzahl Phasen (1 oder 3)"
        mppt_count: "Anzahl MPPT-Tracker"
        battery_enabled: "Batterie-Unterstützung aktiviert"
        firmware_version: "Firmware-Version"
        connection_type: "Verbindungstyp"
```

## 🔢 Float Data Types

### Supported Formats
- **IEEE 754 32-bit** (float32) - 4 bytes, count=2
- **IEEE 754 64-bit** (float64) - 8 bytes, count=4

### Float Sensor Examples
```yaml
# Battery Current (float32)
- name: "Battery Current"
  unique_id: "battery_current"
  address: 5000
  data_type: "float32"      # 32-bit IEEE 754
  count: 2                   # Auto-assigned
  scale: 0.1
  precision: 2

# Grid Power (float32)
- name: "Grid Power"
  unique_id: "grid_power"
  address: 5002
  data_type: "float32"
  count: 2
  scale: 1.0
  precision: 0

# High Precision Measurement (float64)
- name: "High Precision Voltage"
  unique_id: "high_precision_voltage"
  address: 5004
  data_type: "float64"      # 64-bit IEEE 754
  count: 4                   # Auto-assigned
  scale: 0.001
  precision: 3
```

### Error Handling
- **Invalid float values** are handled gracefully
- **Conversion errors** are logged for debugging
- **Fallback values** provided when conversion fails

## 🔧 Services & Diagnostics

### Available Services

#### Register Optimization
```yaml
service: modbus_manager_optimize_registers
data:
  device_id: "sungrow_inverter_sg1"
```

#### Performance Monitoring
```yaml
service: modbus_manager_get_performance
data:
  device_id: "sungrow_inverter_sg1"
```

#### Reset Performance Metrics
```yaml
service: modbus_manager_reset_performance
data:
  device_id: "sungrow_inverter_sg1"
```

### Diagnostics Panel Features
- **Comprehensive performance metrics**
- **Success rates and operation tracking**
- **Register optimization statistics**
- **Batch reading analysis**
- **Real-time monitoring data**
- **Connection status monitoring**

## 📋 Register Mapping

### Key Register Groups

| Group | Description | Sensors | Float Support |
|-------|-------------|---------|---------------|
| `PV_battery_power` | Battery power management | SOC, power, temperature | float32 |
| `PV_mppt_power` | Solar generation | MPPT1/2 power, total power | float32 |
| `PV_grid_power` | Grid interaction | Import/export, net power | float32 |
| `PV_load_power` | Load management | Load power, phase power | float32 |
| `PV_efficiency` | System efficiency | Various efficiency calculations | float32 |

### Dynamic Register Availability

#### Phase-Dependent Registers
```yaml
# 1 Phase Registers
phases: 1
available_registers:
  - Grid Voltage Phase 1
  - Grid Current Phase 1
  - Load Power Phase 1

# 3 Phase Registers
phases: 3
available_registers:
  - Grid Voltage Phase 1/2/3
  - Grid Current Phase 1/2/3
  - Load Power Phase 1/2/3
  - Phase Power Balance
```

#### MPPT-Dependent Registers
```yaml
# MPPT1 Only
mppt_count: 1
available_registers:
  - MPPT1 Power
  - MPPT1 Voltage
  - MPPT1 Current

# MPPT1 + MPPT2
mppt_count: 2
available_registers:
  - MPPT1 Power/Voltage/Current
  - MPPT2 Power/Voltage/Current
  - Total MPPT Power
```

## 🏗️ Setup Instructions

### 1. Add the Template

1. **Open Home Assistant** → Configuration → Integrations
2. **Click "Add Integration"** → "Modbus Manager"
3. **Select "Sungrow SHx Inverter"** template
4. **Enter device details**:
   - **Host**: IP address of the inverter
   - **Port**: Modbus TCP port (usually 502)
   - **Slave ID**: Modbus slave address
   - **Prefix**: Unique prefix for this device (e.g., "sg1")

### 2. Configure Device Parameters

#### Basic Configuration
```yaml
# Device Parameters
phases: 3                    # Number of phases
mppt_count: 2                # Number of MPPT trackers
battery_enabled: true        # Battery support
firmware_version: "SAPPHIRE-H_03011.95.01"
connection_type: "LAN"       # Connection type
```

#### Advanced Configuration
```yaml
# Advanced Settings
scan_interval: 30            # Scan interval in seconds
timeout: 10                  # Connection timeout
retries: 3                   # Retry attempts
```

### 3. Verify Configuration

After setup, verify that:
- **Sensors are created** based on your configuration
- **Phase sensors** match your phase count
- **MPPT sensors** match your tracker count
- **Battery sensors** are present if enabled
- **Float sensors** are working correctly

## 📊 Usage Examples

### Basic Monitoring Setup
```yaml
# Basic monitoring configuration
prefix: "sg1"
phases: 3
mppt_count: 2
battery_enabled: true
connection_type: "LAN"

# Resulting sensors:
# - sg1_battery_level
# - sg1_battery_power
# - sg1_mppt1_power
# - sg1_mppt2_power
# - sg1_grid_power
# - sg1_load_power
```

### Advanced Control Setup
```yaml
# Advanced control configuration
prefix: "sg1"
phases: 3
mppt_count: 2
battery_enabled: true
firmware_version: "SAPPHIRE-H_03011.95.01"

# Available controls:
# - sg1_max_soc
# - sg1_min_soc
# - sg1_export_power_limit
# - sg1_ems_mode
```

### Performance Optimization
```yaml
# Optimize register reading
service: modbus_manager_optimize_registers
data:
  device_id: "sungrow_inverter_sg1"

# Monitor performance
service: modbus_manager_get_performance
data:
  device_id: "sungrow_inverter_sg1"
```

## 🔧 Advanced Configuration

### Custom Sensor Configuration
```yaml
# Custom sensor setup
custom_sensors:
  - name: "Custom Battery Efficiency"
    unique_id: "custom_battery_efficiency"
    address: 6000
    data_type: "float32"
    count: 2
    scale: 0.01
    precision: 2
```

### Integration with Aggregate Sensors
```yaml
# Aggregate sensor configuration
aggregate_groups:
  - PV_battery_power
  - PV_mppt_power
  - PV_grid_power
  - PV_load_power
  - PV_efficiency
```

### Automation Examples
```yaml
# Battery optimization automation
automation:
  - alias: "Optimize Battery Charging"
    trigger:
      platform: numeric_state
      entity_id: sensor.sg1_battery_level
      below: 20
    action:
      service: number.set_value
      target:
        entity_id: number.sg1_max_soc
      data:
        value: 100
```

## ⚠️ Important Notes

### Firmware Compatibility
- **Check firmware version** before enabling advanced features
- **Some sensors** may not be available in older firmware versions
- **Battery features** require specific firmware versions

### Network Requirements
- **Stable network connection** required for reliable operation
- **Firewall settings** must allow Modbus TCP traffic
- **Network latency** affects sensor update frequency

### Performance Considerations
- **Scan interval** affects system performance
- **Number of sensors** impacts memory usage
- **Float calculations** require additional processing

### Float Data Type Notes
- **IEEE 754 conversion** may introduce small precision differences
- **Byte order** must match device configuration
- **Invalid values** are handled gracefully with fallbacks

## 🔍 Troubleshooting

### Common Issues

#### Connection Problems
```yaml
# Check network connectivity
ping: [device_ip_address]

# Verify Modbus port
telnet: [device_ip_address]:502

# Check firewall settings
# Allow port 502 for Modbus TCP
```

#### Sensor Issues
```yaml
# Verify sensor creation
# Check Home Assistant logs for errors
# Ensure device parameters are correct

# Common solutions:
# - Restart Home Assistant
# - Check device IP address
# - Verify Modbus slave ID
# - Confirm firmware version
```

#### Float Conversion Issues
```yaml
# Check byte order configuration
# Verify data type settings
# Monitor conversion errors in logs

# Debug steps:
# - Check raw register values
# - Verify IEEE 754 conversion
# - Test with known values
```

#### Performance Issues
```yaml
# Optimize register reading
service: modbus_manager_optimize_registers
data:
  device_id: "sungrow_inverter_sg1"

# Monitor performance metrics
service: modbus_manager_get_performance
data:
  device_id: "sungrow_inverter_sg1"
```

### Debug Information
```yaml
# Enable debug logging
logger:
  custom_components.modbus_manager: debug

# Check diagnostics panel
# Configuration → Integrations → Modbus Manager → Diagnostics
```

## 📞 Support

### Getting Help
- **Issues**: [GitHub Issues](https://github.com/TCzerny/ha-modbus-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/TCzerny/ha-modbus-manager/discussions)
- **Repository**: [GitHub Repository](https://github.com/TCzerny/ha-modbus-manager)

### Documentation
- **[Home](Home)** - Main documentation
- **[Aggregate Sensors](Aggregate-Sensors)** - Aggregate sensor configuration
- **[Compleo eBox Professional](Compleo-eBox-Professional)** - EV charger template

### Version Information
- **Current Version**: 0.5.0
- **Status**: Production Ready
- **Last Updated**: January 2025
- **Maintainer**: [TCzerny](https://github.com/TCzerny)

---

**Template**: Sungrow SHx Series  
**Version**: 0.5.0  
**Status**: Production Ready  
**Compatibility**: Home Assistant 2023.8+