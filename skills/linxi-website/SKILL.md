---
name: linxi-website
description: Build or change a website in the person's Linxi account (My websites) -- start a site, write pages, the header and menu, the brand, and contact forms. Use when they ask for a website, a landing page or changes to one they host on Linxi.
---

# Building a website in Linxi

1. Call `website_builder_guide` once and follow it: it is Linxi's own guide to the page markup, the brand, the menu and the forms, and it is kept up to date by Linxi.
2. Call `my_websites` to see what exists before changing anything. Read a page with `read_website_page` before rewriting it.
3. A new site: `start_website`, then rewrite each page with `update_website_page`, the header and footer with `set_website_part`, colours and fonts with `set_website_brand`, and add a contact form with `add_website_form`.
4. Use only facts the person gave you or that are already on their site. Where something is missing, write a clear `[placeholder]` and list the placeholders for them at the end.
5. Nothing goes live from you. A site nobody else can see yet is simply saved; a live site's changes wait in its test site until the person presses Publish in My websites. Tell them where to look.
