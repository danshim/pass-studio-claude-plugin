---
name: serve-a-cardholder
description: Look after one customer's wallet card with Pass Studio. Use when someone wants to find a customer's card or points balance, add or remove points, redeem a reward, issue a card to a person, or send a lost card or link again.
---

# Serve a cardholder

Uses the Pass Studio connector. Work on one person at a time.

## Find the card first

Call `find_holder` with exactly one of `email`, `phone` or `barcodeContent`. For a card in a wallet, the `balance` of each entry in `banks` is the points balance.

`found: false` does not prove there is no card. A card that was issued and not yet added to a wallet is not returned: check `list_cards` on the pass with `stage` set to `issued`. A page can be empty while `hasMore` is true, so follow `nextCursor` to the end. When the account has several passes, ask which card the person has before searching them one by one. If a name fits more than one person, or a person has more than one card, ask which one. Never pick.

## Say it, then do it

Before any call that changes a card, say in one line what will happen and to whom, and wait for a yes: "Add 5 points to Anna Miller's card on Harbor Bread Loyalty?"

| Request | Tool | Notes |
|---|---|---|
| Add or remove points | `award_points` | `delta` is positive or negative. A balance does not go below 0. Identify the card by `instanceId`, by `barcodeContent`, or by `email` with `passId`. |
| Redeem a reward | `redeem_reward` | On a card with its own reward, leave `cost` out. `409 no_reward_pending` means the reward is not reached yet: give the `balance` and the `threshold`. |
| Use a coupon | `redeem_code` | `code` is the card's `barcodeContent`. |
| Give someone a card | `issue_card` | See below. |
| Send a card again | `issue_card` with `existingOnly: true` | Emails the person's existing card and never makes a new one. `404 card_not_found`: nothing was sent. |
| Replace a card's link | `new_card_link` | The earlier link stops working at once. Phones that hold the card keep it. |

Send an `externalRef` of your own with `award_points` and `redeem_reward`, and use the same one on a retry, so that points move once.

## Issue a card

- With an email, the wallet email is sent by default. Say so before the call. `sendEmail: false` issues the card without it.
- `alreadyExisted: true` means the person already had this card: nothing new was made, and no email went out.
- With no email and no phone, send the `name` and a `customerId` of your own. A retry with the same `customerId` returns the same card.
- Give the user `addToWalletUrl`. It is that one person's card, and is not to be posted. The link anyone can sign up with is the pass's `shareUrl`.

## Report what the answer says

Give the new balance from the answer. If `rewardUnlocked` is true, say that a reward is ready. Say that a customer was notified only when that is certain: a card that is not in a wallet yet reaches no phone, and a points award notifies only on a pass where that is turned on. Reaching a reward notifies by default.

For a list of people, Pass Studio imports members from a CSV file, in the Studio.
