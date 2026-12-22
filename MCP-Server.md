> [!CAUTION]
> This feature will be included in version `2.0.0` of the Pressidium Cookie Consent plugin. It has not been released yet. The information provided here is subject to change.

![MCP tab](https://github.com/user-attachments/assets/c12576f9-b7ea-40cd-97d2-33c189098877)

Pressidium Cookie Consent comes with a built-in [MCP](https://modelcontextprotocol.io/) (Model Context Protocol) server that lets AI agents (e.g. Claude Code, Claude Desktop, Cursor) manage your cookie consent settings. For example, you could ask your AI agent to:

- “List all stored analytics cookies and add descriptions to the ones that don’t have one”
- “Block the Hotjar scripts until users consent to targeting cookies”
- “Add a Spanish translation of the cookie consent banner”
- “How many visitors accepted analytics cookies?”

> [!WARNING]
> AI agents can make mistakes. Always review the changes they make to your settings, especially before letting them delete anything.

## Requirements

- **WordPress 6.9** or later (the MCP server is built on top of the [Abilities API](https://developer.wordpress.org/apis/abilities/))
- The **[MCP Adapter](https://wordpress.org/plugins/mcp-adapter/)** plugin (installed and activated)
- A user with the `manage_options` capability (i.e. an administrator)
- **[Application passwords](https://developer.wordpress.org/advanced-administration/security/application-passwords/)** must be available on your site, which means that your site must be served over HTTPS (or be a local development site), and no plugin should disable them

## Getting started

### Installing the MCP Adapter plugin

1. In your WordPress admin dashboard, go to **Cookie Consent → MCP**
2. Click **Install MCP Adapter** (or **Activate MCP Adapter**, if it’s already installed)
3. Once the MCP Adapter plugin is active, the “Status” will change to “Active”

Alternatively, you can install the MCP Adapter plugin via **Plugins → Add Plugin**, or via WP-CLI:

```bash
wp plugin install mcp-adapter --activate
```

| Status          | Meaning                                                                 |
|-----------------|-------------------------------------------------------------------------|
| **Active**      | The MCP server is active. AI agents can connect to it.                  |
| **Inactive**    | The MCP Adapter plugin is either not installed or not active.           |
| **Unsupported** | Your site is running a WordPress version prior to 6.9.                  |

### Finding the MCP server endpoint

You’ll find the endpoint of the MCP server under **Cookie Consent → MCP**. It looks like this:

```
https://example.com/wp-json/pressidium-cookie-consent/v1/mcp
```

### Creating an application password

![Creating an application password from the MCP tab](https://github.com/user-attachments/assets/6137fd43-372c-43fd-882d-bcbe720847a9)

AI agents authenticate with an [application password](https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/) of your user.

1. In your WordPress admin dashboard, go to **Cookie Consent → MCP**
2. Click **Create application password**
3. Copy the application password, or the ready-to-use configuration for Claude Code or Claude Desktop

> [!IMPORTANT]
> You will not be able to see the application password again once you leave the page. It grants **full access to your site as your user**, not only to the MCP server, so keep it safe.

You can also create (and revoke) application passwords under **Users → Profile → Application Passwords**. To revoke the ones you created from the MCP tab, look for the ones named “Pressidium Cookie Consent MCP (…)”.

## Connecting your AI agent

### Claude Code

Run the command you copied from the MCP tab. It looks like this:

```bash
claude mcp add --transport http pressidium-cookie-consent \
  https://example.com/wp-json/pressidium-cookie-consent/v1/mcp \
  --header "Authorization: Basic <base64 of username:application-password>"
```

To generate the base64-encoded credentials yourself:

```bash
echo -n 'username:xxxx xxxx xxxx xxxx xxxx xxxx' | base64
```

Then, run `/mcp` in Claude Code to confirm that the `pressidium-cookie-consent` server is connected.

### Claude Desktop

Go to **Settings → Developer → Edit Config** and add the configuration you copied from the MCP tab to your `claude_desktop_config.json` file. It uses the [`@automattic/mcp-wordpress-remote`](https://www.npmjs.com/package/@automattic/mcp-wordpress-remote) proxy (requires Node.js):

```json
{
  "mcpServers": {
    "pressidium-cookie-consent": {
      "command": "npx",
      "args": ["-y", "@automattic/mcp-wordpress-remote@latest"],
      "env": {
        "WP_API_URL": "https://example.com/wp-json/pressidium-cookie-consent/v1/mcp",
        "WP_API_USERNAME": "username",
        "WP_API_PASSWORD": "xxxx xxxx xxxx xxxx xxxx xxxx"
      }
    }
  }
}
```

Restart Claude Desktop for the changes to take effect.

### Other AI agents

Any MCP client that supports the **Streamable HTTP** transport with custom headers can connect directly to the endpoint, using the `Authorization: Basic <base64 of username:application-password>` header. Clients that only support the **STDIO** transport can use the `@automattic/mcp-wordpress-remote` proxy, as shown in the Claude Desktop example above.

For more information, refer to the [MCP Adapter documentation](https://github.com/WordPress/mcp-adapter/blob/trunk/docs/getting-started/site-owners.md).

## Available tools

The MCP server exposes the following tools. Each tool is also registered as an [ability](https://developer.wordpress.org/apis/abilities/) under the `pressidium-cookie-consent` category (e.g. the `pressidium-cookie-consent-add-cookie` tool is the `pressidium-cookie-consent/add-cookie` ability).

| Tool                                                    | Description                                                                                          | Read-only | Destructive |
|---------------------------------------------------------|------------------------------------------------------------------------------------------------------|:---------:|:-----------:|
| `pressidium-cookie-consent-get-settings`                | Return all settings (banner behavior, categories, cookies, languages, colors, Google Consent Mode)   | ✅        |             |
| `pressidium-cookie-consent-update-banner-behavior`      | Update the banner behavior (e.g. “Auto show”, “Re-consent”) and/or the consent cookie definition    |           |             |
| `pressidium-cookie-consent-update-colors`               | Update the color palette                                                                             |           |             |
| `pressidium-cookie-consent-list-categories`             | List the four cookie categories, along with whether they’re enabled and read-only                    | ✅        |             |
| `pressidium-cookie-consent-set-category-enabled`        | Enable or disable a cookie category (the “necessary” category is always enabled)                     |           |             |
| `pressidium-cookie-consent-list-cookies`                | List the cookies of a cookie category                                                                | ✅        |             |
| `pressidium-cookie-consent-add-cookie`                  | Add a cookie to a cookie category                                                                    |           |             |
| `pressidium-cookie-consent-update-cookie`               | Update a cookie                                                                                      |           |             |
| `pressidium-cookie-consent-remove-cookie`               | Remove a cookie                                                                                      |           | ⚠️          |
| `pressidium-cookie-consent-generate-cookie-description` | Generate a description for a cookie, using the configured [AI provider](https://github.com/pressidium/pressidium-cookie-consent/wiki/AI-Integration) | ✅        |             |
| `pressidium-cookie-consent-list-languages`              | List the configured languages and the language auto-detection strategy                               | ✅        |             |
| `pressidium-cookie-consent-get-translation`             | Return the translation of a language                                                                 | ✅        |             |
| `pressidium-cookie-consent-set-translation`             | Add or replace the translation of a language                                                         |           |             |
| `pressidium-cookie-consent-list-blocked-scripts`        | List the blocked scripts                                                                             | ✅        |             |
| `pressidium-cookie-consent-add-blocked-script`          | Add a blocked script                                                                                 |           |             |
| `pressidium-cookie-consent-update-blocked-script`       | Update a blocked script                                                                              |           |             |
| `pressidium-cookie-consent-remove-blocked-script`       | Remove a blocked script                                                                              |           | ⚠️          |
| `pressidium-cookie-consent-update-gcm`                  | Update the Google Consent Mode settings, including the default consent states of each region        |           |             |
| `pressidium-cookie-consent-list-consent-records`        | List the recorded consents (paginated)                                                               | ✅        |             |
| `pressidium-cookie-consent-get-consent-stats`           | Return the total number of recorded consents, and how many of them accepted each cookie category     | ✅        |             |
| `pressidium-cookie-consent-delete-consent-records`      | Permanently delete **all** recorded consents                                                         |           | ⚠️          |
| `pressidium-cookie-consent-get-logs`                    | Return the plugin’s logs                                                                             | ✅        |             |

A few things to keep in mind:

- Changes made via the MCP server take effect immediately, just like clicking “Save” on the settings page. If you have the settings page open in another tab, reload it before saving, or you’ll overwrite them.
- If you’ve enabled the “Re-consent” option, adding, updating, or removing cookies will increment the `revision`, meaning your visitors will be asked to consent again.
- `update-gcm` keeps any regions you don’t mention, and adds new ones with all consent types denied by default.
- `generate-cookie-description` requires a configured AI provider (see [AI Integration](https://github.com/pressidium/pressidium-cookie-consent/wiki/AI-Integration)).

## Troubleshooting

### The “Status” is “Inactive” or “Unsupported”

Make sure that your site is running **WordPress 6.9 or later**, and that the [MCP Adapter plugin](https://wordpress.org/plugins/mcp-adapter/) is **installed and activated**.

### “Application passwords are not available on this site”

WordPress only offers application passwords on sites served over **HTTPS** (or local development sites, i.e. when `WP_ENVIRONMENT_TYPE` is set to `local`). Also, some security plugins disable them. Make sure your site is served over HTTPS and that application passwords are enabled.

### My AI agent gets a `401 Unauthorized` error

Double-check the username and application password. Note that the username is your **login** (e.g. `admin`), not your display name or email address.

### My AI agent doesn’t see any tools

Only users with the `manage_options` capability (i.e. administrators) can use the tools. Make sure the application password belongs to an administrator.

### Your issue is not listed here?

Please [open an issue](https://github.com/pressidium/pressidium-cookie-consent/issues/new?template=bug_report.yml).