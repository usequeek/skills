# Queek skills

Skills that teach an AI agent how to run a Queek store: set it up, move an existing website over, add products from photos, improve listings, run a sale, build pages, check the day, bring customers back and win the first ones.

| Skill | Use it to |
| --- | --- |
| `set-up-my-store` | Take a store from empty to a verified storefront |
| `move-my-website-to-queek` | Bring your own existing site over: its look, brand, products, collections, pages and search settings, with products and pages as drafts |
| `add-products-from-photos` | Turn product photos into unpublished draft products |
| `improve-my-listings` | Strengthen photos, descriptions and search visibility, one approved change at a time |
| `run-a-sale` | Build a sale from a coupon, a collection and a homepage banner |
| `build-my-website` | Edit pages, sections, theme, blog posts and search settings |
| `edit-theme-code` | Write the store's own theme files (a landing page template, sections, its own CSS) as a draft, published only on your confirmation |
| `daily-store-check` | Get a short read-only summary of sales, orders and store health |
| `bring-customers-back` | Message past customers by SMS or email, with the count and cost shown first |
| `get-my-first-customers` | Get a store ready to sell, bring people in, then follow up |

## Install in Claude

**Claude Code**

```bash
claude plugin marketplace add usequeek/skills
claude plugin install queek-os@queek
```

**claude.ai, Claude Desktop and Cowork**: open Customize > Plugins > Add > Add marketplace, enter `usequeek/skills`, then open Queek OS and select Add. Connect Queek OS on the plugin's Connectors tab.

**If Plugins is not available on your plan**: download the repository ZIP, unzip it, zip one folder from `skills/`, and upload it at Customize > Skills (turn on code execution first). Add the Queek OS connector separately (https://mcp.usequeek.com/merchant/).

The `queek-os` plugin carries every skill in the table above and the Queek OS connector.

Updates: in Claude Code run `claude plugin marketplace update queek`, then `claude plugin update queek-os@queek`, or turn on auto-update for queek in /plugin > Marketplaces. On claude.ai, select Check for updates or turn on Sync automatically.

## Install with npx

```bash
npx skills add usequeek/skills
```

Pick the skills and the agents to install them for. Add `-g` to install across all your projects.

## What they need

The skills call Queek tools, so they need one of:

- **Queek OS connected to your AI client.** Add the connector at `https://mcp.usequeek.com/merchant/` and sign in. See [Queek OS](https://docs.usequeek.com/docs/queek-os).
- **The Queek CLI**, when your agent has no connector: `npm i -g @usequeek/cli`, then `queek auth login`. The skills then run each tool as `queek call <tool> '<json>'`.

Skills never publish, send or delete on their own: each change that matters waits for the merchant's yes.

## Learn more

- [usequeek.com/skill.md](https://usequeek.com/skill.md)
- [Queek OS docs](https://docs.usequeek.com/docs/queek-os)

## About this repository

This repository is the public distribution of the skills. It is generated from Queek's own source, so pull requests here cannot be merged as-is; open an issue with what you would change and we will make it at the source.

## License

MIT, see [LICENSE](LICENSE).
