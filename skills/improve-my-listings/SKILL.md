---
name: improve-my-listings
description: Use when the merchant wants stronger product listings with better photos, descriptions, or search visibility.
---

Tools come from the Queek OS connector. With no connector, run each as `queek call <tool> '<json>'` using the Queek CLI (`npm i -g @usequeek/cli`, then `queek auth login`); `queek tools --json` lists every tool's inputs. If a change needs the merchant's approval, the CLI prints a link: give it to them exactly as printed and never approve for them.

Fix weak listings one change at a time, showing each change before it is saved.

1. Find weak products with `list_products` and `get_product`: missing photo, short description. Find search gaps with `get_seo`.
2. Show each proposed fix to the merchant BEFORE calling any write tool: the photo to apply, the rewritten copy, the SEO values. STOP on anything they decline.
3. Only for approved fixes, apply them: photo with `set_product_image` (media id from `search_my_files`), copy with `update_product`, search gaps with `set_seo`. Never invent a media id or photo address.
4. Stop after reporting which listings changed and which were left alone.
