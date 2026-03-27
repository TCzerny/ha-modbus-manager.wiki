# Capabilities and limits

## Versions

See root [README.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/README.md) for current **Home Assistant**, **Python**, and **pymodbus** expectations. The integration may not load on older cores.

## Safety and responsibility

The integration reads and can **write** Modbus registers (depending on the template). You are responsible for validating behavior with your firmware and site. The project README states **use at your own risk**.

## Connectivity

- If the Modbus host is **unreachable**, entities become **unavailable** (normal Home Assistant behavior).
- Home Assistant’s Modbus stack retries TCP on its own schedule (see core behavior).

## Multi-device and prefixes

- Each device **prefix** must be **unique across your entire Home Assistant instance** for **all** Modbus Manager devices—not only among devices on the **same hub**. Example: two Sungrow SHxRT inverters (on one Modbus line or on two separate hubs) must use **different** prefixes (e.g. `sg_house` and `sg_garage`), not the same value like `sg` twice. Otherwise `unique_id` / `entity_id` values collide in the entity registry.
- Prefixes also keep entities distinct when **several devices share one hub** (e.g. inverter + battery with different prefixes).
- Some options (e.g. **entity IDs without prefix**) are only safe when **at most one** affected device uses that mode **instance-wide** (collisions can also occur **across hubs**). Details: affected templates (e.g. Sungrow SHx migration).

## Templates and filtering

- **Dynamic** templates hide or show blocks based on your answers in the UI (model, meter type, firmware, etc.).
- Wrong options can hide needed entities or expose invalid controls—always match the wizard to your installation.

## Performance

- The integration batches reads where possible; **[docs/SERVICES.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/SERVICES.md)** describes `modbus_manager.performance_monitor` for insight.

## What the Wiki does *not* replace

- **Per-device register lists** and hardware-specific notes live in **`docs/README_*.md`** in the repo (linked from **[Home](Home)**).
