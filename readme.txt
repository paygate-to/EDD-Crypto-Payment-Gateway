=== PayGate.to Crypto Payments for Easy Digital Downloads ===
Contributors: paygatedotto
Tags: easy digital downloads, edd, crypto, bitcoin, payment gateway
Requires at least: 6.2
Tested up to: 7.1
Stable tag: 1.0.2
Requires PHP: 7.4
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Accept Bitcoin, Ethereum, USDT, USDC, Solana, Monero, Zcash and more in Easy Digital Downloads with instant payouts to your own wallets. No KYC.

== Description ==

Let customers pay for digital downloads with crypto on PayGate.to's hosted multi-coin page. Every payment is forwarded instantly to your own wallets.

= Features =

* The only crypto payment gateway with instant payouts for Solana, Monero, Zcash and Bitcoin.
* Bitcoin, Ethereum, USDT, USDC (EVM networks, Tron, Solana), Litecoin, Bitcoin Cash, Dogecoin, Monero, Zcash, TON, XRP.
* No sign up, no API keys, no KYC.
* Optional: the customer pays the blockchain fee; underpayment tolerance.
* Signed payment confirmations, checked against the bundled PayGate.to public key.
* Orders complete automatically; underpaid or unexpected payments are put on hold with a note.
* Your own white-label checkout domain and free dedicated API endpoint (both required).
* Fees: 1% + blockchain fees.

Step-by-step guide: https://paygate.to/crypto-payment-gateway-no-kyc-instant-payouts/easy-digital-downloads/

The service through the [PayGate.to Crypto Payment Gateway API](https://paygate.to/crypto-payment-gateway-no-kyc-instant-payouts/) is subject to the [service terms](https://paygate.to/info/terms/) and [Privacy Policy](https://paygate.to/info/privacy-policy/).

== Installation ==

1. Upload the plugin ZIP in Plugins > Add New Plugin > Upload Plugin and activate it.
2. Go to Downloads > Settings > Payments > General and switch on PayGate.to Crypto Payments under Active Gateways.
3. Open the PayGate.to Crypto tab, enter a wallet for each network you accept and save.

= Minimum Requirements =

* Easy Digital Downloads 3.7 or newer (free or Pro)
* WordPress 6.2 or newer
* PHP 7.4 or newer with OpenSSL

== Frequently Asked Questions ==

= Do I need an account or KYC? =

No. Your wallet addresses are all you need.

= The customer paid but the order is still pending? =

The payment may still be confirming on the blockchain. Otherwise open the order notes; if there is no PayGate.to note, check that index.php?edd-listener=paygate_crypto is reachable from the internet.

== Screenshots ==

1. Crypto gateway settings.
2. Payment methods at checkout.
3. Order notes of a paid crypto order.

== Changelog ==

= 1.0.2 =
* Changed: your own dedicated API endpoint and your own checkout domain are now required. The shared api.paygate.to and checkout.paygate.to no longer accept store payments, so there is no longer a default.
* Changed: until both are set, the gateway sends customers back to checkout with a clear message and creates no payment, and an admin notice explains what to add.
* Changed: "Tested up to" is now only in readme.txt and lists the major WordPress version, as WordPress.org requires. Passes the WordPress Plugin Check.

= 1.0.1 =
* Added: native XRP on the XRP Ledger. Enter your XRP wallet as r…, r…?dt=TAG with a destination tag, or an X-address.

= 1.0.0 =
* First release.

== Upgrade Notice ==

= 1.0.2 =
Action required: add your free dedicated API endpoint and your own checkout domain in Downloads > Settings > Payments. The shared PayGate addresses no longer accept store payments.
