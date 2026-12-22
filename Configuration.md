The plugin’s settings are split into 12 tabs:

- General
- Cookies
- Translations
- MCP
- Modals
- Floating Button
- Consent Mode
- Tag Gateway
- Blocked Scripts
- Consent Records
- Logs
- About

> [!NOTE]
> **Upgrading from `1.x`?** Version `2.0.0` migrates to [`vanilla-cookieconsent`](https://github.com/orestbida/cookieconsent) v3, so a few options were renamed to match it. Your existing settings are migrated automatically.
>
> | `1.x`          | `2.0.0`                  |
> | -------------- | ------------------------ |
> | Autorun        | Auto show                |
> | Force consent  | Disable page interaction |
> | Page scripts   | Manage script tags       |
> | Settings modal | Preferences modal        |
> | Swap buttons   | Flip buttons             |
>
> The “Delay” option, the modal transitions, and the “Primary button”/“Secondary button” options were removed, since `vanilla-cookieconsent` v3 no longer supports them.

At the bottom of every tab, you’ll find the following buttons:

- **Save** - Save your changes
- **Preview Consent** — Preview the consent modal with the current (unsaved) settings
- **Preview Settings** — Preview the preferences modal with the current (unsaved) settings
- **Preview Floating Button** — Preview the floating button with the current (unsaved) settings
- **Export Settings** — Download your settings as a JSON file
- **Import Settings** — Import settings from a previously exported JSON file
- **Reset Settings** — Reset all settings to their default values

Note that your changes won’t be saved until you click the “Save” button.

## General

![General settings](https://github.com/user-attachments/assets/5dd628ae-fd79-4f26-b2b7-2843c574c481)

Under the “General” tab, you’ll find all the basic configuration options, toggleable features, color palette, etc.

### Toggleable features

| Option                       | Enabled                                                                                                | Disabled                                                          |
|------------------------------|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| **Auto show**                | Will show the cookie consent as soon as possible                                                       | You will have to manually call the `.show()` method               |
| **Disable page interaction** | Page interaction will be blocked until user action                                                     | Users will be able to interact without needing to consent first   |
| **Auto-clear cookies**       | Cookies will be deleted automatically when user opts-out of a specific category inside cookie settings | Cookies will have to be deleted manually                          |
| **Manage script tags**       | Will manage existing third-party script tags                                                           | Won’t manage existing third-party script tags                     |
| **Hide from bots**           | Won’t run when a bot/crawler/webdriver is detected                                                     | Will always run, even when a bot/crawler/webdriver is detected    |
| **Re-consent**               | Will ask users to “re-consent” when a cookies list changes                                             | Won’t ask users for consent more than once                        |
| **Record consents**          | Will record user consents to be able to provide proof of consent for auditing purposes                 | Won’t record any user consents                                    |
| **Hide empty categories**    | Will hide a cookie category if it has no cookies                                                       | Won’t hide any cookie categories                                  |

- **“Auto show”** will show the cookie consent as soon as possible. If disabled, you’ll have to manually call the `.show()` method of the global `pressidiumCookieConsent` object.

    ```js
    // Manually show the cookie consent modal
    window.pressidiumCookieConsent.show();
    ```

  For more information about the `pressidiumCookieConsent` object, refer to the [Control programmatically](https://github.com/pressidium/pressidium-cookie-consent/wiki/Control-programmatically) section of this wiki.

- **“Disable page interaction”** will block users from interacting with the page until they make a choice.

- **“Auto-clear cookies”** will clear any cookies set on the [Cookies](https://github.com/pressidium/pressidium-cookie-consent/wiki/Configuration#cookies) tab when the user opts-out of a specific category.

- **“Manage script tags”** will manage third-party script tags. For more information on how to block them, refer to the [Blocking Scripts](https://github.com/pressidium/pressidium-cookie-consent/wiki/Blocking-scripts) section of this wiki.

- **“Re-consent”** will ask users to consent again whenever you change any of the cookie tables (e.g. when you add, edit, or remove a cookie), including when you do so via the [MCP server](https://github.com/pressidium/pressidium-cookie-consent/wiki/MCP-Server).

- **“Hide empty categories”** will hide any cookie category (e.g. “Functionality and Preferences cookies”) from the preferences modal, if you haven’t listed any cookies under it on the [Cookies](https://github.com/pressidium/pressidium-cookie-consent/wiki/Configuration#cookies) tab.

### Basic configuration options

| Option            | Description                              | Default value      |
| ----------------- | ---------------------------------------- | ------------------ |
| Cookie expiration | Number of days before the cookie expires | `182` days         |
| Cookie path       | Path where the cookie will be set        | `/`                |
| Cookie domain     | Specify your domain or a subdomain       | Your site’s domain |

### Font & Colors

![Font & Colors](https://github.com/user-attachments/assets/f8da220c-b5d1-490d-8d8b-ae1851d2d538)

Select one of the fonts that you have installed via the Font Library (requires **WordPress 6.5 or later**).

Choose one of the 14 predefined themes:

- Light Blue
- Light Fuchsia
- Light Green
- Light Orange
- Light Purple
- Light Red
- Light Teal
- Dark Blue
- Dark Green
- Dark Orange
- Dark Purple
- Dark Red
- Dark Turquoise
- Dark Yellow

Then, adjust any color you wish individually.

## Cookies

![Cookie tables](https://github.com/user-attachments/assets/fd02e503-d3fa-47d1-8a89-1dff4c079989)

> [!TIP]
> You may also leverage AI to automatically generate descriptions for the cookies used on the website. For more information, refer to the [AI Integration](https://github.com/pressidium/pressidium-cookie-consent/wiki/AI-Integration) section of this wiki.

List all of your **necessary**, **analytics**, **targeting**, and **preferences** cookies.

For each cookie, fill its:

- **Name** (e.g. `^_ga`)
- **Domain** (e.g. `example.com`)
- **Expiration** (e.g. `2 years`)
- **Path** (e.g. `/`)
- **Description** (e.g. `Google Analytics to count pageviews`)

Note that the cookie **names** can be either exact matches or regular expressions (if you select the “Is Regex?” toggle).

The cookie tables will be displayed on the preferences modal under the “Strictly necessary”, “Performance and Analytics”, “Advertisement and Targeting”, and “Functionality and Preferences” cookies respectively. They will also be used by the “Auto-clear cookies” feature, which will clear these cookies when a user opts-out of their category.

You can also display them on any page, using the [Pressidium Cookies Table block](https://github.com/pressidium/pressidium-cookie-consent/wiki/Pressidium-Cookies-Table-block) or the [`[pressidium_cookie_consent_cookies]` shortcode](https://github.com/pressidium/pressidium-cookie-consent/wiki/Shortcode).

## Translations

![Translations](https://github.com/user-attachments/assets/0837fe25-dc35-4857-a38a-e89607a3d2fd)

> [!TIP]
> You may also leverage AI to automatically translate your cookie consent banner and its modals to any language. For more information, refer to the [AI Integration](https://github.com/pressidium/pressidium-cookie-consent/wiki/AI-Integration) section of this wiki.

On the “Translations” tab, you can select the **language auto-detection strategy**:

- **Browser** — Read the user’s browser language
- **document** — Read value from `<html lang="...">` of current page

Then, add languages and fill their translations.

By default, the **English** (🇬🇧) translation will be prepopulated for you.

## MCP

![MCP](https://github.com/user-attachments/assets/d83793c2-c9c7-4cf9-bf80-40460c6432c5)

On the “MCP” tab, you can check the status of the plugin’s built-in MCP server, find its endpoint, and create an application password to connect your AI agent (e.g. Claude Code, Claude Desktop) to it.

The MCP server requires **WordPress 6.9 or later**, and the [MCP Adapter](https://wordpress.org/plugins/mcp-adapter/) plugin. If the MCP Adapter plugin isn’t installed (or active), you’ll see an “Install MCP Adapter” (or “Activate MCP Adapter”) button instead.

For more information about the MCP server, refer to the [MCP Server](https://github.com/pressidium/pressidium-cookie-consent/wiki/MCP-Server) section of this wiki.

## Modals

![Modals](https://github.com/user-attachments/assets/3ccdd88a-3b53-49c8-8438-ba1dacadb9c0)

Adjust the settings of the consent and preferences modals.

### Consent Modal

| Option               | Description                                                                           |
| -------------------- | ------------------------------------------------------------------------------------- |
| Layout               | `Box`, `Cloud`, or `Bar`                                                              |
| Vertical position    | `Top`, `Middle`, or `Bottom`                                                          |
| Horizontal position  | `Left`, `Center`, or `Right` (only for the `Box` and `Cloud` layouts)                 |
| Equal weight buttons | Give all buttons the same visual weight (instead of highlighting “Accept all”)        |
| Flip buttons         | Invert the order of the buttons                                                       |
| Show close icon      | Show a close icon (`×`) that rejects all optional cookies (only for the `Box` layout) |
| Show footer          | Show the footer links you’ve set under the [Translations](https://github.com/pressidium/pressidium-cookie-consent/wiki/Configuration#translations) tab |

### Preferences Modal

![Preferences modal](https://github.com/user-attachments/assets/45a6299b-dca8-472b-80f9-b8a69e3cc3e9)

| Option               | Description                                   |
| -------------------- | --------------------------------------------- |
| Layout               | `Box` or `Bar`                                |
| Position             | `Left` or `Right` (only for the `Bar` layout) |
| Equal weight buttons | Give all buttons the same visual weight       |
| Flip buttons         | Invert the order of the buttons               |

At any point, you can click the **“Preview Consent”** or **“Preview Settings”** buttons to preview the consent or preferences modal with the currently selected settings. Note that your changes won’t be saved until you click the “Save” button.

## Floating Button

![Floating Button](https://github.com/user-attachments/assets/91ef0216-cd90-4e14-af78-9e4df7b3c5d4)

On the “Floating Button” tab, you can enable a floating settings button that opens the preferences modal, allowing users to change their cookie preferences at any time.

You can adjust the button’s **size**, **position**, **icon**, and **transition**.

## Consent Mode

![Google tag](https://github.com/user-attachments/assets/496cf8d6-cd45-4dbc-a278-f08156ce08d3)

On the “Consent Mode” tab, you can enable [Google Consent Mode](https://developers.google.com/tag-platform/security/concepts/consent-mode) v2 (GCM) and integrate with:

* Google tag (gtag.js)
* Google Tag Manager (GTM)

If you’re using Google tag, you can configure everything directly from the plugin’s settings page.

![Google Tag Manager](https://github.com/user-attachments/assets/50bcbcca-0998-4922-9195-95faa5dda29a)

If you’re using Google Tag Manager, you can get our [Google Tag Manager template](https://tagmanager.google.com/gallery/#/owners/pressidium/templates/pressidium-cookie-consent-gtm-template) via the [Community Template Gallery](https://tagmanager.google.com/gallery/#/owners/pressidium/templates/pressidium-cookie-consent-gtm-template) (or import it manually by downloading the `template.tpl` file from the [GitHub repository](https://github.com/pressidium/pressidium-cookie-consent-gtm-template/)).

Selecting **Google Tag Manager (GTM) template** as the Implementation will show a panel containing step-by-step directions that will guide you through:

* Importing the Google Tag Manager template
* Create a new tag
* Configuring the Pressidium Cookie Consent tag

For more information about how to integrate with Google Consent Mode, refer to the [Google Consent Mode](https://github.com/pressidium/pressidium-cookie-consent/wiki/Google-Consent-Mode) section of this wiki.

## Tag Gateway

![Google tag gateway](https://github.com/user-attachments/assets/2cd2db39-2442-422f-aa26-a2f2cf9a166d)

On the “Tag Gateway” tab, you can enable [Google tag gateway for advertisers](https://developers.google.com/tag-platform/tag-manager/gateway/) and serve a Google tag from your own domain using your CDN, load balancer, or web server.

By default, Google scripts are loaded from Google’s domains, like `https://www.googletagmanager.com/`. Google tag gateway for advertisers lets you load Google scripts from your **own domain**.

There are multiple ways to set up Google tag gateway for advertisers:

* [Set up with a CDN](https://developers.google.com/tag-platform/tag-manager/gateway/setup-guide)
* [Set up with a Tagging server](https://developers.google.com/tag-platform/tag-manager/server-side/dependency-serving?option=sgtm)
* [Set up with a PHP proxy](https://github.com/pressidium/pressidium-cookie-consent/wiki/Google-tag-gateway#one-click-php-proxy)

For more information about how to integrate with Google tag gateway, refer to the [Google tag gateway](https://github.com/pressidium/pressidium-cookie-consent/wiki/Google-tag-gateway) section of this wiki.

## Blocked Scripts

![Blocked Scripts tab](https://github.com/user-attachments/assets/4bb5ca03-19eb-4586-a387-637177623b94)

On the “Blocked Scripts” tab, you can block third-party scripts from loading until the user has given consent. That way, they won’t set any cookies that the user hasn’t explicitly consented to.

For this feature to work, you’ll have to enable the “Manage script tags” option, under the General tab.

Script blocking may not always be effective due to variations in script loading methods. To make sure that you’re GDPR-compliant, you should double-check that the scripts you’ve configured are actually getting blocked. If you experience any issues, please let us know by [opening an issue](https://github.com/pressidium/pressidium-cookie-consent/issues/new).

To block a script, you just need to copy-paste the URL of its `src`.

For example, to block the following script until the user has given consent for the “analytics” cookies:

```html
<script src="https://www.google-analytics.com/analytics.js" type="text/javascript"></script>
```

You would enter the following:

| Script Source                                    | Cookie Category |
| ------------------------------------------------ | --------------- |
| `https://www.google-analytics.com/analytics.js`  | Analytics       |

You could also use a **regular expression** (if you select the “Is Regex?” toggle). For example, to block any script on the `*.google-analytics.com` domain, you could use:

```
^(?:https?:)?\/\/(?:www\.)?google-analytics\.com
```

For more information about how to block scripts from running, refer to the [Blocking scripts](https://github.com/pressidium/pressidium-cookie-consent/wiki/Blocking-scripts) section of this wiki.

## Consent Records

![Consent Records](https://github.com/user-attachments/assets/c37cb053-9a76-4cb5-8016-aaae164ed699)

Under the “Consent Records” tab, you’ll find all the consent records that have been collected by the plugin.

To enable the consent recording, you’ll have to turn on the “Record consents” option, under the General tab.

You can also export all recorded consents into a CSV file by clicking the “Export CSV” button, or permanently delete all recorded consents by clicking the “Clear Records” button and then “Delete records” in the confirmation modal.

Note that the “Location” information is only recorded if the server responds with one of the following headers:

- `MM_COUNTRY_CODE`
- `GEOIP_COUNTRY_CODE`
- `HTTP_CF_IPCOUNTRY`
- `HTTP_X_COUNTRY_CODE`

## Logs

![Logs](https://github.com/user-attachments/assets/7b099765-2ad9-4b8b-bdfb-cc95c79dc66d)

Under the “Logs” tab, you’ll find logs and other information, useful for debugging.

## About

Under the “About” tab, you’ll find an overview of the plugin’s features, along with links to its documentation, support forum, and GitHub repository.