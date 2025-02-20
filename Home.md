# rKonik GTM Plugin Wiki

Welcome to the official Wiki for the **rKonik GTM** plugin – a lightweight, powerful Joomla system plugin designed to simplify the integration of Google Tag Manager (GTM) into your website.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technical Requirements](#technical-requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Plugin Manifest & Files](#plugin-manifest--files)
- [Usage & Functionality](#usage--functionality)
- [Troubleshooting](#troubleshooting)
- [Changelog](#changelog)
- [Contributing](#contributing)
- [License](#license)
- [References](#references)

---

## Overview

**rKonik GTM** is built to help you integrate Google Tag Manager seamlessly into Joomla 4 and newer versions. The plugin injects the necessary GTM scripts automatically into your website’s output. Whether you are a beginner needing a quick setup or an advanced user requiring custom dataLayer configuration, this plugin caters to both scenarios.

[[Screenshot: Home page of the plugin on the Joomla Extensions Manager]]

---

## Features

- **Quick and Simple Integration:**  
  Just enter your GTM ID and let the plugin handle the rest.
  
- **Customizable Data Layer:**  
  Advanced users can modify the dataLayer name for specialized tracking and analytics.

- **Optimized for Joomla:**  
  Designed specifically for Joomla 4+ and tested on multiple versions (including Joomla 5+).

- **Automatic Script Injection:**  
  Automatically injects both the main GTM script and the noscript fallback into your site’s output.

[[Screenshot: Plugin settings page showing GTM ID and dataLayer configuration]]

---

## Technical Requirements

- **PHP:** Minimum 7.2.5  
- **Joomla:** Minimum version 4.0  
- **Supported Joomla Versions:** 4.4, 4.3, 4.2, 4.1, 4.0, and 5+

---

## Installation

To install **rKonik GTM**, follow these steps:

1. **Download the Extension Package:**  
   Get the latest release from the [GitHub Releases](https://github.com/rkonikpl/rkonik-GTM/releases) page.

2. **Install via Joomla Extension Manager:**  
   - Log into your Joomla Administrator panel.
   - Navigate to **Extensions > Manage > Install**.
   - Upload the package file.
   
   [[Screenshot: Joomla Extension Manager with package upload dialog open]]

3. **Verify Installation:**  
   Ensure that the plugin is listed and enabled in the **Extensions > Plugins** section under the **System** group.

For more details, refer to the official [Joomla documentation on installing extensions](https://docs.joomla.org/Installing_an_extension).

---

## Configuration

After installation, configure the plugin settings:

1. **Access the Plugin Settings:**  
   - Go to **Extensions > Plugins**.
   - Filter by "System" and search for "rKonik GTM".
   - Open the plugin to view its parameters.

2. **Enter Your GTM ID:**  
   Input your Google Tag Manager ID (e.g., `GTM-XXXXXX`).  
   *Note: The plugin validates the format to ensure the ID starts with "GTM-" followed by alphanumeric characters.*

3. **Optional – Rename dataLayer:**  
   Enable the `renameDataLayer` option if you wish to customize the name of the data layer.  
   Provide a custom name in the `dataLayerName` field (defaults to "dataLayer").

[[Screenshot: Plugin configuration page highlighting the GTM ID and dataLayer fields]]

---

## Plugin Manifest & Files

The plugin's manifest file (XML) and installation script define its structure and requirements. Key details include:

- **Manifest File (`rkonikgtm.xml`):**  
  - Defines the plugin type (`plugin`), group (`system`), name, author, version, and other metadata.
  - Specifies which files are part of the plugin (e.g., `rkonikgtm.php` and `index.html`).
  - Configures language files for multi-language support (English and Polish).
  - Includes configuration fields for GTM ID and dataLayer customization.

- **Installation Script (`script.php`):**  
  - Sets the minimum Joomla version (4.0) and PHP version.
  - Ensures compatibility during installation and upgrades.

These files ensure that the plugin integrates smoothly with Joomla's extension system.

[[Screenshot: Code snippet from the manifest file highlighting key metadata]]

---

## Usage & Functionality

The **rKonik GTM** plugin works by hooking into Joomla's rendering process:

- **onBeforeRender:**  
  Injects the primary GTM JavaScript into the `<head>` of your HTML output using Joomla’s WebAssetManager.

- **onAfterRender:**  
  Inserts a noscript version of the GTM iframe immediately after the opening `<body>` tag for fallback support.

This dual-hook approach ensures that GTM is properly loaded for both modern browsers and those with JavaScript disabled.

[[Diagram: Flowchart showing how onBeforeRender and onAfterRender integrate GTM into the page]]

---

## Troubleshooting

- **GTM ID Format Issues:**  
  If the provided GTM ID does not match the expected format (must start with "GTM-"), the plugin will log an error and default to a placeholder value.  
  Check your Joomla logs (located in the directory specified by `log_path` in your `configuration.php`) for any error messages.

- **Plugin Not Injecting Scripts:**  
  Ensure that:
  - The plugin is enabled.
  - You are viewing a front-end page (not in the administrator area).
  - The document type is HTML.
  
- **Log Files Location:**  
  Joomla logs are typically located in the `/logs` folder in your Joomla root directory. Refer to your configuration for the exact path.

[[Screenshot: Example of a Joomla log file entry related to the plugin]]

---


## Changelog

For a detailed list of changes, improvements, and bug fixes, please refer to the [changelog.xml](https://raw.githubusercontent.com/rkonikpl/rkonik-GTM/main/changelog.xml) on GitHub.

---

## License

This project is released under the GNU General Public License (GNU/GPL).  
For more information, please see the [LICENSE](LICENSE) file.

---

## References

- [Joomla Plugin Documentation](https://docs.joomla.org/Plugin)
- [Google Tag Manager Web Documentation](https://developers.google.com/tag-platform/tag-manager/web)
- [Joomla Extension Installation Guide](https://docs.joomla.org/Installing_an_extension)

---

*Thank you for using rKonik GTM! For additional support or inquiries, please contact [extensions@rkonik.com](mailto:extensions@rkonik.com) or visit [rkonik.com](http://rkonik.com).*
