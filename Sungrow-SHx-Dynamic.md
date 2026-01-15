# Sungrow SHx Dynamic Template

## 📋 Overview

The **Sungrow SHx Dynamic Template** is a complete, dynamically configurable template for all Sungrow SHx inverter models. Based on the mkaiser implementation, it contains all available registers and supports automatic filtering based on device configuration.

## 🏭 Supported Inverter Models

The template supports **all 36** following Sungrow SHx models:

### 🔋 Hybrid-Inverters (with Battery Support)
- **SH5.0RT, SH6.0RT, SH8.0RT, SH10RT** - Standard Hybrid Models
- **SH5.0RT-20, SH6.0RT-20, SH8.0RT-20, SH10RT-20** - 20kW Hybrid Models
- **SH5.0RT-V112, SH6.0RT-V112, SH8.0RT-V112, SH10RT-V112** - V112 Versions
- **SH5.0RT-V122, SH6.0RT-V122, SH8.0RT-V122, SH10RT-V122** - V122 Versions

### ⚡ String-Inverters (without Battery)
- **SH3K6, SH4K6, SH5K-20, SH5K-V13** - Standard String Models
- **SH3K6-30, SH4K6-30, SH5K-30** - 30kW String Models
- **SH3.0RS, SH3.6RS, SH4.0RS, SH5.0RS, SH6.0RS, SH8.0RS, SH10RS** - RS Series

### 🏠 Residential Models
- **SH5T, SH6T, SH8T, SH10T, SH12T, SH15T, SH20T, SH25T** - T Series

### 🏢 Commercial Models
- **MG5RL, MG6RL** - Commercial Series

## ⚙️ Dynamic Configuration

### 📊 Configurable Parameters

| Parameter | Options | Default | Description |
|-----------|----------|---------|-------------|
| **Phases** | 1, 3 | 1 | Number of phases (1-phase or 3-phase) |
| **MPPT** | 1, 2, 3 | 1 | Number of MPPT trackers |
| **Battery** | true, false | false | Battery support enabled |
| **Firmware** | String | "SAPPHIRE-H_03011.95.01" | Firmware version (e.g. "SAPPHIRE-H_03011.95.01") |
| **Strings** | 1-24 | 1 | Number of PV strings |
| **Connection** | LAN, WINET | LAN | Connection type |
| **Meter Type** | DTSU666, DTSU666-20, iHomeManager | DTSU666 | Grid meter type (DTSU666 standard, DTSU666-20 dual-channel, iHomeManager EMS) ⚠️ **BETA**: iHomeManager support requires end-user testing |

### 🔄 Automatic Filtering

#### **Phase Filtering**
- **1-phase:** Only Phase A registers are loaded
- **3-phase:** All Phase A, B, C registers are loaded

#### **MPPT Filtering**
- **MPPT 1:** Only MPPT1 registers
- **MPPT 2:** MPPT1 + MPPT2 registers
- **MPPT 3:** All MPPT1, MPPT2, MPPT3 registers

#### **Battery Filtering**
- **Battery disabled:** No battery registers
- **Battery enabled:** All battery registers + backup power

#### **Connection Filtering**
- **LAN:** All registers available
- **WINET:** Some statistical registers not available

#### **Firmware Adaptation**
- Automatic sensor parameter adjustment based on firmware version
- Support for different data formats between firmware versions

## 📡 Available Sensors

### 🔧 Basic Inverter Data
- **Inverter Serial** - Serial number
- **Device Type Code** - Automatic model detection
- **Inverter Temperature** - Inverter temperature
- **System State** - System status with flags

### ⚡ MPPT Data (1-3 Trackers)
- **MPPT Voltage/Current** - Voltage and current per tracker
- **MPPT Power** - Calculated power per tracker
- **Total DC Power** - Total DC power

### 🔌 Phase Data (1 or 3 Phases)
- **Phase Voltage/Current** - Voltage and current per phase
- **Phase Power** - Calculated power per phase
- **Total Active Power** - Total AC power

### 🔋 Battery Data (only with Battery Support)
- **Battery Voltage/Current** - Battery voltage and current
- **Battery Power** - Battery power (charging/discharging)
- **Battery Level** - Battery state of charge (SoC)
- **Battery Temperature** - Battery temperature
- **Battery State of Health** - Battery health
- **Backup Power** - Backup power per phase

### 📊 Energy Data
- **Daily/Total PV Generation** - Daily/Total PV generation
- **Daily/Total Export** - Daily/Total export
- **Daily/Total Import** - Daily/Total import
- **Daily/Total Battery Charge/Discharge** - Battery charge cycles

### 🎛️ Meter Data (Grid Monitoring)
- **Meter Active Power** - Grid active power
- **Meter Phase Power** - Phase-specific power
- **Meter Voltage/Current** - Grid voltage and current
- **Grid Frequency** - Grid frequency
- **Meter Type Support**:
  - **DTSU666**: Standard single-channel meter (registers 5600-5606)
  - **DTSU666-20**: Dual-channel meter with Channel 2 support (registers 5600-5606 + 13199-13205)
  - **iHomeManager**: iHomeManager EMS with different register addresses (8156, 8558-8562, scale: 10)
    - ⚠️ **BETA**: iHomeManager support is in beta testing and requires end-user testing. Please report any issues you encounter.

