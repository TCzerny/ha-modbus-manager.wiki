# Local customization

You can supply **your own YAML templates** without modifying the `custom_components` tree.

## Custom template directory

Place YAML files under:

```text
<config>/modbus_manager/templates/
```

(`<config>` is your Home Assistant configuration directory—the same folder that contains `configuration.yaml`.)

**Not** `custom_templates`, **not** inside `custom_components/`. The integration resolves this path in code as `config_dir/modbus_manager/templates` (see `get_custom_template_dir()` in [`template_loader.py`](https://github.com/TCzerny/ha-modbus-manager/blob/main/custom_components/modbus_manager/template_loader.py).)

## Behavior

- Custom templates are loaded from that folder.
- A custom file **with the same template name** as a built-in one **overrides** the built-in definition (highest priority).
- Built-in templates live under `custom_components/modbus_manager/device_templates/` in the repository.

## When to use this

- One-off register tweaks or experimental mappings on your system.
- Faster iteration before contributing upstream (see **[Contributing](Contributing)** and **[Creating Templates](Creating-Templates)**).

## Reference

Full YAML field documentation: **[Template-Reference](Template-Reference)**.
