# Modbus Manager

Template-based Modbus integration for Home Assistant: connect devices through **hubs** and **YAML templates** without hand-writing Modbus entities.

## Quick start

1. Add this repo to **HACS** (Integrations) or install manually from [Releases](https://github.com/TCzerny/ha-modbus-manager/releases).
2. **Settings → Devices & services → Add integration → Modbus Manager.**
3. Set up the **hub** (TCP/RTU, host, port, timing).
4. **Add device** → choose a template → finish the device wizard.

More detail: **[User Guide](User-Guide)**.

## Wiki topics

| Topic | Page |
|--------|------|
| Using the integration | **[User Guide](User-Guide)** |
| Template YAML reference | **[Template Reference](Template-Reference)** (incl. **`[[mm:…]]`** cross-refs) |
| Authoring template YAML | **[Creating Templates](Creating-Templates)** → **[Template Reference](Template-Reference)** |
| Entity ID strategy & history | **[Entity ID strategy (repository)](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/ENTITY_ID_STRATEGY.md)** |
| Versions, limits, safety | **[Capabilities and Limits](Capabilities-and-Limits)** |
| Overrides in `config/` | **[Local Customization](Local-Customization)** |
| How to contribute (workflow, PRs) | **[Contributing](Contributing)** |
| Services | **[docs/SERVICES.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/SERVICES.md)** (repository only) |
| Migrate SHx from mkaiser YAML | **[Migration from mkaiser](Migration-from-mkaiser)** |
| mkaiser vs Modbus Manager IDs | **[Migration mkaiser unique_id comparison](Migration-mkaiser-unique-id-comparison)** |

**Repository:** [TCzerny/ha-modbus-manager](https://github.com/TCzerny/ha-modbus-manager) · **Changelog:** [CHANGELOG.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/CHANGELOG.md)

## Device-specific documentation (`docs/`)

Registers, supported models, and hardware notes live in the repo—one README per template:

### Supported (verified / primary)

- [Sungrow SHx Dynamic](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_sungrow_shx_dynamic.md)
- [Sungrow SG Dynamic](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_sungrow_sg_dynamic.md)
- [Sungrow SBR Battery](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_sungrow_sbr_battery.md)
- [Solvis SC2/SC3](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_solvis_sc3.md)
- [Compleo eBox Professional](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_compleo_ebox_professional.md)
- [Victron EV Charging Station](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_victron_ev_charging_station.md)
- [Sungrow AC011E Wallbox](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_sungrow_ac011e_wallbox.md)

### Needs testing (BETA / documentation-based)

- [Heidelberg Energy Control](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_heidelberg_energy_control.md)
- [Sungrow iHomeManager](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_iHomeManager.md)
- [BYD Battery Box](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_byd_battery_box.md)
- [Fronius GEN24 Dynamic](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_fronius_dynamic.md)
- [Growatt MIN/MOD/MAX Dynamic](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_growatt_min_mod_max_dynamic.md)
- [SMA Dynamic](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_sma_dynamic.md)
- [SolaX Dynamic](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/README_solax_dynamic.md)

## Support

- [Issues](https://github.com/TCzerny/ha-modbus-manager/issues)
- [Discussions](https://github.com/TCzerny/ha-modbus-manager/discussions)
