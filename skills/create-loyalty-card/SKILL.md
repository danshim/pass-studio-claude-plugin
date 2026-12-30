---
name: create-loyalty-card
description: Create a digital loyalty card, punch card, stamp card or points program in Apple Wallet and Google Wallet with Pass Studio. Use when someone wants a loyalty card, a rewards or points program, a digital replacement for paper punch cards, or a wallet card made from their website.
---

# Create a loyalty card

Uses the Pass Studio connector. If its tools are not available, ask the user to connect Pass Studio from this plugin and sign in; an account can be created there. Never ask for an API key, an Apple certificate or a webhook.

## 1. Look before creating

Call `list_passes`. If the account already has an active loyalty pass, say so and ask whether to change that one or make another.

## 2. Propose

Ask for the business's website and call `analyze_website` with `{ "url": "https://..." }`. Nothing is saved by this call. With no website, ask for the business name, the main color and a logo image address.

Show the user one short proposal and let them change anything:

- Name on the card, colors, logo
- How customers earn: 1 point per visit suits a counter; points per amount spent suits baskets that vary a lot
- The reward and when it is reached, for example "a free croissant at 10 points"
- The rule as it will read on the back of the card

If `analyze_website` left something out, say what is missing. Do not invent a logo or a color.

## 3. Create, after a yes

Call `create_pass` once:

```json
{
  "name": "Harbor Bread Loyalty",
  "passType": "loyalty",
  "status": "active",
  "design": {
    "organizationName": "Harbor Bread",
    "title": "Harbor Bread",
    "backgroundColor": "#1f3a5f",
    "foregroundColor": "#ffffff",
    "labelColor": "#d9e2ec",
    "fields": { "programText": "1 point per visit. Free croissant at 10 points." }
  },
  "earning": {
    "enabled": true,
    "model": "visits",
    "rate": 1,
    "reward": {
      "threshold": 10,
      "cost": 10,
      "offer": { "type": "free_item", "itemText": "Free croissant" }
    }
  }
}
```

- The logo: add `logoUrl` to `design`, with the address that `analyze_website` returned or the user gave. Without it the card shows a default logo.
- Points per amount spent: `"model": "amount", "rate": 1, "per": 1` is 1 point per 1.00 spent.
- Other rewards: `percentage` or `fixed_amount` with `value`, or `free_shipping`.
- With the visits model a card earns one visit per hour at most. `visitBufferHours` can be 1, 6, 12 or 24.
- `programText` must match the earning rule. The card states the rule only when this text is there.

Read the answer before reporting success:

- `published: false`: the pass is a draft. Fix what `publishBlockers` lists with `update_pass`.
- An error that carries `passId`: a draft was saved. Correct it with `update_pass` on that id. A second `create_pass` makes a second pass.

## 4. Hand it over

1. Give the pass's `shareUrl` (the public sign-up link) and `shareQrUrl` (its QR code).
2. Ask the user to add the card to their own phone first, to see what their customers will get.
3. Then offer one next step:
   - The counter: in Pass Studio, under Settings, Registers, create a register and open its link on the counter's phone or tablet. Staff scan cards there to count visits and redeem rewards. https://www.thepassstudio.com/docs/pos
   - The website: a join button and the QR code. https://www.thepassstudio.com/docs/add-to-your-website
   - A welcome offer that becomes this card (the `welcome-offer` skill).

For any question about rates, link to https://www.thepassstudio.com/docs/billing and do not quote a figure.
