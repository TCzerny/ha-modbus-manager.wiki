# Compleo eBox Professional Template

## Table of Contents

1. [Overview](#overview)
2. [Device Information](#device-information)
3. [🚀 New in Version 0.5.0](#-new-in-version-050)
4. [🔧 Template Features](#-template-features)
5. [🌍 Internationalization](#-internationalization)
6. [🔢 Float Data Types](#-float-data-types)
7. [🔧 Services & Diagnostics](#-services--diagnostics)
8. [📋 Register Mapping](#-register-mapping)
9. [🏗️ Setup Instructions](#-setup-instructions)
10. [📊 Usage Examples](#-usage-examples)
11. [🔧 Advanced Configuration](#-advanced-configuration)
12. [⚠️ Important Notes](#-important-notes)
13. [🔍 Troubleshooting](#-troubleshooting)
14. [📞 Support](#-support)

## Overview

The Compleo eBox Professional template provides comprehensive support for the Compleo eBox Professional EV charger (also known as Innogy eBox). This **production-ready** template includes all sensors, controls, calculated values, and advanced features needed for monitoring and controlling EV charging.

## Device Information

- **Manufacturer**: Compleo
- **Model**: eBox Professional
- **Type**: EV Charger
- **Protocol**: Modbus TCP
- **Features**: 3-phase charging, current control, fallback settings
- **Status**: Production Ready

## 🚀 New in Version 0.5.0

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

### ⚙️ Enhanced Configuration
- **Improved field descriptions** for better user experience
- **Dynamic sensor creation** based on device capabilities
- **Better error handling** and validation

## 🔧 Template Features

### 📊 Sensors

#### Device Information
- **eBox ID**: Device identification string
- **eBox Serial Number**: Device serial number
- **eBox Active Protocol**: Active communication protocol
- **eBox Manufacturer**: Manufacturer information
- **eBox Firmware**: Firmware version with compatibility checks

#### Charging Status
- **eBox Status**: Current charging status with detailed state information
- **eBox Cable Status**: Cable connection status
- **eBox Charging Active**: Binary sensor for active charging
- **eBox Cable Connected**: Binary sensor for cable connection
- **eBox Error Status**: Error status and codes

#### Current Measurements
- **eBox Current Phase 1/2/3**: Real-time current per phase (float32)
- **eBox Total Current**: Calculated total current across all phases (float32)
- **eBox Actual Max Current Phase 1/2/3**: Current maximum current settings (float32)
- **eBox Average Current**: Average current across phases (float32)

#### Power Calculations
- **eBox Charging Power**: Calculated charging power (W) with float32 precision
- **eBox Max Charging Power**: Maximum possible charging power (float32)
- **eBox Charging Efficiency**: Current efficiency percentage (float32)
- **eBox Power Factor**: Power factor measurement (float32)

#### Voltage Measurements
- **eBox Voltage Phase 1/2/3**: Voltage per phase (float32)
- **eBox Average Voltage**: Average voltage across phases (float32)
- **eBox Voltage Imbalance**: Voltage imbalance calculation (float32)

### 🎛️ Controls

#### Current Settings
- **eBox Max Current Phase 1/2/3**: Set maximum current per phase (0-16A, float32)
- **eBox Fallback Max Current Phase 1/2/3**: Set fallback current per phase (float32)
- **eBox Remaining Time Before Fallback**: Time until fallback activation (uint16)

#### Number Controls
- **eBox Set Max Current**: Unified control for setting current on all phases
- **eBox Set Fallback Current**: Unified control for fallback current settings

#### Advanced Controls
- **eBox Charging Mode**: Set charging mode (normal, eco, fast)
- **eBox Load Balancing**: Enable/disable load balancing
- **eBox Emergency Stop**: Emergency stop control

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
        host: "Device IP address"
        port: "Modbus TCP port (usually 502)"
        slave_id: "Modbus slave address"
        prefix: "Unique prefix for this device"
        scan_interval: "Scan interval in seconds"
```

#### German Configuration
```yaml
config:
  step:
    device_config:
      data:
        host: "Geräte-IP-Adresse"
        port: "Modbus TCP-Port (normalerweise 502)"
        slave_id: "Modbus-Slave-Adresse"
        prefix: "Eindeutiges Präfix für dieses Gerät"
        scan_interval: "Scan-Intervall in Sekunden"
```

### Translation Features
- **Automatic language detection** based on Home Assistant locale
- **Fallback to English** if translations are missing
- **Asynchronous loading** to prevent UI blocking
- **Dynamic field updates** based on selected language

## 🔢 Float Data Types

### Supported Formats
- **IEEE 754 32-bit** (float32) - 4 bytes, count=2
- **IEEE 754 64-bit** (float64) - 8 bytes, count=4

### Float Sensor Examples
```yaml
# Current Measurement (float32)
- name: "eBox Current Phase 1"
  unique_id: "ebox_current_phase_1"
  address: 1006
  data_type: "float32"      # 32-bit IEEE 754
  count: 2                   # Auto-assigned
  scale: 0.1
  precision: 2

# Power Calculation (float32)
- name: "eBox Charging Power"
  unique_id: "ebox_charging_power"
  address: 1012
  data_type: "float32"
  count: 2
  scale: 1.0
  precision: 0

# High Precision Voltage (float64)
- name: "eBox High Precision Voltage"
  unique_id: "ebox_high_precision_voltage"
  address: 1020
  data_type: "float64"      # 64-bit IEEE 754
  count: 4                   # Auto-assigned
  scale: 0.001
  precision: 3
```

### Error Handling
- **Invalid float values** are handled gracefully
- **Conversion errors** are logged for debugging
- **Fallback values** provided when conversion fails
- **Range validation** for current and power values

## 🔧 Services & Diagnostics

### Available Services

#### Register Optimization
```yaml
service: modbus_manager_optimize_registers
data:
  device_id: "compleo_ebox_ebox1"
```

#### Performance Monitoring
```yaml
service: modbus_manager_get_performance
data:
  device_id: "compleo_ebox_ebox1"
```

#### Reset Performance Metrics
```yaml
service: modbus_manager_reset_performance
data:
  device_id: "compleo_ebox_ebox1"
```

### Diagnostics Panel Features
- **Comprehensive performance metrics**
- **Success rates and operation tracking**
- **Register optimization statistics**
- **Batch reading analysis**
- **Real-time monitoring data**
- **Connection status monitoring**
- **Charging session statistics**

## 📋 Register Mapping

### Input Registers (Read-Only)

| Register | Name | Data Type | Description | Float Support |
|----------|------|-----------|-------------|---------------|
| 0 | eBox ID | String(25) | Device identification | No |
| 25 | eBox Serial Number | String(25) | Serial number | No |
| 50 | eBox Active Protocol | String(25) | Active protocol | No |
| 100 | eBox Manufacturer | String(25) | Manufacturer info | No |
| 200 | eBox Firmware | String(25) | Firmware version | No |
| 275 | eBox Status | String(25) | Charging status | No |
| 300 | eBox Cable Status | uint16 | Cable connection status | No |
| 1000 | Actual Max Current Phase 1 | float32 | Current max current setting | Yes |
| 1002 | Actual Max Current Phase 2 | float32 | Current max current setting | Yes |
| 1004 | Actual Max Current Phase 3 | float32 | Current max current setting | Yes |
| 1006 | Current Phase 1 | float32 | Real-time current | Yes |
| 1008 | Current Phase 2 | float32 | Real-time current | Yes |
| 1010 | Current Phase 3 | float32 | Real-time current | Yes |
| 1020 | Voltage Phase 1 | float32 | Voltage measurement | Yes |
| 1022 | Voltage Phase 2 | float32 | Voltage measurement | Yes |
| 1024 | Voltage Phase 3 | float32 | Voltage measurement | Yes |

### Holding Registers (Read/Write)

| Register | Name | Data Type | Description | Float Support |
|----------|------|-----------|-------------|---------------|
| 1012 | Max Current Phase 1 | float32 | Set maximum current | Yes |
| 1014 | Max Current Phase 2 | float32 | Set maximum current | Yes |
| 1016 | Max Current Phase 3 | float32 | Set maximum current | Yes |
| 1018 | Fallback Max Current Phase 1 | float32 | Set fallback current | Yes |
| 1020 | Fallback Max Current Phase 2 | float32 | Set fallback current | Yes |
| 1022 | Fallback Max Current Phase 3 | float32 | Set fallback current | Yes |
| 1024 | Remaining Time Before Fallback | uint16 | Fallback timer (minutes) | No |

### Calculated Sensors

| Sensor | Calculation | Data Type | Description |
|--------|-------------|-----------|-------------|
| eBox Total Current | Sum of all phases | float32 | Total current |
| eBox Average Current | Average of all phases | float32 | Average current |
| eBox Charging Power | Current × Voltage × √3 | float32 | Charging power |
| eBox Max Charging Power | Max Current × Voltage × √3 | float32 | Max power |
| eBox Charging Efficiency | (Actual Power / Max Power) × 100 | float32 | Efficiency % |
| eBox Average Voltage | Average of all phases | float32 | Average voltage |
| eBox Voltage Imbalance | Max deviation from average | float32 | Voltage imbalance |

## 🏗️ Setup Instructions

### 1. Add the Template

1. **Open Home Assistant** → Configuration → Integrations
2. **Click "Add Integration"** → "Modbus Manager"
3. **Select "Compleo eBox Professional"** template
4. **Enter device details**:
   - **Host**: IP address of the eBox
   - **Port**: Modbus TCP port (usually 502)
   - **Slave ID**: Modbus slave address
   - **Prefix**: Unique prefix for this device (e.g., "ebox1")

### 2. Configure Device Parameters

#### Basic Configuration
```yaml
# Device Parameters
host: "192.168.1.100"        # eBox IP address
port: 502                    # Modbus TCP port
slave_id: 1                  # Modbus slave address
prefix: "ebox1"              # Unique prefix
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
- **Current sensors** are working correctly
- **Power calculations** are accurate
- **Float sensors** are working correctly
- **Controls are responsive**

## 📊 Usage Examples

### Basic Monitoring Setup
```yaml
# Basic monitoring configuration
prefix: "ebox1"
host: "192.168.1.100"
port: 502
slave_id: 1

# Resulting sensors:
# - ebox1_current_phase_1
# - ebox1_current_phase_2
# - ebox1_current_phase_3
# - ebox1_total_current
# - ebox1_charging_power
# - ebox1_charging_efficiency
```

### Advanced Control Setup
```yaml
# Advanced control configuration
prefix: "ebox1"
host: "192.168.1.100"
port: 502
slave_id: 1

# Available controls:
# - ebox1_max_current_phase_1
# - ebox1_max_current_phase_2
# - ebox1_max_current_phase_3
# - ebox1_fallback_current_phase_1
# - ebox1_fallback_current_phase_2
# - ebox1_fallback_current_phase_3
```

### Performance Optimization
```yaml
# Optimize register reading
service: modbus_manager_optimize_registers
data:
  device_id: "compleo_ebox_ebox1"

# Monitor performance
service: modbus_manager_get_performance
data:
  device_id: "compleo_ebox_ebox1"
```

### Automation Examples
```yaml
# Solar-powered charging automation
automation:
  - alias: "Solar-Powered EV Charging"
    trigger:
      platform: numeric_state
      entity_id: sensor.solar_power
      above: 5000
    action:
      service: number.set_value
      target:
        entity_id: number.ebox1_max_current_phase_1
      data:
        value: 16

# Fallback current automation
automation:
  - alias: "Set Fallback Current"
    trigger:
      platform: time
      at: "22:00:00"
    action:
      service: number.set_value
      target:
        entity_id: number.ebox1_fallback_current_phase_1
      data:
        value: 6
```

## 🔧 Advanced Configuration

### Custom Sensor Configuration
```yaml
# Custom sensor setup
custom_sensors:
  - name: "Custom Charging Efficiency"
    unique_id: "custom_charging_efficiency"
    address: 2000
    data_type: "float32"
    count: 2
    scale: 0.01
    precision: 2
```

### Integration with Aggregate Sensors
```yaml
# Aggregate sensor configuration
aggregate_groups:
  - EV_charging_power
  - EV_current
  - EV_efficiency
  - EV_voltage
```

### Load Balancing Configuration
```yaml
# Load balancing setup
load_balancing:
  enabled: true
  max_total_current: 32
  priority: "solar_first"
  fallback_current: 6
```

### Charging Session Monitoring
```yaml
# Session monitoring
session_monitoring:
  track_sessions: true
  session_timeout: 300
  energy_tracking: true
  cost_calculation: true
```

## ⚠️ Important Notes

### Safety Features
- **Current limits** are enforced by the device
- **Fallback settings** provide safety backup
- **Emergency stop** functionality available
- **Overload protection** built into device

### Network Requirements
- **Stable network connection** required for reliable operation
- **Firewall settings** must allow Modbus TCP traffic
- **Network latency** affects sensor update frequency
- **Connection monitoring** for reliability

### Performance Considerations
- **Scan interval** affects system performance
- **Number of sensors** impacts memory usage
- **Float calculations** require additional processing
- **Real-time monitoring** for optimal performance

### Float Data Type Notes
- **IEEE 754 conversion** may introduce small precision differences
- **Byte order** must match device configuration
- **Invalid values** are handled gracefully with fallbacks
- **Range validation** for safety

### Charging Behavior
- **Current settings** are applied immediately
- **Fallback settings** provide backup operation
- **Load balancing** optimizes charging across phases
- **Efficiency monitoring** tracks charging performance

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
# - Confirm device is powered on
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

#### Charging Control Issues
```yaml
# Verify current settings
# Check fallback configuration
# Monitor device status

# Debug steps:
# - Check device error status
# - Verify cable connection
# - Monitor current limits
# - Check load balancing settings
```

#### Performance Issues
```yaml
# Optimize register reading
service: modbus_manager_optimize_registers
data:
  device_id: "compleo_ebox_ebox1"

# Monitor performance metrics
service: modbus_manager_get_performance
data:
  device_id: "compleo_ebox_ebox1"
```

### Debug Information
```yaml
# Enable debug logging
logger:
  custom_components.modbus_manager: debug

# Check diagnostics panel
# Configuration → Integrations → Modbus Manager → Diagnostics
```

### Error Codes
| Error Code | Description | Solution |
|------------|-------------|----------|
| E001 | Communication error | Check network connection |
| E002 | Invalid register | Verify register mapping |
| E003 | Float conversion error | Check data type settings |
| E004 | Current limit exceeded | Reduce current setting |
| E005 | Device not responding | Check device power and network |

## 📞 Support

### Getting Help
- **Issues**: [GitHub Issues](https://github.com/TCzerny/ha-modbus-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/TCzerny/ha-modbus-manager/discussions)
- **Repository**: [GitHub Repository](https://github.com/TCzerny/ha-modbus-manager)

### Documentation
- **[Home](Home)** - Main documentation
- **[Sungrow SHx Series](Sungrow-SHx-Series)** - Solar inverter template
- **[Aggregate Sensors](Aggregate-Sensors)** - Aggregate sensor configuration

### Version Information
- **Current Version**: 0.5.0
- **Status**: Production Ready
- **Last Updated**: January 2025
- **Maintainer**: [TCzerny](https://github.com/TCzerny)

---

**Template**: Compleo eBox Professional  
**Version**: 0.5.0  
**Status**: Production Ready  
**Compatibility**: Home Assistant 2023.8+
