# Creating Device Templates

This guide explains how to create new device templates for the Modbus Manager integration. Templates allow users to quickly integrate Modbus-compatible devices without manual YAML configuration.

## 🎯 Why Create Templates?

Templates are the core of this integration. They provide:
- **Quick Setup**: Users can add devices in minutes instead of hours
- **Consistency**: Standardized configuration across all users
- **Maintainability**: Centralized updates and improvements
- **Community**: Share your work with the Home Assistant community

## 🏭 What Devices Need Templates?

We actively seek templates for:
- **Solar Inverters**: SMA, Fronius, Huawei, SolarEdge, Kostal, Growatt
- **Heat Pumps**: Vaillant, Viessmann, Buderus, Bosch
- **EV Chargers**: Wallbox, ABB, Schneider Electric, Tesla
- **Battery Systems**: BYD, LG Chem, Tesla Powerwall, Sonnen
- **Smart Meters**: Landis+Gyr, Kamstrup, Itron
- **Industrial Equipment**: PLCs, HMIs, SCADA systems

## 📋 Template Structure Overview

Every template is a YAML file with the following structure:

```yaml
# Template Header (Required)
name: "Device Name"
version: 1.0.0
description: "Device description"
manufacturer: "Manufacturer Name"
model: "Model Series"

# Dynamic Configuration (Optional)
dynamic_config:
  parameter_name:
    description: "Parameter description"
    options: [option1, option2]
    default: option1

# Sensors (Read-only)
sensors:
  - name: "Sensor Name"
    unique_id: "sensor_id"
    default_entity_id: "sensor_id"  # Optional: force entity_id
    address: 40001
    input_type: input
    data_type: uint16
    # ... more fields

# Controls (Read/Write)
controls:
  - type: "number"
    name: "Control Name"
    unique_id: "control_id"
    default_entity_id: "control_id"  # Optional: force entity_id
    address: 40002
    # ... more fields

# Calculated Sensors (Optional)
calculated:
  - name: "Calculated Sensor"
    unique_id: "calculated_id"
    type: "sensor"
    state: "{{ ... }}"
```

## ⚙️ Dynamic Configuration Tips

### Battery Flow Trigger

If a template defines `dynamic_config.battery_config`, the configuration flow
shows a dedicated battery step. The UI decides the final value and stores it as
`none`, `other`, or the selected battery template name. Template authors should
use `battery_config` only to enable the flow, not to drive user selection.

```yaml
dynamic_config:
  battery_config:
    description: "Battery configuration"
    options: ["none", "sbr_battery"]
    default: "none"
```

### Model Selection Requirement

If `dynamic_config.valid_models` exists, `selected_model` becomes a required
field in the config/options flow. Use `selected_model` in conditions to target
model-specific entities.

```yaml
dynamic_config:
  valid_models:
    "SG10RT": {phases: 3, mppt_count: 2, string_count: 2}
    "SG12RT": {phases: 3, mppt_count: 2, string_count: 2}
```

### Unique IDs and Prefixing

`unique_id` values should not include a device prefix. The integration adds the
configured prefix automatically.

## 📝 Required Template Header

Every template **must** include these fields:

```yaml
name: "Device Name"                    # Required: Display name in UI
version: 1.0.0                        # Required: Template version
description: "Device description"      # Optional but recommended
manufacturer: "Manufacturer Name"      # Optional but recommended
model: "Model Series"                  # Optional but recommended
type: "device_type"                    # Optional: e.g., "PV_Hybrid_Inverter"
default_prefix: "DEV"                  # Optional: Entity ID prefix
default_slave_id: 1                    # Optional: Default Modbus slave ID
```

### Header Field Details

- **`name`**: Shown in the Home Assistant configuration UI
- **`version`**: Increment when template is updated (e.g., 1.0.0 → 1.1.0)
- **`description`**: Brief description of device capabilities
- **`manufacturer`**: Company that produces the device
- **`model`**: Specific model or model series
- **`type`**: Device category for grouping (e.g., "PV_Hybrid_Inverter", "ev_charger")
- **`default_prefix`**: Prefix for entity IDs (e.g., "SG" creates `sensor.sg1_temperature`)
- **`default_slave_id`**: Default Modbus slave/unit ID (usually 1)

## 🔧 Sensors (Read-Only)

Sensors read data from Modbus Input Registers (read-only) or Holding Registers (read-only access).

### Required Sensor Fields

