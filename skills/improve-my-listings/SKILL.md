---
name: improve-my-listings
description: Use when the merchant wants stronger product listings with better photos, descriptions, or search visibility.
---

Tools come from the Queek OS connector. With no connector, run each as `queek call <tool> '<json>'` using the Queek CLI (`npm i -g @usequeek/cli`, then `queek auth login`, or `queek auth login --device` when there is no browser); `queek tools --json` lists every tool's inputs. Inside the JSON, write an apostrophe as \u0027. If it says there are several stores, ask the merchant which one and pass `--store <p_id>`; never pick one yourself. If a change needs the merchant's approval, the CLI prints a link: give it to them exactly as printed and never approve for them. The command exits with code 3 while it waits. Never run the same call again: that asks for a second approval. After they approve, check with `queek call confirmation_status '{"code":"<code>"}'` using the printed code, or add `--wait` (exit 0 approved, 4 refused).

Fix weak listings one change at a time, showing each change before it is saved.

1. Find weak products with `list_products` and `get_product`: missing photo, short description. Find search gaps with `get_seo`.
2. Show each proposed fix to the merchant BEFORE calling any write tool: the photo to apply, the rewritten copy, the SEO values. STOP on anything they decline.
3. Only for approved fixes, apply them: photo with `set_product_image` (media id from `search_my_files`), copy with `update_product`, search gaps with `set_seo`. Never invent a media id or photo address.
4. Stop after reporting which listings changed and which were left alone.