### 📈 Statistical Data (LAN only)
- **Monthly PV Generation** - Monthly PV generation (12 months)
- **Yearly PV Generation** - Yearly PV generation (2019-2029)
- **Monthly Export** - Monthly export (12 months)
- **Yearly Export** - Yearly export (2019-2029)

## 🎛️ Controls (Write Access)

### 🔧 System Modes
- **EMS Mode Selection** - Energy management mode
- **Load Adjustment Mode** - Load adjustment mode
- **Backup Mode** - Enable/disable backup mode

### ⚡ Power Control
- **Export Power Limit** - Export power limitation
- **Export Power Limit Mode** - Enable/disable export limitation

### 🔋 Battery Control
- **Max SoC** - Maximum battery state of charge
- **Min SoC** - Minimum battery state of charge
- **Reserved SoC for Backup** - Reserved SoC for backup
- **Battery Max Charge Power** - Maximum battery charge power
- **Battery Max Discharge Power** - Maximum battery discharge power
- **Battery Charging Start Power** - Power threshold to start battery charging
- **Battery Discharging Start Power** - Power threshold to start battery discharging

### 🔄 System Control
- **Forced Startup Under Low SoC Standby** - Enable/disable forced startup when battery is in low SoC standby mode
  - **Address:** 13016 (register 13017)
  - **Values:** 0xAA (Enabled) / 0x55 (Disabled)
  - **Purpose:** Allows the inverter to start even when battery is in low SoC standby mode
  - **Note:** This control addresses issue #444 from mkaiser's implementation (SH10RT no standby mode after latest firmware update)

## 🧮 Calculated Sensors

### ⚡ Power Calculations
- **MPPT Power** - Calculated power per MPPT (MPPT1-4)
- **Total MPPT Power** - Total MPPT power (sum of all MPPT trackers)
- **Phase Power** - Calculated power per phase (A, B, C)
- **Total Phase Power** - Total phase power

### 🔄 Grid Power Calculations
- **Grid Import Power** - Grid import (positive)
- **Grid Export Power** - Grid export (negative)
- **Net Grid Power** - Net grid power

### 🔋 Battery Power Calculations
- **Battery Charging Power** - Battery charging power
- **Battery Discharging Power** - Battery discharging power
- **Signed Battery Power** - Signed battery power

### 📊 Efficiency Calculations
- **Solar to Grid Efficiency** - PV to grid efficiency
- **Battery to Load Efficiency** - Battery to load efficiency
- **DC to AC Efficiency** - Inverter efficiency (AC output / DC input)
- **Power Balance** - System power balance

### 🛡️ Meter Power Handling
- **Meter Active Power** - With 0x7FFFFFFF error handling
- **Meter Phase Power** - Phase-specific with error handling

### 🏠 Home Assistant Energy Dashboard Compatible Sensors
These sensors follow the HA Energy Dashboard convention: **positive values for consumption/discharging/import, negative values for generation/charging/export**.

- **Battery Charging Power Signed** - Positive when charging (for display purposes)
- **Battery Discharging Power Signed** - Positive when discharging (matches HA convention)
- **Grid Power Signed** - Negative when exporting (generation), positive when importing (consumption)
- **Grid Export Power Signed** - Only export power as negative values
- **Grid Import Power Signed** - Only import power as positive values

**Usage:** Use `sensor.{PREFIX}_battery_power` directly for HA Energy Dashboard battery sensor (already has correct sign). Use `sensor.{PREFIX}_grid_power_signed` for grid power in Energy Dashboard.

### 📈 PV Analysis & Performance Metrics

#### Self-Consumption & Autarky
- **Self-Consumption Rate** - Percentage of PV generation consumed directly (not exported to grid)
- **Autarky Rate** - Percentage of load supplied by PV/Battery (self-sufficiency)
- **Grid Dependency** - Percentage of load that depends on grid (inverse of autarky)

#### Energy Flow Analysis
- **PV to Load Direct** - PV power going directly to load (without battery)
- **PV to Battery** - PV power going to battery (charging)
- **Battery to Load** - Battery power going to load (discharging)
- **Grid to Load** - Grid power going to load (importing)
- **Net Consumption** - Net consumption after PV and battery supply

#### MPPT Performance Analysis
- **MPPT Power Deviation** - Maximum deviation from average MPPT power (indicates imbalance)
- **MPPT Utilization** - How much of total DC power comes from MPPT trackers (should be close to 100%)

#### PV System Performance
- **PV Capacity Factor** - Current PV power as percentage of inverter rated capacity
- **PV Generation Hours Today** - Equivalent generation hours at current power level (approximation)

## 📋 Complete Entity Reference

This section contains all entities that will be created by this template, including Modbus register addresses and unique IDs. Entities are automatically filtered based on your device configuration (phases, MPPT count, battery enabled, connection type).