Every sensor **must** have:
- `name`: Human-readable name
- `unique_id`: Unique identifier (no spaces, use underscores)
- `address`: Modbus register address
- `input_type`: `input` (Input Register) or `holding` (Holding Register)
- `data_type`: `uint16`, `int16`, `uint32`, `int32`, `float32`, `string`
- `scan_interval`: Update frequency in seconds

### Basic Sensor Example

```yaml
sensors:
  - name: "Device Temperature"
    unique_id: "device_temperature"
    default_entity_id: "device_temperature"
    address: 40001
    input_type: input
    data_type: int16
    unit_of_measurement: "°C"
    device_class: temperature
    state_class: measurement
    scale: 0.1
    precision: 1
    scan_interval: 30
```

### Data Types and Scaling

#### 16-bit Integers
```yaml
data_type: uint16    # Unsigned: 0 to 65535
data_type: int16     # Signed: -32768 to 32767
scale: 0.1           # Multiply raw value by 0.1
```

#### 32-bit Integers (requires `count: 2`)
```yaml
data_type: uint32
count: 2             # Read 2 registers
swap: word           # Swap word order if needed
scale: 1
```

#### Floating Point (requires `count: 2`)
```yaml
data_type: float32
count: 2
swap: word
scale: 1
```

#### Strings
```yaml
data_type: string
count: 10            # Number of characters
encoding: "utf-8"    # Character encoding
```

### Common Device Classes

```yaml
# Power and Energy
device_class: power
state_class: measurement
unit_of_measurement: "W"

device_class: energy
state_class: total_increasing
unit_of_measurement: "kWh"

# Electrical
device_class: voltage
unit_of_measurement: "V"

device_class: current
unit_of_measurement: "A"

device_class: frequency
unit_of_measurement: "Hz"

# Temperature and Battery
device_class: temperature
unit_of_measurement: "°C"

device_class: battery
unit_of_measurement: "%"
```

## 🎛️ Controls (Read/Write)

Controls allow users to write values to Modbus Holding Registers. Each control type has specific requirements.

### Number Control

For numeric input with validation:

```yaml
controls:
  - type: "number"
    name: "Max Power"
    unique_id: "max_power"
    default_entity_id: "max_power"
    address: 40002
    input_type: holding
    data_type: uint16
    unit_of_measurement: "W"
    device_class: power
    state_class: measurement
    min_value: 0
    max_value: 10000
    step: 100
    scale: 1
    scan_interval: 30
```

## ✅ Best Practices

- Keep `unique_id` stable and free of device prefixes.
- Use `condition` filters for model-specific registers instead of separate templates.
- Prefer `default_entity_id` only when a stable entity name is required.
- Document register sources and scaling in comments for long-term maintenance.

### Select Control

For dropdown selection with predefined options:

```yaml
controls:
  - type: "select"
    name: "Operating Mode"
    unique_id: "operating_mode"
    default_entity_id: "operating_mode"
    address: 40003
    input_type: holding
    data_type: uint16
    scan_interval: 30
    options:
      0: "Auto"
      1: "Manual"
      2: "Scheduled"
      3: "Disabled"
```

### Switch Control

For on/off control. Supports custom values:

```yaml
controls:
  - type: "switch"
    name: "Enable Feature"
    unique_id: "enable_feature"
    default_entity_id: "enable_feature"
    address: 40004
    input_type: holding
    data_type: uint16
    scan_interval: 30
    write_value: 1           # Value written when turning ON
    write_value_off: 0      # Value written when turning OFF
    on_value: 1             # Optional: Value that represents ON (defaults to write_value)
    off_value: 0            # Optional: Value that represents OFF (defaults to write_value_off)
```

**Custom Switch Values (e.g., 0xAA/0x55):**
```yaml
controls:
  - type: "switch"
    name: "Forced Startup"
    unique_id: "forced_startup"
    address: 40005
    input_type: holding
    data_type: uint16
    scan_interval: 30
    write_value: 0xAA       # 170 - Enable
    write_value_off: 0x55    # 85 - Disable
    # on_value and off_value automatically use write_value/write_value_off
```

### Button Control

For action triggers:

```yaml
controls:
  - type: "button"
    name: "Reset Error"
    unique_id: "reset_error"
    default_entity_id: "reset_error"
    address: 40006
    input_type: holding
    data_type: uint16
    write_value: 1234       # Value written when button pressed
    icon: "mdi:refresh"
```

### Text Control

For string input/output:

