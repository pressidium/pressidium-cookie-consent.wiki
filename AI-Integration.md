![AI translation](https://github.com/user-attachments/assets/0ba8395a-c2bc-4ce9-bc80-22dbe043df5a)

> [!WARNING]
> AI-generated translations and cookie descriptions may occasionally be inaccurate or misleading. Always review and verify the output.

Pressidium Cookie Consent integrates with AI to allow users to translate the cookie consent banner, or generate descriptions for the cookies used on the website.

On WordPress 7.0 and later, the plugin uses the **WordPress AI** client, so it works with any AI provider you’ve connected under **Settings → Connectors** (e.g. OpenAI, Anthropic, Google). On earlier WordPress versions, you can still use OpenAI or Gemini directly, by entering your own API key (these providers are now considered legacy).

## Getting started

### Configuring AI integration

![AI configuration](https://github.com/user-attachments/assets/547ef415-e5f2-4a35-8a37-495f20e4088b)

Navigate to wp-admin → Cookie Consent → Translations, select a language to translate and click the “AI Settings” button.

Alternatively, you can access the AI settings by clicking the “AI Settings” button in the AI toolbar of any text field.

### Selecting a provider

Currently, the plugin supports the following AI providers:

| Provider              | Requirements                                             | Configured under                |
|-----------------------|----------------------------------------------------------|---------------------------------|
| **WordPress AI**      | WordPress 7.0+ and at least one connected AI provider    | Settings → Connectors           |
| OpenAI (legacy)       | An [OpenAI](https://openai.com/) API key                 | Cookie Consent → AI Settings    |
| Gemini (legacy)       | A [Gemini](https://gemini.google.com/) API key           | Cookie Consent → AI Settings    |

If WordPress AI is available, it’s selected by default.

#### WordPress AI

<p align="center">
  <img src="https://github.com/user-attachments/assets/863009b4-8d2b-4237-a0a8-10ac43a8bf99" width="600" />
</p>

WordPress manages AI provider credentials and model selection under **Settings → Connectors**. Click “Open WordPress AI connector settings” to connect an AI provider (if you haven’t already). There’s no API key or model to configure in the plugin itself.

> [!NOTE]
> If you connect an AI provider in another browser tab, reload the Cookie Consent settings page for the “WordPress AI” option to become available.

#### OpenAI and Gemini (legacy)

Select “OpenAI (legacy)” or “Gemini (legacy)” and enter your API key.

### Defining encryption key and salt

> [!NOTE]
> This section only applies to the legacy OpenAI and Gemini providers. When using WordPress AI, credentials are managed by WordPress.

Before entering an API key, it’s highly recommended to specify the `PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_KEY` and `PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_SALT` constants in your `wp-config.php` file. These constants are used to encrypt and decrypt the API keys you enter.

If you do not specify these constants, the plugin will use the default WordPress `LOGGED_IN_KEY` and `LOGGED_IN_SALT` constants for encryption.

> [!WARNING]
> Once the `PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_KEY` and `PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_SALT` constants are set, they should never be changed. Changing these constants will result in the loss of all previously stored API keys, and you will need to re-enter them.

To set the constants, add the following lines to your `wp-config.php` file:

```php
define( 'PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_KEY', 'your_encryption_key' );
define( 'PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_SALT', 'your_encryption_salt' );
```

Replace `your_encryption_key` and `your_encryption_salt` with your own values. You can generate a random key and salt using the WordPress.org secret key generator: https://api.wordpress.org/secret-key/1.1/salt/

### Generate API key

<p align="center">
  <img src="https://github.com/user-attachments/assets/0b6d0ec7-1170-404f-b794-130c853430b2" width="600" />
</p>

To generate your keys, follow the instructions provided by the respective AI provider. For more information, refer to the following links:

* [Generate an API key for OpenAI](https://platform.openai.com/account/api-keys)
* [Generate an API key for Gemini](https://aistudio.google.com/docs/api-key)

Enter your API key in the “API key” field and click “Add API key” to save it. The key will be encrypted and stored in the database.

You can click the “Remove API key” button to delete the key from the database. The key will be removed from the database, but it will not be deleted from the AI provider’s account.

### Models

<p align="center">
  <img src="https://github.com/user-attachments/assets/b4c0cbbf-ca31-4f0b-b30b-2a3084241f3f" width="600" />
</p>

When using a legacy provider, you can select the AI model you want to use for translations and cookie descriptions. Model availability varies based on your selected AI provider and what your account supports (when using WordPress AI, the model is selected by WordPress).

Explore available models and compare their capabilities on the respective provider’s website:

* [OpenAI models](https://platform.openai.com/docs/models)
* [Gemini models](https://aistudio.google.com/docs/models)

At the moment, the plugin supports the following models:

| Model identifier               | Provider |
|--------------------------------|----------|
| `gpt-6-luna` (default)         | OpenAI   |
| `gpt-6-sol`                    | OpenAI   |
| `gpt-5.6-sol`                  | OpenAI   |
| `gpt-5.6-terra`                | OpenAI   |
| `gpt-5.6-luna`                 | OpenAI   |
| `gpt-5.1`                      | OpenAI   |
| `gpt-5-pro`                    | OpenAI   |
| `gpt-5`                        | OpenAI   |
| `gpt-5-mini`                   | OpenAI   |
| `gpt-5-nano`                   | OpenAI   |
| `gpt-4.1`                      | OpenAI   |
| `gpt-4.1-mini`                 | OpenAI   |
| `gpt-4o`                       | OpenAI   |
| `gpt-4o-mini`                  | OpenAI   |
| `o3`                           | OpenAI   |
| `models/gemini-3-pro-preview`  | Google   |
| `models/gemini-2.5-pro`        | Google   |
| `models/gemini-2.5-flash`      | Google   |
| `models/gemini-2.5-flash-lite` | Google   |
| `models/gemini-2.0-flash`      | Google   |
| `models/gemini-2.0-flash-lite` | Google   |

That’s it! You have successfully configured the AI integration. You can now use the AI features to generate translations and cookie descriptions :tada:

## Generating translations

You can either generate translations for a specific text field or text area, or translate all text fields and text areas for the selected language.

### Translating specific text

![AI Translate button](https://github.com/user-attachments/assets/d1fb2124-ab88-4b32-b9bb-222428a99249)

To translate a specific text field or text area, click the “AI Translate” button in the AI toolbar of that field.

![Translating a text field](https://github.com/user-attachments/assets/83f99e87-add5-4928-b599-5261c18bab63)

An animation will play while the AI is generating the translation. Once the translation is complete, it will be automatically inserted into the text field or text area.

![Translated text field](https://github.com/user-attachments/assets/19b9828d-06c5-4c5d-8525-7552a7b5af29)

### Translating everything

To translate all text fields and text areas for the selected language, click the “AI Translation” button at the top of the panel.

![AI translating all text](https://github.com/user-attachments/assets/f190ca53-097f-4f69-961b-2211540dde91)

An animation will play for each text field and text area the AI is generating the translations for. Once all translations have been successfully generated, they will be automatically inserted into the text fields and text areas.

![All text translated](https://github.com/user-attachments/assets/3787a516-afb5-48d5-8daf-289ea22a75c8)

## Generating cookie descriptions

![AI Generate button](https://github.com/user-attachments/assets/fb27e836-3e0e-4e8a-bde1-3385732c695f)

Navigate to wp-admin → Cookie Consent → Cookies, select a cookie to generate a description for, and click the “AI Generate” button in the AI toolbar.

![AI generating cookie description](https://github.com/user-attachments/assets/9d620f56-bc0e-4164-903f-5dec4a0c4515)

An animation will play while the AI is generating the description. Once the description is complete, it will be automatically inserted into the description field.

![AI generated cookie description](https://github.com/user-attachments/assets/bbf0b987-32f5-4ff8-aaf5-a07d7240c859)

If the AI is unable to generate a description, an error message will be displayed instead.

AI agents connected to the [MCP server](https://github.com/pressidium/pressidium-cookie-consent/wiki/MCP-Server) can also generate cookie descriptions (via the `generate-cookie-description` tool), using the same AI provider.

## Troubleshooting

If you encounter any issues with the AI integration, please check the following before opening an issue.

Ensure that you have:

* completed the entire setup process
* connected an AI provider under **Settings → Connectors** (when using WordPress AI), **or**
* entered a **valid API key** for the selected AI provider and selected a valid AI model that is supported by your account (when using a legacy provider)

### The “WordPress AI” option is missing

The “WordPress AI” option is only available on **WordPress 7.0 and later**, once at least one AI provider that supports text generation is connected under **Settings → Connectors**. If you’ve just connected one, reload the settings page.

### Could not fetch AI models

![Could not fetch AI models](https://github.com/user-attachments/assets/870f38e5-7dde-4762-a758-3fababe7560d)

>Something went wrong while fetching AI models. Is your API key valid?

This error message indicates that the plugin was unable to fetch the available AI models from the selected provider. This could be due to an invalid API key or a temporary issue with the provider’s API.

Please check your API key and ensure that it is valid for the selected provider. You can also try again later to see if the issue resolves itself.

### Could not translate text

![Translation failed](https://github.com/user-attachments/assets/6b68cd4a-6e98-4553-bf9c-8efda64106e1)

>Translation failed. Double-check your AI settings — the integration may not be fully configured.

This error message indicates that the AI integration is not fully configured. You may have attempted to generate a translation without entering a valid API key or selecting a valid AI model.

Please check your AI settings and ensure that you have entered a valid API key and selected a valid AI model.

### Could not generate cookie description

![Could not generate cookie description](https://github.com/user-attachments/assets/6b71a16d-078b-4335-9561-4ef2d3bd5568)

>The AI does not have enough information to generate a description for this cookie. Please provide a description manually.

This error message indicates that the AI was unable to generate a description for the selected cookie. This is intended behavior, as the AI may not have enough information to generate a accurate description, so an error message is displayed instead of providing potentially inaccurate information.

Please provide a description manually for the selected cookie.

### Your issue is not listed here?

If you encounter any other issues with the AI integration, please [open an issue](https://github.com/pressidium/pressidium-cookie-consent/issues/new?template=bug_report.yml).