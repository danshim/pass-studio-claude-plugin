---
name: message-cardholders
description: Write and send a message to the people who hold a business's wallet card, with Pass Studio. Use when someone wants to announce opening hours, an event or an offer to cardholders or loyalty members, win back quiet customers, or schedule or cancel a wallet message.
---

# Message cardholders

A message goes to real customers' phones and cannot be called back once it is sent. Uses the Pass Studio connector.

## 1. Prepare

Find the pass with `list_passes`, and look at `list_campaigns` to see what was sent lately. If a message went out in the last few days, tell the user before going on.

Write the message in the business's voice, in at most 200 characters, with the useful fact first. Use only facts the user gave: no invented date, discount or deadline.

It can be personal: `{firstName|there}` is the first name, or "there" on a card with no name. `{name}`, `{points}` and `{level}` also work.

## 2. Choose who and when

`audience` is one of:

- `all`, the default
- `highly_engaged`
- `going_cold`, for people who have been quiet
- `new_this_week`
- `apple` or `google`
- On a coupon that is used once: `unredeemed`, `redeemed` or `recently_redeemed`
- On the pass of a loyalty program, in place of those three: `loop_no_reward`, `loop_earning`, `loop_close`, `loop_reward_ready` or `loop_not_ordered`

An audience that does not fit the pass is refused, and the error lists those that do.

`startsAt` is a date and time with its offset, for example `2026-10-01T17:45:00-07:00`; without it the message goes now. `endsAt` takes the message off the back of the card, at most 90 days after the start; without it the message stays there until the next one.

If the pass has added languages, write each one in `translations`.

## 3. Show it and wait

Show the exact text, the pass, the audience and the time. Send only after a clear yes to that version. If anything changes, show it again.

## 4. Send once

Call `send_campaign` with an `externalRef` of your own. If the call fails or times out, retry with the same `externalRef`: a repeat returns the first campaign and sends nothing.

Then read `get_campaign` and report its status and the devices reached. People whose card is not in a wallet are not reached.

A scheduled message that has not started can be canceled with `cancel_campaign`, on the user's yes.
