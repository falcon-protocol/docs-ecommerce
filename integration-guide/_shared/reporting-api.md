# Reporting API

## Overview

The Reporting API provides analytics and performance data for your placements and sites.

### Base Endpoint

```text
https://pr-api.falconlabs.us/api/report
```

### Authentication

Use the publisher’s **Private Key**:

```text
Authorization: Bearer PUBLISHER_PRIVATE_KEY
```

### Get Performance Report

Retrieves performance metrics for placements or sites.

### Endpoint

```text
GET /api/report
```

### Query Parameters

**Date Range (Required):**

- `dateStart` (string): Start date in YYYYMMDD format (e.g., “20240101”)
- `dateEnd` (string): End date in YYYYMMDD format (e.g., “20240131”)
- Cannot be more than 180 days in the past
- Cannot be in the future

**Report Type:**

- `reportType` (string): Type of report
- `PLACEMENT` (default): Report by placement
- `SITE`: Report by site

**Filters:**

- `placementId` (string or array): Filter by specific placement ID(s)
- Single: `placementId=clx4d5e6f7g8h9i0j1k2l3m4n`
- Multiple: `placementId=id1,id2,id3` or multiple params
- `siteId` (string or array): Filter by specific site ID(s) (when `reportType=SITE`)
- `pubSub1`, `pubSub2`, `pubSub3` (string or array): Filter by the `at.pubSub1/2/3` values sent on your ad requests. Requires pubSub access, see [pubSub reports](#pubsub-reports)
- Multiple values: repeat the param, e.g. `pubSub1=spring&pubSub1=summer`. Commas are not treated as separators, because a pubSub value may contain one

**Grouping and Breakdown:**

- `groupBy` (string or array): Group results by dimension(s)
- `PLACEMENT`: Group by placement (cannot use with `reportType=SITE`)
- `SITE`: Group by site (cannot use with `reportType=PLACEMENT`)
- `COUNTRY`: Group by country
- `PUBSUB1`, `PUBSUB2`, `PUBSUB3`: Group by the `at.pubSub1/2/3` values sent on your ad requests. Requires pubSub access, see [pubSub reports](#pubsub-reports)
- Multiple: `groupBy=PLACEMENT&groupBy=COUNTRY`
- `breakdownBy` (string): Time-based breakdown
- `DAY`: Daily breakdown
- `WEEK`: Weekly breakdown
- `MONTH`: Monthly breakdown
- `NONE` (default): No time breakdown

### Response Format

The endpoint returns a **bare JSON array** of report rows. There is no `data` wrapper and no `summary` object — totals and averages are not computed by the API. Each element of the array is a single row.

The core fields (`date`, `clicks`, `transactions`, `revenue`, `adUnitDisplays`, `site`, `siteId`) are present on every row, except that [pubSub reports](#pubsub-reports) return `conversions` in place of `transactions`. The remaining fields appear only under the conditions noted below.

| Field | Type | Present when | Notes |
| --- | --- | --- | --- |
| `date` | string | Always | Format depends on `breakdownBy` — see below |
| `clicks` | number | Always | Number of clicks on offers |
| `transactions` | number | Always, except on pubSub reports | Event count of requests that resulted in postback/conversion tracking |
| `conversions` | number | On pubSub reports | Number of conversions reported by advertisers |
| `revenue` | number | Always | Revenue generated. This is the only revenue field returned |
| `adUnitDisplays` | number \| null | Always | Number of times the ad unit was displayed. See [Ad unit displays](#ad-unit-displays) |
| `site` | string | Always | Site name |
| `siteId` | string | Always | |
| `placement` | string | On `PLACEMENT` reports | Placement name |
| `placementId` | string | On `PLACEMENT` reports | |
| `country` | string \| null | When grouped by `COUNTRY` | ISO country code, or `null` when unknown |
| `pubSub1`, `pubSub2`, `pubSub3` | string \| null | When grouped by `PUBSUB1`, `PUBSUB2` or `PUBSUB3` | The pubSub value, or `null` for requests that did not send that value |

> **`date` format:** when `breakdownBy` is `NONE` (the default), `date` is the report's start date in `YYYY-MM-DD` form (e.g. `"2024-01-01"`). For any time breakdown (`DAY`, `WEEK`, `MONTH`), `date` is formatted as `DD/MM/YYYY` (e.g. `"15/01/2024"`).

### Example Requests

### Get Daily Report for All Placements

```bash
curl -X GET "https://pr-api.falconlabs.us/api/report?dateStart=20240101&dateEnd=20240131&reportType=PLACEMENT&breakdownBy=DAY" \
  -H "Authorization: Bearer priv_1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef"
```

### Get Report for Specific Placement Grouped by Country

```bash
curl -X GET "https://pr-api.falconlabs.us/api/report?dateStart=20240101&dateEnd=20240131&placementId=clx4d5e6f7g8h9i0j1k2l3m4n&groupBy=COUNTRY" \
  -H "Authorization: Bearer priv_1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef"
```

### Get Daily Report Grouped by pubSub1, for Two pubSub2 Values

```bash
curl -X GET "https://pr-api.falconlabs.us/api/report?dateStart=20240101&dateEnd=20240131&breakdownBy=DAY&groupBy=PUBSUB1&pubSub2=email&pubSub2=sms" \
  -H "Authorization: Bearer priv_1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef"
```

### Get Monthly Report by Site

```bash
curl -X GET "https://pr-api.falconlabs.us/api/report?dateStart=20240101&dateEnd=20240630&reportType=SITE&breakdownBy=MONTH" \
  -H "Authorization: Bearer priv_1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef"
```

### Success Response (200 OK)

The response is a bare array of row objects:

```json
[
  {
    "date": "15/01/2024",
    "clicks": 85,
    "transactions": 1250,
    "revenue": 450.5,
    "adUnitDisplays": 1310,
    "placementId": "clx4d5e6f7g8h9i0j1k2l3m4n",
    "placement": "Thank You Page Placement",
    "siteId": "clx0s1t2e3i4d5x6y7z8",
    "site": "example.com",
    "country": "US"
  },
  {
    "date": "16/01/2024",
    "clicks": 96,
    "transactions": 1420,
    "revenue": 562.75,
    "adUnitDisplays": 1495,
    "placementId": "clx4d5e6f7g8h9i0j1k2l3m4n",
    "placement": "Thank You Page Placement",
    "siteId": "clx0s1t2e3i4d5x6y7z8",
    "site": "example.com",
    "country": "US"
  }
]
```

---

#### Ad unit displays

`adUnitDisplays` is the number of times the Falcon ad unit was displayed on your page during the row's period. It counts each display of the ad unit once, no matter how many offers it showed.

It is reported for information only. It does not change how `revenue` or `transactions` are calculated, and revenue per transaction (RPT) does not depend on it.

Ad unit displays are available from **1 July 2026**. Rows for earlier dates return `null`. A row whose period spans 1 July 2026 (for example a `MONTH` breakdown) counts only the displays from 1 July 2026 onward.

#### pubSub reports

If you send `at.pubSub1`, `at.pubSub2` or `at.pubSub3` on your ad requests, you can group and filter your report by those values. A report becomes a pubSub report when it uses a `PUBSUB1`, `PUBSUB2` or `PUBSUB3` groupBy, or a `pubSub1`, `pubSub2` or `pubSub3` filter.

pubSub reports must be enabled for your account. Without it, a pubSub report is refused with `403 Forbidden`. Contact your Falcon account manager to enable it.

pubSub reports differ from other reports in these ways:

- They include only traffic from ad requests that sent at least one pubSub value. Their totals are lower than your full report when some of your requests send no pubSub value.
- They return `conversions` instead of `transactions`.
- They cannot be grouped by `COUNTRY`.
- `revenue` is your revenue for each placement and day, split between pubSub values by their share of that day's orders.

#### Click-through rate (CTR)

CTR reporting is not enabled for all accounts. If your account has CTR access, each row will also include a `ctr` field (`number`) — the row's click-through rate, derived from clicks over ad impressions. If your account does not have CTR access, the field is simply omitted from the response.
