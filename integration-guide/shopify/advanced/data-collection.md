---
title: "Data collection"
---

# What the Falcon Shopify app collects

The Falcon app's blocks run in the shopper's browser on the Thank You and Order Status pages, and send everything from there directly to Falcon. Nothing passes through your servers. For each order the blocks make a configuration request and an offers request, then a tracking request for each offer the shopper sees or clicks.

## What is sent

<!--@include: ../../_shared/shopify-fields-sent.md-->

## How it is sent

Every request goes over HTTPS, so the data is encrypted in transit, and shopper data travels in the request body, never in the URL. The fields are sent as their actual values, not hashed. The app also computes SHA-256 hashes of the email and phone in the browser and sends them alongside. The email is trimmed and lowercased before hashing, and the phone is put in E.164 form, so `+1 (555) 000-1234` hashes as `+15550001234`.

## Restricting the fields Falcon collects

You can stop Falcon from collecting any of the fields below for your shop. Send your account manager the list of fields you want restricted, using the names in this table. Nothing changes in the app or your theme.

| Field                                       | What it is                    |
| ------------------------------------------- | ----------------------------- |
| `email`                                     | Shopper email, and its hash   |
| `phoneNumber`                               | Shopper phone, and its hash   |
| `customerId`                                | Shopify customer id           |
| `firstName`, `lastName`                     | Shopper name                  |
| `billingAddress`                            | Billing address               |
| `city`, `billingZipcode`, `shippingZipcode` | City and postal codes         |
| `country`, `provinceCode`                   | Country and region            |
| `amount`, `shippingAmount`, `currency`      | Order amount and currency     |
| `language`                                  | Shopper language              |
| `paymentType`                               | Payment type                  |
| `lineItems`                                 | The items in the cart         |

Only these fields can be restricted. Everything else is always collected, including `orderId`, which Falcon needs to attribute conversions to your order, and the shopper's IP address and user agent.

The app keeps sending every field from the browser. Falcon drops the restricted ones as soon as a request arrives, before anything is stored, matched to a shopper or used, on both the configuration request and the offers request.

What restricting a field costs:

- `email`, `phoneNumber` and `customerId` are how Falcon recognises a returning shopper. Restrict all three and every order is treated as a new shopper. Restricting `email` alone also stops advertisers' suppression lists from applying to your shoppers.
- `firstName` appears in the offer's own copy, so without it the offer reads generically.
- `country`, `provinceCode` and `billingZipcode` decide which regional campaigns are eligible, so restricting them narrows the pool of offers.
- `language` sets the language of the offer labels. Without it they show in English.

## What Falcon keeps and how it is used

<!--@include: ../../_shared/shopify-data-kept.md-->

## Removing shopper data

To have a shopper's data deleted, email [privacy@falconlabs.com](mailto:privacy@falconlabs.com), or submit a deletion request through the [DSAR API](/integration-guide/dsar-api).
