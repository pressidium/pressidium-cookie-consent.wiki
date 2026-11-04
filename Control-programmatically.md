The plugin exposes both client-side and server-side APIs to control the cookie consent modal programmatically.

## Client-side API

The plugin exposes the `pressidiumCookieConsent` object on the `window` object.

### Show/hide modals

#### `show()`

Show the consent modal.

```js
pressidiumCookieConsent.show(optionalDelay, createModal)
```

- `optionalDelay` — (optional) `number`
- `createModal` — (optional) `boolean`

Pass `true` to the `createModal` parameter to create a modal if it doesn’t exist.

Examples:

```js
// Immediately show the consent modal
pressidiumCookieConsent.show();

// Wait 250 ms, then show the consent modal
pressidiumCookieConsent.show(250);

// Show the consent modal. If it doesn't already exist, create one
pressidiumCookieConsent.show(0, true);
```

#### `hide()`

Hide the consent modal.

```js
pressidiumCookieConsent.hide()
```

Example:

```js
// Hide the consent modal
pressidiumCookieConsent.hide();
```

#### `showSettings()`

Show the settings modal.

```js
pressidiumCookieConsent.showSettings(optionalDelay)
```

- `optionalDelay` — (optional) `number`

Examples:

```js
// Immediately show the settings modal
pressidiumCookieConsent.showSettings();

// Wait 250 ms, then show the settings modal
pressidiumCookieConsent.showSettings(250);
```

Keep in mind that by appending the `data-cc="c-settings"` attribute to a button (or link) within the consent modal, users can access the settings modal.

```html
<!-- button with the `data-cc="c-settings"` attribute in the consent modal -->
<button type="button" aria-label="View cookie settings" data-cc="c-settings">Cookie settings</button>
```

#### `showPreferences()`

> [!CAUTION]
> This filter will be included in version `2.0.0` of the Pressidium Cookie Consent plugin. It has not been released yet. The information provided here is subject to change.

Show the preferences modal. Use this instead of `showSettings()`.

```js
pressidiumCookieConsent.showPreferences()
```

Examples:

```js
// Immediately show the preferences modal
pressidiumCookieConsent.showPreferences();
```

#### `hideSettings()`

Hide the settings modal.

```js
pressidiumCookieConsent.hideSettings()
```

Example:

```js
// Hide the settings modal
pressidiumCookieConsent.hideSettings();
```

#### `hidePreferences()`

> [!CAUTION]
> This filter will be included in version `2.0.0` of the Pressidium Cookie Consent plugin. It has not been released yet. The information provided here is subject to change.

Hide the preferences modal.

```js
pressidiumCookieConsent.hidePreferences()
```

Example:

```js
// Hide the preferences modal
pressidiumCookieConsent.hidePreferences();
```

### Manage cookies/scripts

#### `accept()`

Accept one (or more) cookie categories.

```js
pressidiumCookieConsent.accept(acceptedCategories, optionalRejectedCategories)
```

- `acceptedCategories` — `string` or `string[]`
- `optionalRejectedCategories` — (optional) `string[]`

Examples:

```js
// Accept all categories
pressidiumCookieConsent.accept('all');

// Accept none (reject all)
pressidiumCookieConsent.accept([]);

// Accept only the `analytics` category
pressidiumCookieConsent.accept('analytics');

// Accept the `analytics` and `targeting` categories
pressidiumCookieConsent.accept(['analytics', 'targeting']);

// Accept all currently selected categories inside modal
pressidiumCookieConsent.accept();

// Accept all except of the `analytics` category
pressidiumCookieConsent.accept('all', ['analytics']);

// Accept all except of the `analytics` and `targeting` categories
pressidiumCookieConsent.accept('all', ['analytics', 'targeting']);
```

#### `allowedCategory()`

Check if the specified category is allowed (i.e. the user has given consent for that category).

```js
pressidiumCookieConsent.allowedCategory(categoryName)
```

- `categoryName` — `string`

Example:

```js
if (pressidiumCookieConsent.allowedCategory('analytics')) {
  // User has accepted the cookie consent with the 'analytics' category enabled
}
```

