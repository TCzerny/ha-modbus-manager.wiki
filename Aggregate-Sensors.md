# Aggregate Sensors Documentation

## Table of Contents

1. [Overview](#overview)
2. [🚀 New in Version 0.5.0](#-new-in-version-050)
3. [What are Aggregate Sensors?](#what-are-aggregate-sensors)
4. [🌍 Internationalization](#-internationalization)
5. [🔢 Float Data Types](#-float-data-types)
6. [🔧 Services & Diagnostics](#-services--diagnostics)
7. [🏗️ Setup and Configuration](#-setup-and-configuration)
8. [📊 Available Aggregate Groups](#available-aggregate-groups)
9. [📋 Example Configuration](#-example-configuration)
10. [⚙️ Template Configuration](#-template-configuration)
11. [📊 Usage Examples](#-usage-examples)
12. [🔧 Advanced Configuration](#-advanced-configuration)
13. [⚠️ Important Notes](#-important-notes)
14. [🔍 Troubleshooting](#-troubleshooting)
15. [📞 Support](#-support)

## Overview

Aggregate sensors allow you to combine values from multiple Modbus Manager devices and create higher-level statistics. This **production-ready** feature is particularly useful for solar installations with multiple inverters, battery storage systems, or other energy devices.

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
- **Enhanced aggregate calculations** with float precision

## What are Aggregate Sensors?

Aggregate sensors collect data from all sensors with the same `group` property and calculate:
- **Sum**: Addition of all values (total power, total current)
- **Average**: Arithmetic mean (average efficiency, average temperature)
- **Maximum**: Highest value (peak power, maximum temperature)
- **Minimum**: Lowest value (minimum voltage, minimum efficiency)
- **Count**: Number of devices/sensors (active device count)

### Key Benefits
- **📊 Unified View**: Combine data from multiple devices
- **📈 Performance Monitoring**: Track overall system performance
- **🔍 Trend Analysis**: Identify patterns across devices
- **⚡ Real-time Aggregation**: Live updates from all devices
- **🎯 Float Precision**: High-precision calculations with IEEE 754 support

## 🌍 Internationalization

### Supported Languages
- **English** (default)
- **German** (Deutsch)

### Dynamic Field Descriptions
The aggregate system provides localized field descriptions for all configuration options:

#### English Configuration
```yaml
config:
  step:
    aggregate_config:
      data:
        prefix: "Unique prefix for aggregate sensors"
        selected_aggregates: "Select aggregate sensors to create"
        scan_interval: "Scan interval in seconds"
```

#### German Configuration
```yaml
config:
  step:
    aggregate_config:
      data:
        prefix: "Eindeutiges Präfix für Aggregat-Sensoren"
        selected_aggregates: "Aggregat-Sensoren auswählen"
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

### Float Aggregate Examples
```yaml
# Float32 Aggregate Sensor
- name: "Total Battery Power"
  unique_id: "total_battery_power"
  group: "battery_power"
  calculation: "sum"
  data_type: "float32"
  precision: 2

# Float64 High Precision Aggregate
- name: "Average Voltage"
  unique_id: "average_voltage"
  group: "voltage"
  calculation: "average"
  data_type: "float64"
  precision: 3
```

### Error Handling
- **Invalid float values** are handled gracefully
- **Conversion errors** are logged for debugging
- **Fallback values** provided when conversion fails
- **Range validation** for aggregate calculations

## 🔧 Services & Diagnostics

### Available Services

#### Aggregate Optimization
```yaml
service: modbus_manager_optimize_registers
data:
  device_id: "modbus_manager_aggregates_total"
```

#### Performance Monitoring
```yaml
service: modbus_manager_get_performance
data:
  device_id: "modbus_manager_aggregates_total"
```

#### Reset Performance Metrics
```yaml
service: modbus_manager_reset_performance
data:
  device_id: "modbus_manager_aggregates_total"
```

### Diagnostics Panel Features
- **Comprehensive performance metrics**
- **Success rates and operation tracking**
- **Register optimization statistics**
- **Batch reading analysis**
- **Real-time monitoring data**
- **Aggregate calculation statistics**
- **Device participation tracking**

## 🏗️ Setup and Configuration

### 1. Create Aggregate Hub

1. **Open Home Assistant** → Configuration → Integrations
2. **Click "Add Integration"** → "Modbus Manager"
3. **Select "Modbus Manager Aggregates"** template
4. **Enter prefix** (e.g., "total" for overall aggregates)
5. **Select aggregate sensors** (see available options below)

### 2. Available Aggregate Groups

#### 🔋 Battery Aggregates
- **`battery_power`**: Total battery power (charging + discharging)
- **`battery_charging`**: Charging power only
- **`battery_discharging`**: Discharging power only
- **`battery_level`**: Average battery level (SOC)
- **`battery_temperature`**: Average battery temperature

#### ⚡ Solar Aggregates
- **`mppt_power`**: MPPT power (Solar Power)
- **`total_dc_power`**: Total DC power
- **`solar_efficiency`**: Average solar efficiency
- **`mppt_voltage`**: Average MPPT voltage
- **`mppt_current`**: Average MPPT current

#### 🔌 Grid Aggregates
- **`grid_power`**: Net grid power
- **`grid_import`**: Grid import (consumption)
- **`grid_export`**: Grid export (feed-in)
- **`grid_frequency`**: Average grid frequency
- **`grid_voltage`**: Average grid voltage

#### 🏠 Load Aggregates
- **`load_power`**: Load power
- **`power_measurement`**: Power measurement
- **`power_balance`**: Power balance
- **`phase_power`**: Phase power
- **`meter_power`**: Meter power

#### ⚡ EV Charging Aggregates
- **`ev_charging_power`**: EV charging power
- **`ev_current`**: EV charging current
- **`ev_efficiency`**: EV charging efficiency
- **`ev_voltage`**: EV charging voltage

#### 📊 Efficiency Aggregates
- **`efficiency`**: Average efficiency
- **`system_efficiency`**: Overall system efficiency
- **`charging_efficiency`**: Average charging efficiency

#### 🔢 Device Aggregates
- **`device_count`**: Number of devices
- **`active_devices`**: Number of active devices
- **`device_status`**: Device status summary

### 3. Post-Configuration

Aggregate hubs can be reconfigured later via the Options Flow:

1. **Integrations** → **Modbus Manager** → **Aggregates Hub** → **Options**
2. **Select/deselect aggregate sensors**
3. **Save changes**

## 📊 Available Aggregate Groups

### Detailed Group Descriptions

#### Battery Management Groups
```yaml
# Battery Power Management
battery_power:
  description: "Total battery power across all devices"
  calculation: "sum"
  unit: "W"
  float_support: true

battery_charging:
  description: "Total battery charging power"
  calculation: "sum"
  unit: "W"
  float_support: true

battery_discharging:
  description: "Total battery discharging power"
  calculation: "sum"
  unit: "W"
  float_support: true

battery_level:
  description: "Average battery state of charge"
  calculation: "average"
  unit: "%"
  float_support: true
```

#### Solar Generation Groups
```yaml
# Solar Power Generation
mppt_power:
  description: "Total MPPT power from all devices"
  calculation: "sum"
  unit: "W"
  float_support: true

total_dc_power:
  description: "Total DC power output"
  calculation: "sum"
  unit: "W"
  float_support: true

solar_efficiency:
  description: "Average solar conversion efficiency"
  calculation: "average"
  unit: "%"
  float_support: true
```

#### Grid Interaction Groups
```yaml
# Grid Power Management
grid_power:
  description: "Net grid power interaction"
  calculation: "sum"
  unit: "W"
  float_support: true

grid_import:
  description: "Total power imported from grid"
  calculation: "sum"
  unit: "W"
  float_support: true

grid_export:
  description: "Total power exported to grid"
  calculation: "sum"
  unit: "W"
  float_support: true
```

## 📋 Example Configuration

### Sungrow Inverter Setup

```yaml
# Example for two SG1 and SG2 inverters
# SG1: Prefix "sg1"
# SG2: Prefix "sg2"

# Aggregate Hub: Prefix "total"
# Selected aggregates:
- Total Battery Power Sum
- Total Solar Power Sum  
- Total Grid Export Power Sum
- Total Load Power Sum
- Average Efficiency
- Device Count Count
```

### Resulting Sensors

After configuration, the following sensors are created:

```yaml
# Generated Aggregate Sensors
sensor.total_battery_power_sum:
  friendly_name: "Total Battery Power"
  unit_of_measurement: "W"
  device_class: "power"
  state_class: "measurement"

sensor.total_solar_power_sum:
  friendly_name: "Total Solar Power"
  unit_of_measurement: "W"
  device_class: "power"
  state_class: "measurement"

sensor.total_grid_export_power_sum:
  friendly_name: "Total Grid Export Power"
  unit_of_measurement: "W"
  device_class: "power"
  state_class: "measurement"

sensor.average_efficiency_average:
  friendly_name: "Average Efficiency"
  unit_of_measurement: "%"
  device_class: "efficiency"
  state_class: "measurement"

sensor.device_count_count:
  friendly_name: "Device Count"
  unit_of_measurement: "devices"
  device_class: "count"
  state_class: "measurement"
```

### Multiple Device Types Setup

```yaml
# Mixed device setup
# Sungrow Inverters: sg1, sg2
# Compleo eBox: ebox1

# Aggregate Hub: Prefix "system"
# Selected aggregates:
- Total Battery Power Sum
- Total Solar Power Sum
- Total EV Charging Power Sum
- Total Grid Power Sum
- Average System Efficiency
- Active Device Count
```

### Advanced Configuration Example

```yaml
# Advanced aggregate configuration
aggregate_hub:
  prefix: "system"
  scan_interval: 30
  timeout: 10
  retries: 3
  
  selected_aggregates:
    - battery_power_sum
    - mppt_power_sum
    - ev_charging_power_sum
    - grid_power_sum
    - efficiency_average
    - device_count_count
    
  float_precision:
    battery_power: 2
    mppt_power: 2
    ev_charging_power: 2
    grid_power: 2
    efficiency: 1
```

## ⚙️ Template Configuration

### Device Template Integration

Each device template automatically provides aggregate groups:

#### Sungrow SHx Series Groups
```yaml
# Sungrow template aggregate groups
groups:
  - PV_battery_power
  - PV_mppt_power
  - PV_grid_power
  - PV_load_power
  - PV_efficiency
```

#### Compleo eBox Professional Groups
```yaml
# Compleo template aggregate groups
groups:
  - EV_charging_power
  - EV_current
  - EV_efficiency
  - EV_voltage
```

### Custom Group Configuration

You can create custom aggregate groups:

```yaml
# Custom aggregate group
custom_groups:
  - name: "custom_solar_efficiency"
    sensors:
      - sg1_solar_efficiency
      - sg2_solar_efficiency
    calculation: "average"
    unit: "%"
    float_support: true
```

## 📊 Usage Examples

### Dashboard Integration

```yaml
# Lovelace Dashboard
type: entities
title: "System Overview"
entities:
  - sensor.total_battery_power_sum
  - sensor.total_solar_power_sum
  - sensor.total_grid_export_power_sum
  - sensor.average_efficiency_average
  - sensor.device_count_count
```

### Automation Examples

```yaml
# High solar generation automation
automation:
  - alias: "High Solar Generation Alert"
    trigger:
      platform: numeric_state
      entity_id: sensor.total_solar_power_sum
      above: 15000  # 15 kW
    action:
      service: notify.mobile_app_phone
      data:
        message: "High solar generation: {{ states('sensor.total_solar_power_sum') }} W"

# Low battery automation
automation:
  - alias: "Low Battery Alert"
    trigger:
      platform: numeric_state
      entity_id: sensor.average_battery_level_average
      below: 20
    action:
      service: notify.mobile_app_phone
      data:
        message: "Low battery level: {{ states('sensor.average_battery_level_average') }}%"

# Device offline automation
automation:
  - alias: "Device Offline Alert"
    trigger:
      platform: numeric_state
      entity_id: sensor.device_count_count
      below: 3
    action:
      service: notify.mobile_app_phone
      data:
        message: "Device offline detected. Active devices: {{ states('sensor.device_count_count') }}"
```

### Performance Monitoring

```yaml
# Performance monitoring automation
automation:
  - alias: "System Performance Report"
    trigger:
      platform: time
      at: "12:00:00"
    action:
      service: notify.mobile_app_phone
      data:
        message: |
          System Performance Report:
          Total Solar: {{ states('sensor.total_solar_power_sum') }} W
          Total Battery: {{ states('sensor.total_battery_power_sum') }} W
          Average Efficiency: {{ states('sensor.average_efficiency_average') }}%
          Active Devices: {{ states('sensor.device_count_count') }}
```

## 🔧 Advanced Configuration

### Custom Calculations

```yaml
# Custom calculation setup
custom_calculations:
  - name: "solar_to_battery_ratio"
    formula: "total_solar_power / total_battery_power"
    unit: "ratio"
    float_support: true
    
  - name: "system_balance"
    formula: "total_solar_power - total_battery_power - total_load_power"
    unit: "W"
    float_support: true
```

### Conditional Aggregation

```yaml
# Conditional aggregation
conditional_aggregates:
  - name: "peak_solar_power"
    condition: "solar_power > 1000"
    calculation: "maximum"
    time_window: "1 hour"
    
  - name: "off_peak_battery_usage"
    condition: "time between 22:00 and 06:00"
    calculation: "average"
    time_window: "8 hours"
```

### Performance Optimization

```yaml
# Performance optimization
optimization:
  batch_reading: true
  parallel_requests: 5
  timeout: 10
  retry_attempts: 3
  
  caching:
    enabled: true
    cache_duration: 30
    max_cache_size: 1000
```

## ⚠️ Important Notes

### Performance Considerations
- **Number of devices** affects aggregation performance
- **Scan interval** impacts system resources
- **Float calculations** require additional processing
- **Real-time updates** may cause delays with many devices

### Data Accuracy
- **Float precision** may introduce small differences
- **Timing differences** between device updates
- **Missing data** handling for offline devices
- **Calculation errors** are logged for debugging

### Network Requirements
- **Stable network connection** required for all devices
- **Network latency** affects aggregation timing
- **Bandwidth usage** increases with device count
- **Connection monitoring** for reliability

### Float Data Type Notes
- **IEEE 754 conversion** may introduce small precision differences
- **Byte order** must match device configuration
- **Invalid values** are handled gracefully with fallbacks
- **Range validation** for aggregate calculations

### Device Compatibility
- **Mixed device types** supported in same aggregate
- **Different data types** are converted automatically
- **Missing sensors** are excluded from calculations
- **Device status** affects aggregate availability

## 🔍 Troubleshooting

### Common Issues

#### Aggregate Sensors Not Updating
```yaml
# Check device connectivity
# Verify all source devices are online
# Check aggregate hub configuration

# Debug steps:
# - Restart Home Assistant
# - Check device IP addresses
# - Verify Modbus connections
# - Check aggregate group selection
```

#### Calculation Errors
```yaml
# Check source sensor values
# Verify data type compatibility
# Monitor calculation logs

# Debug steps:
# - Check individual sensor values
# - Verify float conversion
# - Monitor calculation errors
# - Test with known values
```

#### Performance Issues
```yaml
# Optimize aggregate reading
service: modbus_manager_optimize_registers
data:
  device_id: "modbus_manager_aggregates_total"

# Monitor performance metrics
service: modbus_manager_get_performance
data:
  device_id: "modbus_manager_aggregates_total"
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
# - Check device compatibility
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
| A001 | Aggregate calculation error | Check source sensor values |
| A002 | Device not responding | Check device connectivity |
| A003 | Float conversion error | Verify data type settings |
| A004 | Invalid calculation method | Check aggregate configuration |
| A005 | No devices available | Verify device setup |

## 📞 Support

### Getting Help
- **Issues**: [GitHub Issues](https://github.com/TCzerny/ha-modbus-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/TCzerny/ha-modbus-manager/discussions)
- **Repository**: [GitHub Repository](https://github.com/TCzerny/ha-modbus-manager)

### Documentation
- **[Home](Home)** - Main documentation
- **[Sungrow SHx Series](Sungrow-SHx-Series)** - Solar inverter template
- **[Compleo eBox Professional](Compleo-eBox-Professional)** - EV charger template

### Version Information
- **Current Version**: 0.5.0
- **Status**: Production Ready
- **Last Updated**: January 2025
- **Maintainer**: [TCzerny](https://github.com/TCzerny)

---

**Feature**: Aggregate Sensors  
**Version**: 0.5.0  
**Status**: Production Ready  
**Compatibility**: Home Assistant 2023.8+