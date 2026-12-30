---
name: card-report
description: Report how a wallet loyalty card, coupon or membership is doing with Pass Studio. Use when someone asks who joined, how their card or loyalty program is doing, how many installs, visits or redemptions they had, which campaign brought sign-ups, or wants a weekly or monthly loyalty report.
---

# How is the card doing?

Read only: nothing in this skill changes a card or messages anyone. Uses the Pass Studio connector.

## 1. Settle the pass and the period

Use `list_passes` to find the pass. With one active pass, use it; with several, ask which one, or report on all. With no period given, use the current month and say so. Dates are `from` and `to`, written YYYY-MM-DD, in the account's time zone, and both days are included.

## 2. Read the reports that fit the pass

| Question | Tool |
|---|---|
| New and active members, points, rewards | `report_loyalty_activity` |
| Cards added to phones, by platform, and removals | `report_installs` |
| Rewards and coupons used | `report_redemptions` |
| Which link or campaign brought people | `report_acquisition` |
| Who they are | `list_holders`, or `list_cards` for one pass |

The reports answer with one row per pass and per `group`: `day`, `week` or `month`. For a month, send `"group": "month"`. Do not add up `activeMembers` over several rows: a member active on two days is in both.

To compare, call the same report again for the period before, with the same number of days. Lists come in pages, and a page can be empty while `hasMore` is true: follow `nextCursor` until `hasMore` is false before giving a total or saying that there is nobody.

## 3. Read the figures correctly

- `newMembers` counts cards first opened on a phone in the period, not cards issued. `activeMembers` counts members who earned, redeemed or visited.
- A person is listed once the card is in their wallet. Before saying that nobody joined, check `list_cards` with `stage` set to `issued`: those cards were handed out and not added yet.
- When a figure is missing from the answer, say that it is missing. Do not estimate it.
- With small numbers, give counts and not percentages.

## 4. Answer

Lead with one sentence that answers the question. Then up to five figures, with the change against the period before when it was read. Then one next step, chosen from what the figures show:

- Cards issued and not added: send them again to the people who have an email on the card
- Rewards reached and few redeemed: a message that reminds members of the reward
- Few new members: a counter sign with the QR code, or a welcome offer

Leave customers' names, emails and phone numbers out unless the user asked who joined. Send nothing without a yes.
