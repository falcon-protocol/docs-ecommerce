---
description: Open the Falcon PerkWall from a link in your order emails. Create one PerkWall placement per store, then add a link to your order confirmation or tracking email. Falcon hosts the page and tracks impressions, clicks and conversions.
---

# PerkWall: Order Email Integration

The PerkWall opens from a link in your order emails, in the shopper's browser. Falcon hosts the page.

> **See also:** [Falcon PerkWall](/integration-guide/falcon-perkwall) for what the page shows, and the [Webview Integration](/integration-guide/partner-rewards-integration-hosted-webview-placement) for the same page inside an app.

## Before you begin

Create one PerkWall placement per store with the [Placements API](/integration-guide/partner-integration/placements-api). Template `31` makes it a PerkWall:

```bash
curl -X POST https://pr-api.falconlabs.us/api/placements \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "STORE_NAME PerkWall",
    "siteId": "SITE_ID",
    "template": 31,
    "pageType": "THANK_YOU_PAGE",
    "surfaceType": "STANDALONE",
    "userInitiated": true,
    "isLiveMode": true
  }'
```

The link uses two identifiers:

| Identifier | Description |
| --- | --- |
| `placementId` | The `id` returned when you create the placement. |
| `publicApiKey` | Identifies the store's publisher account. Safe to use in a link. |

Send your Falcon contact the placement ID before your first send, and we'll confirm it's ready.

## Integration

Add this link to your order confirmation or tracking email, for example on a button:

```text
https://pr.falconlabs.us/partners-rewards?placementId=YOUR_PLACEMENT_ID&publicApiKey=YOUR_PUBLIC_API_KEY&sessionId=ORDER_ID&sdkVariant=webSDK
```

| Parameter | Required | Description |
| --- | --- | --- |
| `placementId` | Required | The store's PerkWall placement. |
| `publicApiKey` | Required | The store's public key. |
| `sessionId` | Required | The order ID (letters, digits, `_` and `-` only), filled in by your email tool. Every open of the same email then counts as one session. |
| `sdkVariant` | Required | Always `webSDK`, spelled exactly like that (it is case-sensitive). It tells Falcon the page was opened from an email, not an app. |

### User data

To sharpen match rate and payout, add order attributes to the link, each with an `at.` prefix. Pass at least the hashed email and the order ID. URL-encode any special characters.

```text
.../partners-rewards?placementId=...&publicApiKey=...&sessionId=ORDER_ID&sdkVariant=webSDK&at.hashedEmail=SHA256_OF_EMAIL&at.orderId=ORDER_ID
```

`at.hashedEmail` is the SHA-256 (lowercase) hex of the trimmed, lowercase email. Don't put the plain email in the link.

Full list: <https://docs.falconlabs.com/integration-guide/overlay.html#custom-attributes>

To test before launch, use the same link on staging (staging credentials are provided separately):

```text
https://staging-pr.falconlabs.us/partners-rewards?placementId=YOUR_PLACEMENT_ID&publicApiKey=YOUR_PUBLIC_API_KEY&sessionId=ORDER_ID&sdkVariant=webSDK
```

## Behavior

- Opens full page in the shopper's browser, on phone or desktop.
- Offers are mostly for US shoppers. The page reads the country from the shopper's connection when it opens.
- Leave out the shopper's IP and user agent: the page takes them from the browser.
- If `placementId` or `publicApiKey` is missing, the page reads "These offers are not available right now."

## Reporting

Impressions, clicks, and conversions are tracked on the Falcon side, per store placement. No tracking code goes into your email.
