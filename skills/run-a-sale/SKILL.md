---
name: run-a-sale
description: Use when the merchant wants to run a sale, discount, or promotion on their Queek store.
---

Tools come from the Queek OS connector. With no connector, run each as `queek call <tool> '<json>'` using the Queek CLI (`npm i -g @usequeek/cli`, then `queek auth login`); `queek tools --json` lists every tool's inputs. If a change needs the merchant's approval, the CLI prints a link: give it to them exactly as printed and never approve for them.

Build a sale as a coupon plus a collection plus a homepage banner, in order.

1. Call `list_products` so the merchant picks exactly which products go on sale. If the request is vague, ask and STOP until the products are named.
2. Confirm the discount terms (code, percentage or amount, expiry) with the merchant, then call `create_coupon`. Never invent a coupon code.
3. Create the sale collection with `create_collection`, then attach the products with `add_products_to_collection`.
4. Announce it on the storefront with `add_page_section` on the homepage.
5. Stop after reporting the coupon code, the collection, and the banner. Never invent page addresses or store links; give a link only exactly as a tool returned it.
