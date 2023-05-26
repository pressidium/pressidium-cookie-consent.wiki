#### Is this plugin free?

Yes! This plugin is 100% free and open source.

#### Will this plugin make my website GDPR/CCPA compliant?

Yes, the plugin will help you be GDPR and CCPA compliant if you set it right.

#### How do I customize the cookie consent banner?

You can customize the cookie consent banner by going to the plugin settings page. On wp-admin, go to Settings -> Cookie Consent.

#### How do I add a cookie consent banner to my website?

Just install and activate the plugin. The cookie consent banner will automatically be added to your website. You can customize the banner by going to the plugin settings page.

#### Does the plugin automatically scan my website to list the cookies it stores?

No, the plugin doesn’t scan your website. You will have to manually list the cookies you use. On wp-admin, go to Settings -> Cookie Consent, select the “Cookies” tab and list all Analytics and Targeting cookies.

#### Does the plugin automatically block third-party scripts?

No, the plugin doesn’t automatically block third-party scripts. You will have to manually list the URLs of the scripts you want to block. On wp-admin, go to Settings -> Cookie Consent, select the “Block Scripts” tab and list all third-party scripts you want to block (regular expressions supported).

#### Can I integrate this plugin with my WordPress theme/plugin to block any scripts it loads?

Yes. On wp-admin, go to Settings -> Cookie Consent, select the “General” tab and make sure the “Page Scripts” option is enabled. Then, set the `type` of your scripts tags to `"text/plain"` and set a `data-cookiecategory` attribute to `"analytics"` or `"targeting"`.

For example, `<script type="text/plain" data-cookiecategory="analytics" src="analytics.js" defer></script>`

For more information, refer to the [Blocking scripts](https://github.com/pressidium/pressidium-cookie-consent/wiki/Blocking-scripts) section of our wiki.

#### Can I use the cookie consent plugin programmatically? Are there any other options/features?

For more information about the Pressidium Cookie Consent plugin, refer [to our wiki](https://github.com/pressidium/pressidium-cookie-consent/wiki/).

#### Why is the cookie consent banner not showing on my website?

Make sure that either the “Autorun” option is enabled on the plugin settings page, or that you manually call the `pressidiumCookieConsent.show()` method.

#### Why are my changes not getting saved?

Make sure you have clicked the “Save” button on the plugin settings page.

#### Where can I report any bugs and/or request additional features?

If you have spotted any bugs, or would like to request additional features from the plugin, please [file an issue](https://github.com/pressidium/pressidium-cookie-consent/issues/new).