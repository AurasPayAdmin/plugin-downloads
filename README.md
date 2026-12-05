# AURAS Pay payment plugins and Dart SDK

Accept crypto payments with AURAS Pay. WooCommerce, OpenCart, Odoo and the Dart SDK support Bitcoin and stablecoin payments in USDT and USDC. The standalone WordPress plugin accepts BTC, ETH and SOL for payments and donations without a shopping cart.

| Platform | Official listing | Where to start |
| --- | --- | --- |
| WooCommerce | [Crypto Payments for WooCommerce](https://wordpress.org/plugins/auras-pay-for-woocommerce/) | [Download 1.5.4](https://github.com/AurasPayAdmin/plugin-downloads/releases/download/woocommerce-v1.5.4/auras-pay-for-woocommerce-1.5.4.zip) · [Upgrade notes and checksum](https://github.com/AurasPayAdmin/plugin-downloads/releases/tag/woocommerce-v1.5.4) |
| WordPress without WooCommerce | [AURAS Pay for WordPress](https://wordpress.org/plugins/auras-pay/) | [Download 1.0.3](https://github.com/AurasPayAdmin/plugin-downloads/releases/download/wordpress-v1.0.3/auras-pay-1.0.3.zip) · [Upgrade notes and checksum](https://github.com/AurasPayAdmin/plugin-downloads/releases/tag/wordpress-v1.0.3) |
| OpenCart 4 | [OpenCart Marketplace](https://www.opencart.com/index.php?route=marketplace/extension/info&extension_id=48958) | [Download 1.0.2](https://github.com/AurasPayAdmin/plugin-downloads/releases/download/opencart-v1.0.2/auraspay.ocmod.zip). Keep the filename `auraspay.ocmod.zip`. For upgrades, read the [release notes](https://github.com/AurasPayAdmin/plugin-downloads/releases/tag/opencart-v1.0.2) first. |
| Odoo 19 | [AURAS Pay payment provider](https://apps.odoo.com/apps/modules/19.0/payment_auraspay) | [Download 19.0.1.3.2](https://github.com/AurasPayAdmin/plugin-downloads/releases/download/odoo-v19.0.1.3.2/payment_auraspay_odoo-19.0.1.3.2.zip) · [Upgrade notes and checksum](https://github.com/AurasPayAdmin/plugin-downloads/releases/tag/odoo-v19.0.1.3.2). Requires custom module support. |
| Dart and Flutter | [auraspay on pub.dev](https://pub.dev/packages/auraspay) | Run `dart pub add auraspay` in your server project. Send only the checkout URL to the app. |

Direct downloads can be newer than the marketplace listings. Check compatibility before upgrading, back up your store and test on staging. Confirm that a signed notification updates the matching order exactly once before enabling live payments. A browser redirect alone is not proof of payment.

## Manual installation

In WordPress, choose **Plugins → Add New Plugin → Upload Plugin** and select the ZIP. For Odoo, extract the module into your addons path and follow its upgrade instructions. GitHub's **Code → Download ZIP** and automatic **Source code** archives contain this index, not an installer.

[API documentation](https://auraspay.com/api-docs) · [Contact AURAS Pay](https://auraspay.com/contact)

Keep API keys and webhook secrets on your server. Never include them in a public issue or screenshot.
