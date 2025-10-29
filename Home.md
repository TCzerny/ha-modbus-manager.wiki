# Modbus Manager

A template-based Modbus integration for Home Assistant that simplifies connecting Modbus devices without manual YAML configuration.

## 🚀 Quick Start

1. **Install via HACS**: Add repository `https://github.com/TCzerny/ha-modbus-manager`
2. **Add Integration**: Settings → Devices & Services → Add Integration → "Modbus Manager"
3. **Select Template**: Choose your device template
4. **Configure**: Enter connection parameters (IP, port, slave ID)
5. **Done**: Entities are automatically created

## 📋 Requirements

- Home Assistant 2025.1.0+
- Python 3.11+
- pymodbus >= 3.5.2

## 🏭 Supported Devices

- **Sungrow SHx Series**: All 36 SHx models with dynamic configuration
- **Sungrow SG Series**: Model selection for SG inverters
- **Compleo eBox Professional**: EV charger integration
- **Sungrow SBR Battery**: Battery system template

## 📚 Documentation

- **[Template Documentation](docs/README_Template.md)**: Complete guide for creating templates
- **[Device Templates](docs/)**: Device-specific documentation
- **[CHANGELOG](https://github.com/TCzerny/ha-modbus-manager/blob/main/CHANGELOG.md)**: Release history

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/CONTRIBUTING.md) for guidelines.

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/TCzerny/ha-modbus-manager/issues)
- **Discussions**: [GitHub Discussions](https://github.com/TCzerny/ha-modbus-manager/discussions)
