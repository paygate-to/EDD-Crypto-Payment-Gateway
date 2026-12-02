# Crypto Payment Gateway Easy Digital Downloads
Accept Bitcoin, Ethereum, USDT, USDC, Solana, Litecoin, Monero, Zcash and more for your digital downloads. Every payment is forwarded instantly to your own wallets. No KYC, no sign up.

> 💳 **Want cards too?** Our free [Easy Digital Downloads card plugin](https://github.com/paygate-to/EDD-Instant-Payment-Gateway) accepts Visa, Mastercard, Apple Pay and Google Pay with instant USDC payouts.

## Features

- The only crypto payment gateway with **instant payouts for Solana (SOL), Monero (XMR), Zcash (ZEC) and Bitcoin (BTC)**.
- **Hosted multi-coin page**: the customer picks any coin of the networks you accept and sees the exact amount, the address and a QR code.
- **No sign up, no API keys, no KYC** for you or your customers. Your wallet addresses are all you need.
- Optional: the customer pays the blockchain fee.
- Optional: an underpayment tolerance.
- **Secure confirmations**:
  - every payment confirmation is signed by PayGate.to and checked against the bundled public key;
  - every callback URL is signed with a secret kept in your database;
  - only confirmed payments are credited, and repeated or simultaneous confirmations are recorded once;
  - when PayGate.to lists the payout addresses, at least 90% of the payout must go to your wallets;
  - the order is priced in the coin the customer chose, as it is at that moment, and the amount received is recorded on the order.
- Requires your own checkout domain and a free dedicated API endpoint ([custom domain guide](https://paygate.to/white-label-api-custom-domain-guide/)). The shared api.paygate.to and checkout.paygate.to no longer accept store payments.
- Fees: **1% + blockchain fees**.

📘 **Step-by-step guide:** [https://paygate.to/crypto-payment-gateway-no-kyc-instant-payouts/easy-digital-downloads/](https://paygate.to/crypto-payment-gateway-no-kyc-instant-payouts/easy-digital-downloads/)

![Crypto gateway settings in Easy Digital Downloads](screenshots/settings.png)

## Requirements

- **Easy Digital Downloads 3.7 or newer** (free or Pro) and WordPress 6.2 or newer. Tested on EDD 3.7.1.1 and WordPress 7.1.3.
- PHP 7.4 or newer with the OpenSSL extension.
- Your site reachable at its public **https** address. Payment confirmations are sent to `https://your-site/index.php?edd-listener=paygate_crypto`.
- A self-custodial wallet address for each network you want to accept.

## Installation

1. **Prepare your wallets**, one per network:
   - **EVM**: one `0x` address for ETH, USDT and USDC on Ethereum, BNB Chain, Polygon, Arbitrum, Base, Optimism and Avalanche.
   - **Bitcoin, Litecoin, Bitcoin Cash, Dogecoin, Solana, Tron (TRX and USDT TRC20), Monero, Zcash and TON**.
   - **XRP Ledger**: `r…`, `r…?dt=TAG` with a destination tag, or an X-address.

   Use wallets only you control: Trust Wallet, Exodus, Phantom, Cake Wallet, or a hardware wallet. **Never use exchange deposit addresses.**
2. **Download** [EDD-Crypto-Payment-Gateway-main.zip](https://github.com/paygate-to/EDD-Crypto-Payment-Gateway/archive/refs/heads/main.zip). Keep it zipped.
3. **Install it.** In WordPress, go to **Plugins › Add New Plugin**, click **Upload Plugin**, choose the ZIP, click **Install Now**, then **Activate Plugin**.

   ![Upload Plugin in WordPress](screenshots/upload.png)

4. **Turn it on.** Go to **Downloads › Settings › Payments › General**. Switch on **PayGate.to Crypto Payments** under **Active Gateways**, then click **Save Changes**.

   ![Active Gateways in Easy Digital Downloads](screenshots/gateways.png)

5. **Enter your wallets.** Open the **PayGate.to Crypto** tab on the same page and fill in:

   | Field | What to enter |
   |---|---|
   | Network wallets | Your wallet for each network you accept. Leave a network empty to not accept it. |
   | The customer pays the network fee | Tick to add the estimated blockchain fee to the amount the customer sends. |
   | Underpayment tolerance | Payments within this margin complete the order. Default 2%. |
   | Dedicated API endpoint | Required: your free endpoint, e.g. `api-yourshop-1a2b3c4d5e6f7a8b9c0d1e2f.paygate.to`, or your own API domain |
   | Checkout domain | Required: your own checkout domain, e.g. `checkout.yourdomain.com` |
   | Colour, logo URL | Optional white-label settings for the hosted page |

   Click **Save Changes**.
6. **Test with an order.** At checkout the customer chooses **Crypto (Bitcoin, USDT, Solana…)**, clicks **Purchase** and picks a coin on the hosted page. When the payment is confirmed on the blockchain, the crypto is forwarded to your wallet and the order is marked **Completed**.

![Payment methods at checkout](screenshots/checkout.png)

## Where to see payments

Open the order under **Downloads › Orders**. A completed crypto payment shows its blockchain **Transaction ID**, and every confirmation is written to the order's **Notes**.

| Order | Meaning |
|---|---|
| *Completed*, note "received … TXID in …" | The order was paid. |
| *On Hold*, note "underpaid" | Less than the amount due arrived, beyond your tolerance. The funds are in your wallet: settle with the customer. |
| *On Hold*, note "unknown coin" | An unexpected coin arrived. Check it before releasing the order. |
| *On Hold*, note "payout did not go to the wallets configured here" | The payment was not paid out to your wallets, so the order was not completed. Contact support if you see this. |
| *On Hold*, note "while the order is On Hold" | You put the order on hold yourself. The payment is recorded but the order was not completed: check it, then complete the order by hand. |
| Note "extra payment" | The order was already completed or refunded, for example the customer paid twice. Refund the customer if needed. |

The order is priced in the coin the customer chose when the confirmation arrives, so a coin that moves a lot while the payment confirms can turn an exact payment into an underpayment: raise the **Underpayment tolerance** if that happens often. Confirmations that are not genuine, or were changed, are refused and nothing is recorded.

Each coin has a minimum ([see the minimums](https://paygate.to/crypto-payment-gateway-no-kyc-instant-payouts/#minimumorder)). Below it, the hosted page asks the customer to choose another coin.

![Order notes of a paid crypto order](screenshots/order.png)

## Updating

Upload the new ZIP the same way. WordPress offers to **Replace current with uploaded**; your settings are kept.

## Troubleshooting

- **The gateway is not at checkout.** Check that it is switched on under **Active Gateways**.
- **"This payment method is not available right now".** Fill in the wallet of at least one network.
- **The customer paid but the order is still pending.**
  - The payment may still be confirming on the blockchain.
  - Otherwise open the order's **Notes**. No PayGate.to note means the confirmation could not reach your site: check **Settings › General** for your public https address and that nothing (maintenance mode, a firewall, a security plugin) blocks `index.php?edd-listener=paygate_crypto`.

Full product page: [https://paygate.to/crypto-payment-gateway-no-kyc-instant-payouts/](https://paygate.to/crypto-payment-gateway-no-kyc-instant-payouts/) · Support: [Telegram](https://t.me/PayGate_to)
