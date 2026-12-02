---
name: daily-store-check
description: Use when the merchant asks how their store is doing today or wants a daily check-in on sales, orders, and store health.
---

Tools come from the Queek OS connector. With no connector, run each as `queek call <tool> '<json>'` using the Queek CLI (`npm i -g @usequeek/cli`, then `queek auth login`, or `queek auth login --device` when there is no browser); `queek tools --json` lists every tool's inputs. Inside the JSON, write an apostrophe as \u0027. If it says there are several stores, ask the merchant which one and pass `--store <p_id>`; never pick one yourself. If a change needs the merchant's approval, the CLI prints a link: give it to them exactly as printed and never approve for them. The command exits with code 3 while it waits. Never run the same call again: that asks for a second approval. After they approve, check with `queek call confirmation_status '{"code":"<code>"}'` using the printed code, or add `--wait` (exit 0 approved, 4 refused).

Give a short read-only summary of what matters today. This skill changes nothing.

1. Call `get_analytics` for recent sales, `list_orders` for orders still needing the merchant, and `get_store_health` for open findings.
2. Report a short summary with the 3 actions that matter today, most urgent first.
3. Stop after the summary. If the merchant picks one of the actions, switch to the skill that owns it instead of improvising. Never invent figures, order numbers, or page addresses.
