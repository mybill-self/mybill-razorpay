# Razorpay for MyBill

Cards, UPI, netbanking and wallets in India through Razorpay Payment Links, confirmed by API check and signed webhook.

This is the official Razorpay payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Razorpay website: https://razorpay.com
- Razorpay API documentation: https://razorpay.com/docs/api/payments/payment-links/

## What it does

- Signed webhook notifications

## Supported currencies

INR, USD, EUR, GBP, SGD, AED, AUD and CAD

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Razorpay** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Razorpay credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Key ID | text | Yes |
| Key Secret | password | Yes |
| Webhook Secret | password | No |

- **Key ID** — Starts with rzp_test_ in test mode and rzp_live_ in live mode.
- **Webhook Secret** — Set when you add the webhook URL in the Razorpay dashboard. Subscribe to payment_link.paid.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-razorpay/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
