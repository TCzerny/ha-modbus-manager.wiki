# Contributing

Thank you for helping improve Modbus Manager. This page describes **how to contribute** (workflow, repository layout, PRs, testing). It does **not** document YAML template syntax—that is **[Template Reference](Template-Reference)** only.

## What we are looking for

We especially welcome **new or improved device templates** (YAML under `custom_components/modbus_manager/device_templates/`), tested against real hardware where possible.

**High-interest areas** (examples, not an exhaustive list): additional solar inverters, heat pumps, EV chargers, batteries, meters, and industrial Modbus devices. Check [Issues](https://github.com/TCzerny/ha-modbus-manager/issues) before starting large work to avoid duplication.

Prefer **dynamic templates** (model/options-driven) when the device family needs it; simpler static templates are fine for straightforward devices. For field names, data types, `dynamic_config`, `condition`, controls, calculated sensors, etc., use **[Template Reference](Template-Reference)** while you author YAML.

For **calculated** / **binary** cross-entity references, use **`[[mm:…]]`** markers (see **[Template Reference — Cross-entity references](Template-Reference#cross-entity-references-mm)**). Per-device **`entity_id_strategy`** and migration/history rules: **[Entity ID strategy (repository)](https://github.com/TCzerny/ha-modbus-manager/blob/main/docs/ENTITY_ID_STRATEGY.md)**.

## Before you open a PR

1. Read **[User Guide](User-Guide)** — hubs, devices, prefixes (**prefixes must be unique instance-wide**; see **[Capabilities and Limits](Capabilities-and-Limits)**).
2. Read **[Template Reference](Template-Reference)** — authoritative template YAML documentation.
3. Skim existing templates in [`device_templates/`](https://github.com/TCzerny/ha-modbus-manager/tree/main/custom_components/modbus_manager/device_templates) for patterns that match your device class.

## Contribution workflow

1. **Fork** the [repository](https://github.com/TCzerny/ha-modbus-manager) and create a branch from `main`.
2. **Add or update** the template YAML in `custom_components/modbus_manager/device_templates/` (filename should match the template’s logical name / conventions used in the repo).
3. **Add device documentation** in the repo as `docs/README_<device>.md` (registers, models, wiring, limitations). Link that file from the root **[README.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/README.md)** (Supported devices / Documentation sections) and add a line on **[Home](Home)** so the Wiki device list stays complete.
4. **Run checks locally** if you can: the repo uses **[pre-commit](https://github.com/TCzerny/ha-modbus-manager/blob/main/.pre-commit-config.yaml)** (formatting, linting). Install pre-commit and run `pre-commit run --all-files` before pushing when possible.
5. **Test** with a real device when feasible; if not, state clearly in the PR that the template is documentation-based or needs community testing (see **[Capabilities and Limits](Capabilities-and-Limits)** for BETA expectations).
6. **Open a Pull Request** against `main` with a short description of the device, what you tested, and any known limitations.

## PR expectations

- **No duplicate YAML reference** in the PR body—point reviewers to **[Template Reference](Template-Reference)** for schema questions.
- **Honest status**: mark risky or untested areas; use README “needs testing” / BETA wording where appropriate.
- **Translations**: if you add user-visible options or entities that need UI strings, update translation files under `custom_components/modbus_manager/translations/` when the project expects it (follow existing templates).

## Local-only experiments

To override or try templates without forking paths inside `custom_components`, see **[Local Customization](Local-Customization)** (`config/modbus_manager/templates/`).

## Getting help

- **[GitHub Issues](https://github.com/TCzerny/ha-modbus-manager/issues)** — bugs and focused requests  
- **[GitHub Discussions](https://github.com/TCzerny/ha-modbus-manager/discussions)** — broader questions  
- The repository still contains a short **[CONTRIBUTING.md](https://github.com/TCzerny/ha-modbus-manager/blob/main/CONTRIBUTING.md)** file (entry point and links); the **workflow above is canonical on this Wiki page**.

## Community

Be respectful and constructive. Share register knowledge and test results so templates stay accurate and safe for real installations.
