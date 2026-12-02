---
name: set-up-my-store
description: Use when the merchant asks to set up their store, choose a theme, or build their storefront pages.
---

Tools come from the Queek OS connector. With no connector, run each as `queek call <tool> '<json>'` using the Queek CLI (`npm i -g @usequeek/cli`, then `queek auth login`, or `queek auth login --device` when there is no browser); `queek tools --json` lists every tool's inputs. Inside the JSON, write an apostrophe as \u0027. If it says there are several stores, ask the merchant which one and pass `--store <p_id>`; never pick one yourself. If a change needs the merchant's approval, the CLI prints a link: give it to them exactly as printed and never approve for them. The command exits with code 3 while it waits. Never run the same call again: that asks for a second approval. After they approve, check with `queek call confirmation_status '{"code":"<code>"}'` using the printed code, or add `--wait` (exit 0 approved, 4 refused).

Take a store from empty to a verified storefront, confirming the destructive step.

1. Call `get_store_overview` to learn the profile, catalogue counts, collections, pages, and theme.
2. When the merchant asks which theme suits them, call `recommend_themes` and present the ranked reasons. Ask which one to use and STOP until they choose.
3. Switch with `change_theme` only after the merchant names the theme. Queek asks them to confirm; if they decline, stop and keep the current theme.
4. Call `build_full_store` only with the merchant's authorization to go live: it PUBLISHES the built homepage and pages to the public storefront. For a draft-only homepage, use `build_homepage` with publish false instead. Then call `get_store_health` to verify.
5. Fix what the health report flags, then call `validate_page` on the homepage.
6. Stop after a short summary: what was built, what went live, the health score, and anything still needing the merchant. Never invent page addresses or store links; give a link only exactly as a tool returned it.
