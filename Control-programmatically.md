The plugin exposes both client-side and server-side APIs to control the cookie consent modal programmatically.

> [!IMPORTANT]
> Version `2.0.0` of the Pressidium Cookie Consent plugin upgraded the underlying library to [CookieConsent v3](https://cookieconsent.orestbida.com/). Some methods (`accept()`, `showSettings()`, `hideSettings()`) were removed or renamed. See [Upgrading from 1.x](#upgrading-from-1x) below.

## Client-side API

The plugin exposes the `pressidiumCookieConsent` object on the `window` object. It’s the [CookieConsent v3 API](https://cookieconsent.orestbida.com/reference/api-reference.html), with a few additions.

### Show/hide modals

#### `show()`

Show the consent modal.

```js
pressidiumCookieConsent.show(createModal)
```

- `createModal` — (optional) `boolean`

Pass `true` to the `createModal` parameter to create the modal if it doesn’t exist (e.g. if consent has already been given).

Examples:

```js
// Show the consent modal
pressidiumCookieConsent.show();

// Show the consent modal. If it doesn't already exist, create one
pressidiumCookieConsent.show(true);
```

#### `hide()`

Hide the consent modal.

```js
pressidiumCookieConsent.hide()
```

#### `showPreferences()`

Show the preferences modal (formerly known as the “settings modal”).

```js
pressidiumCookieConsent.showPreferences()
```

Example:

```js
// Show the preferences modal
pressidiumCookieConsent.showPreferences();
```

Keep in mind that by appending the `data-cc="show-preferencesModal"` attribute to a button (or link), users can open the preferences modal by clicking it.

```html
<button type="button" data-cc="show-preferencesModal">Cookie preferences</button>
```

For backwards compatibility, buttons (or links) with the `data-cc="c-settings"` attribute will open the preferences modal as well.

#### `hidePreferences()`

Hide the preferences modal.

```js
pressidiumCookieConsent.hidePreferences()
```

### Manage cookies/scripts

#### `acceptCategory()`

Accept one (or more) cookie categories. This method replaces the `accept()` method of 1.x.

```js
pressidiumCookieConsent.acceptCategory(categories, excludedCategories)
```

- `categories` — (optional) `string` or `string[]`
- `excludedCategories` — (optional) `string[]`

Examples:

```js
// Accept all categories
pressidiumCookieConsent.acceptCategory('all');

// Accept none (reject all)
pressidiumCookieConsent.acceptCategory([]);

// Accept only the `analytics` category
pressidiumCookieConsent.acceptCategory('analytics');

// Accept the `analytics` and `targeting` categories
pressidiumCookieConsent.acceptCategory(['analytics', 'targeting']);

// Accept all currently selected categories inside the preferences modal
pressidiumCookieConsent.acceptCategory();

// Accept all except the `analytics` category
pressidiumCookieConsent.acceptCategory('all', ['analytics']);
```

#### `acceptedCategory()`

Check if the specified category was accepted.

```js
pressidiumCookieConsent.acceptedCategory(categoryName)
```

- `categoryName` — `string`

Example:

```js
if (pressidiumCookieConsent.acceptedCategory('analytics')) {
  // User has accepted the cookie consent with the 'analytics' category enabled
}
```

#### `allowedCategory()`

Alias of `acceptedCategory()`, kept for backwards compatibility (e.g. for third-party integrations written for 1.x).

```js
pressidiumCookieConsent.allowedCategory(categoryName)
```

#### `validConsent()`

Check if consent has been given (and is still valid, e.g. it hasn’t expired and no re-consent is required).

```js
if (pressidiumCookieConsent.validConsent()) {
  // User has already expressed their choice
}
```

#### `getUserPreferences()`

Return the user’s preferences, e.g. the accepted and rejected categories.

```js
const { acceptType, acceptedCategories, rejectedCategories } = pressidiumCookieConsent.getUserPreferences();
```

#### `getCookie()`

Return the value of the consent cookie (or a single field of it).

```js
// Return the whole consent cookie
const cookie = pressidiumCookieConsent.getCookie();

// Return the accepted categories
const categories = pressidiumCookieConsent.getCookie('categories');
```

#### `validCookie()`

Check if the cookie with the specified name exists (and has a non-empty value).

```js
pressidiumCookieConsent.validCookie(cookieName)
```

- `cookieName` — `string`

Example:

```js
if (pressidiumCookieConsent.validCookie('_gid')) {
  // the `_gid` cookie is set
}
```

#### `eraseCookies()`

Erase the cookies with the specified name(s).

```js
pressidiumCookieConsent.eraseCookies(cookies, path, domain)
```

- `cookies` — `string`, `RegExp`, or `(string|RegExp)[]`
- `path` — (optional) `string`
- `domain` — (optional) `string`

Examples:

```js
// Erase the `_gid` cookie if it exists
pressidiumCookieConsent.eraseCookies('_gid');

// Erase these 2 cookies
pressidiumCookieConsent.eraseCookies(['cookie1', 'cookie2']);

// Erase all cookies starting with `_ga`
pressidiumCookieConsent.eraseCookies(/^_ga/);

// Pass the optional `path` and `domain` parameters
pressidiumCookieConsent.eraseCookies('_gid', '/demo', location.hostname);
```

#### `loadScript()`

Load a script. Returns a `Promise` that resolves to `true` if the script was loaded successfully.

```js
pressidiumCookieConsent.loadScript(src, attributes)
```

- `src` — `string`
- `attributes` — (optional) `object`

Examples:

```js
pressidiumCookieConsent.loadScript('https://www.google-analytics.com/analytics.js')
  .then((loaded) => {
    // Script loaded, do something
  });

pressidiumCookieConsent.loadScript('https://www.google-analytics.com/analytics.js', {
  id: 'ga_id',
  'another-attribute': 'value',
});
```

### Languages

#### `getCurrentLanguage()`

Return the language code of the current language of the modals (e.g. `en`).

```js
const language = pressidiumCookieConsent.getCurrentLanguage();
```

#### `setLanguage()`

Change the language of the modals. Returns a `Promise` that resolves to `true` if the language was changed.

```js
pressidiumCookieConsent.setLanguage('de');
```

### Floating button

The plugin also exposes the `pressidiumFloatingButton` object on the `window` object.

```js
// Show the floating button
pressidiumFloatingButton.show();

// Hide the floating button
pressidiumFloatingButton.hide();
```

### Events

#### `pressidium-cookie-consent-first-consent`

A custom event that gets triggered only the very first time the user expresses their choice of consent (accept/reject).

```js
window.addEventListener('pressidium-cookie-consent-first-consent', (event) => {
  // `cookie` contains the current value of the consent cookie
  const { cookie } = event.detail;
});
```

#### `pressidium-cookie-consent-accepted`

A custom event that gets triggered:

* At the first moment that consent is given
* After every page load, if consent ("accept" or "reject" action) has already been given

```js
window.addEventListener('pressidium-cookie-consent-accepted', (event) => {
  // `cookie` contains the current value of the consent cookie
  const { cookie } = event.detail;
});
```

#### `pressidium-cookie-consent-changed`

A custom event that gets triggered:

* When the user changes their preferences (i.e. accepts/rejects a cookie category), only if consent has already been given

```js
window.addEventListener('pressidium-cookie-consent-changed', (event) => {
  // `cookie` contains the current value of the consent cookie
  // `changedCategories` is an array of the categories whose state (accepted/rejected) just changed
  // `changedServices` is an object of the services whose state just changed, per category
  const { cookie, changedCategories, changedServices } = event.detail;
});
```

#### `pressidium-cookie-consent-modal-shown`, `pressidium-cookie-consent-modal-hidden`, `pressidium-cookie-consent-modal-ready`

Custom events that get triggered when a modal is shown, hidden, or created and appended to the DOM, respectively.

```js
window.addEventListener('pressidium-cookie-consent-modal-shown', (event) => {
  // `modalName` is either `consentModal` or `preferencesModal`
  const { modalName } = event.detail;
});
```

## Server-side API

The plugin exposes global functions that you can use in your PHP code.

### `pressidium_cookie_consent_get_cookies()`

Return an array containing all cookie categories and their cookies.

```php
pressidium_cookie_consent_get_cookies()
```

**Returns**

_(array)_ an `array` of cookie categories, where each category is an `array` of all of its listed cookies.

**Example**

```php
array(
    'necessary' => array(
        array(
            'name'        => 'pressidium_cookie_consent',
            'domain'      => 'example.com',
            'expiration'  => '6 months',
            'path'        => '/',
            'description' => 'Pressidium Cookie Consent to store cookie consent preferences.',
            'is_regex'    => false,
        ),
        // ...
    ),
    // ...
)
```

## Hooks

The plugin exposes actions and filters that you can use in your PHP code.

### `pressidium_cookie_consent_logs_path` filter

Filters the path to the log file.

```php
apply_filters( 'pressidium_cookie_consent_logs_path', string $log_path )
```

**Parameters**

`$log_path`  
_(string)_ Path to the log file.

### `pressidium_cookie_consent_tag_gateway_host` filter

Filters the host the Google tag gateway proxy sends requests to.

```php
apply_filters( 'pressidium_cookie_consent_tag_gateway_host', string $host )
```

**Parameters**

`$host`  
_(string)_ The `*.fps.goog` host the Google tag gateway proxy sends requests to.

### `pressidium_cookie_consent_rate_limit_ip_address` filter

Filters the IP address used for rate limiting the REST API endpoint that records consents. Useful if your site is behind a reverse proxy or a CDN, where `$_SERVER['REMOTE_ADDR']` is the IP address of the proxy.

```php
apply_filters( 'pressidium_cookie_consent_rate_limit_ip_address', string $ip_address )
```

**Parameters**

`$ip_address`  
_(string)_ Client IP address. Defaults to `$_SERVER['REMOTE_ADDR']`.

**Example**

```php
add_filter( 'pressidium_cookie_consent_rate_limit_ip_address', function ( $ip_address ) {
    return $_SERVER['HTTP_CF_CONNECTING_IP'] ?? $ip_address;
} );
```

## Upgrading from `1.x`

| `1.x`                                                 | `2.x`                                                                  |
| ----------------------------------------------------- | ---------------------------------------------------------------------- |
| `show(delay, createModal)`                            | `show(createModal)`                                                    |
| `showSettings(delay)`                                 | `showPreferences()`                                                    |
| `hideSettings()`                                      | `hidePreferences()`                                                    |
| `accept(categories, rejectedCategories)`              | `acceptCategory(categories, excludedCategories)`                       |
| `allowedCategory(category)`                           | `acceptedCategory(category)` (`allowedCategory()` still works)         |
| `eraseCookies(cookieNames, path, domains)`            | `eraseCookies(cookies, path, domain)`                                  |
| `loadScript(path, callback, customAttributes)`        | `loadScript(src, attributes)` (returns a `Promise`)                    |
| `data-cc="c-settings"`                                | `data-cc="show-preferencesModal"` (`data-cc="c-settings"` still works) |
| `<script data-cookiecategory="analytics">`            | `<script data-category="analytics">`                                   |