### Sensors (Read-only)

| Address | Name | Unique ID |
|---------|------|-----------|
| 4989 | Sungrow inverter serial | inverter_serial |
| 4999 | Sungrow device type code | sungrow_device_type_code |
| 5002 | Daily PV generation & battery discharge | daily_pv_gen_battery_discharge |
| 5003 | Total PV generation & battery discharge | total_pv_gen_battery_discharge |
| 5007 | Inverter temperature | inverter_temperature |
| 5010 | MPPT1 voltage | mppt1_voltage |
| 5011 | MPPT1 current | mppt1_current |
| 5012 | MPPT2 voltage | mppt2_voltage |
| 5013 | MPPT2 current | mppt2_current |
| 5014 | MPPT3 voltage | mppt3_voltage |
| 5015 | MPPT3 current | mppt3_current |
| 5016 | Total DC power | total_dc_power |
| 5018 | Phase A voltage | phase_a_voltage |
| 5019 | Phase B voltage | phase_b_voltage |
| 5020 | Phase C voltage | phase_c_voltage |
| 5032 | Reactive power | reactive_power |
| 5034 | Power factor | power_factor |
| 5241 | Grid frequency | grid_frequency |
| 5600 | Meter active power raw | meter_active_power_raw |
| 5602 | Meter phase A active power raw | meter_phase_a_active_power_raw |
| 5604 | Meter phase B active power raw | meter_phase_b_active_power_raw |
| 5606 | Meter phase C active power raw | meter_phase_c_active_power_raw |
| 5627 | BDC rated power | bdc_rated_power |
| 5634 | BMS max. charging current | bms_max_charging_current |
| 5635 | BMS max. discharging current | bms_max_discharging_current |
| 5638 | Battery capacity | battery_capacity |
| 5722 | Backup phase A power | backup_phase_a_power |
| 5723 | Backup phase B power | backup_phase_b_power |
| 5724 | Backup phase C power | backup_phase_c_power |
| 5725 | Total backup power | total_backup_power |
| 5740 | Meter phase A voltage | meter_phase_a_voltage |
| 5741 | Meter phase B voltage | meter_phase_b_voltage |
| 5742 | Meter phase C voltage | meter_phase_c_voltage |
| 5743 | Meter phase A current | meter_phase_a_current |
| 5744 | Meter phase B current | meter_phase_b_current |
| 5745 | Meter phase C current | meter_phase_c_current |
| 6226 | Monthly PV generation (01 January) | monthly_pv_generation_01_january |
| 6227 | Monthly PV generation (02 February) | monthly_pv_generation_02_february |
| 6228 | Monthly PV generation (03 March) | monthly_pv_generation_03_march |
| 6229 | Monthly PV generation (04 April) | monthly_pv_generation_04_april |
| 6230 | Monthly PV generation (05 May) | monthly_pv_generation_05_may |
| 6231 | Monthly PV generation (06 June) | monthly_pv_generation_06_june |
| 6232 | Monthly PV generation (07 July) | monthly_pv_generation_07_july |
| 6233 | Monthly PV generation (08 August) | monthly_pv_generation_08_august |
| 6234 | Monthly PV generation (09 September) | monthly_pv_generation_09_september |
| 6235 | Monthly PV generation (10 October) | monthly_pv_generation_10_october |
| 6236 | Monthly PV generation (11 November) | monthly_pv_generation_11_november |
| 6237 | Monthly PV generation (12 December) | monthly_pv_generation_12_december |
| 6257 | Yearly PV generation (2019) | yearly_pv_generation_2019 |
| 6259 | Yearly PV generation (2020) | yearly_pv_generation_2020 |
| 6261 | Yearly PV generation (2021) | yearly_pv_generation_2021 |
| 6263 | Yearly PV generation (2022) | yearly_pv_generation_2022 |
| 6265 | Yearly PV generation (2023) | yearly_pv_generation_2023 |
| 6267 | Yearly PV generation (2024) | yearly_pv_generation_2024 |
| 6269 | Yearly PV generation (2025) | yearly_pv_generation_2025 |
| 6271 | Yearly PV generation (2026) | yearly_pv_generation_2026 |
| 6273 | Yearly PV generation (2027) | yearly_pv_generation_2027 |
| 6275 | Yearly PV generation (2028) | yearly_pv_generation_2028 |
| 6277 | Yearly PV generation (2029) | yearly_pv_generation_2029e |
| 6595 | Monthly export (01 January) | monthly_export_01_january |
| 6596 | Monthly export (02 February) | monthly_export_02_february |
| 6597 | Monthly export (03 March) | monthly_export_03_march |
| 6598 | Monthly export (04 April) | monthly_export_04_april |
| 6599 | Monthly export (05 May) | monthly_export_05_may |
| 6600 | Monthly export (06 June) | monthly_export_06_june |
| 6601 | Monthly export (07 July) | monthly_export_07_july |
| 6602 | Monthly export (08 August) | monthly_export_08_august |
| 6603 | Monthly export (09 September) | monthly_export_09_september |
| 6604 | Monthly export (10 October) | monthly_export_10_october |
| 6605 | Monthly export (11 November) | monthly_export_11_november |
| 6606 | Monthly export (12 December) | monthly_export_12_december |
| 6615 | Yearly Export (2019) | yearly_export_2019 |
| 6617 | Yearly Export (2020) | yearly_export_2020 |
| 6619 | Yearly Export (2021) | yearly_export_2021 |
| 6621 | Yearly Export (2022) | yearly_export_2022 |
| 6623 | Yearly Export (2023) | yearly_export_2023 |
| 6625 | Yearly Export (2024) | yearly_export_2024 |
| 6627 | Yearly Export (2025) | yearly_export_2025 |
| 6629 | Yearly Export (2026) | yearly_export_2026 |
| 6631 | Yearly Export (2027) | yearly_export_2027 |
| 6633 | Yearly Export (2028) | yearly_export_2028 |
| 12999 | System state | system_state |
| 13000 | Running state | running_state |
| 13001 | Load Adjustment Mode Raw | load_adjustment_mode_selection_raw |
| 13001 | Daily PV generation | daily_pv_generation |
| 13002 | Total PV generation | total_pv_generation |
| 13004 | Daily exported energy from PV | daily_exported_energy_from_PV |
| 13005 | Total exported energy from PV | total_exported_energy_from_pv |
| 13007 | Load power | load_power |
| 13009 | Export power raw | export_power_raw |
| 13010 | Load Adjustment Mode ON/OFF Selection raw | load_adjustment_mode_on_off_selection_raw |
| 13011 | Daily battery charge from PV | daily_battery_charge_from_pv |
| 13012 | Total battery charge from PV | total_battery_charge_from_pv |
| 13016 | Daily direct energy consumption | daily_direct_energy_consumption |
| 13016 | Forced Startup Under Low SoC Standby raw | forced_startup_under_low_soc_standby_raw |
| 13017 | Total direct energy consumption | total_direct_energy_consumption |
| 13019 | Battery voltage | battery_voltage |
| 13020 | Battery current | battery_current |
| 13021 | Battery power raw | battery_power_raw |
| 13022 | Battery level | battery_level |
| 13023 | Battery state of health | battery_state_of_health |
| 13024 | Battery temperature | battery_temperature |
| 13025 | Daily battery discharge | daily_battery_discharge |
| 13026 | Total battery discharge | total_battery_discharge |
| 13030 | Phase A current | phase_a_current |
| 13031 | Phase B current | phase_b_current |
| 13032 | Phase C current | phase_c_current |
| 13033 | Total active power | total_active_power |
| 13035 | Daily imported energy | daily_imported_energy |
| 13036 | Total imported energy | total_imported_energy |
| 13039 | Daily battery charge | daily_battery_charge |
| 13040 | Total battery charge | total_battery_charge |
| 13044 | Daily exported energy | daily_exported_energy |
| 13045 | Total exported energy | total_exported_energy |
| 30229 | Global mpp scan manual raw | global_mpp_scan_manual_raw |

