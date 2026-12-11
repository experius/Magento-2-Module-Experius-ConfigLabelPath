# experius/module-configlabelpath

## Description

`experius/module-configlabelpath` registers the Magento 2 module **Experius_ConfigLabelPath**. It improves the **Stores → Configuration** admin UI by showing each field’s configuration path in the comment area above the existing comment text. Developers and integrators can copy the exact XML/config path (for `config.xml`, `system.xml`, environment-specific overrides, or database config) without digging through source or core configuration structure files.

## Requirements

| Requirement | Source |
|-------------|--------|
| **Package** | `experius/module-configlabelpath` (`composer.json`) |
| **Module** | `Experius_ConfigLabelPath` (`registration.php`, `etc/module.xml`) |
| **Module version** | `1.0.0` (`etc/module.xml` `setup_version`) |
| **PHP / Magento constraints** | Not declared in `composer.json` (`require` is empty) |
| **Declared module dependencies** | None in `etc/module.xml` (no `<sequence>`) |

At runtime the module plugins `Magento\Config\Model\Config\Structure\Element\Field`, so a working Magento 2 installation with the core **Configuration** admin structure is required.

## Installation

```bash
composer require experius/module-configlabelpath
bin/magento module:enable Experius_ConfigLabelPath
bin/magento setup:upgrade
bin/magento cache:flush
```

## Configuration

This module has no `etc/adminhtml/system.xml`, `etc/config.xml`, `etc/acl.xml`, or other store-scoped settings. **No admin configuration is required.** After installation and cache flush, config paths appear automatically on configuration fields that render a comment via the core `Field` element.

## Features and usage

1. Open **Stores → Configuration** in the Magento admin.
2. Open any configuration section that uses standard system configuration fields.
3. For each field that has (or can have) a comment, the **config path** is shown first in gray text (`#808080`, `1.1rem`), on its own line, followed by the original comment HTML.

The path is `getConfigPath()` when set on the field; otherwise `getPath()` from the configuration structure element.

Example appearance (conceptual):

```text
general/locale/code
[original field comment, if any]
```

Use the displayed path in:

- `app/etc/config.php` or `env.php` overrides
- `system.xml` / `config.xml` lookups
- Direct `core_config_data` queries (path column)

No frontend storefront behavior is added; changes apply only in admin configuration UI.

## Technical reference

### Plugins

| Plugin name | Type | Sort order | Method | Behavior |
|-------------|------|------------|--------|----------|
| `Experius_ConfigLabelPath_Plugin_Magento_Config_Model_Config_Structure_Element_Field` | `Magento\Config\Model\Config\Structure\Element\Field` | `10` | `afterGetComment` | Prepends HTML showing the escaped config path before the existing comment |

Defined in `etc/di.xml`. Implementation: `Experius\ConfigLabelPath\Plugin\Magento\Config\Model\Config\Structure\Element\Field`.

### Not present in this module

The codebase does not include:

- CLI console commands
- Cron jobs (`etc/crontab.xml`)
- Event observers (`etc/events.xml`)
- Class preferences (`<preference>` in DI)
- `db_schema.xml` / install or upgrade scripts / data patches
- Web API (`etc/webapi.xml`)
- Admin controllers, layouts, templates, or RequireJS

## Uninstall

Disable and remove the package:

```bash
bin/magento module:disable Experius_ConfigLabelPath
composer remove experius/module-configlabelpath
bin/magento setup:upgrade
bin/magento cache:flush
```

If you use `module:uninstall` (and Composer-based uninstall is set up for the package), you may use Magento’s standard uninstall flow for the module name `Experius_ConfigLabelPath` instead.

## License

See [LICENSE.txt](LICENSE.txt) (OSL 3.0).

## Changelog

No `CHANGELOG` file is present in this repository.