The plugin’s settings are split into eight tabs:

- General
- Cookies
- Translations
- Consent Modal
- Settings Modal
- Consent Mode
- Blocked Scripts
- Consent Records
- Logs

## General

![screenshot-1](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/c0bb60b8-1675-48b7-b3d5-c93fa4305ea2)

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

### Colors

![screenshot-2](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/c96c6a15-03ae-4a6e-a77a-d76a97fe559a)

Choose one of the three predefined themes:

- Light
- Dark Blue
- Dark Turquoise

Then, adjust any color you wish individually.

## Cookies

![screenshot-3](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/5c7513ec-95a2-4864-b734-72465b407651)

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

![screenshot-4](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/c93e4ef6-8e36-448d-a0de-22eea41c8ba0)

On the “Translations” tab, you can select the **language auto-detection strategy**:

- **Browser** — Read the user’s browser language
- **document** — Read value from `<html lang="...">` of current page

Then, add languages and fill their translations.

By default, the **English** (🇬🇧) translation will be prepopulated for you.

## Consent Modal

![screenshot-5](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/9651d7b2-c48a-4e50-81bd-ce0c0d4ccac0)

Select the **layout**, **position**, **transition**, and adjust the **buttons** of the consent modal.

At any point, you can click the **“Preview Consent”** button to preview the consent modal with the currently selected settings. Note that your changes won’t be saved until you click the “Save” button.

## Settings Modal

![screenshot-6](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/6cf1a454-200b-4b18-9245-3e2874a306c4)

Select the **layout**, **position**, and **transition** of the settings modal.

At any point, you can click the **“Preview Settings”** button to preview the settings modal with the currently selected settings. Note that your changes won’t be saved until you click the “Save” button.

## Consent Mode

![screenshot-gtag](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/c8d86198-d86e-404c-86eb-2796901ae471)

On the “Consent Mode” tab, you can enable [Google Consent Mode](https://developers.google.com/tag-platform/security/concepts/consent-mode) v2 (GCM) and integrate with:

* Google tag (gtag.js)
* Google Tag Manager (GTM)

If you’re using Google tag, you can configure everything directly from the plugin’s settings page.

![screenshot-gtm](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/40a36e1b-4431-4c66-b163-d81fba66e965)

If you’re using Google Tag Manager, you can download our [Google Tag Manager custom template](https://github.com/pressidium/pressidium-cookie-consent-gtm-template) and configure everything via Tag Manager.

Selecting **Google Tag Manager (GTM) template** as the Implementation will show a panel containing step-by-step directions that will guide you through

* Importing the Google Tag Manager template
* Create a new tag
* Configuring the Pressidium Cookie Consent tag

## Blocked Scripts

![screenshot-7](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/7610f687-32e1-4767-99c5-72125a99b15a)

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

![screenshot-8](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/ce5c0cf8-b0b3-474a-a801-ddc314913160)

Under the “Consent Records” tab, you’ll find all the consent records that have been collected by the plugin.

To enable the consent recording, you’ll have to turn on the “Record consents” option, under the General tab.

You can also export all recorded consents into a CSV file by clicking the “Export CSV” button, or permanently delete all recorded consents by clicking the “Clear Records” button and then “Delete records” in the confirmation modal.

Note that the “Location” information is only recorded if the server responds with one of the following headers:

- `MM_COUNTRY_CODE`
- `GEOIP_COUNTRY_CODE`
- `HTTP_CF_IPCOUNTRY`
- `HTTP_X_COUNTRY_CODE`

## Logs

![screenshot-9](https://github.com/pressidium/pressidium-cookie-consent/assets/6157348/3421a045-d9cc-46a9-847a-fb3400e13392)

Under the “Logs” tab, you’ll find logs and other information, useful for debugging.