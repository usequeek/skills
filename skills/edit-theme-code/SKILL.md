---
name: edit-theme-code
description: Use when the merchant wants a page or a part of their storefront designed beyond what sections and theme settings can do, by writing their store's own theme files (a landing page template, a section, a snippet, the store's own CSS).
---

Tools come from the Queek OS connector. With no connector, run each as `queek call <tool> '<json>'` using the Queek CLI (`npm i -g @usequeek/cli`, then `queek auth login`, or `queek auth login --device` when there is no browser); `queek tools --json` lists every tool's inputs. Inside the JSON, write an apostrophe as '. If it says there are several stores, ask the merchant which one and pass `--store <p_id>`; never pick one yourself. If a change needs the merchant's approval, the CLI prints a link: give it to them exactly as printed and never approve for them. The command exits with code 3 while it waits. Never run the same call again: that asks for a second approval. After they approve, check with `queek call confirmation_status '{"code":"<code>"}'` using the printed code, or add `--wait` (exit 0 approved, 4 refused).

Write the store's own theme files over its theme. Everything you write lands in a draft that shoppers never see; only the merchant's own confirmation puts it live. Try the page and theme tools first: write code only for what they cannot do.

Rules every file must follow (a save that breaks one is refused or fails its check):
- Only these files: templates/page.<name>.liquid, sections/<type>--<variant>.liquid, snippets/<name>.liquid and assets/store.css (it loads after the theme's own stylesheet). Never layout, config or locales files, and never the theme's own assets/theme.css.
- A new page template gets a name of its own: page.lp- followed by 6 random hex characters (for example templates/page.lp-4f9a2c.liquid), new for every landing page. Never page.about, page.contact, page.faq or page.landing: every page built with that name would change.
- No JavaScript: no .js files, no script tags, no inline event handlers.
- Colours come from the store's tokens, var(--brand-bg), var(--brand-surface), var(--brand-text), var(--brand-text-muted), var(--brand-primary), var(--brand-accent), var(--brand-border): never a fixed colour, so the merchant's colour settings keep working.
- Words come from the page's blocks and the section's settings, never typed into the template: the merchant edits them, and they translate. Keep the page's own content output that templates/page.liquid has, and style around it.
- A form posts only to a store route ({{ routes.cart_url }} and the other routes values) or a same-site path starting with a single slash. No iframes. No address off the store: images and url() only from Queek's own media host or the theme's own files.

Steps:
1. Read first: `get_theme_code` lists every file with its status (theme, changed, new) and the draft's rev; read templates/page.liquid and any section you adapt with `get_theme_code` and its path.
2. Write everything in ONE `write_theme_code` call (up to 100 files, at most 128 KB each and 6 MB in one save; split a bigger change over several saves, waiting for each check) with base_rev set to that rev. It waits for the check: fix each finding (rule, file, line) and write again with the new rev until check_status is passed. Give the merchant the preview link it returns, exactly as returned; it shows the draft on their own store.
3. Make the page use the template: `build_page` for a new page, then `update_page` with fields {"template": "lp-4f9a2c"} (the name without page. and .liquid). Until the code is published the page shows the theme's normal page template.
4. Publish only when the merchant asks: `publish_theme_code`. It checks the whole theme first (a rejection comes back as cold_findings: fix them and write again), then asks the merchant to confirm; only their press publishes. A schema_confirm_required answer lists pages that lose section settings: tell the merchant, and call again with accept_page_setting_loss true only on their yes.
5. Verify with `check_live_page` for the page, and give the merchant the link it returns.

When the theme has an update, `get_theme_code` with view update says so. Work through it with `resolve_theme_update`: check, then decide each listed file with the merchant (mine keeps their file, theirs takes the theme's), then apply, which the merchant confirms. Nothing changes live before that. Taking a file back to the theme's own is `write_theme_code` with remove; discard drops the whole draft. Never confirm anything on the merchant's behalf.
