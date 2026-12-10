# AutoLoad Forge

<p align="center">
  <img src="https://img.shields.io/badge/WordPress-6.4%2B-21759B?logo=wordpress&logoColor=white" alt="WordPress 6.4+">
  <img src="https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white" alt="PHP 7.4+">
  <img src="https://img.shields.io/badge/Tested%20up%20to-7.2-21759B?logo=wordpress&logoColor=white" alt="Tested up to 7.2">
  <img src="https://img.shields.io/badge/License-GPLv2%2B-3DA639?logo=gnu&logoColor=white" alt="License GPLv2+">
  <img src="https://img.shields.io/badge/version-1.2.1-brightgreen" alt="Version 1.2.0">
  <img src="https://img.shields.io/badge/deletes%20nothing-safe-blue" alt="Deletes nothing">
</p>

<p align="center">
  <b>Find what's bloating your autoloaded options and trim it, safely.</b><br>
  A single Tools screen that shows the weight, names the likely culprit, and lets you switch autoload off without deleting a thing.
</p>

---

## The problem

Every WordPress request loads your autoloaded options together, in one query, before anything else runs. Plugins keep adding to that pile, and plenty of it doesn't need to be there on every page. Let it grow into the megabytes and the whole site carries the weight on each load.

Most fixes mean opening phpMyAdmin and running raw SQL against `wp_options`, which is exactly where people get nervous. AutoLoad Forge keeps it inside wp-admin and keeps it reversible.

## What you get

| | |
|---|---|
| **The number** | Total autoloaded size and how many options make it up, with a health status (healthy → getting heavy → too heavy). |
| **The offenders** | Your largest autoloaded options, biggest first. |
| **The culprit** | A best-effort match of each option to the plugin that likely created it. |
| **The leftovers** | Options that seem to come from a plugin you have installed but not activated get an "(inactive)" badge, and a card adds up how many there are and how much data they carry. These are often the easiest ones to switch off. |
| **The fix** | One click to stop an option autoloading. It stays in the database, it just stops loading on every request. |
| **The undo** | A list of everything you've switched off, each with a restore button. |
| **The watch** | A weekly check that shows a dismissible notice if autoloaded data grows too heavy, plus a Site Health test that flags it. |

## Why it's safe

AutoLoad Forge never deletes an option. Switching autoload off changes one flag: whether WordPress loads that option automatically on every page. The data stays put and fully intact. If something turns out to need it, WordPress still reads it on demand, and you can restore autoloading from the same screen.

That's the deliberate difference from "one-click database cleaner" plugins. Nothing here is destructive, so nothing here is a gamble.

## Installation

**From your dashboard**

1. Download this repository as a ZIP.
2. **Plugins → Add New → Upload Plugin**, pick the ZIP, install and activate.

**Manually**

1. Copy the `autoloadforge` folder into `wp-content/plugins/`.
2. Activate **AutoLoad Forge**.

Then open **Tools → AutoLoad Forge**.

## How to use it

1. Open **Tools → AutoLoad Forge**. The cards up top tell you the total autoloaded size and whether it's in a good range.
2. Scan the largest-options table. The "Likely source" column tells you which plugin most rows belong to, and "(inactive)" marks options from plugins that are installed but not active.
3. For anything you know doesn't need to load on every page, click **Stop autoloading**.
4. Changed your mind, or something needs it back? Find it under **Switched off by AutoLoad Forge** and click **Restore autoloading**.

## Screenshot

![The AutoLoad Forge screen with totals, the largest autoloaded options, and the stop-autoloading action](.wordpress-org/screenshot-1.png)

## Requirements

- WordPress 6.4 or newer (uses the core autoload API added in 6.4)
- PHP 7.4 or newer

## Changelog

The full changelog lives in [`readme.txt`](readme.txt). Recent releases:

### 1.2.1
- Moved the "Tested up to" value out of the main plugin file. It now lives only in readme.txt, as WordPress.org requires. No feature changes.

### 1.2.0
- New: options that look like leftovers from an installed but inactive plugin now get an "(inactive)" badge next to their likely source.
- New: a summary card shows how many autoloaded options seem to come from inactive plugins and how much data they add. These are often the easiest ones to switch off. The match is still a best guess based on the option name.

### 1.1.1
- Tested and confirmed compatible with WordPress 7.1.4.

### 1.1.0
- New: a weekly automatic audit keeps an eye on your autoloaded options and nudges you with a dismissible notice if they grow too heavy, so you do not have to remember to check.
- New: a WordPress Site Health test reports your autoloaded size and flags when it goes past the recommended ceiling, with a link straight to the AutoLoad Forge screen.
- The screen now shows when the last automatic check ran and whether your autoload size went up or down since the previous one.

### 1.0.2
- Display name is now "AutoLoad Forge".

### 1.0.1
- Display name updated.

### 1.0.0
- First release: autoload overview, per-option source guess, and a reversible switch to stop and restore autoloading.

## Support

Find it useful? You can [buy me a coffee on Ko-fi](https://ko-fi.com/gunjanjaswal).

Bug or idea? Open an issue, or email [hello@gunjanjaswal.me](mailto:hello@gunjanjaswal.me).

## Author

**Gunjan Jaswal**

- Website: [gunjanjaswal.me](https://www.gunjanjaswal.me)
- Email: [hello@gunjanjaswal.me](mailto:hello@gunjanjaswal.me)
- Ko-fi: [ko-fi.com/gunjanjaswal](https://ko-fi.com/gunjanjaswal)
- GitHub: [github.com/gunjanjaswal](https://github.com/gunjanjaswal)
- WordPress.org: [wordpress.org/plugins/autoloadforge](https://wordpress.org/plugins/autoloadforge/)

## License

Released under the [GPLv2 or later](https://www.gnu.org/licenses/gpl-2.0.html).