**Note:** Monthly and yearly statistical sensors are only available with LAN connection. Battery-related sensors are only available when battery is enabled.

### Controls (Read/Write)

| Address | Name | Unique ID |
|---------|------|-----------|
| 13001 | Load Adjustment Mode | load_adjustment_mode_selection |
| 13010 | Load Adjustment Mode ON/OFF | load_adjustment_mode_on_off_selection |
| 13016 | Forced Startup Under Low SoC Standby | forced_startup_under_low_soc_standby |
| 13049 | EMS Mode Selection | ems_mode_selection |
| 13050 | Battery forced charge discharge cmd raw | battery_forced_charge_discharge_cmd_raw |
| 13051 | Battery forced charge discharge power | battery_forced_charge_discharge_power |
| 13057 | Max SoC | max_soc |
| 13058 | Min SoC | min_soc |
| 13073 | Export Power Limit | export_power_limit |
| 13074 | Backup Mode | backup_mode |
| 13086 | Export Power Limit Mode | export_power_limit_mode |
| 13099 | Reserved SoC for Backup | reserved_soc_for_backup |
| 33046 | Battery Max Charge Power | battery_max_charge_power |
| 33047 | Battery Max Discharge Power | battery_max_discharge_power |
| 33148 | Battery Charging Start Power | battery_charging_start_power |
| 33149 | Battery Discharging Start Power | battery_discharging_start_power |

### Calculated Sensors

#### Power Calculations
| Address | Name | Unique ID |
|---------|------|-----------|
| - | MPPT1 Power | mppt1_power |
| - | MPPT2 Power | mppt2_power |
| - | MPPT3 Power | mppt3_power |
| - | MPPT4 Power | mppt4_power |
| - | Total MPPT Power | total_mppt_power |
| - | Phase A Power | phase_a_power |
| - | Phase B Power | phase_b_power |
| - | Phase C Power | phase_c_power |
| - | Total Phase Power | total_phase_power |