```yaml
controls:
  - type: "text"
    name: "Device Name"
    unique_id: "device_name"
    default_entity_id: "device_name"
    address: 40007
    input_type: holding
    data_type: string
    count: 20               # Maximum string length
    encoding: "utf-8"
    max_length: 20
    scan_interval: 600
```

## 🧮 Calculated Sensors

Calculated sensors use Jinja2 templates to derive values from other entities.

### Basic Calculation

```yaml
calculated:
  - name: "Total Power"
    unique_id: "total_power"
    default_entity_id: "total_power"
    type: "sensor"
    state: "{{ (states('sensor.{PREFIX}_power_1') | float(0)) + (states('sensor.{PREFIX}_power_2') | float(0)) }}"
    unit_of_measurement: "W"
    device_class: power
    state_class: measurement
```

### Conditional Logic

```yaml
calculated:
  - name: "Grid Import Power"
    unique_id: "grid_import_power"
    default_entity_id: "grid_import_power"
    type: "sensor"
    state: >-
      {% set grid_power = states('sensor.{PREFIX}_grid_power') | float(0) %}
      {% if grid_power > 0 %}
        {{ grid_power }}
      {% else %}
        0
      {% endif %}
    unit_of_measurement: "W"
    device_class: power
```

### Availability Templates

```yaml
calculated:
  - name: "Calculated Sensor"
    unique_id: "calculated_sensor"
    default_entity_id: "calculated_sensor"
    type: "sensor"
    availability: >-
      {{ not is_state('sensor.{PREFIX}_base_sensor', 'unavailable') }}
    state: "{{ states('sensor.{PREFIX}_base_sensor') | float(0) }}"
    unit_of_measurement: "W"
    device_class: "power"
    state_class: measurement
```

### String Values and Precision Control

**Important:** If a calculated sensor returns a string value (e.g., "Cell Position 520 (3.3500 V)"), do NOT use `state_class: measurement` as this will cause validation errors. The system automatically removes `suggested_display_precision` for string values.

```yaml
calculated:
  - name: "Cell Position Info"
    unique_id: "cell_position_info"
    type: "sensor"
    state: >-
      {% set pos = states('sensor.{PREFIX}_cell_position') | int(0) %}
      {% set voltage = states('sensor.{PREFIX}_cell_voltage') | float(0) %}
      {% if pos > 0 and voltage > 0 %}
        Cell Position {{ pos }} ({{ "%.4f" | format(voltage) }} V)
      {% else %}
        Unknown
      {% endif %}
    # Note: No state_class for string values
    # No precision needed for string values
```

**For numeric calculated sensors**, you can optionally specify `precision` to control decimal places:

```yaml
calculated:
  - name: "Efficiency"
    unique_id: "efficiency"
    default_entity_id: "efficiency"
    type: "sensor"
    state: "{{ (states('sensor.{PREFIX}_output') | float(0) / states('sensor.{PREFIX}_input') | float(1) * 100) | round(2) }}"
    unit_of_measurement: "%"
    device_class: "power_factor"
    state_class: measurement
    precision: 2  # Optional: Controls decimal places (defaults to 5 if not specified)
```

### Calculated Sensor Field Descriptions

- **`name`**: Display name
- **`unique_id`**: Unique identifier
- **`default_entity_id`**: Optional entity_id override (defaults to unique_id)
- **`type`**: `"sensor"` or `"binary_sensor"`
- **`state`**: Jinja2 template expression (use `{PREFIX}` placeholder)
- **`unit_of_measurement`**: Unit for sensor type
- **`device_class`**: Home Assistant device class
- **`state_class`**: State class for sensor type (should NOT be used for string values)
- **`precision`**: Decimal places for display (optional, only for numeric values)
- **`icon`**: Material Design Icon name
- **`group`**: Group identifier
- **`availability`**: Optional Jinja2 template for entity availability

## 🔄 Dynamic Configuration

Dynamic configuration allows templates to adapt based on device parameters selected during setup.

### Basic Dynamic Config

```yaml
dynamic_config:
  phases:
    description: "Number of phases"
    options: [1, 3]
    default: 1

  battery_enabled:
    description: "Battery support enabled"
    default: false
```

### Firmware Version Support

```yaml
dynamic_config:
  firmware_version:
    description: "Firmware version string"
    default: "1.0.0"
    sensor_replacements:
      battery_current:
        "2.0.0":
          data_type: "int16"
          scale: 0.1
```

### Sensor Filtering

Sensors can be filtered based on dynamic parameters:

