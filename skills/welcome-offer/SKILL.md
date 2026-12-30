---
name: welcome-offer
description: Make a welcome offer or first-visit coupon in Apple Wallet and Google Wallet that turns into the business's loyalty card once it is used, with Pass Studio. Use when someone wants to attract new customers, post a coupon online or on a flyer, or turn first-time buyers into loyalty members.
---

# A welcome offer that becomes the loyalty card

Two passes and one card in the customer's wallet: the coupon first, and the loyalty card once the coupon is used. Uses the Pass Studio connector. If its tools are not available, ask the user to connect Pass Studio from this plugin.

## 1. Settle the offer

Find the loyalty pass with `list_passes`. If there is none, create it first with the `create-loyalty-card` skill, because the coupon names its id.

Agree on:

- **The offer**: 15% off, 5.00 off, free shipping, or a free item
- **How long it lasts**: until it is used, or a number of days after each person joins
- **Where it is used**: a connected store, or a counter where staff apply it by hand

Show the offer as it will read on the card, and wait for a yes.

## 2. Create the coupon with its journey

One `create_pass` call, with these fields. The values are an example. In `journey`, put the real id of the loyalty pass in `to`:

- `name`: `"Welcome offer"`
- `passType`: `"coupon"`
- `status`: `"active"`
- `design`: `{"organizationName": "Harbor Bread", "fields": {"offerTitle": "15% off your order", "discountType": "percentage", "discountValue": 15, "terms": "Valid for 30 days after you join.", "expiryDate": "", "maxUses": 1}}`
- `journey`: `{"hops": [{"when": "redeemed", "to": "id of the loyalty pass"}, {"when": "days", "days": 30, "to": "id of the loyalty pass"}]}`

- **`maxUses: 1` is required here.** Without it the coupon is never used up, so the card never moves to the loyalty card.
- **The discount is `discountType` with `discountValue`.** The title gives no discount by itself. `free_shipping` takes no value. For a free item or a gift, use `informational`.
- **The `days` step is only for an offer with a time limit.** It moves an unused offer to the loyalty card on day 30 or 31. Leave the step and the sentence in `terms` out when there is no limit.
- An error that carries `passId` saved a draft: correct it with `update_pass`.

## 3. Hand it over

Give the coupon's `shareUrl` and `shareQrUrl`. These are the links to post or print; the loyalty card's own link skips the offer. Suggest trying it on the user's own phone first.

At a counter with no store integration, staff read the offer on the card, apply it by hand, then scan the card so that it is marked used and becomes the loyalty card. `redeem_code` with the card's code does the same from here, on the user's yes. The card then carries a new code, the loyalty card's: read it with `list_cards` on the loyalty pass before the next call on that card.

For any question about rates, send the user to the Billing page of the Pass Studio documentation and do not quote a figure.
