# Modbus Manager

A template-based Modbus integration for Home Assistant that simplifies connecting Modbus devices without manual YAML configuration.

## 🚀 Quick Start

1. **Install via HACS**: Add repository `https://github.com/TCzerny/ha-modbus-manager`
2. **Add Integration**: Settings → Devices & Services → Add Integration → "Modbus Manager"
3. **Select Template**: Choose your device template
4. **Configure**: Enter connection parameters (IP, port, slave ID)
5. **Done**: Entities are automatically created

## 🆔 Entity ID Handling

- `unique_id` always includes the device prefix.
- `default_entity_id` is optional and defaults to `unique_id` if not set.
- If `default_entity_id` is set in a template, the entity will be created with that exact `entity_id`.

## 📋 Requirements

- Home Assistant 2025.1.0+
- Python 3.11+
- pymodbus >= 3.5.2

## 🏭 Supported Devices

- **Sungrow SHx Series**: All 36 SHx models with dynamic configuration
- **Sungrow SG Series**: Model selection for SG inverters
- **Sungrow iHomeManager EMS**: Separate iHomeManager energy management template
- **Sungrow SBR Battery**: Battery system template
- **Solvis SC2/SC3**: Heating controller template
- **Compleo eBox Professional**: EV charger integration

## 📚 Documentation

- **[Creating Templates](Creating-Templates)**: Complete guide for creating new device templates
- **[Services](Services)**: Available services and how to use them
- **[Sungrow SHx Dynamic](Sungrow-SHx-Dynamic)**: SHx inverter template documentation
- **[Sungrow SG Dynamic](Sungrow-SG-Dynamic)**: SG inverter template documentation
- **[Sungrow iHomeManager](Sungrow-iHomeManager)**: iHomeManager template documentation
- **[Sungrow SBR Battery](Sungrow-SBR-Battery)**: SBR battery template documentation
- **[Solvis SC3](Solvis-SC3)**: Solvis SC2/SC3 template documentation
- **[Compleo eBox Professional](Compleo-eBox-Professional)**: EV charger template documentation
- **[CHANGELOG](https://github.com/TCzerny/ha-modbus-manager/blob/main/CHANGELOG.md)**: Release history
- **[Full Template Documentation](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_Template.md)**: Detailed template reference

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/CONTRIBUTING.md) for guidelines.

**Want to add support for a new device?** Check out our [Creating Templates](Creating-Templates) guide!

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/TCzerny/ha-modbus-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/TCzerny/ha-modbus-manager/discussions)