```yaml
sensors:
  - name: "Phase A Current"
    unique_id: "phase_a_current"
    address: 40001
    # ... other fields
    # This sensor is only loaded if phases >= 1

  - name: "Phase B Current"
    unique_id: "phase_b_current"
    address: 40002
    # ... other fields
    # This sensor is only loaded if phases >= 2
```

## 📊 Value Processing

### Map (Direct Value Mapping)

```yaml
sensors:
  - name: "Status"
    unique_id: "status"
    address: 40010
    input_type: input
    data_type: uint16
    map:
      0: "Off"
      1: "Standby"
      2: "Running"
      3: "Error"
```

### Options (for Select Controls)

```yaml
controls:
  - type: "select"
    name: "Mode"
    unique_id: "mode"
    address: 40011
    input_type: holding
    data_type: uint16
    options:
      0: "Auto"
      1: "Manual"
      2: "Scheduled"
```

### Flags (Bit-based Evaluation)

```yaml
sensors:
  - name: "Running State"
    unique_id: "running_state"
    address: 40012
    input_type: input
    data_type: uint16
    flags:
      0x1: "PV Generating"
      0x2: "Battery Charging"
      0x4: "Battery Discharging"
      0x8: "Load Active"
```

## 🧪 Testing Your Template

### Testing Checklist

- [ ] **Modbus Connection**: Verify device communication works
- [ ] **Sensor Values**: Check data accuracy and scaling
- [ ] **Control Functions**: Test read/write operations
- [ ] **Calculated Sensors**: Verify calculations are correct
- [ ] **Dynamic Features**: Test parameter filtering
- [ ] **Error Handling**: Test with invalid data
- [ ] **Documentation**: Create README for your template

### Enable Debug Logging

```yaml
logger:
  default: info
  logs:
    custom_components.modbus_manager: debug
```

## 📝 Template Documentation

Every template should have a corresponding README file in `docs/` directory.

### README Structure

```markdown
# Device Name Template

## Overview
Brief description of the device and template capabilities.

## Supported Models
List of supported device models.

## Configuration
Required and optional parameters.

## Features
Available sensors, controls, and calculated sensors.

## Installation
Step-by-step installation guide.

## Troubleshooting
Common issues and solutions.

## Version
Template version and compatibility information.
```

## 🚀 Development Process

### 1. Research Phase
1. **Find Device Manual**: Locate Modbus documentation
2. **Identify Registers**: List all relevant registers
3. **Understand Data Types**: Note scaling and units
4. **Test Communication**: Verify Modbus connectivity

### 2. Template Creation
1. **Create Basic Template**: Start with essential sensors
2. **Add Controls**: Include read/write capabilities
3. **Implement Calculations**: Add calculated sensors
4. **Add Dynamic Config**: If device has variants
5. **Test Thoroughly**: Verify all functionality

### 3. Documentation
1. **Create README**: Document template features
2. **Add Examples**: Provide configuration examples
3. **Include Troubleshooting**: Common issues and solutions
4. **Update Wiki**: Add to wiki if needed

### 4. Submission
1. **Create Pull Request**: Submit template for review
2. **Include Testing**: Provide test results
3. **Documentation**: Include README and examples
4. **Follow Guidelines**: Ensure compliance with standards

## 📚 Example Templates

Study existing templates for reference:
- **[Sungrow SHx Dynamic](Sungrow-SHx-Dynamic)**: Complex dynamic template with firmware support
- **[Sungrow SG Dynamic](Sungrow-SG-Dynamic)**: Model selection template
- **[Compleo eBox Professional](Compleo-eBox-Professional)**: EV charger template

## 🤝 Getting Help

### Resources
- **[Full Template Reference](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_Template.md)**: Complete technical documentation
- **[CONTRIBUTING.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/CONTRIBUTING.md)**: Contribution guidelines
- **[GitHub Issues](https://github.com/TCzerny/ha-modbus-manager/issues)**: Ask questions or request help
- **[GitHub Discussions](https://github.com/TCzerny/ha-modbus-manager/discussions)**: General discussion

### Before Contributing
- **Check Existing Templates**: Avoid duplicates
- **Test with Real Device**: Ensure functionality works
- **Follow Standards**: Use consistent formatting
- **Document Everything**: Include comprehensive documentation

---

**Thank you for contributing!** Your templates help make this integration more useful for the entire Home Assistant community.

**Priority**: We especially need templates for popular solar inverters, heat pumps, and EV chargers!

