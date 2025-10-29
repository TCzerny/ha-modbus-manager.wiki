# Compleo eBox Professional

EV charger template for Compleo eBox Professional and Innogy eBox.

## Features

- 3-phase charging control
- Current and power monitoring per phase
- Cable status and charging status sensors
- Calculated sensors: Total current, charging power, efficiency
- Dynamic configuration: Phases, max current, connectors

## Setup

1. Add Integration → "Modbus Manager"
2. Select "Compleo eBox Professional"
3. Enter connection parameters:
   - IP address
   - Port (default: 502)
   - Slave ID (default: 1)
   - Device prefix (default: "eBox")
4. Configure dynamic settings if needed
5. Complete setup

## Sensors

- Current per phase (Phase 1, 2, 3)
- Total current (calculated)
- Charging power (calculated)
- Max current settings (controls)
- Cable status
- Charging status

## Controls

- Max Current per Phase (Number entities)
- Charging Enabled (Switch)

## Documentation

See [README_compleo_ebox_professional.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_compleo_ebox_professional.md) for detailed documentation.
