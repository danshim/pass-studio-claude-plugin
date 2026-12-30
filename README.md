# Pass Studio

Pass Studio puts your loyalty card in your customers' Apple Wallet and Google Wallet, and runs the loyalty program on it. This plugin connects Claude to your Pass Studio account and adds five skills for the jobs a business does most: you say what you want, and Claude does it with you.

## What you can ask

| Skill | Something to say | What happens |
|---|---|---|
| Create a loyalty card | "Make me a loyalty card for my business. Here is my website." | Claude reads the site and proposes a card in your colors, with how customers earn and what they get. It creates the card on your yes and gives you its sign-up link and QR code. |
| Welcome offer | "Make a 15% welcome offer that turns into my loyalty card." | Claude makes a coupon to post online or print. When a customer uses it, the same card in their wallet becomes your loyalty card. |
| Serve a cardholder | "Add 5 points to Anna's card and redeem her reward." | Claude finds the card, adds or removes points, redeems a reward, issues a card, or sends a card again. |
| Card report | "How is my card doing this month? Who joined?" | Claude reads your members and your reports, and suggests one next step. |
| Message cardholders | "Tell my cardholders about Saturday's opening hours." | Claude drafts the message and shows you the audience and the time. It sends on your yes. |

The connector also makes membership cards, event tickets and boarding passes, drafts a card's translation, invites your Shopify customers, and manages partners and webhooks. Platforms can create and manage a workspace for each of their merchants.

## Set up

1. Add the plugin and connect Pass Studio from it.
2. Sign in to Pass Studio, or create your account there.
3. Choose the workspace and the access: full access, or read access that changes nothing.

You do not need an API key, an Apple certificate or a webhook.

At the counter, your staff count visits and redeem rewards by scanning cards in Pass Studio's staff app, without the assistant: https://www.thepassstudio.com/docs/pos

## Data and access

- **What the plugin contains.** Text instructions (the skills) and the address of one remote server. It runs no code on your device, installs nothing else and stores nothing itself.
- **Where requests go.** To the Pass Studio server at www.passstudio.online. The sign-in page is on our website, www.thepassstudio.com. Both belong to IDARDIRECT LLC, DBA Pass Studio.
- **What it can read.** The passes, cards, reports and customers of the workspace you choose, including customers' names, email addresses, phone numbers and sign-up answers.
- **What it can change, with full access.** Passes, cards, points, rewards, messages to cardholders, partners and webhooks. The skills have Claude tell you what will happen, and to whom, and wait for your yes.
- **Webhooks and partner postbacks.** They send events to an address you give. None exists until you set one up.
- **AI model.** Reading a website to propose a card and drafting a translation are done by Google's Gemini models, which receive the website address or the card's texts.
- **Disconnect.** Remove the connector's key in Pass Studio, under Settings, API keys.

Privacy: https://www.thepassstudio.com/legal/privacy

## Help

Documentation: https://www.thepassstudio.com/docs/mcp

Billing: https://www.thepassstudio.com/docs/billing

Support: support@thepassstudio.com
