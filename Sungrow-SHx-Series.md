# Sungrow SHx Series

Complete template for all 36 Sungrow SHx inverter models with dynamic configuration.

## Supported Models

All SHx models including:
- SHxK6, SHxK-20/V13, SHxK-30
- SHx.0RS, SHx.0RT/RT-20/RT-V112/RT-V122
- SHxT series
- MGxRL series

## Features

- Dynamic configuration: phases, MPPT count, battery, firmware, strings, connection type
- Multi-step setup: Connection → Dynamic configuration
- Battery management: SOC, charging/discharging, temperature monitoring
- MPPT tracking: 1-3 MPPT trackers with power calculations
- String tracking: 0-4 strings with individual monitoring
- Grid interaction: Import/export, phase monitoring, frequency
- Calculated sensors: Efficiency, power balance, signed battery power

## Setup

1. Add Integration → "Modbus Manager"
2. Select "Sungrow SH Series Inverter"
3. Enter connection parameters
4. Configure dynamic settings:
   - Phases (1 or 3)
   - MPPT count (1-4)
   - Battery configuration
   - Firmware version
   - Connection type (LAN/WINET)
5. Complete setup

## Documentation

See [README_sungrow_shx_dynamic.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_sungrow_shx_dynamic.md) for complete documentation.
