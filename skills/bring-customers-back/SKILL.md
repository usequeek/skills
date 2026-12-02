---
name: bring-customers-back
description: Use when the merchant wants to message their past customers or subscribers by SMS or email, for example to bring back people who ordered once, announce new stock, or share an offer. Writes the message with the merchant, saves it as a draft to one ready-made customer group, shows the count and the cost, and sends or schedules it only after the merchant confirms.
---

Tools come from the Queek OS connector. With no connector, run each as `queek call <tool> '<json>'` using the Queek CLI (`npm i -g @usequeek/cli`, then `queek auth login`); `queek tools --json` lists every tool's inputs. If a change needs the merchant's approval, the CLI prints a link: give it to them exactly as printed and never approve for them.

Message one ready-made group of the store's own customers by SMS or email, paid from the store's campaign credits. Work only from what the tools return. You see groups and counts, never who the customers are; never ask for or offer a list of people. Never invent a figure, price, link, code or date. Nothing is sent until the merchant confirms it themselves.

1. Read. Changes nothing. Call `list_customer_groups` and `list_campaigns`. Pick the group with the merchant, by its name and its size, for example customers with one order or newsletter subscribers. A group's size is not how many a campaign reaches; only the estimate in step 4 says that. Reuse a draft from `list_campaigns` only when its status is draft and its group has a key; a draft on a saved group shows none and stays the dashboard's. If saving or sending it answers that it was designed with content blocks in the dashboard, leave it and make a new draft. A draft with a send time is sent at that time with `schedule_campaign`; to send it now instead, call `update_campaign` with clear_time true first.

2. Write the message with the merchant, in chat. Changes nothing. Ask which channel they want, SMS or email. An SMS reaches only customers who subscribed to SMS for this store and have a valid phone, so in a new store it may reach nobody. Customers subscribe with the checkbox when they add their phone on the storefront or the switch in their account, or the merchant's staff mark a customer who agreed, in the dashboard; you cannot do that here. A customer who stopped SMS themselves can only subscribe again from their own account. Email reaches everyone in the group with an email who has not unsubscribed. Write it from real details: a product, its price and its link exactly as `get_product` returned them, or a coupon the merchant gave. Queek sends an SMS as `Store name: message Stop: short link`, and the whole SMS must fit one page: 160 characters, or only 70 once any character is outside the SMS alphabet, such as an emoji, a curly quote, a long dash, the ellipsis character or an accented letter like ô. Keep it short, use plain letters and plain punctuation (straight quotes, hyphen, three dots), and do not repeat the store name. If saving says it is too long, tell the merchant what it says and shorten it. An email needs a subject. Show the full message and wait for a yes.

3. Save the draft. Changes the store, sends nothing. `create_campaign` with the group key, channel, name, message and, for email, the subject; or `update_campaign` on the draft you reuse. To send later, add the time the merchant gives, on the store's own clock. If the answer says a channel is not available here, tell the merchant exactly what it says and offer what it names, or Campaigns in the dashboard.

4. Check the reach and the cost. Changes nothing. `estimate_campaign` on the draft. Tell the merchant how many customers it reaches, the credits it needs and, when shown, the balance. If nobody can be reached, the credits do not cover it, or the group is above the limit here, say so plainly with the numbers and stop. An SMS that reaches nobody, or a send refused as having nobody to send to, means no one in the group has subscribed to SMS for this store: say so, and recommend the same message by email or growing SMS subscribers. Credits are bought in Campaigns in the dashboard.

5. Ask to send. `send_campaign` sends a draft with no time now; `schedule_campaign` schedules a draft that has one. Either asks the merchant to confirm: their client shows them the message, group, count and credits, or the answer gives a link where they press Confirm in the Queek dashboard. Give that link exactly as returned. Do not ask them to type yes, and never confirm for them. Until an answer says sent true or scheduled true, nothing is sent or scheduled.

6. Check what happened. Changes nothing. Call `list_campaigns` once, and report only what it shows:
   - sending or completed with sent_count above 0: messages went out, with that count.
   - sending with sent_count 0: the send has started and nothing is counted yet. Say so and stop; do not check again.
   - scheduled: it is scheduled for the time shown. The group is counted and credits are charged at that time; if credits are short then, it does not send and the merchant is told.
   - still draft: it is waiting for the merchant to confirm. Say so and stop.
   - completed with sent_count 0: none went out; give the failed and skipped counts it shows.
   - failed or cancelled: say so, with the reason it shows. message_too_long means the SMS no longer fit one page at its time: with the merchant's yes, `unschedule_campaign` turns it back into a draft to shorten and schedule again.
   To cancel a schedule, ask the merchant first, then `unschedule_campaign` turns it back into a draft. Never cancel a schedule without their yes.

Stop after a short summary: the group, the channel, the count and credits, and whether it is sent, scheduled, or waiting for the merchant to confirm.