#### Grid Power Calculations
| Address | Name | Unique ID |
|---------|------|-----------|
| - | Net Grid Power | net_grid_power |
| - | Import Power | import_power |
| - | Export Power | export_power |
| - | Total Load Power | total_load_power |
| - | Meter Active Power | meter_active_power |
| - | Meter Phase A Active Power | meter_phase_a_active_power |
| - | Meter Phase B Active Power | meter_phase_b_active_power |
| - | Meter Phase C Active Power | meter_phase_c_active_power |

#### Battery Power Calculations
| Address | Name | Unique ID |
|---------|------|-----------|
| - | Signed battery power | signed_battery_power |
| - | Battery charging power | battery_charging_power |
| - | Battery discharging power | battery_discharging_power |
| - | Battery level (nominal) | battery_level_nom |
| - | Battery charge (nominal) | battery_charge_nom |
| - | Battery charge | battery_charge |
| - | Battery charge (health-rated) | battery_charge_health_rated |

#### Home Assistant Energy Dashboard Compatible
| Address | Name | Unique ID | Description |
|---------|------|-----------|-------------|
| - | Battery charging power signed | battery_charging_power_signed | Positive when charging (display) |
| - | Battery discharging power signed | battery_discharging_power_signed | Positive when discharging (HA convention) |
| - | Grid power signed | grid_power_signed | Negative=export, Positive=import (HA convention) |
| - | Grid export power signed | grid_export_power_signed | Only export as negative values |
| - | Grid import power signed | grid_import_power_signed | Only import as positive values |

#### PV Analysis & Performance Metrics
| Address | Name | Unique ID | Description |
|---------|------|-----------|-------------|
| - | Self-Consumption Rate | self_consumption_rate | % of PV consumed directly |
| - | Autarky Rate | autarky_rate | % of load supplied by PV/Battery |
| - | Grid Dependency | grid_dependency | % of load depending on grid |
| - | DC to AC Efficiency | dc_to_ac_efficiency | Inverter efficiency (%) |
| - | PV Capacity Factor | pv_capacity_factor | Current power as % of rated capacity |
| - | PV Generation Hours Today | pv_generation_hours_today | Equivalent generation hours |

#### Energy Flow Analysis
| Address | Name | Unique ID | Description |
|---------|------|-----------|-------------|
| - | PV to Load Direct | pv_to_load_direct | PV power directly to load |
| - | PV to Battery | pv_to_battery | PV power charging battery |
| - | Battery to Load | battery_to_load | Battery power to load |
| - | Grid to Load | grid_to_load | Grid power to load |
| - | Net Consumption | net_consumption | Net consumption after PV/Battery |

#### MPPT Performance Analysis
| Address | Name | Unique ID | Description |
|---------|------|-----------|-------------|
| - | MPPT Power Deviation | mppt_power_deviation | Max deviation from average (imbalance indicator) |
| - | MPPT Utilization | mppt_utilization | % of DC power from MPPT trackers |

#### Efficiency Calculations
| Address | Name | Unique ID |
|---------|------|-----------|
| - | Solar to Grid Efficiency | solar_to_grid_efficiency |
| - | Battery to Load Efficiency | battery_to_load_efficiency |
| - | Power Balance | power_balance |

#### Energy Statistics
| Address | Name | Unique ID |
|---------|------|-----------|
| - | Daily consumed energy | daily_consumed_energy |
| - | Total consumed energy | total_consumed_energy |
| - | Monthly PV generation (current) | monthly_pv_generation_current |
| - | Yearly PV generation (current) | yearly_pv_generation_current |
| - | Monthly export (current) | monthly_export_current |
| - | Yearly export (current) | yearly_export_current |

#### Status Displays
| Address | Name | Unique ID |
|---------|------|-----------|
| - | Inverter Status Display | inverter_status_display |
| - | Grid Status | grid_status |
| - | Battery Status Indicator | battery_status_indicator |
| - | Battery Health Status | battery_health_status |

### Binary Sensors

| Address | Name | Unique ID |
|---------|------|-----------|
| - | PV generating | pv_generating |
| - | PV generating (delay) | pv_generating_delay |
| - | Battery charging | battery_charging |
| - | Battery charging (delay) | battery_charging_delay |
| - | Battery discharging | battery_discharging |
| - | Battery discharging (delay) | battery_discharging_delay |
| - | Exporting power | exporting_power |
| - | Exporting power (delay) | exporting_power_delay |
| - | Importing power | importing_power |
| - | Importing power (delay) | importing_power_delay |
| - | Positive load power | positive_load_power |
| - | Negative load power | negative_load_power |

**Note:** Address "-" indicates that the entity is calculated or derived from other entities and does not have a direct Modbus register address.

### iHomeManager-Specific Sensors (Input Registers)

⚠️ **BETA**: iHomeManager support is in beta testing and requires end-user testing. Please report any issues you encounter.

When `meter_type` is set to `"iHomeManager"`, the following additional sensors are available:

