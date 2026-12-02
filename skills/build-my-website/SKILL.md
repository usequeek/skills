---
name: build-my-website
description: Use when the merchant asks for storefront pages, page sections, blog posts, or page search settings after their store is set up.
---

Tools come from the Queek OS connector. With no connector, run each as `queek call <tool> '<json>'` using the Queek CLI (`npm i -g @usequeek/cli`, then `queek auth login`); `queek tools --json` lists every tool's inputs. If a change needs the merchant's approval, the CLI prints a link: give it to them exactly as printed and never approve for them.

Build and refine pages, blog, and search settings. Preview everything; publish only when asked.

1. Read before writing: call `list_pages` and `get_page` for the page in question, and `get_page_section` for a section's full text. Find a phrase across pages with `search_page_content`.
2. Change sections with `add_page_section`, `update_page_section`, `move_page_section`, or `remove_page_section`, using only the fields the page listing shows for that section type. Recolour with `update_theme_colors`, and reach the finer design (surface tones, fonts, corners, motion) with `update_theme_tokens`; set the Shop, Collections and Blog page banners with `update_page_banner`; change the header (logo, announcement bar, icons) with `update_theme_header` and the footer with `update_theme_footer`. Change the storefront's own button, link and label wording (e.g. "Continue shopping") with `get_theme_text` to find the key, then `update_theme_text`; page content stays with the page tools. Set the store logo or banner with `update_business_profile` and the media id `upload_image` returned. Add writing with `create_post` — drafts only, never pass publish true unless the merchant explicitly asked to publish — and search settings with `set_seo`. Never invent a media id, photo address, or page address.
3. Validate saved work with `get_page` and `validate_page`. Use `check_live_page` only for pages meant to be live: never claim a saved draft is live, and never force publication — or fail a valid saved draft — just to satisfy a live check.
4. Toggle page visibility with `set_page_published` (publishing puts the page's draft live; `get_draft_preview_url` links to the draft first), or post visibility with `set_post_published`, only when the merchant explicitly asks for it. `discard_page_draft` returns a page to its published version. Destructive removals ask the merchant to confirm (in their client, or through the approval link); never confirm on their behalf.
5. Stop after reporting what changed and the validation result. Give a page link only exactly as `check_live_page` returned it; when it returns only a relative dashboard path or no URL, name the dashboard location in words without fabricating a hyperlink.
