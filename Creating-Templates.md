# Creating device templates

This page is a **short entry point**. The full YAML schema, field reference, and examples live in **[Template-Reference](Template-Reference)**.

## Before you start

1. Read **[User Guide](User-Guide)** for how hubs, devices, and prefixes work.
2. Use **[Template-Reference](Template-Reference)** while editing YAML (`sensors`, `controls`, `condition`, `byte_order`, `map`, calculated sensors, etc.).
3. Prefer a **device-specific doc** in the repo: add `docs/README_<your_device>.md` and link it from the root [README.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/README.md) and from **[Home](Home)**.

## Workflow

1. Add or extend a template under `custom_components/modbus_manager/device_templates/` in a fork.
2. Validate against real hardware where possible; mark BETA or “needs testing” honestly.
3. Open a PR following **[CONTRIBUTING.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/CONTRIBUTING.md)**.
4. For **local-only** changes without forking the component tree, see **[Local-Customization](Local-Customization)**.

## Related

- **[Capabilities and limits](Capabilities-and-Limits)** — versions, constraints, and safety expectations  
- **[Contributing (Wiki)](Contributing)** — pointer to repo contributing guide  