#### Device Information
| Address | Name | Unique ID | Data Type | Scale | Unit |
|---------|------|-----------|-----------|-------|------|
| 7999 | iHomeManager device type code | ihm_device_type_code | uint16 | 1 | - |
| 8000 | iHomeManager protocol number | ihm_protocol_number | uint32 | 1 | - |
| 8002 | iHomeManager protocol version | ihm_protocol_version | uint32 | 1 | - |
| 8004 | iHomeManager total devices connected | ihm_total_devices_connected | uint16 | 1 | - |
| 8005 | iHomeManager devices in fault | ihm_devices_in_fault | uint16 | 1 | - |

#### System Capacity
| Address | Name | Unique ID | Data Type | Scale | Unit |
|---------|------|-----------|-----------|-------|------|
| 8144 | iHomeManager total nominal active power | ihm_total_nominal_active_power | uint32 | 0.1 | kW |
| 8146 | iHomeManager total battery rated capacity | ihm_total_battery_rated_capacity | uint32 | 0.1 | kWh |

#### Battery Limits
| Address | Name | Unique ID | Data Type | Scale | Unit |
|---------|------|-----------|-----------|-------|------|
| 8148 | iHomeManager battery charge discharge limit | ihm_battery_charge_discharge_limit | uint32 | 0.1 | kW |
| 8150 | iHomeManager battery max charge power | ihm_battery_max_charge_power | uint16 | 0.1 | kW |
| 8151 | iHomeManager battery min charge power | ihm_battery_min_charge_power | uint16 | 0.1 | kW |
| 8152 | iHomeManager battery max discharge power | ihm_battery_max_discharge_power | uint16 | 0.1 | kW |
| 8153 | iHomeManager battery min discharge power | ihm_battery_min_discharge_power | uint16 | 0.1 | kW |

#### Real-Time Power
| Address | Name | Unique ID | Data Type | Scale | Unit |
|---------|------|-----------|-----------|-------|------|
| 8154 | iHomeManager total active power | ihm_total_active_power | int32 | 10 | W |
| 8158 | Load power | load_power | int32 | 10 | W |
| 8160 | Battery power | battery_power | int32 | 10 | W |

#### Battery State
| Address | Name | Unique ID | Data Type | Scale | Unit |
|---------|------|-----------|-----------|-------|------|
| 8162 | Battery level | battery_level | uint16 | 0.1 | % |

#### Energy Totals
| Address | Name | Unique ID | Data Type | Scale | Unit |
|---------|------|-----------|-----------|-------|------|
| 8175 | iHomeManager grid import energy | ihm_grid_import_energy | uint32 | 0.1 | kWh |
| 8177 | iHomeManager grid export energy | ihm_grid_export_energy | uint32 | 0.1 | kWh |

#### Grid Meter Channel 1
| Address | Name | Unique ID | Data Type | Scale | Unit |
|---------|------|-----------|-----------|-------|------|
| 8156 | Meter active power raw | meter_active_power_raw | int32 | 10 | W |
| 8553 | iHomeManager output type raw | ihm_output_type_raw | uint16 | 1 | - |
| 8554 | iHomeManager phase A voltage | ihm_phase_a_voltage | uint16 | 0.1 | V |
| 8555 | iHomeManager phase B voltage | ihm_phase_b_voltage | uint16 | 0.1 | V |
| 8556 | iHomeManager phase C voltage | ihm_phase_c_voltage | uint16 | 0.1 | V |
| 8557 | Grid frequency | grid_frequency | uint16 | 0.1 | Hz |
| 8558 | Meter phase A active power raw | meter_phase_a_active_power_raw | uint32 | 1 | W |
| 8560 | Meter phase B active power raw | meter_phase_b_active_power_raw | uint32 | 1 | W |
| 8562 | Meter phase C active power raw | meter_phase_c_active_power_raw | uint32 | 1 | W |

#### Grid Meter Channel 2
| Address | Name | Unique ID | Data Type | Scale | Unit |
|---------|------|-----------|-----------|-------|------|
| 8564 | iHomeManager phase A voltage ch2 | ihm_phase_a_voltage_ch2 | uint16 | 0.1 | V |
| 8565 | iHomeManager phase B voltage ch2 | ihm_phase_b_voltage_ch2 | uint16 | 0.1 | V |
| 8566 | iHomeManager phase C voltage ch2 | ihm_phase_c_voltage_ch2 | uint16 | 0.1 | V |
| 8567 | iHomeManager grid frequency ch2 | ihm_grid_frequency_ch2 | uint16 | 0.1 | Hz |
| 8568 | iHomeManager phase A active power ch2 | ihm_phase_a_active_power_ch2 | uint32 | 1 | W |
| 8570 | iHomeManager phase B active power ch2 | ihm_phase_b_active_power_ch2 | uint32 | 1 | W |
| 8572 | iHomeManager phase C active power ch2 | ihm_phase_c_active_power_ch2 | uint32 | 1 | W |

#### Charger Status
| Address | Name | Unique ID | Data Type | Scale | Unit |
|---------|------|-----------|-----------|-------|------|
| 8551 | iHomeManager charger status raw | ihm_charger_status_raw | uint16 | 1 | - |