#### `acceptedCategory()`

> [!CAUTION]
> This filter will be included in version `2.0.0` of the Pressidium Cookie Consent plugin. It has not been released yet. The information provided here is subject to change.

Check if the specified category was accepted.

In `opt-out` mode, before the user makes a choice, it return `true` for the categories that are enabled by default.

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
pressidiumCookieConsent.eraseCookies(cookieNames, optionalPath, optionalDomains)
```

- `cookieNames` — `string[]`
- `path` — (optional) `string`
- `domains` — (optional) `string[]`

Examples:

```js
// Erase `cc_cookie` if it exists
pressidiumCookieConsent.eraseCookies(['cc_cookie']);

// Erase these 2 cookies
pressidiumCookieConsent.eraseCookies(['cookie1', 'cookie2']);

// Pass the optional `path` parameter
pressidiumCookieConsent.eraseCookies(['cc_cookie'], '/demo');

// Pass the optional `path` and `domains` parameters
pressidiumCookieConsent.eraseCookies(['cc_cookie'], '/demo', [location.hostname]);
```

#### `loadScript()`

Load a previously blocked script.

```js
pressidiumCookieConsent.loadScript(path, callback, optionalCustomAttributes)
```

- `path` — `string`
- `callback` — `function`
- `optionalCustomAttributes` — `object[]`

Examples:

```js
pressidiumCookieConsent.loadScript('https://www.google-analytics.com/analytics.js', () => {
  // Script loaded, do something
});

pressidiumCookieConsent.loadScript('https://www.google-analytics.com/analytics.js', () => {
  // Script loaded, do something
}, [
  { name: 'id', value: 'ga_id' },
  { name: 'another-attribute', value: 'value' },
]);
```

### Events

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
window.addEventListener('pressidium-cookie-consent-accepted', (event) => {
  // `cookie` contains the current value of the consent cookie
  // `changedCategories` is an array of the categories whose state (accepted/rejected) just changed
  const { cookie, changedCategories } = event.detail;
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

> [!CAUTION]
> This filter will be included in version `2.0.0` of the Pressidium Cookie Consent plugin. It has not been released yet. The information provided here is subject to change.

Filters the IP address used for rate limiting REST API endpoints.

```php
apply_filters( 'pressidium_', string $ip_address )
```

**Parameters**

`$ip_address`  
_(string)_ Client IP address.

### `pressidium_cookie_consent_geo_ip_address` filter

> [!CAUTION]
> This filter will be included in version `2.0.0` of the Pressidium Cookie Consent plugin. It has not been released yet. The information provided here is subject to change.

Filters the IP address used for geolocation.

```php
apply_filters( 'pressidium_cookie_consent_geo_ip_address', string $ip_address )
```

**Parameters**

`$ip_address`  
_(string)_ Client IP address.

### `pressidium_cookie_consent_geo_server_keys` filter

> [!CAUTION]
> This filter will be included in version `2.0.0` of the Pressidium Cookie Consent plugin. It has not been released yet. The information provided here is subject to change.

Filters the keys used to detect the country code from the `$_SERVER` superglobal for geolocation.

Request headers appear as `HTTP_` followed by the header name in uppercase, with hyphens replaced by underscores (e.g. `X-Country-Code` → `HTTP_X_COUNTRY_CODE`).

```php
apply_filters( 'pressidium_cookie_consent_geo_server_keys', string $server_keys )
```

**Parameters**

`$server_keys`  
_(string)_ Indexed array of server keys. The first key found in the `$_SERVER` superglobal will be used to determine the country code.

### `pressidium_cookie_consent_geo_country_code` filter

> [!CAUTION]
> This filter will be included in version `2.0.0` of the Pressidium Cookie Consent plugin. It has not been released yet. The information provided here is subject to change.

Filters the country code for geolocation.

```php
apply_filters( 'pressidium_cookie_consent_geo_country_code', string $country_code, string $ip_address )
```

**Parameters**

`$country_code`  
_(string)_ Country code or `null` if we couldn't detect a country.

`$ip_address`  
_(string)_ Client IP address.