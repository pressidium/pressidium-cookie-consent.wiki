The plugin’s settings are split into 12 tabs:

- General
- Cookies
- Translations
- Modals
- Floating Button
- Consent Mode
- Tag Gateway
- Geo Rules
- Blocked Scripts
- Consent Records
- Logs
- About

## General

![General settings](https://github.com/user-attachments/assets/a8aacc18-2d92-4529-9910-4b104c582446)

Under the “General” tab, you’ll find all the basic configuration options, toggleable features, color palette, etc.

### Toggleable features
| Option                 | Enabled                                                                                                | Disabled                                                          |
|------------------------|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| **Autorun**            | Will show the cookie consent as soon as possible                                                       | You will have to manually call the `.show()` method               |
| **Force consent**      | Page navigation will be blocked until user action                                                      | Users will be able to navigate without needing to consent first   |
| **Auto-clear cookies** | Cookies will be deleted automatically when user opts-out of a specific category inside cookie settings | Cookies will have to be deleted manually                          |
| **Page scripts**       | Will manage existing third-party script tags                                                           | Won't manage existing third-party script tags                     |
| **Hide from bots**     | Won't run when a bot/crawler/webdriver is detected                                                     | Will always run, even when a bot/crawler/webdriver is detected    |
| **Re-consent**         | Will ask users to “re-consent” when a cookies list changes                                             | Won't ask users for consent more than once                        |
| **Record consents**    | Will record user consents to be able to provide proof of consent for auditing purposes                 | Won't record any user consents                                    |

- **“Autorun”** will show the cookie consent as soon as possible. If disabled, you’ll have to manually call the `.show()` method of the global `pressidiumCookieConsent` object.

    ```js
    // Manually show the cookie consent modal
    window.pressidiumCookieConsent.show();
    ```

  For more information about the `pressidiumCookieConsent` object, refer to the [Control programmatically](https://github.com/pressidium/pressidium-cookie-consent/wiki/Control-programmatically) section of this wiki.

- **“Auto-clear cookies”** will clear any cookies set on the [Cookies](https://github.com/pressidium/pressidium-cookie-consent/wiki/Configuration#cookies) tab when the user opts-out of a specific category.

- **“Page scripts”** will manage third-party script tags. For more information on how to block them, refer to the [Blocking Scripts](https://github.com/pressidium/pressidium-cookie-consent/wiki/Blocking-scripts) section of this wiki.

### Basic configuration options

| Option            | Description                                             | Default value      |
|-------------------|---------------------------------------------------------|--------------------|
| Delay             | Number of milliseconds before showing the consent modal | `0` ms             |
| Cookie Expiration | Number of days before the cookie expires                | `182` days         |
| Cookie Path       | Path where the cookie will be set                       | `/`                |
| Cookie Domain     | Specify your domain or a subdomain                      | Your site’s domain |

### Font & Colors

![Font & Colors](https://github.com/user-attachments/assets/1c834769-14f2-4b22-b918-69d2c00cf10f)

Select one of the fonts that you have installed via the Font Library (WordPress 6.5+).

Choose one of the three predefined themes:

- Light
- Dark Blue
- Dark Turquoise

Then, adjust any color you wish individually.

## Cookies

![Cookie tables](https://github.com/user-attachments/assets/a76636ab-0b3e-495a-8cf7-0ef31fe917f4)

> [!TIP]
> You may also leverage AI to automatically generate descriptions for the cookies used on the website. For more information, refer to the [AI Integration](https://github.com/pressidium/pressidium-cookie-consent/wiki/AI-Integration) section of this wiki.

List all of your **analytics**, **targeting**, and **preferences** cookies.

For each cookie, fill its:

- **Name** (e.g. `^_ga`)
- **Domain** (e.g. `example.com`)
- **Expiration** (e.g. `2 years`)
- **Path** (e.g. `/`)
- **Description** (e.g. `Google Analytics to count pageviews`)

Note that the cookie **names** can be either exact matches or regular expressions (if you select the “Is Regex?” toggle).

The cookie tables will be displayed on the settings modal under the “Analytics”, “Targeting”, “Preferences” or  cookies respectively. They will also be used by the “Auto-clear cookies” feature, which will clear these cookies when a user opts-out of their category.

## Translations

![Translations](https://github.com/user-attachments/assets/fae52a50-3e7f-4aa4-bc05-a16a9d6db4ff)

> [!TIP]
> You may also leverage AI to automatically translate your cookie consent banner and its modals to any language. For more information, refer to the [AI Integration](https://github.com/pressidium/pressidium-cookie-consent/wiki/AI-Integration) section of this wiki.

On the “Translations” tab, you can select the **language auto-detection strategy**:

- **Browser** — Read the user’s browser language
- **document** — Read value from `<html lang="...">` of current page

Then, add languages and fill their translations.

By default, the **English** (🇬🇧) translation will be prepopulated for you.

## Modals

![Modals](https://github.com/user-attachments/assets/30448108-0abc-4494-9104-f77356de7af5)

Adjust the settings of the consent and settings modals. Select the **layout**, **position**, **transition**, and adjust the **buttons** of the consent modal. Select the **layout**, **position**, and **transition** of the settings modal.

At any point, you can click the **“Preview Consent”** or **“Preview Settings”** buttons to preview the modals with the currently selected settings. Note that your changes won’t be saved until you click the “Save” button.

## Floating Button

![Floating Button](https://github.com/user-attachments/assets/35761fc9-61a7-495f-89da-4990db3bcd38)

On the “Floating Button” tab, you can enable a floating settings button that allows users to change their cookie preferences at any time.

You can adjust the button’s **size**, **position**, **icon**, and **transition**.

## Consent Mode

![Google tag](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/c8d86198-d86e-404c-86eb-2796901ae471)

On the “Consent Mode” tab, you can enable [Google Consent Mode](https://developers.google.com/tag-platform/security/concepts/consent-mode) v2 (GCM) and integrate with:

* Google tag (gtag.js)
* Google Tag Manager (GTM)

If you’re using Google tag, you can configure everything directly from the plugin’s settings page.

![Google Tag Manager](https://github.com/user-attachments/assets/f7fe78d4-979e-4be6-bbeb-02386cd910ff)

If you’re using Google Tag Manager, you can get our [Google Tag Manager template](https://tagmanager.google.com/gallery/#/owners/pressidium/templates/pressidium-cookie-consent-gtm-template) via the [Community Template Gallery](https://tagmanager.google.com/gallery/#/owners/pressidium/templates/pressidium-cookie-consent-gtm-template) (or import it manually by downloading the `template.tpl` file from the [GitHub repository](https://github.com/pressidium/pressidium-cookie-consent-gtm-template/)).

Selecting **Google Tag Manager (GTM) template** as the Implementation will show a panel containing step-by-step directions that will guide you through:

* Importing the Google Tag Manager template
* Create a new tag
* Configuring the Pressidium Cookie Consent tag

For more information about how to integrate with Google Consent Mode, refer to the [Google Consent Mode](https://github.com/pressidium/pressidium-cookie-consent/wiki/Google-Consent-Mode) section of this wiki. 

## Tag Gateway

![Google tag gateway](https://github.com/user-attachments/assets/420d62fe-3aa7-4e2c-a9d4-31c1937328e1)

On the “Tag Gateway” tab, you can enable [Google tag gateway for advertisers](https://developers.google.com/tag-platform/tag-manager/gateway/) and serve a Google tag from your own domain using your CDN, load balancer, or web server.

By default, Google scripts are loaded from Google’s domains, like `https://www.googletagmanager.com/`. Google tag gateway for advertisers lets you load Google scripts from your **own domain**.

There are multiple ways to set up Google tag gateway for advertisers:

* [Set up with a CDN](https://developers.google.com/tag-platform/tag-manager/gateway/setup-guide)
* [Set up with a Tagging server](https://developers.google.com/tag-platform/tag-manager/server-side/dependency-serving?option=sgtm)
* [Set up with a PHP proxy](https://github.com/pressidium/pressidium-cookie-consent/wiki/Google-tag-gateway#one-click-php-proxy)

For more information about how to integrate with Google tag gateway, refer to the [Google tag gateway](https://github.com/pressidium/pressidium-cookie-consent/wiki/Google-tag-gateway) section of this wiki.

## Geo Rules

> [!CAUTION]
> This tab will be included in version `2.0.0` of the Pressidium Cookie Consent plugin. It has not been released yet. The information provided here is subject to change.

On the “Geo Rules” tab, you can choose whether visitors from specific countries see the cookie consent in `opt-in` or `opt-out` mode.

- **Default consent mode**: Used for visitors who aren’t located in any of the declared regions, or whose country can’t be detected (`opt-in` by default)
- **Opt-in regions**: Countries where users must explicitly consent before scripts run
- **Opt-out regions**: Countries where scripts run automatically unless the user opts out

To add countries to a list, click the “Add Region” button, select the countries, and click “Add”. A country can only belong to one of the two lists.

The visitor’s country is detected from headers set by your server or CDN (e.g. Cloudflare’s `CF-IPCountry`). The notice at the top of the tab shows the country detected for your own current request. If no country can be detected for a visitor, they get the default consent mode.

For more information about how region-based consent rules work, how the visitor’s country is detected, and how to customize country detection, refer to the [Region-based consent rules](https://github.com/pressidium/pressidium-cookie-consent/wiki/Region-based-consent-rules) section of this wiki.

## Blocked Scripts

![Blocked Scripts tab](https://github.com/user-attachments/assets/f455cb0b-5a7d-4002-a6c7-4c1e8d39162b)

On the “Blocked Scripts” tab, you can block third-party scripts from loading until the user has given consent. That way, they won’t set any cookies that the user hasn’t explicitly consented to.

For this feature to work, you’ll have to enable the “Page Scripts” option, under the General tab.

Script blocking may not always be effective due to variations in script loading methods. To make sure that you’re GDPR-compliant, you should double-check that the scripts you’ve configured are actually getting blocked. If you experience any issues, please let us know by [opening an issue](https://github.com/pressidium/pressidium-cookie-consent/issues/new).

To block a script, you just need to copy-paste the URL of its `src`.

For example, to block the following script until the user has given consent for the “analytics” cookies:

```html
<script src="https://www.google-analytics.com/analytics.js" type="text/javascript"></script>
```

You would enter the following:

| Target Source                                    | Cookie Category |
| ------------------------------------------------ | --------------- |
| `https://www.google-analytics.com/analytics.js`  | Analytics       |

You could also use a **regular expression**. For example, to block any script on the `*.google-analytics.com` domain, you could use:

```
^(?:https?:)?\/\/(?:www\.)?google-analytics\.com
```

For more information about how to block scripts from running, refer to the [Blocking scripts](https://github.com/pressidium/pressidium-cookie-consent/wiki/Blocking-scripts) section of this wiki.

## Consent Records

![Consent Records](https://github.com/user-attachments/assets/9e597c83-c3eb-46ac-94d4-8c08bd36d1ee)

Under the “Consent Records” tab, you’ll find all the consent records that have been collected by the plugin.

To enable the consent recording, you’ll have to turn on the “Record consents” option, under the General tab.

You can also export all recorded consents into a CSV file by clicking the “Export CSV” button, or permanently delete all recorded consents by clicking the “Clear Records” button and then “Delete records” in the confirmation modal.

Note that the “Location” information is only recorded if the server responds with one of the following headers:

- `MM_COUNTRY_CODE`
- `GEOIP_COUNTRY_CODE`
- `HTTP_CF_IPCOUNTRY`
- `HTTP_X_COUNTRY_CODE`

## Logs

![Logs](https://github.com/user-attachments/assets/fb86204d-b4df-4354-b5e5-8cbc1b33b65d)

Under the “Logs” tab, you’ll find logs and other information, useful for debugging.