### iHomeManager-Specific Controls (Holding Registers)

⚠️ **BETA**: iHomeManager support is in beta testing and requires end-user testing. Please report any issues you encounter.

When `meter_type` is set to `"iHomeManager"`, the following additional controls are available:

#### EMS Settings
| Address | Name | Unique ID | Type | Data Type | Options/Values |
|---------|------|-----------|------|-----------|----------------|
| 8023 | EMS Mode Selection | ems_mode_selection | select | uint16 | 0: Self-consumption, 1: Time-of-use, 2: Fixed charge/discharge, 3: External EMS, 4: VPP |
| 8024 | Battery forced charge discharge cmd | battery_forced_charge_discharge_cmd | select | uint16 | 0: Auto, 1: Charge, 2: Discharge, 3: Standby |
| 8025 | Battery forced charge discharge power | battery_forced_charge_discharge_power | number | uint32 | 0-100 kW (scale: 0.1) |
| 8027 | Export Power Limit Mode | export_power_limit_mode | select | uint16 | 0: Disabled, 1: Absolute, 2: Percentage |
| 8028 | Export Power Limit | export_power_limit | number | uint32 | 0-100 kW (scale: 0.1) |
| 8030 | Export Power Limit Ratio | export_power_limit_ratio | number | int32 | 0-100 % (scale: 0.1) |
| 8032 | External VPP Heartbeat | external_vpp_heartbeat | number | uint16 | 0-65535 s |
| 8046 | Inverter Run Mode | inverter_run_mode | select | uint16 | 0: Off, 1: On |
| 8047 | Charger Mode | charger_mode | select | uint16 | 0: Disabled, 1: Enabled |
| 8048 | Charger Enable | charger_enable | switch | uint16 | 0: Disabled, 1: Enabled |
| 8049 | Charger Grid Power Draw | charger_grid_power_draw | select | uint16 | 0: Disabled, 1: Enabled |
| 8050 | Charger Power Limitation Enable | charger_power_limitation_enable | switch | uint16 | 0: Disabled, 1: Enabled |
| 8051 | Charger Power Limit Percentage | charger_power_limit_percentage | number | uint16 | 0-100 % (scale: 0.1) |

**Note:** All iHomeManager-specific registers are automatically filtered based on the `meter_type` configuration. When `meter_type` is set to `"DTSU666"` or `"DTSU666-20"`, iHomeManager registers are not loaded, and vice versa. This ensures only compatible registers are available for your specific meter configuration.

**Important:** iHomeManager uses different register addresses and scales compared to DTSU666 meters:
- **Total power**: Address 8156 (scale: 10) vs 5600 (scale: 1) for DTSU666
- **Phase power**: Addresses 8558-8562 (scale: 1) vs 5602-5606 (scale: 1) for DTSU666
- **Controls**: Different addresses (8023-8029) vs standard SHxRT addresses (13049-13099)
- All iHomeManager power values use scale 10 (0.1W units) for input registers

## 🚀 Example Configurations

### 🔋 3-phase Hybrid Inverter (SH10RT)
```yaml
phases: 3
mppt_count: 2
battery_enabled: true
firmware_version: "SAPPHIRE-H_03011.95.01"
string_count: 8
connection_type: "LAN"
```

### ⚡ 1-phase String Inverter (SH5K-20)
```yaml
phases: 1
mppt_count: 1
battery_enabled: false
firmware_version: "SAPPHIRE-H_03011.95.01"
string_count: 4
connection_type: "LAN"
```

### 🏠 Residential Inverter (SH6T)
```yaml
phases: 1
mppt_count: 3
battery_enabled: false
firmware_version: "SAPPHIRE-H_03011.95.01"
string_count: 6
connection_type: "WINET"
```

## 📝 Special Features

### 🔄 Automatic Model Detection
The template automatically detects the inverter model via `dev_code` and adjusts available registers accordingly.

### 🛡️ Firmware Compatibility
- **Firmware v1.x:** Standard data formats
- **Firmware v2.x:** Signed values for battery current/power
- **Firmware v2.1+:** Higher precision for certain sensors

### 🔌 Connection Type Support
- **LAN:** Full access to all registers
- **WINET:** Limited access (no statistical data)

### 📊 Error Handling
- **0x7FFFFFFF Handling:** Automatic handling of meter errors
- **Unavailable State:** Graceful handling of unavailable sensors

## 🔗 Based on

- **mkaiser Implementation:** https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant
- **100% Register Compatibility:** All registers exactly taken over
- **Extended Functionality:** Dynamic configuration added

## 🙏 Acknowledgments

### 🏆 mkaiser - The Original Pioneer
This template is built upon the **outstanding work of mkaiser** and their comprehensive Sungrow SHx Modbus implementation. Their dedication to reverse-engineering and documenting the Sungrow Modbus protocol has made this integration possible.

