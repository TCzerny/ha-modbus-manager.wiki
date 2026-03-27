# User Guide

## What Modbus Manager does

Modbus Manager is a **template-based** Home Assistant integration: you add a **hub** (TCP/RTU connection), then **devices** from YAML templates. Entities are created from the template definition—no manual Modbus YAML per entity.

## Quick start

1. Install via **HACS** or copy `custom_components/modbus_manager` (see root [README.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/README.md)).
2. **Settings → Devices & services → Add integration → Modbus Manager.**
3. Configure the **hub** (host, port, slave ID, timeouts/delays as prompted).
4. **Add device** → pick a **template** → complete the **dynamic/options** steps for your hardware.
5. Entities appear under the Modbus Manager device; use **Configure** on the hub or device to adjust options later.

## Hubs and devices

- One **hub** is one Modbus connection (e.g. one IP:502 or one serial line).
- Multiple **devices** can share a hub (e.g. inverter + battery) when slave IDs and templates allow it.
- Each device uses a **prefix**. Prefixes must be **unique for every Modbus Manager device in Home Assistant** (all hubs). Example: two SH inverters need two different prefixes—even if they are on different hubs.

## Entity IDs

- **`unique_id`** always includes the device prefix (registry stability).
- **`entity_id`** is normally derived from `unique_id` (with prefix), unless the template sets `default_entity_id` or you use options such as **entity IDs without prefix** (see **[Capabilities and limits](Capabilities-and-Limits)** and **[Migration from mkaiser](Migration-from-mkaiser)** for SHx).

## Template YAML

Authoring and field reference: **[Template-Reference](Template-Reference)**.

## Services

Integration services are documented in the repository: **[docs/SERVICES.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/SERVICES.md)**.

## Device-specific documentation

Registers, models, and wiring notes are **not** duplicated in the Wiki. Use the per-device files in **`docs/`** (linked from **[Home](Home)**).

## Further reading

- **[Capabilities and limits](Capabilities-and-Limits)**  
- **[Local customization](Local-Customization)**  
- **[Contributing](Contributing)**  
