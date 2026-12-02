---
name: get-my-first-customers
description: Use when the merchant wants customers or more sales on their Queek store, for example no orders yet, people ask but do not buy, posts get no results, or ads did not work. Gets the store ready to turn interest into orders, then brings people to it, then follows up, from the store's own data.
---

Tools come from the Queek OS connector. With no connector, run each as `queek call <tool> '<json>'` using the Queek CLI (`npm i -g @usequeek/cli`, then `queek auth login`, or `queek auth login --device` when there is no browser); `queek tools --json` lists every tool's inputs. Inside the JSON, write an apostrophe as \u0027. If it says there are several stores, ask the merchant which one and pass `--store <p_id>`; never pick one yourself. If a change needs the merchant's approval, the CLI prints a link: give it to them exactly as printed and never approve for them. The command exits with code 3 while it waits. Never run the same call again: that asks for a second approval. After they approve, check with `queek call confirmation_status '{"code":"<code>"}'` using the printed code, or add `--wait` (exit 0 approved, 4 refused).

Get the store ready to turn interest into orders, then bring people to it, then follow up. Work only from what the tools return for this store, never generic advice. Never invent a figure, price, link, code or date. Anything that changes the store happens only after the merchant says yes to that change.

1. Read the store. Changes nothing. Call `get_store_overview`, `get_store_health`, `list_products`, and `get_analytics` with report sources and days 0, which is the store's full history. Tell the merchant in a few short lines what is on sale, what stops people buying, and where orders have come from so far. If no product is published, or the health report shows customers cannot check out, offer set-up-my-store or improve-my-listings and STOP.

2. Get ready to sell. Changes the store, one item at a time, each only after a yes.
   - A published product not listed on the Queek marketplace: `update_product` with is_marketplace true. To list the whole store, the merchant goes to Marketplace in the dashboard side menu.
   - A first-order coupon: `create_coupon` once per customer, with the discount and end date the merchant gives. Never pick them yourself.
   - Before any paid ads, find the Meta and TikTok pixel apps with `list_apps` and give the link from `get_app_install_link` exactly as returned. The merchant installs them; never say one is installed.
   - Pay on delivery: you cannot see whether it is on. Ask the merchant to check Settings, Payment Methods, Accept cash on delivery.

3. Answer fast and close the chat. Changes the store only after a yes.
   - Chat inboxes first: Instagram and Telegram messages are answered in Inboxes in the dashboard side menu. The merchant connects them there.
   - Then the WhatsApp chat button. Read `get_storefront_apps`. If the WhatsApp chat app is not installed, give the `get_app_install_link` link for whatsapp-chat. If it is installed, switch the button on with `update_storefront_apps`. A new or changed number is shown to the merchant to confirm.
   - Write a short reply script in chat, no tool: greet, answer from the product's real details, give the price, and end with the product link exactly as `get_product` returned it, so the customer orders there.
   - To take an order for a customer who is still chatting, the merchant uses Orders, New order. People who started checkout and stopped are in Orders, the more actions menu, Abandoned checkouts.

4. Bring people in. Only the subscribe form changes the store.
   - Write three posts in chat, no tool. Each is about one real product from `get_product`, with its price and its link exactly as returned. The merchant posts them; never say a post went out.
   - The store link and QR code are in Settings, Business Info.
   - Subscribe form, after a yes: `update_storefront_apps` with subscribe on. Never invent a placement name. If the save fails, say so and skip it.

5. Follow up and measure. Only a campaign changes the store, after a yes.
   - To message past customers or subscribers, follow bring-customers-back: it saves the message as a draft with `create_campaign`, and `send_campaign` sends it only once the merchant confirms, paid from their own campaign credits. Never say it was sent until `list_campaigns` shows it.
   - SMS reaches only customers who subscribed to SMS for this store, which in a new store may be nobody. They subscribe with the checkbox when they add their phone on the storefront or the switch in their account, or the merchant's staff mark a customer who agreed, in the dashboard; you cannot do that here. A customer who stopped SMS themselves can only subscribe again from their own account. If `estimate_campaign` shows no SMS reach, recommend email. An SMS uses plain letters and punctuation: one curly quote, long dash or emoji cuts it to 70 characters.
   - Call `get_analytics` with report sources and with report orders, both with days 0. Say where orders came from and give one next step. Untracked is not the same as direct. Suggest ads only once the store turns visits into orders.

Stop after a short summary: what changed in the store, what the merchant still does in the dashboard, and the one next step.