**Key Contributions:**
- **Complete Register Mapping:** All 36 Sungrow SHx models documented
- **Reverse Engineering:** Extensive work to understand undocumented registers
- **Community Support:** Ongoing maintenance and support for the Home Assistant community
- **Documentation:** Detailed comments and explanations for each register

### 🌟 Community Contributions
Special thanks to the **photovoltaikforum.com** and **forum.iobroker.net** communities for their collaborative reverse-engineering efforts, particularly for:
- **Undocumented Sensors:** Battery charging/discharging start power registers
- **Firmware Compatibility:** Understanding differences between firmware versions
- **Error Handling:** 0x7FFFFFFF meter error handling
- **Real-world Testing:** Validation across different inverter models

### 🔗 Original Repository
- **GitHub:** https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant
- **License:** Please check the original repository for licensing information
- **Support:** For issues specific to the original implementation, please refer to mkaiser's repository

## 📋 Version

**Version:** 1.2.6
**Last Update:** January 2026
**Compatibility:** All 36 Sungrow SHx Models

### 🔄 Changelog

#### Version 1.2.6 (January 2026)
- ✨ **New: iHomeManager EMS Support** ⚠️ **BETA - Requires End-User Testing**
  - Added `meter_type` dynamic configuration option with three options: `DTSU666`, `DTSU666-20`, `iHomeManager`
  - **Note**: iHomeManager support is in beta testing. Please test thoroughly and report any issues you encounter.
  - Added comprehensive iHomeManager-specific input registers:
    - Device Information (device type code, protocol number/version, device status)
    - System Capacity (nominal active power, battery rated capacity)
    - Battery Limits (charge/discharge limits, min/max power)
    - Real-Time Power (total active power, load power, battery power)
    - Battery State (battery level)
    - Energy Totals (grid import/export energy)
    - Grid Meter Channels 1 & 2 (voltage, frequency, phase power)
    - Charger Status
  - Added iHomeManager-specific holding registers (controls):
    - EMS Mode Selection (Timing, ON/OFF, Power optimization, Disabled)
    - Charger Enable/Disable
  - Implemented conditional loading based on `meter_type` to ensure only compatible registers are loaded
  - Standardized `unique_id` and `name` fields for functionally equivalent registers across meter types
  - Enhanced template_loader.py to support `AND` and `!=` operators in condition statements
  - **Important:** iHomeManager uses different register addresses and scales compared to DTSU666 meters:
    - Total power: Address 8156 (scale: 10) vs 5600 (scale: 1)
    - Phase power: Addresses 8558-8562 (scale: 1) vs 5602-5606 (scale: 1)
    - All power values use scale 10 (0.1W units) for iHomeManager

#### Version 1.2.0 (December 2025)
- ✨ **New: Home Assistant Energy Dashboard Compatible Sensors**
  - Added `battery_charging_power_signed` - Positive when charging (for display)
  - Added `battery_discharging_power_signed` - Positive when discharging (HA convention)
  - Added `grid_power_signed` - Negative=export, Positive=import (HA convention)
  - Added `grid_export_power_signed` - Only export as negative values
  - Added `grid_import_power_signed` - Only import as positive values
  - All sensors follow HA Energy Dashboard convention: positive for consumption/discharging/import, negative for generation/charging/export

- 📊 **New: PV Analysis & Performance Metrics**
  - Added `self_consumption_rate` - Percentage of PV generation consumed directly
  - Added `autarky_rate` - Percentage of load supplied by PV/Battery
  - Added `grid_dependency` - Percentage of load depending on grid
  - Added `dc_to_ac_efficiency` - Inverter efficiency (AC output / DC input)
  - Added `pv_capacity_factor` - Current power as percentage of rated capacity
  - Added `pv_generation_hours_today` - Equivalent generation hours

- 🔄 **New: Energy Flow Analysis**
  - Added `pv_to_load_direct` - PV power going directly to load
  - Added `pv_to_battery` - PV power charging battery
  - Added `battery_to_load` - Battery power going to load
  - Added `grid_to_load` - Grid power going to load
  - Added `net_consumption` - Net consumption after PV/Battery supply

- 📈 **New: MPPT Performance Analysis**
  - Added `mppt_power_deviation` - Maximum deviation from average MPPT power (imbalance indicator)
  - Added `mppt_utilization` - Percentage of DC power from MPPT trackers
  - Added `mppt4_power` - Power calculation for MPPT4 tracker

- 🎨 **Dashboard Examples:** Added comprehensive PV analysis dashboard examples (standard, mushroom, simple) with new calculated sensors

#### Version 1.1.0 (2025-11-07)
- ✨ **New Control:** Added "Forced Startup Under Low SoC Standby" control (Address 13016 holding)
  - Resolves issue with SH10RT inverters not entering standby mode after firmware update
  - Allows forced startup when battery is in low SoC standby mode
  - Values: 0xAA (Enabled) / 0x55 (Disabled)
- 📊 **New Sensor:** Added "Forced Startup Under Low SoC Standby raw" sensor for status monitoring
- 🔧 **Enhanced Switch Support:** Switches now support `on_value` and `off_value` for custom state interpretation
