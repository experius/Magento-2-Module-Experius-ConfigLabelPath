![Config Label Path](docs/images/banner.svg)

# experius/module-configlabelpath

## Business value / Commercial overview

### Problem and audience

Magento stores hundreds of settings under **Stores → Configuration**. Each setting has an internal **configuration path** (for example `general/locale/code`) used in the database, deployment config, and module XML. That path is not shown in the default admin UI, so finding it means searching code, documentation, or `core_config_data`.

This module addresses that gap **for people who work on or operate a Magento shop**:

| Audience | How they benefit |
|----------|------------------|
| **Developers and agencies** | See the exact path while browsing admin settings—useful for `env.php` / `config.php`, imports, scripts, and support tickets. |
| **Shop administrators / merchants** | Clearer context when a field comment is shown (path appears above the comment); no extra training or screens required. |
| **Account managers / sales (overview)** | Low-footprint developer aid: no merchant-facing storefront change, no new menu, no license configuration in this package—install via Composer and enable the module. |

The module does not target **B2C/B2B customers** on the storefront: there is no customer-facing behavior in the code.

### Key benefits and example scenarios

- **Faster configuration work:** An admin opens **Stores → Configuration**, navigates to a setting, and reads the gray path line above the field comment to copy into a ticket or override file.
- **Fewer wrong paths in deployments:** Paths are taken from Magento’s configuration structure (`getConfigPath()` or `getPath()`), not guessed from labels.
- **Zero merchant setup:** No new admin configuration pages; behavior is automatic after the module is enabled (see Installation).

### Who sees what, and where

| Role | Storefront | Admin | CLI |
|------|------------|-------|-----|
| **Customer (guest or logged in)** | No change | Not applicable | Not applicable |
| **Admin user** with access to **Stores → Configuration** | No change | Config path line on fields that use the core `Field` comment output | No change |
| **Developer** | No change | Same as admin when using configuration UI | No module-specific commands |

### Related Experius / merchant dependencies

- **Composer package:** `experius/module-configlabelpath` only.
- **`composer.json` `require`:** empty — no other Experius (or third-party) packages are declared as dependencies.
- **`etc/module.xml`:** no `<sequence>` — no declared hard dependency on other Magento or Experius modules (runtime use of core `Magento\Config` is implicit via the plugin target class).

### Limitations — what this module does **not** do

- Does not add, change, or save configuration values—only **displays** the path in the comment HTML.
- Does not change the **storefront**, checkout, customer account, or catalog.
- Does not add admin menus, grids, cron jobs, REST/GraphQL APIs, email, or reports.
- Does not provide toggles to turn the path display on/off (no `system.xml` in this module).
- Fields that do not render comments through `Magento\Config\Model\Config\Structure\Element\Field::getComment()` are not altered by this plugin.
- Does not declare PHP, Magento, Luma, or Hyvä compatibility in `composer.json`; theme/admin theme behavior follows whatever renders the standard Magento configuration form.

---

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

### Compatibility notes (from repository code only)

| Topic | In this codebase |
|-------|------------------|
| **PHP version** | Not constrained in `composer.json`. |
| **Magento edition / version** | Not constrained in `composer.json`. Plugin targets core class `Magento\Config\Model\Config\Structure\Element\Field` (standard admin configuration). |
| **Luma vs Hyvä (storefront)** | No `view/frontend` assets; **no storefront impact** regardless of theme. |
| **Admin UI / Hyvä Admin / Mage-OS admin** | Not referenced in PHP, XML, or `composer.json` on this branch. Behavior depends on whether the configuration screen still uses the same `Field::getComment()` pipeline. |
| **Autoload** | PSR-4 `Experius\ConfigLabelPath\` → package root (`composer.json`). |

## Installation

```bash
composer require experius/module-configlabelpath
bin/magento module:enable Experius_ConfigLabelPath
bin/magento setup:upgrade
bin/magento cache:flush
```

## Configuration

### Module-owned settings

This module ships **no** merchant-facing configuration of its own:

| Artifact | Present in repo? |
|----------|------------------|
| `etc/adminhtml/system.xml` | No |
| `etc/config.xml` | No |
| `etc/adminhtml/menu.xml` | No |
| `etc/acl.xml` | No |

**No config paths, labels, scopes, or defaults are defined by this module.** After installation and cache flush, paths appear automatically on configuration fields that render a comment via the core `Field` element.

### Admin paths affected (read-only UX)

| Admin area | Path | What changes |
|------------|------|--------------|
| Configuration | **Stores → Configuration** (core Magento menu) | Field comments gain a leading line with the config path (see Features and usage). |

No new admin screens, grids, or system configuration sections are added.

## Features and usage

1. Open **Stores → Configuration** in the Magento admin.
2. Open any configuration section that uses standard system configuration fields.
3. For each field whose comment is built through `Field::getComment()`, the **config path** is shown first in gray text (`#808080`, `1.1rem`), on its own line, followed by the original comment HTML.

