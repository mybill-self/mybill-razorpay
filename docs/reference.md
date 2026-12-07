# Razorpay integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `razorpay`
- Class: `Modules\PaymentGateways\Razorpay\RazorpayGateway`
- Installed path: `modules/payment-gateways/razorpay/RazorpayGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `key_id` (text), required — Key ID. Starts with rzp_test_ in test mode and rzp_live_ in live mode.
- `key_secret` (password), required — Key Secret
- `webhook_secret` (password) — Webhook Secret. Set when you add the webhook URL in the Razorpay dashboard. Subscribe to payment_link.paid.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
