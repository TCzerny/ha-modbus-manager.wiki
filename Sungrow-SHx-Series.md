# Sungrow SHx Series Template

## Table of Contents

1. [Overview](#overview)
2. [Device Information](#device-information)
3. [Template Features](#-template-features)
4. [Register Mapping](#-register-mapping)
5. [Setup Instructions](#-setup-instructions)
6. [Usage Examples](#-usage-examples)
7. [Advanced Configuration](#-advanced-configuration)
8. [Important Notes](#-important-notes)
9. [Troubleshooting](#-troubleshooting)
10. [Support](#-support)

## Overview

The Sungrow SHx Series template provides comprehensive support for Sungrow SHx hybrid inverters. This template includes all sensors, controls, and calculated values needed for monitoring and controlling solar energy systems.

## Device Information

- **Manufacturer**: Sungrow
- **Model**: SHx Series (SH5K, SH10K, SH15K, SH20K)
- **Type**: Solar Hybrid Inverter
- **Protocol**: Modbus TCP
- **Features**: Battery management, MPPT tracking, grid interaction, load management

## 🔧 Template Features

### 📊 Sensors

#### Device Information
- **Device Serial Number**: Device identification
- **Firmware Version**: Current firmware
- **Device Status**: Operating status

#### Battery Management
- **Battery Level**: State of charge (SOC)
- **Battery Power**: Charging/discharging power
- **Battery Temperature**: Battery temperature
- **Battery Voltage**: Battery voltage
- **Battery Current**: Battery current

#### Solar Generation
- **MPPT1/2 Power**: Individual MPPT tracker power
- **Total MPPT Power**: Combined solar generation
- **Total DC Power**: Total DC power output

#### Grid Interaction
- **Grid Import Power**: Power consumed from grid
- **Grid Export Power**: Power fed into grid
- **Net Grid Power**: Net grid interaction
- **Grid Frequency**: Grid frequency

#### Load Management
- **Load Power**: Total load consumption
- **Phase Power**: Power per phase

### 🎛️ Controls

#### Battery Settings
- **Max SOC**: Maximum state of charge
- **Min SOC**: Minimum state of charge
- **Reserved SOC**: Reserved SOC for backup
- **Max Charge Power**: Maximum charging power
- **Max Discharge Power**: Maximum discharging power

#### Grid Settings
- **Export Power Limit**: Maximum export power
- **Export Power Limit Mode**: Export limit mode

#### System Settings
- **EMS Mode**: Energy management mode
- **Load Adjustment Mode**: Load adjustment settings

## 📋 Register Mapping

### Key Register Groups

| Group | Description | Sensors |
|-------|-------------|---------|
| `PV_battery_power` | Battery power management | SOC, power, temperature |
| `PV_mppt_power` | Solar generation | MPPT1/2 power, total power |
| `PV_grid_power` | Grid interaction | Import/export, net power |
| `PV_load_power` | Load management | Load power, phase power |
| `PV_efficiency` | System efficiency | Various efficiency calculations |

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

### 2. Configure Modbus Connection

```yaml
# configuration.yaml
modbus:
  - name: Sungrow
    type: tcp
    host: 192.168.1.100  # Inverter IP address
    port: 502
    slave: 1  # Modbus slave ID
```

### 3. Verify Sensors

After setup, you should see these sensors:
- `sensor.sg1_battery_level`
- `sensor.sg1_total_mppt_power`
- `sensor.sg1_grid_export_power`
- `sensor.sg1_charging_efficiency`

## 📊 Usage Examples

### Dashboard Integration

```yaml
# Lovelace Dashboard
type: entities
title: "Solar System Status"
entities:
  - sensor.sg1_battery_level
  - sensor.sg1_total_mppt_power
  - sensor.sg1_grid_export_power
  - sensor.sg1_charging_efficiency
  - sensor.sg1_load_power
```

### Battery Management

```yaml
# Control battery settings
type: number
entity: number.sg1_max_soc
min: 0
max: 100
step: 1
unit_of_measurement: "%"
```

### Automations

```yaml
# automation.yaml
- alias: "High Solar Generation"
  trigger:
    platform: numeric_state
    entity_id: sensor.sg1_total_mppt_power
    above: 8000  # 8 kW
  action:
    service: notify.mobile_app_phone
    data:
      message: "High solar generation: {{ states('sensor.sg1_total_mppt_power') }} W"

- alias: "Battery Low"
  trigger:
    platform: numeric_state
    entity_id: sensor.sg1_battery_level
    below: 20  # 20%
  action:
    service: notify.mobile_app_phone
    data:
      message: "Battery low: {{ states('sensor.sg1_battery_level') }}%"
```

## 🔧 Advanced Configuration

### Multiple Inverters

For multiple Sungrow inverters, use different prefixes:

```yaml
# First inverter
prefix: "sg1"
host: 192.168.1.100

# Second inverter  
prefix: "sg2"
host: 192.168.1.101
```

### Aggregate Integration

Add solar aggregates to your aggregate hub:

```yaml
# In aggregates hub configuration
selected_aggregates:
  - "Total PV Battery Power"
  - "Total PV Solar Power"
  - "Total PV Grid Export Power"
  - "Average PV Efficiency"
```

### Custom Calculations

The template includes several calculated sensors:

- **Battery Charging Power**: Calculated from battery power raw
- **Battery Discharging Power**: Calculated from battery power raw
- **Grid Import Power**: Calculated from meter active power
- **Grid Export Power**: Calculated from meter active power
- **Charging Efficiency**: Battery to load efficiency
- **Solar Efficiency**: Solar to grid efficiency

## ⚠️ Important Notes

### Group Prefixes

All groups use the `PV_` prefix to distinguish from other device types:
- `PV_battery_power` - Battery power management
- `PV_mppt_power` - Solar generation
- `PV_grid_power` - Grid interaction
- `PV_load_power` - Load management
- `PV_efficiency` - System efficiency

### Power Calculations

- **Battery Power**: Positive = charging, Negative = discharging
- **Grid Power**: Positive = import, Negative = export
- **Solar Power**: Always positive (generation)

### Safety Features

- **SOC Limits**: Battery SOC is limited to 0-100%
- **Power Limits**: All power settings have reasonable limits
- **Grid Limits**: Export power can be limited

## 🔍 Troubleshooting

### Common Issues

#### Sensors Show "Unknown"
- **Check Modbus connection**: Verify IP address and port
- **Check slave ID**: Ensure correct Modbus slave address
- **Check network**: Ensure inverter is reachable

#### Battery Not Charging
- **Check SOC limits**: Verify min/max SOC settings
- **Check power limits**: Verify charge power limits
- **Check grid status**: Ensure grid is available

#### Solar Not Generating
- **Check MPPT status**: Verify MPPT trackers are active
- **Check irradiance**: Ensure sufficient sunlight
- **Check inverter status**: Verify inverter is running

### Debug Logging

Enable debug logging for troubleshooting:

```yaml
# configuration.yaml
logger:
  default: info
  logs:
    custom_components.modbus_manager: debug
```

## 📞 Support

For issues with the Sungrow SHx template:

1. **Check logs** for Modbus communication errors
2. **Verify register mapping** matches your device
3. **Test Modbus connection** with external tools
4. **Create GitHub issue** with debug information

### Related Documentation
- **[Home](Home)** - Main documentation and overview
- **[Compleo eBox Professional](Compleo-eBox-Professional)** - EV charger template
- **[Aggregate Sensors](Aggregate-Sensors)** - Aggregate sensor configuration

---

**Template Version**: 1.0  
**Last Updated**: January 2025  
**Compatible Devices**: Sungrow SH5K, SH10K, SH15K, SH20K series