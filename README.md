# AURAS Pay payment plugins and Dart SDK

Choose the integration that matches your checkout. Use **WooCommerce** for store orders and the **standalone WordPress plugin** for payment pages without WooCommerce. You do not need a GitHub account to open the listings below.

| Platform | Official listing | Where to start |
| --- | --- | --- |
| WooCommerce | [Crypto Payments for WooCommerce](https://wordpress.org/plugins/auras-pay-for-woocommerce/) | Install from WordPress, then configure AURAS Pay under WooCommerce → Settings → Payments. |
| WordPress without WooCommerce | [AURAS Pay for WordPress](https://wordpress.org/plugins/auras-pay/) | Install from Plugins → Add New Plugin. Follow the listing's setup instructions for payment pages. |
| OpenCart 4 | [OpenCart Marketplace](https://www.opencart.com/index.php?route=marketplace/extension/info&extension_id=48958) | [Download 1.0.2](https://github.com/AurasPayAdmin/plugin-downloads/releases/download/opencart-v1.0.2/auraspay.ocmod.zip). Keep the filename `auraspay.ocmod.zip`. For upgrades, read the [release notes](https://github.com/AurasPayAdmin/plugin-downloads/releases/tag/opencart-v1.0.2) first. |
| Odoo 19 | [AURAS Pay payment provider](https://apps.odoo.com/apps/modules/19.0/payment_auraspay) | Use an Odoo environment that accepts custom modules. Install the module and configure the payment provider. |
| Dart and Flutter | [auraspay on pub.dev](https://pub.dev/packages/auraspay) | Run `dart pub add auraspay` in your server project. Send only the checkout URL to the app. |

The listings show the versions published on each platform. Check compatibility before upgrading, back up your store and test on staging. Confirm that a signed notification updates the matching order exactly once before enabling live payments. A browser redirect alone is not proof of payment.

## Manual WooCommerce installation

[Download WooCommerce 1.5.3 (ZIP)](https://github.com/AurasPayAdmin/plugin-downloads/releases/download/woocommerce-v1.5.3/auras-pay-for-woocommerce-1.5.3.zip) · [Release notes and checksum](https://github.com/AurasPayAdmin/plugin-downloads/releases/tag/woocommerce-v1.5.3)

In WordPress, choose **Plugins → Add New Plugin → Upload Plugin** and select the ZIP. For newer versions, check the WordPress directory above. GitHub's **Code → Download ZIP** and automatic **Source code** archives contain this index, not an installer.

[API documentation](https://auraspay.com/api-docs) · [Contact AURAS Pay](https://auraspay.com/contact)

Keep API keys and webhook secrets on your server. Never include them in a public issue or screenshot.
