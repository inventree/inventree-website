---
name: inventree-autoipn-generator
author: MrRyzz
license: MIT
open_source: true
stable: true
maintained: true
pypi: true
package_name: inventree-autoipn-generator
github: https://github.com/MrRyzz/inventree-autoIPN-generator
gitlab:
source:
issue_tracker: https://github.com/MrRyzz/inventree-autoIPN-generator/issues
website:
categories:
  - Settings
  - Validation
  - Urls
  - UserInterface
tags:
  - Part
  - IPN
  - Category
  - Generator
---
Give each part category a prefix. When a new part is saved, it gets an IPN like `RES-0042`, without anyone typing it in.

- The IPN is written in the same save as the part, so no background worker is needed. CSV imports get IPNs too.
- Subcategories use their parent's prefix unless they have their own.
- An IPN someone typed in by hand is left alone.
- If there is no free IPN left, you get an error that says so. The plugin never makes a duplicate.

![Settings page](https://raw.githubusercontent.com/MrRyzz/inventree-autoIPN-generator/main/docs/images/settings-page.png)

## Installation

Go to *Admin Center → Plugins → Install Plugin* and enter `inventree-autoipn-generator` as the package name, or add it to `plugins.txt`. Then activate the plugin, and turn on *Enable URL integration* and *Enable interface integration* in *System Settings → Plugin Settings* for the settings page and the category tab.

Built and tested with InvenTree 1.7.5.

## Patterns

Patterns are picked from a few choices on the settings page, or written by hand:

| Token | Becomes |
| --- | --- |
| `{prefix}` | The category prefix. Subcategories without one use the nearest parent's. |
| `{seq:N}` | The next number in sequence, N digits, zero padded. |
| `{rand:N}` | A random N-digit number that no other part uses. |

A category can have its own pattern. Prefixes can be suggested from category names, imported and exported as JSON, and parts that already exist can get their IPNs in one go, with a preview first.

See the [README](https://github.com/MrRyzz/inventree-autoIPN-generator#readme) for the full guide.
