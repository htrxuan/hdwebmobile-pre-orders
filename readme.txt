=== HDWebmobile Pre-Orders ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: pre-order, preorder, release date, coming soon, backorder
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Sell products before they are released, with a chosen availability date. Buyers pay now, see the release date, and are told when the item ships.

== Description ==

HDWebmobile Pre-Orders lets you sell a product before it is available. Tick "Pre-order" on the product, set an "Available from" date, and buyers can order it right away: the add-to-cart button becomes "Pre-order", the product page and cart show when it ships, and the order confirmation and emails carry an estimated availability date. When you are ready, one click on the order marks it released and notifies the customer. After the release date, the product simply sells as normal — no cleanup needed.

= Key Features =
* Per-product "Pre-order" toggle and "Available from" date — no separate pre-order product type to manage
* Add-to-cart button becomes "Pre-order"; product page, cart, checkout, order confirmation and emails all show the availability date
* One-click "Release now" on the order marks it shipped-ready and sends the customer a note
* A hub list of every order still awaiting a pre-order release
* Automatically reverts to a normal sale once the release date passes
* Works for guests and logged-in shoppers, on classic and block-based Checkout (all display is on order-object and email hooks, which fire for both)

= Technical & Security Highlights =
* **No new public endpoints.** Customers see their pre-orders only in WooCommerce's My Account area.
* **Status comes from the products ordered,** not from anything the browser sends.
* **One protected admin action.** "Release now & notify customer" is limited to shop managers and emails only that order's customer.
* **Block and classic Checkout.** Pre-order details are shown through order and email hooks that run for both the block-based and the classic Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* "Charge now" only — this version does not support "charge on release" / tokenized later payment
* No pre-order price adjustment (surcharge or discount) — the pre-order price is just the product price
* No per-customer pre-order limits or pre-order stock cap
* The "Available from" date is a single global date per product, not per-variation

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-pre-orders/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-pre-orders/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-pre-orders` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Edit a product, tick **Pre-order** in the Product data panel, and set an **Available from** date.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. Pre-order details are shown through order and email hooks that run for both the block-based and the classic Checkout.

= Will it work with my theme? =
The pre-order notice is added through WooCommerce's standard product-page hooks, so it works with classic themes and with block themes that use WooCommerce's product templates. If your theme or page builder replaces the product page with its own layout, it may not appear. Ask in the support forum and include your theme name.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Mark a product as a pre-order =
On the product's Product data panel (General tab), tick "Pre-order" and choose the "Available from" date.

= 2. Customers pre-order it =
The add-to-cart button reads "Pre-order", and the product page, cart and checkout show when the item ships. Checkout works exactly as normal and the customer is charged now.

= 3. Release it =
On the order (or from **WooCommerce > HDWebmobile > Pre-Orders**), click "Release now & notify customer". The customer gets a note that their pre-order is on its way. Once the "Available from" date has passed, the product sells normally with no further action.

== Screenshots ==

1. The Pre-order toggle and Available-from date on the Product data panel.
2. The "Pre-order: ships from ..." notice and "Pre-order" button on the product page.
3. The Pre-Orders tab under WooCommerce > HDWebmobile, listing orders awaiting release.

== Changelog ==

= 1.0.0 =
* Initial release: per-product pre-order toggle and availability date, storefront and email messaging, one-click release with customer notification, and a pre-order status that is always derived from the order rather than accepted from a request.
