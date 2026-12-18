**Shopper fields**, sent by default:

| Field                                       | What it is                    |
| ------------------------------------------- | ----------------------------- |
| `email`                                     | Shopper email                 |
| `phoneNumber`                               | Shopper phone                 |
| `customerId`                                | Shopify customer id           |
| `firstName`, `lastName`                     | Shopper name                  |
| `billingAddress`                            | First line of billing address |
| `city`, `billingZipcode`, `shippingZipcode` | City and postal codes         |
| `country`, `provinceCode`                   | Country and region            |

**Order details**, sent by default:

| Field            | What it is                         |
| ---------------- | ---------------------------------- |
| `orderId`        | Shopify order id                   |
| `amount`         | Order amount                       |
| `shippingAmount` | Shipping amount                    |
| `currency`       | Order currency                     |
| `language`       | Shopper language                   |
| `paymentType`    | Payment type (Thank You page only) |
| Cart line items  | The items in the cart              |

**Request details.** Like any web request, each one carries the shopper's IP address and browser user agent. Falcon uses them for location and device targeting.
