In order to be GDPR-compliant, you need to conditionally load third-party scripts once users have given their consent.

In this section, we’ll explore the various ways to _block_ those scripts from running, until the user has given consent.

## Controlling scripts automatically

![Blocked Scripts tab](https://github.com/user-attachments/assets/78675f3c-8325-439f-a335-f401b42e3212)

1. Enable **Manage script tags** (formerly “Page Scripts”), under the “General” tab of the cookie consent plugin
2. Configure the “Blocked Scripts” tab (for more information, refer to the [Blocked Scripts](https://github.com/pressidium/pressidium-cookie-consent/wiki/Configuration#blocked-scripts) section of this wiki)
3. That’s it! :tada:

### How does it work?

The plugin will automatically:

- Scan for any existing `script` tags
- Use a [mutation observer](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver) to watch for changes being made to the DOM tree
- [Monkey patch](https://en.wikipedia.org/wiki/Monkey_patch) the [`document.createElement()`](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement) to intercept `script` tags 

## Controlling scripts manually

If your theme/plugin contains a `<script>` tag you can control, you have to:

1. Enable **Manage script tags** (formerly “Page Scripts”), under the “General” tab of the cookie consent plugin
2. Set the `type` of your `script` tag to `"text/plain"`
3. Set the `data-category` attribute to `"analytics"`, `"targeting"`, or `"preferences"`

```html
<script type="text/plain" data-category="analytics" src="analytics.js" defer></script>

<script type="text/plain" data-category="targeting">
  // Targeting JavaScript
</script>
```