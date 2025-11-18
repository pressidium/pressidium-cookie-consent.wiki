![AI Translate Language](https://github.com/user-attachments/assets/f5771f7c-883b-4bcd-a440-e25889d3c751)

> [!WARNING]
> AI-generated translations and cookie descriptions may occasionally be inaccurate or misleading. Always review and verify the output.

Pressidium Cookie Consent integrates with AI to allow users to translate the cookie consent banner, or generate descriptions for the cookies used on the website. The plugin supports multiple AI providers, including OpenAI and Google, with models like `gpt-4o` and `gemini-2.0-flash`.

## Getting started

### Defining encryption key and salt

Before using the AI integration, it’s highly recommended to specify the `PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_KEY` and `PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_SALT` constants in your `wp-config.php` file. These constants are used to encrypt and decrypt the API keys you enter.

If you do not specify these constants, the plugin will use the default WordPress `LOGGED_IN_KEY` and `LOGGED_IN_SALT` constants for encryption.

> [!WARNING]
> Once the `PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_KEY` and `PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_SALT` constants are set, they should never be changed. Changing these constants will result in the loss of all previously stored API keys, and you will need to re-enter them.

To set the constants, add the following lines to your `wp-config.php` file:

```php
define( 'PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_KEY', 'your_encryption_key' );
define( 'PRESSIDIUM_COOKIE_CONSENT_ENCRYPTION_SALT', 'your_encryption_salt' );
```

Replace `your_encryption_key` and `your_encryption_salt` with your own values. You can generate a random key and salt using the WordPress.org secret key generator: https://api.wordpress.org/secret-key/1.1/salt/

### Configuring AI integration

![AI configuration](https://github.com/user-attachments/assets/8819b6d1-26b5-492a-8c1b-46c5450afdc0)

Navigate to wp-admin → Cookie Consent → Translations, select a language to translate and click the “AI Settings” button.

<p align="center">
  <img src="https://github.com/user-attachments/assets/88de7a9b-3a6a-465d-92ba-00ef019455f7" width="600" />
</p>

Alternatively, you can access the AI settings by clicking the “AI Settings” button in the AI toolbar.

### Selecting a provider

Select the AI provider you want to use, and enter your API key.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e6e2e94d-a189-476b-81fc-ea735124e540" width="600" />
</p>

Currently, the plugin supports the following AI providers:

* [OpenAI](https://openai.com/)
* [Gemini](https://gemini.google.com/)

### Adding an API key

![API key](https://github.com/user-attachments/assets/15c997e5-dc4f-4054-8309-2c211929b0af)

To generate your keys, follow the instructions provided by the respective AI provider. For more information, refer to the following links:

* [Generate an API key for OpenAI](https://platform.openai.com/account/api-keys)
* [Generate an API key for Gemini](https://ai.google.dev/gemini-api/docs/api-key)

Enter your API key in the “API key” field and click “Add API key” to save it. The key will be encrypted and stored in the database.

![Remove API key](https://github.com/user-attachments/assets/972d5851-60a6-48f0-8496-19ffc61d6348)

You can click the “Remove API key” button to delete the key from the database. The key will be removed from the database, but it will not be deleted from the AI provider’s account.

### Selecting a model

<p align="center">
  <img src="https://github.com/user-attachments/assets/15c40b44-de4a-41ae-b1e1-e13212e1359c" width="600" />
</p>

You can select the AI model you want to use for translations and cookie descriptions. Model availability varies based on your selected AI provider and what your account supports.

Explore available models and compare their capabilities on the respective provider’s website:

* [OpenAI models](https://platform.openai.com/docs/models)
* [Gemini models](https://ai.google.dev/gemini-api/docs/models)

At the moment, the plugin supports the following models:

| Model name            | Model identifier               | Provider |
|-----------------------|--------------------------------|----------|
| GPT-4 turbo           | `gpt-4-turbo`                  | OpenAI   |
| GPT-4.1 mini          | `gpt-4.1-mini`                 | OpenAI   |
| GPT-4                 | `gpt-4`                        | OpenAI   |
| GPT-4.1               | `gpt-4.1`                      | OpenAI   |
| GPT-4.1 nano          | `gpt-4.1-nano`                 | OpenAI   |
| o1-pro                | `o1-pro`                       | OpenAI   |
| o1                    | `o1`                           | OpenAI   |
| GPT-4o mini           | `gpt-4o-mini`                  | OpenAI   |
| GPT-5 mini            | `gpt-5-mini`                   | OpenAI   |
| GPT-5                 | `gpt-5`                        | OpenAI   |
| GPT-5 nano            | `gpt-5-nano`                   | OpenAI   |
| GPT-5.1               | `gpt-5.1`                      | OpenAI   |
| o3 mini               | `o3-mini`                      | OpenAI   |
| GPT-3.5 turbo         | `gpt-3.5-turbo`                | OpenAI   |
| GPT-4o                | `gpt-4o`                       | OpenAI   |
| o4-mini               | `o4-mini`                      | OpenAI   |
| GPT-5 pro             | `gpt-5-pro`                    | OpenAI   |
| o3                    | `o3`                           | OpenAI   |
| Gemini 2.5 Flash      | `models/gemini-2.5-flash`      | Google   |
| Gemini 2.5 Pro        | `models/gemini-2.5-pro`        | Google   |
| Gemini 2.0 Flash      | `models/gemini-2.0-flash`      | Google   |
| Gemini 2.0 Flash-Lite | `models/gemini-2.0-flash-lite` | Google   |
| Gemini 2.5 Flash-Lite | `models/gemini-2.5-flash-lite` | Google   |

That’s it! You have successfully configured the AI integration. You can now use the AI features to generate translations and cookie descriptions :tada:

## Generating translations

You can either generate translations for a specific text field or text area, or translate all text fields and text areas for the selected language.

### Translating specific text

<p align="center">
  <img src="https://github.com/user-attachments/assets/dc942d90-9b77-4f93-b77e-7c8060aa299f" width="600" />
</p>

To translate a specific text field or text area, select the text you want to translate and click the “AI Translate” button in the AI toolbar.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c0bc4856-ae35-48c6-8065-3cc911ed6889" width="600" />
</p>

An animation will play while the AI is generating the translation. Once the translation is complete, it will be automatically inserted into the text field or text area.

### Translating everything

To translate all text fields and text areas for the selected language, click the “AI Translation” button at the top of the panel.

![AI Translate all text](https://github.com/user-attachments/assets/c6fb90fe-bb43-4d01-8395-a3504367768c)

An animation will play for each text field and text area the AI is generating the translations for. Once all translations have been successfully generated, they will be automatically inserted into the text fields and text areas.

![AI translations generated](https://github.com/user-attachments/assets/87aa9991-30f1-490c-b159-a7bdafb35b6e)

## Generating cookie descriptions

![AI generate cookie description](https://github.com/user-attachments/assets/bcfcc485-4d50-4f2a-a7b1-a752a270e311)

Navigate to wp-admin → Cookie Consent → Cookies, select a cookie to generate a description for, and click the “AI Generate” button in the AI toolbar.

![AI generating cookie description](https://github.com/user-attachments/assets/52b89dfe-4f2b-46d9-bb00-a31507ec8ca3)

An animation will play while the AI is generating the description. Once the description is complete, it will be automatically inserted into the description field.

![AI generated cookie description](https://github.com/user-attachments/assets/e6b5d73a-184b-4ac4-b059-116a25b06bba)

If the AI is unable to generate a description, an error message will be displayed instead.

## Troubleshooting

If you encounter any issues with the AI integration, please check the following before opening an issue.

Ensure that you have:

* completed the entire setup process
* entered a **valid API key** for the selected AI provider
* selected a valid AI model that is supported by your account

### Could not fetch AI models

![Could not fetch AI models](https://github.com/user-attachments/assets/c9d0f86a-7119-4cbd-bb3c-eacc33090151)

>Something went wrong while fetching AI models. Is your API key valid?

This error message indicates that the plugin was unable to fetch the available AI models from the selected provider. This could be due to an invalid API key or a temporary issue with the provider’s API.

Please check your API key and ensure that it is valid for the selected provider. You can also try again later to see if the issue resolves itself.

### Could not translate text

![Translation failed](https://github.com/user-attachments/assets/b71d2569-ef9c-4691-88bd-a8094a9b92b0)

>Translation failed. Double-check your AI settings — the integration may not be fully configured.

This error message indicates that the AI integration is not fully configured. You may have attempted to generate a translation without entering a valid API key or selecting a valid AI model.

Please check your AI settings and ensure that you have entered a valid API key and selected a valid AI model.

### Could not generate cookie description

![Could not generate cookie description](https://github.com/user-attachments/assets/faf58251-2021-475c-8da9-e49da20388f4)

>The AI does not have enough information to generate a description for this cookie. Please provide a description manually.

This error message indicates that the AI was unable to generate a description for the selected cookie. This is intended behavior, as the AI may not have enough information to generate a accurate description, so an error message is displayed instead of providing potentially inaccurate information.

Please provide a description manually for the selected cookie.

### Your issue is not listed here?

If you encounter any other issues with the AI integration, please [open an issue](https://github.com/pressidium/pressidium-cookie-consent/issues/new?template=bug_report.md).