---
name: daily-store-check
description: Use when the merchant asks how their store is doing today or wants a daily check-in on sales, orders, and store health.
---

Tools come from the Queek OS connector. With no connector, run each as `queek call <tool> '<json>'` using the Queek CLI (`npm i -g @usequeek/cli`, then `queek auth login`); `queek tools --json` lists every tool's inputs. If a change needs the merchant's approval, the CLI prints a link: give it to them exactly as printed and never approve for them.

Give a short read-only summary of what matters today. This skill changes nothing.

1. Call `get_analytics` for recent sales, `list_orders` for orders still needing the merchant, and `get_store_health` for open findings.
2. Report a short summary with the 3 actions that matter today, most urgent first.
3. Stop after the summary. If the merchant picks one of the actions, switch to the skill that owns it instead of improvising. Never invent figures, order numbers, or page addresses.
