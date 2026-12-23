<p align="center">
    <img width="128" height="128" src="https://github.com/user-attachments/assets/4cc4c153-ff5c-442d-af8a-bec7cc0707de" />
</p>

**Pressidium Cookie Consent** makes it easy to add a stylish, customizable cookie consent banner to your website and conditionally load third-party scripts (analytics, performance, targeting, etc.) based on the user-selected preferences to help you comply with EU GDPR cookie law, CCPA, and similar regulations.

## Requirements

- **WordPress 6.0** or later
- **PHP 8.1** or later

Some features have additional requirements:

- [AI Integration](https://github.com/pressidium/pressidium-cookie-consent/wiki/AI-Integration) via WordPress AI requires **WordPress 7.0** or later (OpenAI and Gemini work on any supported WordPress version)
- The [MCP server](https://github.com/pressidium/pressidium-cookie-consent/wiki/MCP-Server) requires **WordPress 6.9** or later, and the [MCP Adapter](https://wordpress.org/plugins/mcp-adapter/) plugin


## Installation

### Automatic installation

![Installing Pressidium Cookie Consent](https://github.com/user-attachments/assets/0207aaf8-d39e-4a59-bd2b-bc876c438b42)

Automatic installation is the easiest option — WordPress will handle the file transfer, and you won’t need to leave your web browser.

1. Log in to your WordPress dashboard
2. Navigate to the “Plugins” menu
3. Search for “Pressidium Cookie Consent”
4. Click “Install Now” and WordPress will take it from there
5. Activate the plugin through the “Plugins” menu on WordPress

### Manual installation

1. Upload the entire `pressidium-cookie-consent` folder to the `wp-content/plugins/` directory
2. Activate the plugin through the “Plugins” menu on WordPress

### Setting it up for development

> [!NOTE]
> **Interested in contributing?** Thank you! You’ll find everything you need in [`CONTRIBUTING.md`](https://github.com/pressidium/pressidium-cookie-consent/blob/master/CONTRIBUTING.md)

1. Install Composer dependencies

    ```
    composer install
    ```

1. Install NPM dependencies

    ```
    npm install
    ```

1. Build the plugin

    ```
    npm run build
    ```

   or start watching for changes

    ```
    npm start
    ```

## About the plugin

This is a free and open source WordPress plugin developed by [Pressidium®](https://pressidium.com/). Pressidium offers Managed WordPress hosting for web professionals designed to optimize the performance, security, and scalability of WordPress websites. With a strong emphasis on reliability, Pressidium utilizes high-available architecture to ensure your website’s uptime.

Under the hood, it utilizes [this vanilla JavaScript cookie consent](https://github.com/orestbida/cookieconsent) (v3) by [Orest Bida](https://github.com/orestbida).

## Getting started

Once the plugin is installed and activated, the cookie consent modal will start running with its default values out of the box. You can adjust its settings by navigating to wp-admin → “Cookie Consent” (or by clicking the “Settings” link of the plugin on the “Plugins” page).

For more information about configuring the plugin, refer to the [Configuration](https://github.com/pressidium/pressidium-cookie-consent/wiki/Configuration) section of this wiki.