The path is `getConfigPath()` when set on the field; otherwise `getPath()` from the configuration structure element.

Example appearance (conceptual):

```text
general/locale/code
[original field comment, if any]
```

Use the displayed path in:

- `app/etc/config.php` or `env.php` overrides
- `system.xml` / `config.xml` lookups
- Direct `core_config_data` queries (`path` column)

No frontend storefront behavior is added; changes apply only in admin configuration UI.

## Technical reference

Repository layout (all deployable code):

```text
registration.php
composer.json
etc/module.xml
etc/di.xml
Plugin/Magento/Config/Model/Config/Structure/Element/Field.php
```

### Dependency injection (`etc/di.xml`)

| Kind | Name / target | Details |
|------|----------------|---------|
| **Plugin** | `Experius_ConfigLabelPath_Plugin_Magento_Config_Model_Config_Structure_Element_Field` | On `Magento\Config\Model\Config\Structure\Element\Field`, `sortOrder="10"`, `disabled="false"`, class `Experius\ConfigLabelPath\Plugin\Magento\Config\Model\Config\Structure\Element\Field` |

### Plugins (detail)

| Plugin name | Subject class | Method | Sort order | Behavior |
|-------------|---------------|--------|------------|----------|
| `Experius_ConfigLabelPath_Plugin_Magento_Config_Model_Config_Structure_Element_Field` | `Magento\Config\Model\Config\Structure\Element\Field` | `afterGetComment` | `10` | Computes `$configPath = $field->getConfigPath() ?: $field->getPath()`; returns HTML: gray `<span>` with `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`, `<br/>`, then original `$result` comment HTML. |

### Observers and events

| Item | Status |
|------|--------|
| `etc/events.xml` | **Not present** |
| `etc/adminhtml/events.xml` | **Not present** |
| `etc/frontend/events.xml` | **Not present** |

No observers are registered.

### Class preferences

| Item | Status |
|------|--------|
| `<preference>` entries in `etc/di.xml` | **None** (only `<plugin>`) |
| `etc/adminhtml/di.xml`, `etc/frontend/di.xml`, `etc/webapi_rest/di.xml`, etc. | **Not present** |

### Cron

| Item | Status |
|------|--------|
| `etc/crontab.xml` | **Not present** |

No scheduled jobs.

### CLI commands

| Item | Status |
|------|--------|
| `Console/Command` classes | **Not present** |
| `etc/di.xml` command registration | **Not present** |

No `bin/magento` commands are added by this module.

### Database

| Item | Status |
|------|--------|
| `etc/db_schema.xml` | **Not present** |
| `Setup/InstallSchema.php`, `UpgradeSchema.php`, `InstallData.php`, `UpgradeData.php` | **Not present** |
| `Setup/Patch/*` | **Not present** |

The module does not create or alter tables or columns.

### Web API

| Item | Status |
|------|--------|
| `etc/webapi.xml` | **Not present** |
| `etc/webapi_rest/` / GraphQL | **Not present** |

No REST or GraphQL endpoints.

### ACL

| Item | Status |
|------|--------|
| `etc/acl.xml` | **Not present** |

Access to the only affected UI remains governed by **existing** Magento ACL for **Stores → Configuration** (not extended by this module).

### Frontend and admin presentation assets

| Item | Status |
|------|--------|
| `view/frontend/layout/*.xml` | **Not present** |
| `view/frontend/templates/` | **Not present** |
| `view/frontend/web/js/` | **Not present** |
| `view/adminhtml/layout/*.xml` | **Not present** |
| `view/adminhtml/templates/` | **Not present** |
| `view/adminhtml/web/js/` | **Not present** |

Presentation change is **inline HTML** returned from the plugin on top of core configuration field comments—no layout handles, blocks, templates, or RequireJS in this package.

### Controllers and routes

| Item | Status |
|------|--------|
| `Controller/` | **Not present** |
| `etc/frontend/routes.xml`, `etc/adminhtml/routes.xml` | **Not present** |

### Translations

| Item | Status |
|------|--------|
| `i18n/*.csv` | **Not present** |

Config paths shown are technical strings from Magento structure, not module-defined phrases.

### Caching / indexing

| Item | Status |
|------|--------|
| Custom cache types or `cache.xml` | **Not present** |
| `Indexer` / `mview.xml` | **Not present** |

Standard `bin/magento cache:flush` after install is sufficient per Installation.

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