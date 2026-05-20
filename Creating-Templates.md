# Creating device templates

This page is a **router**: YAML structure and semantics live only in **[Template Reference](Template-Reference)**. **How to fork, document, test, and open a PR** is **[Contributing](Contributing)**.

## Read first

1. **[User Guide](User-Guide)** — hubs, devices, prefixes (instance-wide uniqueness).
2. **[Template Reference](Template-Reference)** — while editing YAML (`sensors`, `controls`, `condition`, `byte_order`, `map`, calculated sensors, **`[[mm:…]]` cross-references**, etc.).
3. **[Entity ID strategy (repository)](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/ENTITY_ID_STRATEGY.md)** — when choosing `entity_id_strategy` or writing calculated/binary templates that reference other entities.
4. **[Contributing](Contributing)** — repository workflow and PR expectations.

## Device doc in the repo

Add `docs/README_<your_device>.md`, link it from the root [README.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/README.md) and from **[Home](Home)**.

## Local overrides

For edits under your HA `config/` without changing the integration tree, see **[Local Customization](Local-Customization)**.

## Related

- **[Capabilities and Limits](Capabilities-and-Limits)** — versions, constraints, safety  
