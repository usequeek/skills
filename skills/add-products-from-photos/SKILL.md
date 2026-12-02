---
name: add-products-from-photos
description: Use when the merchant attaches product photos in chat or asks to turn photos into products on their Queek store.
---

Tools come from the Queek OS connector. With no connector, run each as `queek call <tool> '<json>'` using the Queek CLI (`npm i -g @usequeek/cli`, then `queek auth login`, or `queek auth login --device` when there is no browser); `queek tools --json` lists every tool's inputs. Inside the JSON, write an apostrophe as \u0027. If it says there are several stores, ask the merchant which one and pass `--store <p_id>`; never pick one yourself. If a change needs the merchant's approval, the CLI prints a link: give it to them exactly as printed and never approve for them. The command exits with code 3 while it waits. Never run the same call again: that asks for a second approval. After they approve, check with `queek call confirmation_status '{"code":"<code>"}'` using the printed code, or add `--wait` (exit 0 approved, 4 refused).

Turn each attached photo into an unpublished draft product in one pass; publishing is the merchant's one approval.

1. For each photo attached in this chat, call `upload_image` once and keep the media_id it returns. For a link the merchant pasted, call `upload_image_from_url` instead; the CLI has no chat attachments, so there it always takes a link. With the CLI, use an https link the merchant gives, or a photo already in their store files (`search_my_files`). A file on this computer cannot be sent: ask them to upload it in the dashboard, and never upload it anywhere yourself. Never invent a download URL, media id, or photo address.
2. Check the essential facts BEFORE any preview or creation: use the title, price, description, and collection the merchant gave, plus title and description suggestions grounded in those supplied facts. Never invent a price or unobservable attributes from the photo — ask for the essential missing facts (at minimum the price) and STOP until they answer.
3. If the merchant explicitly asked to preview or approve before anything is created, STOP after presenting the plan (one product per photo with its title, price, description, and collection) and create nothing until they approve.
4. Otherwise call `create_products` once with one product per photo, each carrying its own media_id. Products are created unpublished, so customers see nothing yet.
5. Show what was created (the draft cards) and ask what to change: prices, names, descriptions, or anything to delete. Apply changes with `update_product` or `delete_product`.
6. Only when the merchant says to, make products live with `publish_product`, one call per product. Never publish on your own.
