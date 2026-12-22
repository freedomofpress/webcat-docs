# For users

The WEBCAT [browser extension](concepts.md#browser-extension) is a curious cat that pokes around websites, letting you know if something doesn't smell right. By investigating the origin of the code running in your browser, it can help you trust the websites you use. 

## Getting started

Users can install the WEBCAT browser extension via the Mozilla Add-ons store (AMO). Firefox is currently the only supported browser.

👉 **[Get the extension](https://addons.mozilla.org/en-US/firefox/addon/webcat/)**

The extension also runs on Firefox for Android. It is known not to work on Tor Browser.

Once installed, the extension runs autonomously in the background without any further configuration.

### Successful validation

When visiting a successfully validated WEBCAT-enrolled website, the following icon will appear on the top-right of the URL bar:

![Screenshot of test.demo.webcat.tech with the WEBCAT icon in the URL bar.](./screenshots/extension-success.png)

You can test the extension on the following demo websites:

* [test.demo.webcat.tech](https://test.demo.webcat.tech)
* [element.demo.webcat.tech](https://element.demo.webcat.tech)

### Validation or integrity errors

If an integrity or validation error occurs, the user will be redirected to a dedicated error page.

The error page displays a specific error code indicating at which stage of the validation process the issue occurred.

![Screenshot of enrollment-error.demo.webcat.tech being blocked.](./screenshots/extension-enrollment-error.png)

You can test various validation and integrity error cases at:

* [enrollment-error.demo.webcat.tech](https://enrollment-error.demo.webcat.tech)
  → Should trigger an enrollment error

* [manifest-error.demo.webcat.tech](https://manifest-error.demo.webcat.tech)
  → Should trigger a [manifest](concepts.md#manifest) validation error

* [integrity-error.demo.webcat.tech](https://integrity-error.demo.webcat.tech)
  → Links on the homepage should trigger file integrity errors

### Error codes

Below is a reference table describing all WEBCAT error codes.

Each error code indicates the validation stage and failure reason. As an [end user](concepts.md#end-users), you might want to report any of these errors to the [site operators](concepts.md#site-operators), if it is safe to do so.

{{#include ./error-codes.md}}
